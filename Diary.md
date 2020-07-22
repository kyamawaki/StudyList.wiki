## 7/22

* BT.709, BT.2020  
BT.709：HDテレビなどで採用されている色空間。  
BT.2020：UHD, 4K, 8Kテレビなどで採用されている色空間。  
https://www.eizo.co.jp/eizolibrary/color_management/hdr/  

* DVI  
パソコンと液晶ディスプレイなどをデジタル接続する規格。  
1920x1200ピクセル以下はシングルリンク、1920x1200を超える場合はデュアルリンク。  
https://www2.elecom.co.jp/cable/display/guide.html

## 5/9

* GitLabの送信メールアドレス設定  
etc/gitlab/gitlab.rb の gitlab_railes['gitlab_email_from']を変更する。  
変更後は gitlab-ctl reconfigure を実行する。

* Redmineの送信メールアドレス設定  
管理 > 設定 > メール通知 > 送信元メールアドレス を変更

## 4/30

* VS 2015でテストエクスプローラーにテストが表示されないときの対応。  
  プロジェクトのプラットフォームターゲットと既定のプロセッサアーキテクチャを合わせリビルドする。  
  （例）テスト設定 > 既定のプロセッサアーキテクチャ > x64に変更する。

## 4/24

* VS 2010の単体テストで、テスト実行フォルダに必要なファイルをコピーする方法。
```
単体テストの実行フォルダは次のようになる。
　D:\TestResults\HOSTNAME_2020-04-24_20_25_52\Out

このフォルダに bin\Debug 以下のモジュールがコピーされれば良いがコピーされないことがある。
DeploymentItemを使用することで、単体テスト実行フォルダにモジュールがコピーされる。
    [DeploymentItem("log4net.xml")]
    [DeploymentItem("SQLite.Interop.dll")]
    [DeploymentItem("SQLite3.dll")]
```

## 4/08

* Dell Inspiron 13 のBoot切り替え
1. F12連打でBOOT MENU表示。BIOS Setup(?)を選択。
1. Security - PTT Security の[PTT On]をOFFにする。
1. General - Advanced Boot Options の [Enable Legacy Option Roms]をONにする。
1. Boot Sequence - [Legacy]をONにする。
1. 再起動してF12連打。外付けHDDから起動できる。

## 3/19

* クイックアクセスを禁止する方法（まだできていない）
1. 下記レジストリの所有者をAdministratorに変更  
  コンピューター\HKEY_CLASSES_ROOT\CLSID\{679f85cb-0220-4080-b29b-5540cc05aab6}\ShellFolder
1. Attributesの値を「a0100000 」→「a0600000」に変更。

* System.Data.SQLite.SQLiteConnection.Open()でデータベースが開けなかったときの対処    
SQLiteConnectionのコンストラクタでparseViaFrameworkをtrueにすることで回避できた。  
テストアプリではparseViaFrameworkを使わないコンストラクタでも問題なかったが、MIRではダメだった。  
System.Data.SQLiteのバージョンが古かったからか？

## 3/10

* 中継準備  
  ストリームサーバーインストール  
  ライセンスファイルを作成して、アプリケーションフォルダにコピー  
  動画ファイルをコンテンツフォルダにコピー

* 中継URLの例  
  rtsp://x.y.z.w/relay/relay1  
  rtsp://x.y.z.w/vod/<category>/movie1  

## 3/3

* SQLiteを使うのに必要なパッケージ。
[一覧](https://qiita.com/kyamawaki/items/26a92fb48da28a0eef7a)  
なお、SQLite.Interop.dllを実行フォルダにコピーしておく必要がある。

## 3/2

* Railsで指定URLから処理をコントローラーに飛ばすにはルーティングが必要  
ルーティングはroutes.rbに記述。  

* フォームを挿入するには erb に次のような記述を行う。  
  <%= form_tag("/hoge") do %>  
  <% end %>  

## 2/28

* railsで項目が必ず存在することを保証するには次の処理を行う。
  1. モデルに次の行を追加する  
  validates:<DBの項目名>,{presence:true}  ※presence=存在すること

## 2/27

* railsのDBマイグレーション手順は次の通り。
  1. rails terminal でマイグレーションファイルを作成  
  rails g migration <filename>
  1. db\migrate\ にファイルができているので、そこに何を行うか記述  
  eg: add_column :users, :password, :string
  1. ターミナルで毎グレート実行  
  rails db:migrate

## 2/26
* またもやAsp.NetでのJpegハンドリングで悩んだ。
[回答](https://qiita.com/kyamawaki/items/12aa5983e8b6fcfac2dd)

## 2/3
* clumsyというツールを使うとサーバーとの通信でエラーを発生させることができる。

## 1/27
* SysPrep実行のたびにUWF機能の有効化を行うこと。  
<pre>
コントロールパネル＞プログラムと機能＞Windowsの機能の有効化または無効化＞デバイスのロックダウン
1. Unified Write Filterを削除
2. 再起動
　UWFが無効になることでMirSystemHelper.UwfHelperでエラーメッセージが出る場合があるが、それは無視してください。
3. Unified Write Filterを追加
4. 再起動
5. DOS窓で "uwfmgr get-config"を実行。失敗したときは「Unified Write Filterを削除」から繰り返す。
</pre>
  有効化を忘れると、次のようなエラーが出た。（ちなみに、まったく同じではない）
<pre>
Error      [0x0f0082] SYSPRP ActionPlatform::LaunchModule: Failure occurred while executing 'UwfSysprepGeneralize' from C:\Windows\System32\wbem\uwfwmi.dll; dwRet = 0x5
Error                 SYSPRP ActionPlatform::ExecuteAction: Error in executing action; dwRet = 0x5
Error                 SYSPRP ActionPlatform::ExecuteActionList: Error in execute actions; dwRet = 0x5
Error                 SYSPRP SysprepSession::Execute: Error in executing actions from C:\Windows\System32\Sysprep\ActionFiles\Generalize.xml; dwRet = 0x5
Error                 SYSPRP RunPlatformActions:Failed while executing SysprepSession actions; dwRet = 0x5
Error      [0x0f0070] SYSPRP RunExternalDlls:An error occurred while running registry sysprep DLLs, halting sysprep execution. dwRet = 0x5
Error      [0x0f00a8] SYSPRP WinMain:Hit failure while processing sysprep generalize internal providers; hr = 0x80070005</pre>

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