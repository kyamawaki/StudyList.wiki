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