# ansible-study

TerraformでAWSインフラを構築した後、Ansibleでサーバー構成管理を行うリポジトリです。
インフラのコード化をTerraformだけでなく構成管理レイヤーまで一貫して実現しました。

## 概要

Terraform（インフラ構築）→ Ansible（サーバー構成管理）

- Terraformで構築したEC2にAnsibleでnginxをインストール・設定
- SSM Session Manager経由で接続（SSHポート不要）
- テンプレートで設定ファイルを管理（環境ごとに変数で切り替え可能）
- 冪等性を意識した設計（何度実行しても同じ結果）

## 構成

```
ansible-study/
├── site.yml           # メインのPlaybook
├── inventory.ini      # 対象サーバーの一覧
└── roles/
    └── nginx/
        ├── tasks/     # インストール・設定ファイル配置・起動
        ├── handlers/  # 設定変更時のnginx再起動
        ├── templates/ # nginx設定ファイルテンプレート
        └── defaults/  # デフォルト変数（ポート番号など）
```

## 使い方

### 前提条件

- Ansible インストール済み
- AWS CLIインストール・プロファイル設定済み（SSO認証）
- TerraformでEC2が構築済み（terraform-studyリポジトリ参照）
- EC2にSSMエージェントがインストール済み（Amazon Linux 2はデフォルト）

### ローカルでの動作確認

```bash
ansible-playbook -i inventory.ini site.yml
```

### EC2に対して実行する場合

```bash
# inventory.iniのec2セクションにインスタンスIDを記載してから実行
ansible-playbook -i inventory.ini site.yml --limit ec2
```

## 冪等性について

何度実行しても同じ結果になります。

- nginxがインストール済みの場合 → スキップ
- 設定ファイルに変更がない場合 → 再起動しない
- 設定ファイルが変更された場合 → 自動でnginxを再起動（handler）

## 関連リポジトリ

- [terraform-study](https://github.com/108-infra/terraform-study) - AWSインフラ構築
