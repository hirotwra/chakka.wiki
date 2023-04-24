## 本アプリケーションについて
Chakka!はRailsAPIによるバックエンド処理、及びReactによるフロントエンド処理を用いて制作されたシングルページアプリケーションです。
ログインフォームや認証情報編集などを除く、学習日誌アプリケーションとしての中心機能は全て単一のHTML上に描画されており、ネイティブアプリのようにロードを挟まずに操作することができます。

## 仕様書
[テーブル定義書](https://docs.google.com/spreadsheets/d/1oFG_5OyEvwJp91MWuIzO0uX2eOuSqk97UnWiLhEpstw/edit#gid=2020033787)
  
[ワイヤーフレーム](https://cacoo.com/diagrams/1RecQjvYicPmsCDN/6B6EA)

## 開発言語・ライブラリ・及びツールなど
- Ruby3.0.1  
- Rails6.1.7  
- PostgreSQL 14.7
- react 18.2.0

## サーバー構成
仮想サーバ：AmazonEC2 Instance-Amazon Linux t2.micro
Webサーバ: Nginx  
アプリケーションサーバ: Unicorn  
RDB: PostgreSQL
構成図: https://cacoo.com/diagrams/DQiGSgsB60q9gKJl/203D5