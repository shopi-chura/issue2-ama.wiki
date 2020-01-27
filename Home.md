# supershipのterraformフレームワークによるIAMロール追加設定手順マニュアル
## はじめに
databricksのClusterを作成するにあたり、事前にIAMロールとそのIAMロールに付与するAWS_S3アクセス権限設定をする必要があります。
 本マニュアルは、Supership社のterraformフレームワークを用いて、AWS上にIAMロールを作成、及び修正をする方法について記載しています。

## 前提
IAMロール設計、S3アクセス権限設定が既に完了していること。
設計に関する資料は <TODO村上さんが作成されている資料のパスを埋め込む> を参照して下さい。

## IAMロール定義の実装
### IAMロールとは
IAMロールはAWSサービスやアプリケーションに対して、AWSの操作権限を与える仕組みです。
例えば、EC2に対してIAMロールを割り与えることにより、EC2上で実行するアプリはアクセスキーID・シークレットアクセスキーを設定することなく、そのEC2に割り当てられたAWSの操作権限を利用することができます。
また、サーバレスのコード実行基盤であるLambdaや、コンテナサービスであるECSなど、実行している個々のタスクに対して、IAMユーザーを割り振れないようなサービスに対してもIAMロールを利用します。
### DatabricksのIAMロール利用について
DatabricksはAWSの分散ストレージ(S3バケット)を利用しています。
Databricksから要求されるS3バケットの操作はIAMロールの権限設定を通して、認可されます。

### 実装の流れ
* 編集ファイル = iam_role.tf

次の要素を記述します。
* プロジェクト名　: 業務プロジェクト名
    * 備考：AWSリソース名は"\-"が使えない為、業務プロジェクト名の"\-"文字を → "\_"文字に変更して下さい。
* 物理IAMロール名 : svc_databricks_<プロジェクト名>_role 
* 論理IAMロール名 : svc-databricks-<プロジェクト名>-role

以下のコードをiam_role.tfに追加します。
```terraform:iam_role.tf
resource "aws_iam_role" "<物理IAMロール名>" {
  name               = "<論理IAMロール名>"
  description        = "databricks cluster role for <プロジェクト名>"
  path               = "/"
  assume_role_policy = data.aws_iam_policy_document.instance_assume_role_policy.json

  tags = {
    terraform = var.terraform_tag
  }
}
```
### 実装例
プロジェクト名 = chura-connected-tvの場合
```terraform:iam_role.tf
resource "aws_iam_role" "svc_databricks_chura_connected_tv_role" {
  name               = "chura-connected-tv"
  description        = "databricks cluster role for chura-connected-tv"
  path               = "/"
  assume_role_policy = data.aws_iam_policy_document.instance_assume_role_policy.json

  tags = {
    terraform = var.terraform_tag
  }
}
```

## IAMインスタンスプロファイルを定義する。
### IAMインスタンスプロファイルとは
IAMロールのコンテナになるAWSリソースです。コンテナはDatabricksにIAMロール情報を渡すために使用されます。
### 実装の流れ
* 編集ファイル = iam_instance_profile.tf

次の要素を記述します。
* 物理インスタンスプロファイル名 : "IAMロール定義の実装"で定義した物理IAMロール名

以下のコードをiam_instance_profile.tfに追加します。
```
resource "aws_iam_instance_profile" "<物理インスタンスプロファイル名>" {
  name = aws_iam_role.<物理インスタンスプロファイル名>.name
  path = "/"
  role = aws_iam_role.<物理インスタンスプロファイル名>.name
}
```
### 実装例
プロジェクト名 = chura-connected-tvの場合
```terraform:iam_role.tf
resource "aws_iam_instance_profile" "svc_databricks_chura_connected_tv_role" {
  name = aws_iam_role.svc_databricks_chura_connected_tv_role.name
  path = "/"
  role = aws_iam_role.svc_databricks_chura_connected_tv_role.name
}
```

### 補足事項
`aws_iam_role.<aws_iam_role>.name`を記述することで、terraform実行時に設定されたIAMロール名が設定されます。


## IAMポリシーの定義
### IAMポリシーとは
AWSへの権限はポリシーで定義します。ポリシーでは「実行可能なアクション」や「操作可能なリソース」を指定でき、柔軟に権限が設定できます。ポリシーを保持するリソースが「IAMポリシー」です。

SupershipのterraformフレームワークでのIAMポリシーは以下の3種類の定義実装を行います。
1. S3バケットに対するFULL権限を扱うポリシーモジュールの実装
1. S3バケットに対するREAD権限を扱うポリシーモジュールの実装
1. 外部会社とデータ交換を行うS3バケットの権限を扱うポリシーリソースの実装

### S3バケットに対するFULL権限、READ権限の追加方法
#### 実装の流れ
* 編集ファイル = iam_policy.tf

次の要素を記述します。
* アクセス権限 : read or fullから選択。
* ソースファイル名 : s3_read_only_access_to_bucket or s3_full_access_to_bucket から選択。
* S3バケット名
* モジュール名 : s3_<アクセス権限>_<S3バケット名>_policy
    * 備考：AWSリソース名は"\-"が使えない為、S3バケット名の"\-"文字を → "\_"文字に変更して下さい。

以下のコードをiam_policy.tfに追加します。
```terraform:iam_policy.tf
module "<モジュール名>" {
  source = "../../../../modules/aws_iam_policies/<ソースファイル名>"
  bucket = "<S3バケット名>"
}
```

#### 実装例
アクセス権限 = read
S3バケット名 = svc-analytics-data-etl の場合

```terraform:iam_policy.tf
module "s3_read_svc_analytics_data_etl_policy" {
  source = "../../../../modules/aws_iam_policies/s3_read_only_access_to_bucket"
  bucket = "svc-analytics-data-etl"
}
```
---
### 他社とデータ交換を行うS3バケットの権限を扱うポリシーリソースの追加方法
#### 実装の流れ
* 編集ファイル = iam_policy.tf

次の要素を記述します。
* プロジェクト名1：業務プロジェクト名
    * 備考：AWSリソース名は"\-"が使えない為、業務プロジェクト名の"\-"文字を → "\_"文字に変更して下さい。

* プロジェクト名2：業務プロジェクト名
*  S3バケット名

以下のコードをiam_policy.tfに追加します。
```terraform:iam_policy.tf
resource "aws_iam_policy" "s3_ext_databricks_access_svc_analytics_data_ext_<プロジェクト名1>_policy" {
  name        = "s3-ext-databricks-access-svc-analytics-data-ext-<プロジェクト名2>-policy"
  path        = "/"
  description = "s3 ext databricks access to svc-analytics-data-ext-<プロジェクト名2>. read incoming/. write outgoing/. block workfiles/."
  policy = templatefile(
    "${path.module}/aws_iam_policies/s3_ext_databricks_access_ext_data_policy.json.tpl",
  { bucket = "<S3バケット名>" })
}
``` 
#### 実装例
プロジェクト名 = datum-on-siteの場合
S3バケット名 = svc-analytics-data-ext-datum-on-siteの場合

```terraform:iam_policy.tf
resource "aws_iam_policy" "s3_ext_databricks_access_svc_analytics_data_ext_datum_on_site_policy" {
  name        = "s3-ext-databricks-access-svc-analytics-data-ext-datum-on-site-policy"
  path        = "/"
  description = "s3 ext databricks access to svc-analytics-data-ext-datum-on-site. read incoming/. write outgoing/. block workfiles/."
  policy = templatefile(
    "${path.module}/aws_iam_policies/s3_ext_databricks_access_ext_data_policy.json.tpl",
  { bucket = "svc-analytics-data-ext-datum-on-site" })
}
```

## IAMポリシーをIAMロールにアタッチ
IAMロールとIAMポリシーは、関連付けないと機能しません。
ここでは、IAMロールにIAMポリシーをアタッチする実装方法について説明します。


### 実装の流れ
* 編集ファイル = iam_role_policy_attachment.tf

次の要素を記述します。
* 物理IAMロール名 : "IAMロール定義の実装"で定義した物理IAMロール名
* アタッチするポリシー:アタッチしたいポリシーを記述して下さい。
    * アタッチするポリシー　= ファイル[iam_policy.tf]で定義したモジュール or リソース名
    * 複数設定可能

以下のコードをiam_policy.tfに追加します。
```
#------------------------------------
resource "aws_iam_role_policy_attachment" "<物理IAMロール名>" {
  for_each = { for p in local.<物理IAMロール名>_policies :
    p.name => p.arn
  }
  role       = aws_iam_role.<物理IAMロール名>.name
  policy_arn = each.value
}

locals {
  <ポリシー名のlocals配列の変数名> = [
    aws_iam_policy.databricks_base_policy,
    <アタッチするポリシー>,
  ]
}
```

### 実装例

物理IAMロール名 = svc_databricks_chura_connected_tv_roleの場合
アタッチするポリシー = module.s3_full_svc_analytics_device_carrier_data_policy, aws_iam_policy.s3_ext_databricks_access_svc_analytics_data_ext_chura_connected_tv_policy の場合


```terraform:iam_role_policy_attachment.tf
resource "aws_iam_role_policy_attachment" "svc_databricks_device_carrier_project_role" {
  for_each = { for p in local.svc_databricks_device_carrier_project_role_policies :
    p.name => p.arn
  }
  role       = aws_iam_role.svc_databricks_device_carrier_project_role.name
  policy_arn = each.value
}

locals {
  svc_databricks_device_carrier_project_role_policies = [
    aws_iam_policy.databricks_base_policy,
    module.s3_full_svc_analytics_device_carrier_data_policy,
    aws_iam_policy.s3_ext_databricks_access_svc_analytics_data_ext_chura_connected_tv_policy,
  ]
}
```

## IAMロールにインラインポリシーを埋め込む
S3のバケット単位ではなく、S3のオブジェクトやprefix配下のオブジェクトに対して、権限設定を行いたい場合には、
IAMロールにインラインポリシーとして設定を行います。

### 実装の流れ
* 編集ファイル = iam_role_policy.tf

次の要素を記述します。
* アクセス権限 : read_only or fullを記述します。
* 物理IAMロール名 : ポリシーを埋め込みたいIAMロールを物理IAMロール名で記述します。
* ソースファイル名 : s3_read_only_access_by_prefix or s3_full_access_by_prefix から選択。
* S3バケット名 : 対象となるS3バケット名を記述します。
* targetのS3バケットprefix = [S3バケットのprefix単位で複数選択可能]


以下のコードをiam_role_policy.tfに追加します。
```terraforf:iam_role_policy.tf
#---------------------------------------------------
# <プロジェクト名>

module "s3_<アクセス権限>_access_<物理IAMロール名>_policy" {
  source = "../../../../modules/aws_iam_role_policies/<ソースファイル名>"
  role   = aws_iam_role.<物理IAMロール名>.name
  target = {
    "<S3バケット名>" = [
      "<targetのS3バケットprefix>",
    ],
    "<S3バケット名>" = [
      "<targetのS3バケットprefix>",
    ],
  }
}
```

### 実装例

アクセス権限 = full
物理IAMロール名 = svc_databricks_datum
S3バケット : svc-analytics-workfiles
targetのS3バケットprefix = ["datum" , "supership/common/LowTV_Targeting/datum/"]

```terraform:iam_role_policy.tf
module "s3_full_access_svc_databricks_datum_by_prefix_role_policy" {
  source = "../../../../modules/aws_iam_role_policies/s3_full_access_by_prefix"
  role   = aws_iam_role.svc_databricks_datum_role.name
  target = {
    "svc-analytics-workfiles" = [
      "datum",
      "supership/common/LowTV_Targeting/datum/",
    ]
  }
}
```
### 補足 S3でprefixワイルドカード指定方法

1. supership/* → supershipディレクトリ配下の全ファイルやディレクトリが対象になります。

2. supership/log* → supership/log* 配下の全ファイルやディレクトリが対象になります。  
   例：log_201912,log_202001, loog 例：log_201912,log_202001 