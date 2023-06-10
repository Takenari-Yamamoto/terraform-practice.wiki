# GCP のサービスアカウントを作る

# 基本の設定ファイルの書き方

```tf
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "4.51.0"
    }
  }
}

provider "google" {
  credentials = file("<NAME>.json")

  project = "<PROJECT_ID>"
  region  = "us-central1"
  zone    = "us-central1-c"
}

resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}
```

## terraform
```tf
terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
      version = "4.51.0"
    }
  }
}
```
- terraform の設定が含まれる
- Terraformがインフラのプロビジョニングに使用する必須プロバイダが含まれています。
- 各プロバイダーについて、source属性はオプションのホスト名、名前空間、プロバイダーの種類を定義します。TerraformはデフォルトでTerraform Registryからプロバイダをインストールします。
- 構成例では、googleプロバイダのソースはhashicorp/googleと定義されており、これはregistry.terraform.io/hashicorp/googleの略記となっています
- required_providersブロックで、各プロバイダーのバージョン制約を定義することができる
- version属性はオプションですが、プロバイダのバージョンを強制するために使用することが推奨される　（Terraformは常に最新バージョンのプロバイダを使用することになり、壊れるような変更をもたらす可能性があります）

## Provider 
```tf
provider "google" {
  credentials = file("<NAME>.json")

  project = "<PROJECT_ID>"
  region  = "us-central1"
  zone    = "us-central1-c"
}
```
- providerブロックは、指定されたプロバイダ（この場合はgoogle）を設定する。
- プロバイダとは、Terraformがリソースを作成・管理するために使用するプラグインのことです。
- Terraformの設定に複数のプロバイダブロックを定義して、異なるプロバイダのリソースを管理することができます。

## Resource
```tf
resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}
```
- 仮想マシン、ストレージアカウント、ネットワーク、データベース、その他のクラウドサービスなど、クラウドプロバイダーが提供する任意のサービスやエンティティのこと
- インフラストラクチャのコンポーネントを定義
- ブロックの前にリソースタイプとリソース名の2つの文字列をもち、タイプのプレフィックスは、プロバイダの名前に対応する
  - リソースタイプは `google_compute_network`
  - `vpc_network`は terraform内部でリソースを一意に識別するための名前。terraform 設定ファイル内でそのリソースを参照するために使用される。
  - `terraform-network` は実際のGCP上で表示される名前。GCP内で一意である必要がある

詳細な設定はこんな感じでかけるよ（解説は割愛）
```tf
resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "f1-micro"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-9"
    }
  }

  network_interface {
    network = "default"

    access_config {
      // Assign a public IP address
    }
  }
}

```

# コマンド
## 初期化
```bash
terraform init
```
- terraform を初期化するためのコマンド
- 新しいTerraformプロジェクトを開始する際や、既存のプロジェクトをチェックアウトした後などに最初に実行する

## 設定を適用する
```bash
terraform apply
```
実行すると変更前後の差分が表示され、yesと入力するとGCPの設定に反映される

## 確認
```bash
terraform plan
```

- 使用しているアカウントの権限のチェック
- 文法のチェック
- 最終的に生成されるリソースのチェック

## フォーマット
```bash
terraform fmt
```

## 構文的に有効かを確認
```bash
terraform validate
```

## 削除
```bash
terraform destroy
```

# terraform.tfstate
- 適用されたファイルは`terraform.tfstate` というファイルにデータを書き込んでいる。
- Terraformはこのファイルに管理しているリソースのIDやプロパティを保存し、今後リソースを更新したり破棄したりできるようにします

# 環境変数
## variable.tf
環境変数定義用のファイル （`variable.tf`） を作成。（名前はなんでも良いです）

```tf
variable "project" { }

variable "credentials_file" { }

variable "region" {
  default = "us-central1"
}

variable "zone" {
  default = "us-central1-c"
}
```

変数は var をつけることで参照できます。
```tf
provider "google" {
  credentials = file(var.credentials_file)

  project = var.project
  region  = var.region
  zone    = var.zone
}
```

## terraform.tfvars
- `.tfvars` 拡張子のファイルを作成し、そこに変数をまとめることも可能。実行時に自動的に読み込んでくれる。
- variable型の値をセットするために使われる
- `.gitignore` に含める

```tf
project                  = "<PROJECT_ID>"
credentials_file         = "<FILE>"
```

`variable.tf` と `terraform.tfvars` の違いは下記ブログに書いてた。

https://cloudnized.com/2022/11/21/verbalize_difference_between_variables-tf_and_terraform-tfvars/

# Outputs
