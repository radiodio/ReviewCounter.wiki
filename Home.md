## モチベーション
* .NET Core を マルチプラットフォームで動かしたい。
* Entity Framework を使って「設定より規約」とか「code first」とかを体感したい。

## 要求仕様
使い物にならないですが、どうせ勉強するならということでレビュー時間計算するアプリを作ることにしました。
* プロダクト(製品)に対してプロジェクト管理ソフトのプロジェクトが１つ
* プロジェクトに対して複数案件が存在する。
* 案件ごとに月間レビュー時間を確認できる。
* 結果をCSVでダウンロードできる。

## 開発要件
* ASP.NET Core
* Entity Framework Core
* SQL Server
> モデルクラス(ドメイン)からCode FirstするにはMS製品を使うしなさそう。

## 開発環境
* Windows10
* .NET Core 1.1
* Visual Studio Community 2017
  * IIS 10.0 Express
  * SQL Server 2016 LocalDB
> IISとLocalDBはVSといっしょにインストールできた。


## 実行環境
インターネット環境必須
### Linux
* CentOS7.2
* .NET Core 1.1
* SQL Server 2017 on Linux

### Windows
* Windows10 Pro
* IIS 10.0
  * .NET Core Windows Server Hosting
* SQL Server 2016 Express
> VSでビルドする。