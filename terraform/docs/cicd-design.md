# Terraform CI/CD 詳細設計

## 1. 概要

RaiseTechのAWS課題で構築したTerraform環境に対して、GitHub ActionsによるCI/CDを実装しました。

Terraformコードの静的解析、セキュリティ検証、テスト、変更内容の確認、承認付きデプロイ、デプロイ後の動作確認を自動化しています。

本構成では、単にTerraformの実行を自動化するだけでなく、IAM権限の分離、機密情報の保護、意図しないリソース変更・削除の防止を考慮しています。

### 1.1 設計目的

- Terraformコードの品質とセキュリティの継続的な検証
- GitHub ActionsとAWSのOIDC連携による認証情報の管理
- PlanとApplyのIAM権限分離
- 承認されたPlanファイルを使用したデプロイ
- 意図しないリソース削除・再作成の防止
- デプロイ後のアプリケーション稼働確認
- Terraform操作の同時実行による競合の防止
- 学習環境における安全な構築・更新・削除

### 1.2 対象環境

| 項目 | 設定 |
|---|---|
| 対象環境 | dev |
| AWSリージョン | ap-northeast-1 |
| Terraform | 1.17.2 |
| AWS Provider | 6.x系（Lock Fileによる固定） |
| CI/CD | GitHub Actions |
| 認証方式 | OpenID Connect（OIDC） |
| State管理 | S3 Backend |
| Stateロック | S3 Native Locking |
| Workspace | default |
| CD対象ブランチ | main |
| CD Runner | ubuntu-24.04 |

## 2. CI/CD全体構成

```mermaid
flowchart TD
    PR["Pull Request / main向け"] --> CI["Terraform CI"]
    PUSH["Push / main"] --> CI
    MANUAL["CI手動実行"] --> CI

    CI --> RESULT{"CI成功"}
    RESULT -->|No| STOP["処理終了"]
    RESULT -->|Yes| EVENT{"mainへのPush"}

    EVENT -->|No| END["CIのみで終了"]
    EVENT -->|Yes| PLAN["Terraform Plan"]

    OIDC1["OIDC / Plan Role"] -.-> PLAN
    STATE[("S3 State Backend")]

    PLAN <-->|State参照・Lock| STATE
    PLAN --> VERIFY{"Plan安全性検証"}

    VERIFY -->|Failure| STOP
    VERIFY -->|Success| CHANGE{"Apply可能"}

    CHANGE -->|No| SKIP["Apply Skip"]
    CHANGE -->|Yes| UPLOAD["Planアップロード"]

    UPLOAD --> STORAGE[("S3 Plan Storage")]
    UPLOAD --> APPROVAL{"Environment承認"}

    APPROVAL -->|Reject| REJECT["Apply中止"]
    APPROVAL -->|Approve| DOWNLOAD["Plan取得・整合性検証"]

    OIDC2["OIDC / Apply Role"] -.-> DOWNLOAD
    STORAGE --> DOWNLOAD

    DOWNLOAD --> APPLY["Terraform Apply"]
    APPLY <-->|State更新・Lock| STATE
    APPLY --> AWS["AWS Resources"]
    APPLY --> SMOKE["Smoke Test"]
    SMOKE --> STATECHECK["State検証"]
    STATECHECK --> CLEANUP["Cleanup"]
```

Pull Requestではコード品質とセキュリティの検証のみを行います。

mainブランチへのPush時は、CIが成功した場合に限り、Reusable Workflowとして定義したCDを呼び出します。

CDではPlanとApplyを別々のJobとして実行し、Apply Jobの開始前にGitHub Environmentによる承認を必要とします。

## 3. ワークフロー構成

### 3.1 ワークフロー一覧

| ファイル | 役割 |
|---|---|
| `terraform-check.yaml` | Terraform CIとCDの呼び出し |
| `terraform-cd.yaml` | 承認付きCD |
| `terraform-plan.yaml` | 手動Plan |
| `terraform-apply.yaml` | 承認付き手動Apply |
| `terraform-destroy.yaml` | 承認付き手動Destroy |

各ワークフローは、リポジトリの `.github/workflows/` に配置しています。

### 3.2 実行条件

| イベント | CI | CD |
|---|---|---|
| main向けPull Request | 実行 | 実行しない |
| mainへのPush | 実行 | CI成功後に実行 |
| featureブランチへのPush | 実行しない | 実行しない |
| CIの手動実行 | 実行 | 実行しない |

PushおよびPull Requestでは、以下のパスに変更がある場合にCIが起動します。

- `terraform/**`
- `.github/workflows/terraform-check.yaml`
- `.github/workflows/terraform-cd.yaml`

現在のパスフィルターには`terraform/**`が含まれるため、Terraformコードだけでなく、Terraform配下のREADMEや設計資料のみを変更した場合もCI/CDが起動します。

AWS環境への変更が不要な場合は、Applyを承認せず、承認拒否またはWorkflowのキャンセルを行います。

手動Plan・Apply・Destroyは、mainブランチを対象とした `workflow_dispatch` により実行します。

## 4. CIの設計

CIでは、AWS環境を構築する前にTerraformコードの品質とセキュリティ設定を検証します。

### 4.1 検証内容

| 検証 | 内容 |
|---|---|
| Terraform fmt | フォーマットの統一 |
| Terraform init | Backend接続なしで初期化 |
| Terraform validate | Terraform構成の妥当性確認 |
| Checkov | セキュリティ設定の静的解析 |
| Terraform Test | Database・Security Moduleのテスト |

CIでは `terraform init -backend=false` を使用し、実際のS3 Backendに接続せずに構成を検証します。

Terraform TestではMock Providerを使用することで、AWSリソースを作成せずにテストを実施します。

### 4.2 Checkov

Checkovのバージョンは3.4.6に固定しています。

| チェックID | 検証内容 |
|---|---|
| CKV_AWS_17 | RDSのパブリックアクセス禁止 |
| CKV_AWS_16 | RDSストレージの暗号化 |
| CKV_AWS_24 | SSHのインターネットへの公開制限 |

今回の学習環境では、上記3項目を検証対象としています。

すべてのAWSセキュリティ要件を網羅するものではありません。

### 4.3 Terraform Test

| Module | テスト名 | 検証内容 |
|---|---|---|
| Database | `rds_security` | RDSの非公開設定・ストレージ暗号化 |
| Security | `ssh_security` | SSH接続元IP・TCP・22番ポート |
| Security | `rds_ingress` | EC2 Security Groupからの3306番ポートへの接続制限 |

合計3つのテストケースで、7つのassertionを定義しています。

### 4.4 CIとCDの依存関係

CDの呼び出し元Jobには `needs: validate` を設定しています。

これにより、CIが失敗した場合はCDが実行されず、AWS環境への変更を防止できます。

## 5. CDの設計

CDは `workflow_call` を使用したReusable Workflowとして実装しています。

PlanとApplyを別々のJobに分割し、それぞれ異なるIAM Roleを使用します。

### 5.1 Plan Job

Plan Jobでは、以下の処理を実行します。

1. 対象コミットの取得
2. Terraform CLIの準備
3. OIDCによるPlan Roleの引き受け
4. AWSアカウントとIAM Roleの確認
5. Terraform Backendの初期化
6. Backend・Workspace・Commitの確認
7. Terraform validate
8. Terraform Planの生成
9. Planの安全性検証
10. 変更対象のSummary出力
11. S3へのPlanアップロード
12. 一時ファイルの削除

Terraform Planは `-out` オプションを使用してファイルとして保存します。

### 5.2 Planの安全性検証

`terraform show -json` と `jq` を使用して、Planの変更内容を検証します。

| 操作 | 判定 |
|---|---|
| リソースの新規作成 | 許可 |
| リソースの更新 | 許可 |
| 変更なし | 許可 |
| Data Sourceの読み取り | 許可 |
| リソースの削除 | 拒否 |
| リソースの再作成 | 拒否 |
| リソースアドレスの移動 | 拒否 |
| Import | 拒否 |
| Deposed Resourceを含む変更 | 拒否 |
| その他の未許可操作 | 拒否 |

リソースの再作成には削除処理が含まれるため、通常のCDでは許可しません。

Planの `complete`、`errored`、`applyable` についても検証し、不完全なPlanやエラーが発生したPlanの適用を防止します。

通常の変更なしPlanでは、S3へのアップロードとApplyをスキップします。

### 5.3 Environmentによる承認

Apply Jobには `terraform-apply` Environmentを設定しています。

| 項目 | 設定 |
|---|---|
| Required reviewers | 有効 |
| 許可ブランチ | main |
| 管理者による承認バイパス | 無効 |
| 自己承認 | 許可 |

Plan JobのSummaryで、変更件数、リソースアドレス、変更操作、変更対象のOutput名を確認できます。

Planに含まれる属性値そのものはSummaryに出力しない構成としています。そのため、承認時には対象コミットのコード差分も確認します。

個人の学習環境であるため自己承認を許可していますが、実運用では作業者と承認者の分離が望ましいと考えています。

### 5.4 Apply Job

Apply Jobでは、以下の処理を実行します。

1. Planメタデータの検証
2. 対象コミットの取得
3. Terraform CLIの準備
4. OIDCによるApply Roleの引き受け
5. AWSアカウントとIAM Roleの確認
6. Terraform Backendの初期化
7. Backend・Workspace・実行環境の確認
8. Terraform validate
9. S3上のPlanファイルの暗号化方式を確認し、ファイルを取得
10. SHA-256による整合性確認
11. Planの有効期限・最新コミットの確認
12. 保存済みPlanによるTerraform Apply
13. Smoke Test
14. Terraform Stateの検証
15. S3上のPlanと一時ファイルの削除

Applyでは新たにPlanを生成せず、Plan Jobで検証・保存したPlanファイルを使用します。

これにより、Plan Jobで確認した変更計画とApply時に使用する変更計画を一致させます。

Planファイルの取得処理では、暗号化方式の確認とファイルの取得を分離しています。

1. head-objectによる暗号化情報の取得
2. 暗号化方式がAES256であることの確認
3. get-objectによるPlanファイルの取得
4. SHA-256によるファイルの整合性確認

head-objectとget-objectの失敗時には、それぞれ異なるエラーメッセージを出力し、後続処理を停止します。

また、一時的な通信障害やスロットリングへの対策として、
AWS CLIの標準リトライ機能を使用しています。

| 設定項目 | 設定値 |
|---|---|
| AWS_RETRY_MODE | standard |
| AWS_MAX_ATTEMPTS | 3（初回を含む） |

排他制御については、既存のConcurrency Group、
S3 Native Locking、Conditional Writeを維持しています。

### 5.5 Smoke Test

Terraform Apply後に、アプリケーションの基本的な稼働確認を実行します。

| 検証項目 | 成功条件 |
|---|---|
| Target Group | 想定したTarget Groupであること |
| EC2 | Terraform Outputで取得したインスタンス |
| Target Health | healthy |
| ALB経由のHTTP通信 | HTTP 200 |

最大30回の確認を行い、未成功の場合は10秒間隔で再試行します。

Smoke Testのタイムアウトは10分に設定しています。

Terraform Applyが成功しても、アプリケーションが正常に動作するとは限らないため、インフラの構築結果とアプリケーションの稼働状態を分けて検証しています。

### 5.6 Stateの検証

Apply後は以下の項目を確認します。

- State serial
- 管理リソース数
- Data Source数
- Tainted Resource数

管理リソース数が0より大きく、Tainted Resource数が0であることを成功条件としています。

## 6. Planファイルの管理

### 6.1 S3バケットの分離

State管理用S3バケットとPlan保存用S3バケットは分離しています。

| 用途 | バケット名 |
|---|---|
| State管理 | `aws-multi-az-portfolio-state-<ACCOUNT_ID>-apne1` |
| Plan保存 | `raisetech-tf-cd-plans-<ACCOUNT_ID>-apne1` |

Stateは以下のキーに保存します。

```
raisetech-aws-labs/dev/terraform.tfstate
```

Planは以下の形式で保存します。

```
dev/<GITHUB_RUN_ID>/<GITHUB_RUN_ATTEMPT>/tfplan
```

Workflowの実行IDと実行回数を使用することで、異なる実行のPlanファイルを識別します。

両バケットはdev環境のTerraform管理対象とは分離し、環境のDestroy後も維持します。

### 6.2 Plan保存用S3のセキュリティ

| 項目 | 設定 |
|---|---|
| パブリックアクセス | 全ブロック |
| 暗号化 | SSE-S3（AES256） |
| Object Ownership | Bucket owner enforced |
| 通信 | TLSを必須とするバケットポリシー |
| 上書き防止 | Conditional Write |
| Lifecycle | 1日で有効期限切れ |

Planファイルには機密情報が含まれる可能性があるため、GitHub Artifactsとして保存せず、アクセス権限を制限したS3バケットに保存します。

### 6.3 Planの上書き防止

Planのアップロード時には以下のオプションを使用します。

```
--if-none-match "*"
```

バケットポリシーでもConditional Writeを要求し、同じキーに対する既存Planの上書きを防止します。

### 6.4 Planメタデータ

Plan JobからApply Jobへ、Job Outputsを使用して以下の情報を渡します。

| Output | 用途 |
|---|---|
| applyable | Apply実行可否 |
| plan_key | S3オブジェクトキー |
| plan_sha256 | Planファイルのハッシュ値 |
| commit_sha | 対象コミット |
| created_at | Planアップロード時刻 |
| working_dir | Terraformの作業ディレクトリ |
| runner_arch | Runnerのアーキテクチャ |

Apply Jobでは、これらの情報を検証してからPlanを適用します。

### 6.5 Planの有効期限

Planの有効期限は、アップロード時刻から60分未満としています。

Apply Jobでは開始時とApply直前に時刻を確認します。

さらに、Apply直前にリモートブランチの最新コミットを取得し、対象コミットより新しいコミットが存在する場合はApplyを中止します。

### 6.6 Cleanup

Planの適用後は、S3上のPlanファイルを削除します。

Apply Jobの失敗時も、メタデータとAWS認証の検証が成功している場合は、S3上のPlan削除処理を実行します。

承認拒否やJob開始前のキャンセルなどにより削除処理が実行されない場合に備え、S3 Lifecycleを設定しています。

Lifecycleによる削除は即時実行を保証するものではありません。

## 7. セキュリティと安全制御

### 7.1 OIDC認証

GitHub ActionsとAWSの認証にはOIDCを使用しています。

AWSの長期アクセスキーをGitHub Secretsに保存せず、STSによる一時的な認証情報を使用します。

### 7.2 IAM権限の分離

| IAM Role | 用途 |
|---|---|
| RaiseTechTerraformCDRole | Plan |
| RaiseTechTerraformApplyRole | Apply・Destroy |

Plan RoleはAWSリソースの参照を中心とした権限を持ちます。

Stateの読み取り、Stateロックの取得・解除、Plan保存用S3へのアップロードについては、必要な書き込み権限を付与しています。

Apply RoleはAWSリソースの作成・更新・削除、State更新、保存済みPlanの取得・削除に必要な権限を持ちます。

### 7.3 認証対象の制限

Plan Roleの信頼ポリシーでは、対象リポジトリのmainブランチからの認証を許可しています。

Apply Roleの信頼ポリシーでは、以下のEnvironmentを使用するJobからの認証を許可しています。

- `terraform-apply`
- `terraform-destroy`

各Environmentにはmainブランチのみを許可する制限と、承認ルールを設定しています。

### 7.4 同時実行制御

Terraformの操作には以下のConcurrency Groupを使用しています。

```yaml
concurrency:
  group: terraform-dev
  cancel-in-progress: false
```

自動CDと手動Plan・Apply・Destroyで同じConcurrency Groupを使用することで、GitHub Actions内のTerraform操作の同時実行を制限しています。

また、Terraform Backendには以下の設定を使用しています。

```hcl
use_lockfile = true
```

GitHub Actionsの同時実行制御に加え、TerraformのStateロックによってStateの競合を防止します。

### 7.5 機密情報の保護

- AWSアクセスキーのGitHub Secretsへの保存を不要とする
- Terraformの入力変数にGitHub Secretsを使用する
- Plan・Stateの生データをWorkflowログに出力しない
- Planファイルを非公開S3に保存する
- 一時ファイルの作成時に `umask 077` を使用する
- 処理終了時に一時ファイルを削除する
- `terraform.tfvars`、State、PlanファイルをGit管理対象から除外する

### 7.6 Destroyの安全制御

通常のCDではリソースの削除・再作成を禁止しています。

環境削除時は専用のDestroyワークフローを使用し、以下の安全制御を実施します。

- mainブランチ限定
- `terraform-destroy` Environmentによる承認
- 削除実行フラグの確認
- 確認文字列 `destroy-dev` の検証
- AWSアカウント・Backend・Workspaceの確認
- 削除許可リストとの照合
- S3バケットの削除対象確認
- Destroy後の空State確認

削除許可リストは以下のファイルで管理しています。

```
terraform/environments/dev/destroy-allowlist.json
```

通常のCDとは削除経路を分離することで、意図しない環境削除を防止します。

## 8. Repository Variables・Secrets

### 8.1 Repository Variables

| 名前 | 用途 |
|---|---|
| AWS_ACCOUNT_ID | 対象AWSアカウントの確認 |
| AWS_ROLE_ARN | Plan RoleのARN |
| AWS_APPLY_ROLE_ARN | Apply RoleのARN |
| EC2_KEY_NAME | EC2接続用キーペア名 |

### 8.2 Repository Secrets

| 名前 | 用途 |
|---|---|
| MY_IP_CIDR | SSH接続元IPアドレス |
| NOTIFICATION_EMAIL | SNSメール通知先 |

Terraformの入力変数には、以下の環境変数を使用して値を渡します。

| Terraform環境変数 | 参照元 |
|---|---|
| TF_VAR_my_ip | MY_IP_CIDR |
| TF_VAR_ec2_key_name | EC2_KEY_NAME |
| TF_VAR_notification_email | NOTIFICATION_EMAIL |

Reusable Workflowの呼び出し時には、必要なSecretsのみを明示的に渡しています。

## 9. 運用手順

### 9.1 通常のコード変更

1. featureブランチを作成する。
2. Terraformコードを変更する。
3. ローカルでfmt・validateなどを実行する。
4. Pull Requestを作成する。
5. CIの実行結果とコード差分を確認する。
6. mainブランチへマージする。
7. CDのPlan実行結果を確認する。
8. 変更内容に問題がなければApplyを承認する。
9. Apply・Smoke Test・State検証の結果を確認する。

不要な環境構築や変更が予定されている場合は、Applyを承認しないでください。

### 9.2 手動Plan

GitHub Actionsから `Terraform Plan` を選択します。

mainブランチを対象として実行し、変更件数などのPlan結果を確認します。

手動PlanではAWSリソースへの変更を適用しません。

### 9.3 手動Apply

GitHub Actionsから `Terraform Apply` を選択します。

| 入力項目 | 内容 |
|---|---|
| Branch | main |
| execute_apply | false：Planのみ、true：Apply実行 |

`terraform-apply` Environmentによる承認後にJobが開始されます。

手動ApplyではJob内で新たにPlanを生成し、安全性を検証したうえで、同じJob内で保存済みPlanを適用します。

自動CDとは異なり、Plan生成後の個別承認やSmoke Testは実装していません。

通常のコード変更によるデプロイでは、自動CDを利用する方針としています。

### 9.4 手動Destroy

GitHub Actionsから `Terraform Destroy` を選択します。

初めに `execute_destroy=false` で実行し、削除予定を確認します。

実際に削除する場合は、以下の入力を指定して実行します。

| 入力項目 | 設定値 |
|---|---|
| Branch | main |
| execute_destroy | true |
| confirmation | destroy-dev |

Environment承認後にDestroy Planが生成され、削除対象の検証に成功した場合のみ削除処理を実行します。

Destroy後は、Stateの管理リソース数が0であることを確認します。

State管理用S3、Plan保存用S3、CI/CD用IAM Roleなどの管理基盤は削除対象に含めていません。

### 9.5 エラー発生時の対応

| 発生箇所 | 対応 |
|---|---|
| CI | 構文・セキュリティ設定・テスト結果を確認する |
| OIDC認証 | IAM信頼ポリシー・Environment設定を確認する |
| Plan | IAM権限・Backend・変数・Terraformコードを確認する |
| Plan安全性検証 | 意図しない削除・再作成などの変更を確認する |
| Plan整合性検証 | Applyを中止し、新しいWorkflowでPlanを生成する |
| Apply | AWSリソースとStateの状態を確認する |
| Smoke Test | Target Health・EC2・アプリケーションログを確認する |
| Cleanup | S3上のPlan・Stateロックの状態を確認する |

ApplyやSmoke Testが失敗した場合でも、それまでに作成・変更されたAWSリソースが自動的に元の状態へ戻るわけではありません。

実際のAWS環境とStateの状態を確認してから、復旧方針を判断します。

## 10. 設計上の制約・今後の改善課題

今回のCI/CDは個人の学習環境を対象としています。

実運用を想定した場合は、以下を改善候補とします。

| 改善項目 | 改善の方向性 |
|---|---|
| 承認者の分離 | 作業者と承認者を分離する |
| IAM権限分離 | Apply RoleとDestroy Roleを分離する |
| ブランチ保護 | mainへの変更をPull Request・レビュー経由に制限する |
| Actionの固定 | GitHub Actionsの参照をCommit SHAで固定する |
| セキュリティ検証 | Checkovの検証対象を拡張する |
| モジュール再利用性 | 入力値やリソース構成の汎用性を高める |
| リソース再作成 | 安全に再作成を実行する専用経路を検討する |
| Drift検知 | 定期的なPlanによる構成差分の確認を検討する |
| 復旧手順 | Apply失敗時の復旧・ロールバック方針を整備する |
| 異常系テスト | Plan有効期限・ハッシュ不一致などの個別検証を拡張する |

現在の同時実行制御は、すべてのWorkflowを順番どおりに処理するキューを保証するものではありません。また、GitHub Actions外からの操作はConcurrency Groupの対象外です。

Planの有効期限や最新コミットの確認によって古いPlanの適用リスクを軽減していますが、確認後の変更やAWS側で発生したすべてのDriftを防止できるわけではありません。

主要な構築・更新・削除および異常系の検証は、検証用ブランチで実施しました。その後、mainブランチを対象とする正式運用向けの設定に変更しています。

正式運用設定でのmain上の実行確認は、最終マージ後に実施予定です。

### 10.1 学習環境と実運用環境の設定差分

今回のCI/CDは個人の学習環境を対象としているため、
実運用環境とは一部異なる設定を採用しています。

| 項目 | 学習環境 | 実運用での推奨設定 |
|---|---|---|
| 承認者 | 自分自身 | 作業者とは別の担当者 |
| 自己承認 | 許可 | 禁止 |
| 管理者による承認バイパス | 無効 | 無効 |
| Plan保存用S3の暗号化 | SSE-S3（AES256） | SSE-KMSの採用を検討 |
| 暗号化キーの管理 | Amazon S3による管理 | カスタマー管理KMSキー |
| IAM Role | Apply・Destroy共用 | 用途別に分離 |
| KMSキー利用の監査 | 対象外 | CloudTrailによる監査 |
| キーローテーション | S3による管理 | KMSキーのローテーション方針を策定 |

個人の学習環境では承認フローの動作確認を目的として
自己承認を許可しています。
実運用では自己承認を禁止し、作業者と承認者を分離することで、
第三者による変更内容の確認を必須とします。

Plan保存用S3については、現在のアクセス制御、
暗号化、TLS必須設定および整合性検証を維持します。

実運用で暗号化キー単位のアクセス制御や監査が必要となる場合は、
SSE-KMSへの移行を検討します。

移行時には、IAMポリシー、KMSキーポリシー、
S3バケットポリシー、Planのアップロード処理および
ダウンロード時の暗号化検証処理をあわせて見直します。

なお、自己承認の禁止およびSSE-KMSへの移行は、
今回の学習環境では実施していません。

KMSの権限設計については、
[IAM・OIDC設計](../../iam/README.md)を参照してください。

## 関連資料

- [Terraform README](../README.md)
- [CI/CD検証記録](cicd-verification.md)
- [IAM・OIDC設計](../../iam/README.md)
- [Terraform動作検証記録](verification.md)
- [Terraform障害調査・復旧記録](troubleshooting.md)
- [Terraform CI](../../.github/workflows/terraform-check.yaml)
- [Terraform CD](../../.github/workflows/terraform-cd.yaml)
- [Terraform Plan](../../.github/workflows/terraform-plan.yaml)
- [Terraform Apply](../../.github/workflows/terraform-apply.yaml)
- [Terraform Destroy](../../.github/workflows/terraform-destroy.yaml)
