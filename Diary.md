## 1/24
* VS2017のXMLコメントの色を変えるには"XMLドキュメント xxxxx"の色を変更する。

## 1/23
* リモートデスクトップがつながらないときの対処法  
  コントロールパネル>システムとセキュリティ>Windows Defender ファイアウォール>ファイアウォールによるアプリケーションの許可を開く。  
  "設定の変更"を押し、リモートデスクトップのチェックボックスを有効にする。  
  
* SQL-Serverで既存DBのレコードを含むSQLスクリプトを作成する手順。  
  1. データベースを選択して右クリック、タスク>スクリプトの生成>からスクリプト生成ウィザードを開く。  
  1. 「スクリプト作成オプションの設定」まで進む。
  1. 「詳細設定」をクリックし、「全般－スクリプトを作成するデータの種類」で「スキーマとデータのみ」を選択する。  
  コピー先にテーブルが存在していてデータだけでよい場合は「データのみ」を選択。

## 1/17
* Jenkinsで"GC overhead limit exceeded"が出るのは、javaが使えるメモリが足りないときに発生する。  
  jenkins.xmlのargumentsを変更すれば使用メモリ量を変更できる。
<pre>
eg. -Xms1024M -Xmx2048M
  Xms - for minimum limit
  Xmx - for maximum limit
</pre>

## 1/14
* ubuntu のアップデート
1. リポジトリにアクセスできなかったので、/etc/apt/apt.confにproxyサーバーを追加。  
  Acquire::http::Proxy "http://proxy-address:port/";  
  ※環境変数にも設定したと思ったが、再起動後確認すると追加されていなかったので  
    実際は設定できていなかったかも。参考までに設定方法を記す。
    export http_proxy="http://proxy-address:port/"

1. gitlabを更新させないように/etc/apt/preferences を作成。  
  Package: gitlab-ce
  Pin: version 11.6.0-ce.0
  Pin-Priority:1000

1. 下記手順でOS更新
  apt-get update  
  apt-get -y upgrade  
  apt-get -y dist-upgrade  
  apt-get -y automove  
  apt-get -y autoclean  

## 1/11
* VS2017 asp.net MVCの環境で他のViewのindex.cshtmlをコピーして使用すると、ブートストラップが適用されなかった。  
ブートストラップを適用するためには、Views/<Folder>上で右クリックして、「ビューの追加」からビューを作成する必要がある。  
このとき、テンプレート、モデルクラスも設定しておくこと。