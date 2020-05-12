# 2020/05/10

## Ubuntuの環境設定
* フォルダ名を日本語に変える。`LANG=C xdg-user-dirs-gtk-updat`
* システム設定 > ネットワーク > ネットワーク設定でプロキシサーバーを設定する。
* 現状の問題  
  * https接続の場合、うまく接続することができない。

## QTの導入
* オフラインインストーラーを取得。（オンラインインストーラーがうまく接続できなかったので）  
http://download.qt.io/archive/qt/5.12/5.12.4/qt-opensource-linux-x64-5.12.4.run
* qtcreatorを起動
* note pad サンプルプログラムを作成(https://doc.qt.io/qt-5/qtwidgets-tutorials-notepad-example.html)  
  * しかし、ビルドエラーが出る。`/usr/bin/ld: cannot find -lGL`
  * GL がないんだなと判断して apt update を実行しようとするが エラーになる。
  * 下記を参考に修正を実行しようとするが、wget で失敗する。  
  https://bugs.launchpad.net/ubuntu/+source/appstream/+bug/1579712/comments/24
  * wget でなくブラウザでdebファイルをダウンロードして、dpkg -i でインストール。
  * その後、apt update するとエラーがなくなった。


