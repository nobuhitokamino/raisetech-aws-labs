# IAM・OIDC設計

## 1. 概要

GitHub ActionsからTerraformを使用してAWS環境を構築・更新・削除するために、OIDC認証とIAM権限の分離を実装しました。

AdministratorAccessなどの広範な権限を付与するのではなく、今回のTerraform環境で必要となるAPI操作を調査し、対象リソース、リージョン、タグ、条件キーなどを使用して権限を制限しています。

### 1.1 設計目的

- AWSの長期アクセスキーを使用しないCI/CDの実現
- PlanとApplyの権限分離
- 対象プロジェクト以外への影響の軽減
- 意図しないAWSリソースの作成・変更・削除の防止
- IAM Role作成時の権限昇格リスクの軽減
- Terraform StateとPlanファイルの保護
- IAMポリシーのコード管理と保守性の向上

### 1.2 対象環境

| 項目 | 設定 |
|---|---|
| プロジェクト | raisetech-aws-labs |
| AWSリージョン | ap-northeast-1 |
| Terraform環境 | dev |
| 認証方式 | OpenID Connect（OIDC） |
| OIDC Provider | token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |
| 対象ブランチ | main |

## 2. IAM全体構成

```mermaid
flowchart TD
    GH["GitHub Actions"]

    GH --> PLAN["Plan Job"]
    GH --> APPROVAL["Environment承認"]
    APPROVAL --> APPLY["Apply / Destroy Job"]

    PLAN --> STS1["AWS STS / OIDC"]
    APPLY --> STS2["AWS STS / OIDC"]

    STS1 --> PLANROLE["RaiseTechTerraformCDRole"]
    STS2 --> APPLYROLE["RaiseTechTerraformApplyRole"]

    PLANROLE --> READ["AWSリソース参照"]
    PLANROLE --> STATE["S3 State Backend"]
    PLANROLE --> STORAGE["S3 Plan Storage"]

    APPLYROLE --> STATE
    APPLYROLE --> STORAGE
    APPLYROLE --> AWS["AWSリソース管理"]

    APPLYROLE --> IAM["EC2用IAM Role作成"]
    BOUNDARY["Permissions Boundary"] -.-> IAM

    IAM --> EC2["EC2 / Spring Boot"]
    EC2 --> SECRET["Secrets Manager"]
    EC2 --> LOGS["CloudWatch Logs"]
```

GitHub Actionsでは、OIDCを使用してAWS STSから一時的な認証情報を取得します。

PlanとApplyでは異なるIAM Roleを使用し、実際にAWSリソースを変更するJobにはEnvironmentによる承認を設定しています。

## 3. IAM Roleの構成

| IAM Role | 用途 | 管理方法 |
|---|---|---|
| RaiseTechTerraformCDRole | Terraform Plan | 事前準備 |
| RaiseTechTerraformApplyRole | Terraform Apply・Destroy | 事前準備 |
| raisetech-tf-app-role | EC2上のアプリケーション実行 | Terraform |

CI/CD用IAM RoleはTerraformによる環境構築前に準備しています。

CI/CD用IAM Role自体をdev環境のTerraform管理対象に含めないことで、環境削除後も再構築に必要な認証基盤を維持できるようにしています。

### 3.1 Plan Role

`RaiseTechTerraformCDRole` はTerraform Planを実行するためのIAM Roleです。

主に以下の権限を付与しています。

- Terraform管理対象リソースの参照
- Data Sourceの取得
- Terraform Stateの読み取り
- Stateロックの取得・解除
- Plan保存用S3バケットへのアップロード

AWSインフラを構築・更新・削除する権限は付与していません。

ただし、Stateロックの管理やPlanファイルのアップロードに必要な書き込み権限があるため、完全な読み取り専用Roleではありません。

### 3.2 Apply Role

`RaiseTechTerraformApplyRole` はTerraform ApplyおよびDestroyを実行するためのIAM Roleです。

主に以下の権限を付与しています。

- Terraform管理対象のAWSリソースの作成・更新・削除
- Terraform Stateの読み取り・更新
- Stateロックの取得・解除
- Plan保存用S3バケットからの取得・削除
- EC2用IAM RoleおよびInstance Profileの管理
- デプロイ後のTarget Health確認

Apply Roleは実際にAWSリソースを変更できるため、GitHub Environmentによる承認を必須としています。

今回の環境ではApplyとDestroyで同じIAM Roleを使用しています。通常のCDで削除を禁止する制御は、IAMだけではなくワークフロー内のPlan検証によって実現しています。

### 3.3 EC2用IAM Role

`raisetech-tf-app-role` はEC2上のアプリケーションがAWSサービスへアクセスするためのIAM Roleです。

以下の用途に使用します。

- Secrets ManagerからRDSの認証情報を取得する
- CloudWatch Agentによってアプリケーションログを送信する

EC2にはIAM Instance Profileを関連付けています。

また、Permissions Boundaryを設定し、EC2用IAM Roleが取得できる権限の上限を制限しています。

## 4. OIDC認証

### 4.1 認証の仕組み

GitHub ActionsとAWSの認証にはOIDCを使用しています。

1. GitHub ActionsがOIDCトークンを取得する。
2. AWS STSにOIDCトークンを渡す。
3. AWSがIAM Roleの信頼ポリシーを検証する。
4. 条件を満たす場合に一時的な認証情報を発行する。
5. GitHub Actionsが認証情報を使用してAWS APIを実行する。

GitHub SecretsにAWSの長期アクセスキーを登録する必要はありません。

AWS認証を行うWorkflowには以下の権限を設定しています。

```yaml
permissions:
  contents: read
  id-token: write
```

`contents: read` はリポジトリの読み取りに使用します。

`id-token: write` はGitHubのOIDCトークンを取得するために必要な権限です。AWSリソースへの書き込み権限を直接付与するものではありません。

### 4.2 信頼ポリシーと権限ポリシー

| ポリシー | 役割 |
|---|---|
| 信頼ポリシー | 誰がIAM Roleを引き受けられるかを定義する |
| 権限ポリシー | IAM Roleを引き受けた後に実行できる操作を定義する |
| Permissions Boundary | IAM Roleなどが取得できる権限の上限を定義する |

信頼ポリシーと権限ポリシーを組み合わせることで、認証できる主体と認証後に実行できる操作の両方を制限しています。

### 4.3 Plan Roleの信頼ポリシー

Plan Roleでは対象リポジトリのmainブランチからの認証のみを許可しています。

主な信頼条件は以下のとおりです。

| 条件 | 設定 |
|---|---|
| Federated Principal | GitHub OIDC Provider |
| Action | sts:AssumeRoleWithWebIdentity |
| aud | sts.amazonaws.com |
| sub | 対象リポジトリのmainブランチ |

`sub` は以下の形式で指定しています。

```text
repo:<OWNER>@<OWNER_ID>/<REPOSITORY>@<REPOSITORY_ID>:ref:refs/heads/main
```

リポジトリ名だけでなく、所有者IDとリポジトリIDを含む形式を使用しています。

検証期間中は `terraform-plan-verify` Environmentからの認証も一時的に許可していましたが、正式運用向けの設定変更時に撤去しました。

### 4.4 Apply Roleの信頼ポリシー

Apply Roleでは対象リポジトリの以下のEnvironmentからの認証を許可しています。

- terraform-apply
- terraform-destroy

`sub` は以下の形式で指定しています。

```text
repo:<OWNER>@<OWNER_ID>/<REPOSITORY>@<REPOSITORY_ID>:environment:terraform-apply

repo:<OWNER>@<OWNER_ID>/<REPOSITORY>@<REPOSITORY_ID>:environment:terraform-destroy
```

Environmentを使用するJobでは、OIDCのSubjectにEnvironment名が含まれます。

そのため、mainブランチのみに認証元を制限するためには、IAM信頼ポリシーだけでなくGitHub Environment側のブランチ制限も必要となります。

### 4.5 GitHub Environment

| 設定 | terraform-apply | terraform-destroy |
|---|---|---|
| Required reviewers | 有効 | 有効 |
| 許可ブランチ | main | main |
| 自己承認 | 許可 | 許可 |
| 管理者による承認バイパス | 無効 | 無効 |

個人の学習環境であるため自己承認を許可しています。

実運用では、作業者と承認者を分離することが望ましいと考えています。

## 5. IAM権限の設計方針

### 5.1 Actionの制限

Terraformによる構築、Refresh、更新、削除に必要なAWS APIを調査し、必要なActionを個別に許可しています。

サービス全体を許可するワイルドカードではなく、可能な限りAPI単位で定義しています。

### 5.2 Resourceの制限

リソースレベルの権限制御が可能なAPIについては、ARNを使用して対象リソースを制限しています。

対象となる主なリソース名は以下のとおりです。

| リソース | 名前 |
|---|---|
| ALB | raisetech-tf-alb |
| Target Group | raisetech-tf-alb-tg |
| RDS | raisetech-tf-rds |
| Web ACL | raisetech-tf-waf |
| SNS Topic | raisetech-tf-monitoring-alerts |
| EC2用IAM Role | raisetech-tf-app-role |
| Instance Profile | raisetech-tf-app-instance-profile |
| ALBログ用S3 | raisetech-tf-alb-logs-* |

AWS APIによってはリソースレベルの権限制御に対応していないため、必要な範囲で `Resource: "*"` を使用しています。

すべてのActionを特定のARNに限定できるわけではありません。

### 5.3 リージョンの制限

対応しているAPIでは、以下の条件キーを使用しています。

```json
"Condition": {
  "StringEquals": {
    "aws:RequestedRegion": "ap-northeast-1"
  }
}
```

今回の学習環境は東京リージョンを対象とするため、不要なリージョンでの操作を制限しています。

IAMなどのグローバルサービスや、APIごとの条件キーの対応状況については、個別に考慮しています。

### 5.4 タグによる権限制御

TerraformのAWS ProviderにDefault Tagsを設定しています。

```hcl
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project   = "raisetech-aws-labs"
      ManagedBy = "Terraform"
    }
  }
}
```

主に以下の条件キーを利用しています。

| 条件キー | 用途 |
|---|---|
| aws:RequestTag/Project | 作成時などに指定されたProjectタグを確認する |
| aws:ResourceTag/Project | 既存リソースのProjectタグを確認する |
| aws:TagKeys | 操作対象となるタグキーを制限する |
| ec2:CreateAction | EC2関連リソースの作成に伴うタグ付与を制限する |

作成時には対象プロジェクトのタグを要求し、既存リソースの変更・削除時にはProjectタグを確認する方式を採用しています。

ただし、タグによる権限制御の対応状況はAWSサービスやAPIごとに異なるため、ARNやその他の条件キーも組み合わせています。

## 6. IAMポリシーテンプレート

### 6.1 ディレクトリ構成

```text
iam/
├── README.md
└── policies/
    ├── raisetech-alb-write.json.tpl
    ├── raisetech-ec2-boundary.json.tpl
    ├── raisetech-ec2-read.json.tpl
    ├── raisetech-ec2-write.json.tpl
    ├── raisetech-iam-write.json.tpl
    ├── raisetech-logs-write.json.tpl
    ├── raisetech-monitoring-write.json.tpl
    ├── raisetech-network-write.json.tpl
    ├── raisetech-rds-write.json.tpl
    ├── raisetech-s3-write.json.tpl
    ├── raisetech-security-write.json.tpl
    ├── raisetech-sns-write.json.tpl
    ├── raisetech-waf-log-delivery.json.tpl
    └── raisetech-waf-write.json.tpl
```

### 6.2 ポリシー一覧

| テンプレート | 主な役割 |
|---|---|
| raisetech-alb-write | ALB・Target Group・Listenerの管理 |
| raisetech-ec2-boundary | EC2用IAM RoleのPermissions Boundary |
| raisetech-ec2-read | EC2・ネットワークリソースの参照 |
| raisetech-ec2-write | EC2の起動・終了、AMI参照 |
| raisetech-iam-write | EC2用IAM Role・Instance Profileの管理 |
| raisetech-logs-write | CloudWatch Log Groupの管理 |
| raisetech-monitoring-write | CloudWatch Alarm・Dashboardの管理 |
| raisetech-network-write | Subnet・IGW・Route Table・VPCの一部操作 |
| raisetech-rds-write | RDS・関連するSecretの作成・管理 |
| raisetech-s3-write | ALBアクセスログ用S3の管理 |
| raisetech-security-write | Security Group・通信ルールの管理 |
| raisetech-sns-write | SNS Topic・メール購読の管理 |
| raisetech-waf-log-delivery | WAFログ配信に必要な権限 |
| raisetech-waf-write | Web ACL・ALB関連付け・ログ設定の管理 |

サービスや用途ごとにポリシーを分割することで、必要な権限の把握と変更時の影響範囲の確認を容易にしています。

### 6.3 ポリシーの管理方式

IAMポリシーは、用途に応じてカスタマー管理ポリシー、インラインポリシー、AWS管理ポリシーを使用しています。

| 種類 | 主な用途 |
|---|---|
| カスタマー管理ポリシー | AWSサービスごとの操作権限、Permissions Boundary |
| インラインポリシー | Role固有の参照権限、State・Plan保存用S3へのアクセスなど |
| AWS管理ポリシー | EC2用CloudWatchAgentServerPolicy |

リポジトリには14個のポリシーテンプレートを保存しています。

ただし、現在AWS上で使用しているすべてのインラインポリシーや信頼ポリシーがテンプレート化されているわけではありません。

そのため、現在のリポジトリだけでIAM環境全体を自動再現できる構成にはなっていません。

### 6.4 プレースホルダー

環境固有の情報を直接記載しないように、ポリシーテンプレートでは以下のプレースホルダーを使用しています。

| プレースホルダー | 用途 |
|---|---|
| `__ACCOUNT_ID__` | AWSアカウントID |
| `__EC2_KEY_NAME__` | EC2用キーペア名 |
| `__KMS_KEY_ID__` | 対象KMSキーのID |
| `__NOTIFICATION_EMAIL__` | SNS通知先メールアドレス |

実際にポリシーを作成する際には、使用環境に応じた値に置き換える必要があります。

## 7. サービス別の権限制御

### 7.1 EC2

EC2の起動では主に以下の制限を設けています。

| 項目 | 制限 |
|---|---|
| インスタンスタイプ | t3.micro |
| リージョン | ap-northeast-1 |
| AMI | Amazon所有のAMI |
| AMI取得 | 指定したAmazon Linux 2023のSSM Parameter |
| キーペア | 指定したキーペア |
| Subnet・Security Group | 対象プロジェクトのタグが付いたリソース |
| インスタンス終了 | 対象プロジェクトのタグが付いたEC2 |

EC2の起動に必要なインスタンス、AMI、Subnet、Security Group、EBS Volume、Network Interfaceなどの権限を個別に定義しています。

### 7.2 RDS

RDSの作成時には以下の条件を設定しています。

| 項目 | 制限 |
|---|---|
| DBインスタンス識別子 | raisetech-tf-rds |
| Database Engine | MySQL |
| Database Class | db.t3.micro |
| Storage Size | 20 GiB |
| Storage Encryption | 有効 |
| Public Access | 無効 |
| Multi-AZ | 無効 |
| マスターパスワード | Secrets Managerによる管理 |

学習環境として必要な構成に限定することで、セキュリティとコストの両方を考慮しています。

現在のポリシーではRDSの任意の設定変更を許可していません。構成変更によっては追加のIAM権限が必要となります。

### 7.3 ALB・WAF

ALBとTarget Groupは指定したリソース名とProjectタグを中心に制限しています。

Listenerの作成ではHTTPプロトコルを条件として指定しています。

WAFについても対象Web ACLとALBを中心に操作権限を定義しています。

一部のWAF APIやログ配信APIでは、リソースを限定できないため、リージョンによる制限を使用しています。

### 7.4 CloudWatch・SNS

CloudWatch Alarmでは、今回の構成で使用する5種類のアラームをARNで指定しています。

アラームの通知先についても、指定したSNS Topicに制限しています。

SNSのメール購読では以下の条件を指定しています。

- 対象SNS Topic
- emailプロトコル
- 指定した通知先メールアドレス

これにより、意図しない通知先へのメール購読作成を制限しています。

### 7.5 S3

ALBアクセスログ用S3の操作権限は、`raisetech-tf-alb-logs-*` の名前を持つバケットに限定しています。

ログオブジェクトの削除については、バケットの所有アカウントも条件として指定しています。

State管理用S3とPlan保存用S3については、別の権限ポリシーで管理しています。

## 8. Permissions Boundary

### 8.1 導入目的

Apply RoleはTerraformを使用してEC2用IAM Roleを作成する権限を持っています。

IAM Roleの作成、権限ポリシーの設定、PassRoleなどを広範に許可すると、作成したIAM Roleを経由して権限が拡大する可能性があります。

そのため、EC2用IAM RoleにPermissions Boundaryを設定しています。

### 8.2 権限の上限

Permissions Boundaryとして以下のカスタマー管理ポリシーを使用します。

```text
RaiseTechEC2PermissionsBoundary
```

対応するテンプレートは以下です。

[raisetech-ec2-boundary.json.tpl](policies/raisetech-ec2-boundary.json.tpl)

主に以下の権限を上限として定義しています。

| AWSサービス | 許可対象 |
|---|---|
| Secrets Manager | 対象RDSインスタンスに関連するSecretの取得 |
| CloudWatch Logs | アプリケーション用Log Streamの参照・作成・ログ送信 |
| CloudWatch Logs | 東京リージョンのLog Group参照 |

Permissions Boundary自体は権限を付与するものではありません。

IAM Roleに付与された権限ポリシーとPermissions Boundaryの両方で許可されている操作が、通常のアイデンティティベースの権限として実行可能になります。

明示的なDenyやその他のポリシーによる制限も適用されます。

### 8.3 Terraformでの設定

Application ModuleのIAM Roleに以下の設定を追加しています。

```hcl
resource "aws_iam_role" "app" {
  name                 = "raisetech-tf-app-role"
  assume_role_policy   = data.aws_iam_policy_document.ec2_assume_role.json
  permissions_boundary = var.ec2_permissions_boundary_arn
}
```

Root ModuleからPermissions BoundaryのARNを渡しています。

これにより、EC2用IAM Roleの作成時にPermissions Boundaryが関連付けられる構成としています。

Permissions Boundary用のカスタマー管理ポリシーは事前に準備する必要があります。

### 8.4 IAM操作の制限

Apply RoleのIAM管理権限では、以下の制御を行っています。

- 作成可能なIAM Role名を限定する
- IAM Roleの作成時にPermissions Boundaryを要求する
- アタッチ可能なAWS管理ポリシーを限定する
- インラインポリシーの設定対象を限定する
- Instance Profile名を限定する
- IAM Roleの作成・権限ポリシー設定・Role削除など、特定のIAM操作にPermissions Boundaryの条件を設定する

これらの制御によってIAM Roleの作成に伴う権限昇格リスクを軽減しています。

Permissions Boundaryのみですべての権限昇格経路を防止できることを保証するものではありません。

### 8.5 PassRoleの制限

Apply Roleに対して、EC2用IAM RoleをEC2サービスへ渡す権限を付与しています。

条件キーには以下を使用しています。

```json
"Condition": {
  "StringEquals": {
    "iam:PassedToService": "ec2.amazonaws.com"
  }
}
```

対象IAM Roleも `raisetech-tf-app-role` に限定しています。

任意のIAM Roleを任意のAWSサービスに渡す権限は付与していません。

## 9. Terraform StateとPlanファイルの保護

### 9.1 State管理権限

| 操作 | Plan Role | Apply Role |
|---|---|---|
| State読み取り | 許可 | 許可 |
| State書き込み | 許可しない | 許可 |
| State削除 | 許可しない | 許可しない |
| Lock取得 | 許可 | 許可 |
| Lock読み取り | 許可 | 許可 |
| Lock解除 | 許可 | 許可 |

State保存先のオブジェクトキーを限定しています。

```text
raisetech-aws-labs/dev/terraform.tfstate
```

S3 Native Lockingを使用するため、対応する `.tflock` オブジェクトへのアクセス権限も付与しています。

State管理用S3バケットは別のTerraformプロジェクトと共有していますが、保存先キーとIAM権限によってアクセス範囲を分離しています。

### 9.2 Plan保存権限

| 操作 | Plan Role | Apply Role |
|---|---|---|
| PutObject | 許可 | 許可しない |
| GetObject | 許可しない | 許可 |
| DeleteObject | 許可しない | 許可 |

Plan保存用S3では、以下のオブジェクトキー形式を使用しています。

```text
dev/<GITHUB_RUN_ID>/<GITHUB_RUN_ATTEMPT>/tfplan
```

Plan RoleはPlanをアップロードし、Apply Roleは保存されたPlanの取得と削除を行います。

アップロードと取得の権限を分離することで、Planファイルへの不要なアクセスを制限しています。

また、S3バケットポリシーによるConditional Writeの要求と、SHA-256によるPlanファイルの整合性検証を組み合わせています。

詳細は[Terraform CI/CD詳細設計](../terraform/docs/cicd-design.md)を参照してください。

### 9.3 SSE-KMS採用時の権限設計

現在のPlan保存用S3ではSSE-S3（AES256）を使用しています。

実運用でSSE-KMSを採用する場合は、
カスタマー管理KMSキーを使用し、
暗号化キーの利用権限についても最小権限を適用します。

| IAM Role | 主な追加権限 | 用途 |
|---|---|---|
| Plan Role | kms:GenerateDataKey | PutObject時の暗号化 |
| Apply Role | kms:Decrypt | GetObject時の復号 |

上記は現在の単一PutObject・GetObjectによる
ファイル受け渡しを前提とした権限です。

SSE-KMSへの移行時には、以下を考慮します。

- IAMポリシーとKMSキーポリシーの整合性
- 対象KMSキーのARNによる権限の制限
- kms:ViaServiceなどの条件キーによる利用経路の制限
- 暗号化キーの管理者と利用者の分離
- S3バケットポリシーによる指定KMSキーの使用強制
- CloudTrailによるKMSキーの利用状況の監査
- キーローテーションの有効化・周期の検討
- KMSキーの無効化・削除に伴うデータ復号への影響
- KMSキーおよびAPIリクエストに伴うコスト

本番環境への導入前には、小規模な検証用オブジェクトを使用し、
各IAM Roleで必要な操作のみが許可されることを確認します。

なお、今回の学習環境ではSSE-KMSへの移行および
KMS関連の権限追加は実施していません。

参考：
- [AWS KMSキーによるサーバー側の暗号化](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [CloudTrailによるAWS KMS APIコールの記録](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/logging-using-cloudtrail.html)

## 10. IAMポリシーの検証

### 10.1 検証方法

IAMポリシーの作成・調整では、以下の方法を使用しました。

| 検証方法 | 目的 |
|---|---|
| IAM Access Analyzer | ポリシーの構文・セキュリティ上の指摘確認 |
| IAM Policy Simulator | 必要な操作の許可・不要な操作の拒否確認 |
| STS GetCallerIdentity | AWSアカウント・IAM Roleの確認 |
| GitHub Actions | OIDC認証と実際のAPI操作の確認 |
| Terraform Plan | 構築前・構築後の参照権限確認 |
| Terraform Apply | 実際のAWSリソース作成・更新確認 |
| Terraform Destroy | AWSリソース削除権限の確認 |

IAM Policy Simulatorだけでは実際のAWS API操作が成功することを保証できないため、GitHub ActionsとTerraformを使用した実動作検証も行っています。

### 10.2 権限分離の検証

以下の項目について検証を実施しました。

| 検証項目 | 結果 |
|---|---|
| Plan Roleによる新規構築Plan | 成功 |
| Plan Roleによる構築済み環境のRefresh | 成功 |
| Plan RoleによるS3へのPlanアップロード | 成功 |
| Plan RoleによるPlan取得 | AccessDenied |
| Plan RoleによるPlan削除 | AccessDenied |
| Apply RoleによるPlan取得 | 成功 |
| Apply RoleによるPlanアップロード | AccessDenied |
| Apply RoleによるPlan削除 | 成功 |
| 同じキーへのPlan再アップロード | 拒否 |
| Apply Roleによる54リソースの構築 | 成功 |
| CloudWatch Alarmの閾値変更・復元 | 成功 |
| Destroyによる54リソースの削除 | 成功 |

### 10.3 最終的な信頼ポリシーの検証

正式運用向けの設定変更時に、Plan Roleの信頼ポリシーから検証用Environmentの認証条件を取り除きました。

IAM Access Analyzerで確認した結果は以下のとおりです。

| Finding Type | 件数 |
|---|---|
| ERROR | 0 |
| SECURITY_WARNING | 0 |
| WARNING | 0 |
| SUGGESTION | 1 |

SUGGESTIONの内容は `CONFIRM_AUDIENCE_CLAIM_TYPE` でした。

Audienceクレームの条件演算子について確認を促す内容であり、既存のポリシーでは集合演算用の修飾子を使用せず、StringEqualsを使用していることを確認しました。

信頼ポリシーの反映後には、作成したJSONとAWSから取得したJSONを正規化して比較し、設定内容が一致することを確認しました。

Apply Roleの信頼ポリシーについても、意図しない変更がないことを確認しました。

なお、正式運用向けに変更したmainブランチからのOIDC認証は、最終マージ後に確認する予定です。

## 11. 設計上の制約・今後の改善課題

今回のIAM設計は、RaiseTechのAWS課題で構築した特定のTerraform環境を対象としています。

必要な権限を限定することを優先しているため、任意のAWS構成やすべてのTerraformによる設定変更に対応するものではありません。

| 改善項目 | 改善の方向性 |
|---|---|
| Apply・Destroyの権限分離 | 専用IAM Roleによる削除権限の分離 |
| IAMのコード管理 | 信頼ポリシー・インラインポリシー・Role設定のテンプレート化 |
| IAM基盤のIaC化 | CI/CD用IAM RoleやS3管理基盤の構成管理 |
| OIDC認証条件 | 特定のWorkflowに限定する認証条件の検討 |
| 権限の継続的な見直し | CloudTrailなどを利用した不要権限の調査 |
| タグによる権限制御 | タグ変更に対する制限と対象APIの拡張 |
| 承認者の分離 | 作業者と承認者の分離 |
| ポリシーの汎用化 | 複数環境や異なるリソース構成への対応 |
| DB認証情報 | アプリケーション専用DBユーザーによる権限分離 |

IAM Access AnalyzerやPolicy Simulatorの検証結果に加えて、今回の構成で実際にAWSリソースを構築・更新・削除できることを確認しました。

ただし、すべてのAWS APIにおける権限の妥当性や、あらゆる運用条件での安全性を保証するものではありません。

今後は、構成変更や運用要件に応じて必要な権限を見直す方針としています。

## 12. 注意事項

本リポジトリは学習を目的としたものです。

IAMポリシーテンプレートを利用する場合は、AWSアカウント、リージョン、リソース名、タグ、キーペア名などを使用環境に合わせて確認してください。

また、CI/CD用IAM Role、OIDC Provider、Permissions Boundary、State管理用S3、Plan保存用S3は事前準備が必要です。

長期アクセスキー、秘密鍵、Terraform State、Planファイル、認証情報などの機密情報をGitHubへ保存しないでください。

## 関連資料

- [Terraform README](../terraform/README.md)
- [Terraform CI/CD詳細設計](../terraform/docs/cicd-design.md)
- [CI/CD検証記録](../terraform/docs/cicd-verification.md)
- [IAMポリシーテンプレート](policies/)
- [Terraform Application Module](../terraform/modules/application/main.tf)
- [Terraform Provider設定](../terraform/environments/dev/providers.tf)
- [Terraform Root Module](../terraform/environments/dev/main.tf)
