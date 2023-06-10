## 実現したいこと
- terraform を使って　Firebaseのプロジェクトを起動できるようになる
- 新規で入ってくれた人でもインフラ構成がすぐわかる、すぐプロジェクトが起動できるようにする
- Prod, Stg, Dev と３環境あり、それぞれの設定は使い回したい
- Prod, Stgはみんなで１つのものを使うが、Dev環境に関しては各々のプロジェクトで作成する

## 必要な知識
- terraform の基礎構文
- そもそもプロジェクトのはじめかた

## 実現できたら嬉しいこと
- Firestore のインデックスとセキュリティルールの作成。個人環境で起動したときいちいちエラーになるのだるい。prod とstg で同じインデックス貼ってるから共通化したい

## 参考になりそうな記事

公式ドキュメント.   
https://firebase.google.com/docs/projects/terraform/get-started?hl=ja

Firebase の環境構築を Terraform で自動化する.   
https://zenn.dev/aldagram_tech/articles/54729ac3954484

## Todo
- terraform 公式チュートリアルやる
- Firebase の公式にある terraform の項目をやる
- 既存の Firebase プロジェクトを terraform でコード化する方法調べる