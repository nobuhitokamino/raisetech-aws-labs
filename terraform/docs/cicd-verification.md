# Terraform CI/CD 検証記録

## 1. 概要

GitHub ActionsによるTerraform CI/CDの実装後、AWS上で正常系・異常系の動作検証を実施しました。

CIによるコード品質の検証、OIDC認証、IAM権限の分離、承認付きApply、Planファイルの管理、デプロイ後の動作確認、意図しない削除の防止を主な検証対象としています。

本資料では、GitHub Actionsの実行履歴とAWS CLI・Terraformによる確認結果をもとに、検証内容と結果を記録します。

### 1.1 検証環境

| 項目 | 内容 |
|---|---|
| 検証期間 | 2026年11月22日〜11月30日（JST） |
| 検証ブランチ | feature/terraform-cicd |
| AWSリージョン | ap-northeast-1 |
| Terraform | 1.17.2 |
| AWS Provider | 6.x系 |
| Terraform環境 | dev |
| Workspace | default |
| State管理 | S3 Backend |
| Stateロック | S3 Native Locking |
| 認証方式 | GitHub Actions OIDC |
| 管理リソース数 | 54 |

### 1.2 検証方針

段階的に以下の検証を実施しました。

1. Terraform CIの動作確認
2. OIDC認証とIAM権限の検証
3. 手動Plan・Applyの検証
4. 承認付きDestroyの検証
5. S3によるPlan受け渡しと権限分離の検証
6. 承認付き自動CDの正常系テスト
7. CI失敗・削除拒否の異常系テスト
8. 検証用コードの復元と環境削除
9. 正式運用向けの設定整理

主要な実動作検証は検証用ブランチで実施しています。

検証完了後、mainブランチを対象とする正式運用向けの設定に変更しました。

## 2. 検証結果一覧

### 2.1 正常系テスト

| 検証項目 | 結果 |
|---|---|
| Terraform fmt | PASS |
| Terraform validate | PASS |
| Checkovによるセキュリティ検証 | PASS |
| Terraform Test | PASS |
| OIDC認証 | PASS |
| Plan RoleによるPlan | PASS |
| Apply Roleによる手動Apply | PASS |
| S3へのPlan保存・取得・削除 | PASS |
| SHA-256による整合性確認 | PASS |
| Environmentによる承認 | PASS |
| 自動CDによる54リソースの構築 | PASS |
| Smoke Test | PASS |
| State検証 | PASS |
| Refresh・冪等性 | PASS |
| 既存リソースの更新 | PASS |
| Git revertによる設定復元 | PASS |
| 設定復元後の冪等性 | PASS |
| 承認付きDestroy | PASS |
| 最終Cleanup | PASS |

### 2.2 異常系テスト

| 検証項目 | 期待する動作 | 結果 |
|---|---|---|
| Terraformフォーマット違反 | CI失敗・CD停止 | PASS |
| フォーマット修正 | CI復旧 | PASS |
| Plan RoleによるPlan取得 | AccessDenied | PASS |
| Plan RoleによるPlan削除 | AccessDenied | PASS |
| Apply RoleによるPlanアップロード | AccessDenied | PASS |
| 同じS3キーへの再アップロード | 上書き拒否 | PASS |
| Conditional Writeなしのアップロード | AccessDenied | PASS |
| 削除を含むPlan | Plan安全性検証で拒否 | PASS |
| 削除拒否後のAWS環境 | 既存リソースを維持 | PASS |
| 不正なDestroy確認入力 | 削除処理を開始しない | PASS |

異常系テストでは、Workflowが期待どおり失敗して後続処理が停止した場合を検証成功としています。

## 3. Terraform CIの検証

### 3.1 検証目的

Terraformコードのフォーマット、構成の妥当性、セキュリティ設定、Moduleの動作をGitHub Actionsで自動検証できることを確認します。

### 3.2 検証内容

| 検証 | 内容 | 結果 |
|---|---|---|
| Terraform fmt | Terraformコードのフォーマット | PASS |
| Terraform init | Backend接続なしで初期化 | PASS |
| Terraform validate | 構成の妥当性 | PASS |
| Checkov | 指定した3種類のセキュリティチェック | PASS |
| Terraform Test | Database・Security Module | PASS |

Checkovでは以下の項目を検証しました。

- CKV_AWS_17：RDSのパブリックアクセス禁止
- CKV_AWS_16：RDSストレージの暗号化
- CKV_AWS_24：SSHのインターネットへの公開制限

### 3.3 Terraform Test

Mock Providerを使用し、実際のAWSリソースを作成せずにテストを実行しました。

| Module | テスト名 | 結果 |
|---|---|---|
| Database | rds_security | PASS |
| Security | ssh_security | PASS |
| Security | rds_ingress | PASS |

合計3つのテストケースで、RDSの非公開設定、ストレージ暗号化、SSHの接続元・プロトコル・ポート、RDSの接続元・ポートを検証しています。

**関連実行履歴**

- [Terraform CIの導入](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/45003666508)
- [Checkovの導入](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/45018773598)
- [Terraform Testの導入](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/45115258883)

## 4. OIDC認証・IAM権限の検証

### 4.1 検証目的

GitHub ActionsからAWSの長期アクセスキーを使用せずに認証できることと、Plan・Applyの権限が適切に分離されていることを確認します。

### 4.2 検証方法

- IAM Access Analyzerによるポリシー検証
- IAM Policy Simulatorによる許可・拒否の確認
- STS GetCallerIdentityによる認証主体の確認
- Terraform Plan・Apply・Destroyによる実API操作の確認

IAM Policy Simulatorの結果だけで判断せず、実際のGitHub ActionsとAWS APIを使用して動作を確認しました。

### 4.3 Plan Role

`RaiseTechTerraformCDRole` を使用して以下を確認しました。

- Terraform Stateの読み取り
- Stateロックの取得・解除
- AWSリソースの参照
- Data Sourceの取得
- 新規構築時のPlan
- 構築済み環境のRefresh

新規構築時のPlanでは54件のリソース作成が予定されることを確認しました。

### 4.4 Apply Role

`RaiseTechTerraformApplyRole` を使用して以下を確認しました。

- AWSリソースの作成
- Terraform Stateの更新
- Stateロックの取得・解除
- 既存リソースの更新
- AWSリソースの削除

IAM権限の調整時には、実際のTerraform実行結果をもとに必要なAPI権限を追加・見直しました。

構築・更新・削除のすべてに成功したことで、今回の学習環境に必要な権限が付与されていることを確認しました。

詳細な権限設計については、[IAM・OIDC設計](../../iam/README.md)を参照してください。

## 5. S3によるPlanファイル管理の検証

### 5.1 検証目的

Plan Jobで生成したPlanをS3に保存し、Apply Jobで取得できることを確認します。

また、不要な権限が付与されていないことと、同じキーへの上書きを防止できることを検証します。

### 5.2 IAM権限分離

ダミーのPlanファイルを使用して、以下の操作を検証しました。

| 操作 | IAM Role | 実行結果 |
|---|---|---|
| PutObject | Plan Role | 成功 |
| GetObject | Plan Role | AccessDenied |
| DeleteObject | Plan Role | AccessDenied |
| GetObject | Apply Role | 成功 |
| PutObject | Apply Role | AccessDenied |
| DeleteObject | Apply Role | 成功 |

Plan Roleではアップロードのみ、Apply Roleでは取得・削除のみが可能であることを確認しました。

### 5.3 暗号化・整合性

| 検証項目 | 結果 |
|---|---|
| SSE-S3による暗号化 | AES256 |
| アップロード前のSHA-256 | 取得成功 |
| ダウンロード後のSHA-256 | 一致 |
| 対象コミットの確認 | 一致 |
| S3オブジェクトキーの確認 | 一致 |

保存前と取得後のSHA-256が一致することを確認しました。

### 5.4 Conditional Write

S3のConditional Writeを使用し、同じキーへの意図しない上書きを防止する仕組みを検証しました。

| 操作 | 結果 |
|---|---|
| 初回アップロード | 成功 |
| 同じキーへの再アップロード | 412 PreconditionFailed |
| Conditional Writeなしのアップロード | AccessDenied |
| 検証後のオブジェクト削除 | 成功 |

### 5.5 関連実行履歴

- [Terraform Plan #4：Plan Storage検証](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46255086410)
- [Terraform Plan #5：通常Planの回帰確認](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46255583543)

## 6. 自動CDによる新規構築

### 6.1 検証目的

CI成功後にCDが起動し、Plan生成、S3保存、Environment承認、Apply、Smoke Test、Cleanupまでの一連の処理が成功することを確認します。

### 6.2 実行情報

| 項目 | 内容 |
|---|---|
| 実施日 | 2026年11月29日 |
| Workflow | Terraform CI #21 |
| Commit | 8651328 |
| 検証前の管理リソース | 0件 |

### 6.3 Plan結果

```json
{
  "add": 54,
  "change": 0,
  "destroy": 0,
  "blocked": 0,
  "applyable": true,
  "complete": true,
  "errored": false
}
```

54リソースの新規作成が予定され、削除や未許可の操作が含まれていないことを確認しました。

### 6.4 Apply結果

Environment承認後にApply Jobを実行しました。

| 検証項目 | 結果 |
|---|---|
| Planメタデータ検証 | PASS |
| OIDC認証 | PASS |
| Backend・Workspace検証 | PASS |
| S3からのPlan取得 | PASS |
| SHA-256整合性検証 | PASS |
| Plan有効期限・最新コミット確認 | PASS |
| 保存済みPlanのApply | PASS |
| Smoke Test | PASS |
| State検証 | PASS |
| S3 Cleanup | PASS |

### 6.5 Smoke Test

実行ログでは、13回目の確認でTarget Healthがhealthyとなり、ALB経由でHTTP 200を取得しました。

```text
Attempt 13/30: Target state = healthy
HTTP status: 200
Smoke test passed.
```

Terraformによるリソース構築だけでなく、アプリケーションへのHTTP通信が正常に行えることを確認しました。

### 6.6 State検証結果

```json
{
  "serial": 37,
  "managed_count": 54,
  "data_count": 6,
  "tainted_count": 0
}
```

54リソースがStateに記録され、Tainted Resourceが存在しないことを確認しました。

Apply後にはS3上のPlanファイルと一時ファイルの削除に成功しました。

**実行履歴：[Terraform CI #21](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46266545846)**

## 7. Refresh・冪等性の検証

### 7.1 検証目的

構築済み環境に対してPlanを再実行し、構成に変更がない場合は不要なApplyが実行されないことを確認します。

### 7.2 実行結果

```json
{
  "add": 0,
  "change": 0,
  "destroy": 0,
  "blocked": 0,
  "applyable": false,
  "complete": true,
  "errored": false
}
```

| 確認項目 | 結果 |
|---|---|
| Plan RoleによるRefresh | 成功 |
| 新規作成予定 | 0件 |
| 更新予定 | 0件 |
| 削除予定 | 0件 |
| Planアップロード | Skip |
| Apply Job | Skip |
| State変更 | なし |
| S3残存Plan | 0件 |
| Stateロック残存 | なし |

構築済みの環境でもPlan Roleの権限でRefreshできることと、変更がない場合にApplyがスキップされることを確認しました。

**実行履歴：[Terraform CI #22](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46269544221)**

## 8. 既存リソースの更新

### 8.1 検証目的

自動CDによって既存リソースを再作成せずに更新できることを確認します。

### 8.2 変更内容

CloudWatch AlarmのEC2 CPU使用率の閾値を70%から75%へ変更しました。

対象リソース：

```text
module.monitoring.aws_cloudwatch_metric_alarm.ec2_cpu
```

変更内容：

```diff
- threshold = 70
+ threshold = 75
```

### 8.3 Plan結果

```json
{
  "add": 0,
  "change": 1,
  "destroy": 0,
  "blocked": 0,
  "applyable": true,
  "complete": true,
  "errored": false
}
```

### 8.4 Apply結果

| 確認項目 | 結果 |
|---|---|
| 更新対象 | CloudWatch Alarm 1件 |
| AWS上の閾値 | 75% |
| State上の閾値 | 75% |
| 管理リソース数 | 54件 |
| Tainted Resource | 0件 |
| Smoke Test | Healthy・HTTP 200 |
| S3残存Plan | 0件 |

既存リソースを削除・再作成せずに更新できることを確認しました。

**実行履歴：[Terraform CI #23](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46271641729)**

## 9. Git revertによる設定復元

### 9.1 検証目的

GitでTerraformコードを以前の構成へ戻し、自動CDによってAWS上の設定を復元できることを確認します。

### 9.2 検証結果

CloudWatch AlarmのCPU閾値を75%から70%へ戻しました。

| 確認項目 | 結果 |
|---|---|
| Plan | 0 add、1 change、0 destroy |
| Apply | 成功 |
| AWS上の閾値 | 70% |
| State上の閾値 | 70% |
| 管理リソース数 | 54件 |
| Smoke Test | 成功 |
| S3 Cleanup | 成功 |

復元後に再度Planを実行し、追加・変更・削除がすべて0件であることを確認しました。

PlanファイルのアップロードおよびApply Jobもスキップされました。

今回の検証は、Git revertによるコード変更とTerraform Applyを組み合わせた設定復元です。

Apply失敗時の自動ロールバックや、削除済みデータの復元機能を実装したものではありません。

**関連実行履歴**

- [Terraform CI #24：設定復元](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46272738483)
- [Terraform CI #25：設定復元後の冪等性](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46273468140)

## 10. CI失敗時のCD停止

### 10.1 検証目的

Terraform CIで問題を検出した場合に、後続のCDが実行されないことを確認します。

### 10.2 テスト方法

Terraformコードのフォーマットを意図的に変更しました。

```diff
- threshold           = 70
+ threshold=70
```

リソースの設定値自体は変更していません。

### 10.3 検証結果

| 処理 | 実行結果 |
|---|---|
| Terraform Format Check | Failure |
| 後続のCI検証 | Skip |
| Terraform CD | Skip |
| Apply | 未実行 |

Terraformのフォーマット違反を検出し、後続のCDが起動しないことを確認しました。

### 10.4 復旧確認

`terraform fmt` を使用してコードを修正し、再度Pushしました。

修正後はTerraform CIが成功することを確認しました。

検証用CD起動条件を付与していないため、復旧確認時のCDはスキップされています。

**関連実行履歴**

- [Terraform CI #26：フォーマット違反](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46274716786)
- [Terraform CI #27：CI復旧](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46275071859)

## 11. 削除を含むPlanの拒否

### 11.1 検証目的

Terraformとしては適用可能なPlanであっても、削除操作が含まれている場合はCD独自の安全性検証によって拒否できることを確認します。

### 11.2 テスト方法

CloudWatch AlarmのEC2 CPU使用率監視リソースに、一時的に `count = 0` を追加しました。

```hcl
resource "aws_cloudwatch_metric_alarm" "ec2_cpu" {
  count = 0

  alarm_name = "raisetech-tf-ec2-high-cpu"

  # 以下省略
}
```

これにより、既存のCloudWatch Alarmの削除を含むPlanを生成しました。

実際のリソース削除は行わず、Plan検証によって停止することを確認します。

### 11.3 Plan結果

```json
{
  "add": 0,
  "change": 0,
  "destroy": 1,
  "blocked": 1,
  "applyable": true,
  "complete": true,
  "errored": false
}
```

Terraformの判定では `applyable: true` ですが、CD独自の安全性検証では `destroy` と `blocked` が0であることを要求しています。

このため、Plan検証に失敗する結果となりました。

### 11.4 Workflow実行結果

| 処理 | 結果 |
|---|---|
| Terraform CI | Success |
| Terraform Plan | Success |
| Verify Terraform Plan | Failure |
| Summarize Terraform Changes | Skip |
| Upload Terraform Plan | Skip |
| Apply Job | Skip |
| 一時ファイルの削除 | Success |

削除操作が含まれるPlanをApply前に拒否できることを確認しました。

### 11.5 AWS環境の維持確認

削除拒否テスト後にAWS CLIを使用して、既存リソースが維持されていることを確認しました。

CloudWatch Alarmの確認結果：

```json
{
  "AlarmName": "raisetech-tf-ec2-high-cpu",
  "Threshold": 70.0,
  "State": "OK"
}
```

| 確認項目 | 結果 |
|---|---|
| Stateメタデータの変更 | なし |
| CloudWatch Alarm | 存在 |
| CPU閾値 | 70% |
| S3残存Plan | 0件 |
| Stateロック残存 | なし |

StateのETag、LastModified、VersionId、ContentLengthをテスト前後で比較し、差分がないことを確認しました。

### 11.6 検証用コードの復元

`git revert` を使用して `count = 0` の追加を取り消しました。

復元後に以下を確認しました。

- Terraform fmt：PASS
- Terraform validate：PASS
- GitHub Actions CI：Success

**関連実行履歴**

- [Terraform CI #28：削除拒否](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46276467293)
- [Terraform CI #29：検証用コードの復元](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46277056056)

## 12. Destroyワークフローの検証

### 12.1 検証目的

通常のCDとは分離したDestroyワークフローにより、安全性を確認したうえで学習環境を削除できることを検証します。

### 12.2 不正な確認入力の拒否

Destroy実行時には `execute_destroy=true` に加え、確認文字列として `destroy-dev` を要求しています。

不正な確認入力を指定した場合に、Verify Destroy Confirmationが失敗し、OIDC認証やTerraform Destroyが実行されないことを確認しました。

**実行履歴：[Terraform Destroy Verification #2](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46164721746)**

### 12.3 最終Destroy

2026年11月30日（JST）に、CI/CD検証で使用したAWS環境の削除を実施しました。

Destroy Planの検証結果：

```json
{
  "delete_count": 54,
  "blocked_count": 0,
  "unexpected_operations": 0,
  "unsafe_s3_targets": 0,
  "applyable": true,
  "complete": true,
  "errored": false
}
```

削除予定の54リソースが許可リストに含まれ、未許可の操作や危険なS3削除対象が存在しないことを確認しました。

### 12.4 Destroy実行結果

| 検証項目 | 結果 |
|---|---|
| 削除確認入力 | PASS |
| OIDC認証 | PASS |
| Backend・Workspace確認 | PASS |
| Destroy Plan生成 | PASS |
| 削除許可リスト検証 | PASS |
| Terraform Destroy | PASS |
| 空Stateの確認 | PASS |
| 一時ファイルの削除 | PASS |

### 12.5 削除後のState

```json
{
  "serial": 42,
  "managed_count": 0,
  "data_count": 0
}
```

### 12.6 削除後の管理基盤

| 確認項目 | 結果 |
|---|---|
| Terraform管理リソース | 0件 |
| Data Source | 0件 |
| Plan保存用S3のオブジェクト | 0件 |
| Stateロック | 残存なし |
| Stateファイル | 維持 |
| CI/CD用IAM Role | 維持 |

dev環境のTerraform管理リソースはすべて削除されました。

CI/CD用IAM Role、OIDC Provider、Permissions Boundary、State管理用S3、Plan保存用S3は再構築に必要な管理基盤として維持しています。

Terraform管理対象外のリソースや保存データなどについて、AWS料金が完全に発生しないことを保証するものではありません。

**実行履歴：[Terraform Destroy Verification #7](https://github.com/nobuhitokamino/raisetech-aws-labs/actions/runs/46277529802)**

## 13. Terraform Stateの推移

自動CDによる構築から最終DestroyまでのStateの推移を以下に示します。

| 工程 | 管理リソース数 | Data Source | State serial |
|---|---:|---:|---:|
| 新規構築 | 54 | 6 | 37 |
| Refresh・冪等性 | 54 | 6 | 37 |
| CPU閾値の更新 | 54 | 6 | 38 |
| CPU閾値の復元 | 54 | 6 | 39 |
| 復元後の冪等性 | 54 | 6 | 39 |
| 削除拒否テスト | 54 | 6 | 39 |
| 最終Destroy | 0 | 0 | 42 |

正常な更新処理ではStateが更新され、変更のないPlanや削除拒否テストではStateが維持されることを確認しました。

```mermaid
flowchart LR
    A["構築前<br/>0リソース"] --> B["新規構築<br/>54リソース"]
    B --> C["冪等性<br/>54リソース"]
    C --> D["既存更新<br/>54リソース"]
    D --> E["設定復元<br/>54リソース"]
    E --> F["異常系テスト<br/>54リソース"]
    F --> G["Destroy<br/>0リソース"]
```

## 14. 正式運用向けの設定整理

実動作検証の完了後、2026年11月30日に正式運用向けの設定整理を実施しました。

| 項目 | 変更内容 |
|---|---|
| CI | mainへのPush・main向けPull Request・手動実行 |
| CD | mainへのPush時のみ実行 |
| 検証用起動条件 | [verify-cd]を撤去 |
| Plan Environment | 検証用Environmentを削除 |
| Apply Environment | main限定・承認必須 |
| Destroy Environment | main限定・承認必須 |
| Plan Role | 検証用Environmentの認証許可を撤去 |
| Apply Role | 既存の信頼ポリシーを維持 |
| 検証用Workflow | 3ファイル削除 |
| 構文検証 | actionlint成功 |
| Git差分検証 | git diff --check成功 |

正式運用向けの変更は以下のコミットに反映しています。

[56cae74：refactor: finalize Terraform CI/CD and remove verification workflows](https://github.com/nobuhitokamino/raisetech-aws-labs/commit/56cae74)

主要なPlan・Apply・Destroy処理は維持し、実行条件や検証専用設定を整理しました。

正式運用向けのmainブランチにおける実行確認は、最終マージ後に実施予定です。

## 15. 未実施の検証・今後の課題

以下の項目については安全制御を実装していますが、個別の異常条件を意図的に発生させる実動作テストは行っていません。

| 検証項目 | 状況 |
|---|---|
| リソース再作成を含むPlanの拒否 | 実装済み・個別検証未実施 |
| リソースアドレス移動・Importの拒否 | 実装済み・個別検証未実施 |
| PlanのSHA-256不一致 | 実装済み・異常系検証未実施 |
| Plan有効期限切れ | 実装済み・異常系検証未実施 |
| 最新コミット不一致 | 実装済み・異常系検証未実施 |
| Environment承認拒否時の動作 | 承認設定済み・個別検証未実施 |
| Terraform State不一致による古いPlanの拒否 | Terraform標準機能・個別検証未実施 |
| Concurrency Groupによる競合制御 | 設定済み・競合テスト未実施 |
| S3 Lifecycleによる期限切れPlan削除 | 設定済み・実際の期限切れ削除は未検証 |
| HTTP通信によるPlan保存用S3へのアクセス拒否 | TLS必須設定済み・実APIによる拒否テスト未実施 |

また、以下は今後の設計改善候補とします。

- Apply RoleとDestroy Roleの分離
- 作業者と承認者の分離
- IAM・CI/CD管理基盤のIaC化
- 定期的なDrift検知
- Apply失敗時の復旧手順の整備
- セキュリティテストの拡張

今回の学習では、主要な正常系と、意図しないデプロイ・削除を防止するための代表的な異常系テストを優先しました。

すべての運用条件や異常条件での安全性を保証するものではありません。

## 16. 総合結果

GitHub ActionsとTerraformを組み合わせたCI/CDの実装により、コード検証からAWS環境の構築、更新、設定復元、削除までの一連の操作を実践しました。

特に以下の仕組みを実装し、主要な動作を確認できました。

- CIによるコード品質・セキュリティの検証
- OIDCによる一時的なAWS認証情報の取得
- PlanとApplyのIAM権限分離
- S3によるPlanファイルの安全な受け渡し
- Environmentによる承認付きデプロイ
- 変更がない場合の不要なApplyの抑制
- CI失敗時のCD停止
- 削除を含むPlanの適用前拒否
- Smoke Testによるデプロイ後の稼働確認
- Destroyによる学習環境の削除

これらの検証を通じて、IaCによる環境構築だけでなく、認証・権限管理、変更管理、セキュリティ、自動化、運用時の安全性を考慮したインフラ管理について理解を深めました。

## 17. レビュー指摘への対応・追加検証

### 17.1 対応目的

レビュー指摘を受け、Planファイル取得処理の明確化と
エラー発生時の切り分けを目的として、
terraform-cd.yamlを修正しました。

### 17.2 修正内容

- head-objectによる暗号化方式の事前確認
- get-objectによるPlanファイル取得処理の分離
- 各AWS CLIコマンドの失敗時のエラー出力
- AWS CLI標準リトライ設定の明示
- SHA-256による既存の整合性検証の維持

terraform-apply.yamlは同一Job内でPlanを生成・適用する構成であり、
S3からのPlan取得処理を使用していないため変更していません。

### 17.3 検証環境

| 項目 | 内容 |
|---|---|
| 検証日 | 2026年11月30日 |
| 実行環境 | macOS・AWS CLI |
| 検証対象 | 既存のPlan保存用S3バケット |
| 検証ファイル | ダミーファイル（37バイト） |
| 暗号化方式 | SSE-S3（AES256） |
| リトライモード | standard |
| 最大試行回数 | 3 |

### 17.4 検証結果

| 検証項目 | 結果 |
|---|---|
| actionlint | PASS |
| git diff --check | PASS |
| S3へのダミーファイル保存 | PASS |
| head-objectによる暗号化情報取得 | PASS |
| 暗号化方式がAES256であることの確認 | PASS |
| get-objectによるファイル取得 | PASS |
| SHA-256の一致確認 | PASS |
| S3上の検証ファイル削除 | PASS |
| S3オブジェクト残存数 | 0件 |
| ローカル検証ファイルの削除 | PASS |

### 17.5 検証エビデンス

Expected SHA-256:

    3794f04bb2706d23d1eacd529b1a433599de767f1941028e045f3ae0f0047e02

Actual SHA-256:

    3794f04bb2706d23d1eacd529b1a433599de767f1941028e045f3ae0f0047e02

実行結果:

    Encryption: AES256
    PASS: Terraform plan encryption verified.
    PASS: Terraform plan downloaded successfully.
    PASS: Terraform plan checksum verified.

検証終了後のS3オブジェクト残存数:

    0

### 17.6 検証範囲・制約

今回の追加検証では、ローカルのAWS CLIを使用して、
変更したS3取得処理の正常系を確認しました。

以下については今回の追加検証の対象外としています。

- GitHub ActionsのOIDC認証による修正後の処理実行
- Apply Roleによる修正後の一貫した動作検証
- 実際のTerraform PlanファイルによるApply
- head-objectおよびget-objectの異常系テスト
- 通信障害を意図的に発生させたリトライ動作の検証

既存の自動CDによるApplyの成功実績と、
今回の修正箇所に対する追加検証結果は区別して管理します。

今回は変更箇所の限定的な検証を目的としているため、
AWSインフラの再構築は実施していません。

## 関連資料

- [Terraform README](../README.md)
- [Terraform CI/CD詳細設計](cicd-design.md)
- [IAM・OIDC設計](../../iam/README.md)
- [Terraform動作検証記録](verification.md)
- [Terraform障害調査・復旧記録](troubleshooting.md)
- [GitHub Actions実行履歴](https://github.com/nobuhitokamino/raisetech-aws-labs/actions)
