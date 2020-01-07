## 2019-12-25
<pre>
・マスタイメージとは他のマシンにクローンするディスクイメージのこと。
・ほかの端末にクローンするためにはWindowsが管理しているSecurityIDなどの機器固有情報を削除する必要がある。
　sysprepはこの機器固有情報を削除するためのツール。
</pre>

## 2019-12-19
<pre>
IISとIIS Expressでルートフォルダが異なる。
例えばIISでは"http:://[server]/site/controller"となっていた場合、IIS Expressでは"http://localhost:11111/controller"となる。
</pre>

## 2019-12-16
<pre>
SRTプロトコル(Secure Reliable Protocol)
・AESを使用して通信ができるためセキュリティが確保されている
・リカバリ制御による高品質な動画再生が可能
・・パケットロスが発生したときに送信側に当該パケットの再生をリクエストする
・・UDPなので低遅延

WORDの左側に見出しなどを出したいときは「表示－ナビゲーションウインドウ」を使用する。
</pre>

## 2019-12-13
<pre>
WNetAddConnection2()のユーザー名にはドメイン名も含んだ形で指定しないと接続できないことがある。(eg. domain\kyamawaki)
https://blogs.msdn.microsoft.com/japan_platform_sdkwindows_sdk_support_team_blog/2015/07/05/wnetaddconnection2-api-wnetaddconnection3-api-lpusername/
</pre>

## 2019-12-08
<pre>
USB-HDDをUbutuで使えるようにする方法。(gparted)
1. gparted というツールをインストールする。"sudo apt-get install gparted"
2. gparted 起動する。
3. 右上のドロップダウンリストから、対象のHDDを選択する。eg. "/dev/sdb"
4. 「デバイス > パーティションテーブルの作成」でパーティションテーブルを作成する。
5. 「パーティション > 新規」でパーティションを作成する。
6. 「編集 > 保留中のすべての操作を適用する」で操作を実行する。
7. sudo mount /dev/sdb1 /media/nas01 でマウントする。(/media/nas01は予め作成しておくこと)

USB-HDDをUbutuで使えるようにする方法。(parted)
1. sudo parted -l で対象となるディスクを見つけておく。（今回は/dev/sdbとする）
2. sudo parted /dev/sdb を実行して対話モードに入る。
3. "mklabel gpt" を実行してパーティションテーブルを作成する。
4. "mkpart" を実行する。
　パーティション名：nas01
　ファイルシステム名：ext4
　開始：0%
　終了：100%
5. "q" で終了。
6. sudo mkfs -t ext4 /dev/sdb1 を実行してフォーマットする。
7. sudo mount /dev/sdb1 /media/nas01 でマウントする。(/media/nas01は予め作成しておくこと)
</pre>

## 2019-12-04
<pre>
ADVANCIA接続テスト。Win10を上側ポート(COM1)につなぐことで通信できた。
</pre>

## 2019-11-29
<pre>
**32bitアプリから64bitアプリへのアクセス方法**
using Microsoft.Win32;
RegistryView regView = (動作環境==Win32) ? RegistryView.Registry32 : RegistryView.Registry64;
using (RegistryKey baseKey = RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, regView))
{
     RegistryKey regKey = baseKey.OpenSubKey(subKey);
     return regKey.GetValue(valueName);
}

**関数ポインタの定義方法**
・（誤）typedef ULONG WINAPI (*FilterEnableProc)();
・（正）typedef ULONG (WINAPI *FilterEnableProc)();
</pre>

## 2019-11-27
<pre>
VS 2010 C++の設定チップス
・出力ディレクトリの設定は「構成プロパティ」>「全般」>「出力ディレクトリ」
・「構成プロパティ」>「リンカー」>「全般」>「出力ファイル」のディレクトリ部は出力ディレクトリと一致しないといけない。
　モジュール名の変更のみに使用するのが無難。
・設定項目によって使用できるマクロは異なる。なのである項目の内容をそのままペースとしてもマクロ内容が反映されないことがある。
</pre>

## 2019-11-25
<pre>
VS 2010のヘッダコメントの色は「XML ドキュメントコメント」で変更できる。

c#からWin32 APIを実行するとき、Win32 APIのlongは32bitでc#のlongは64bit。ここを注意しておかないとWin32 APIが正しく動作しない。
型が違っていても例外とかが発生しないので気が付きにくい。
</pre>

## 2019-11-21
<pre>
Jenkinsでビルドに成功してもメールが来なかった。
単純なメール通知の設定では失敗時は通知が来るが、成功時はメールが通知されない。
設定で「ビルド後の処理」>「拡張E-Mail通知」> 「Advanced Settings...」>「Add Trigger」で「Success」を選択する必要がある。
指定したメールアドレスに送信するときは"RecipientList"。（確認していないがソース変更者に送るときは"Developpers"を選択と思われる。）
</pre>

## 2019-11-12
<pre>
System.Timers.Timer はタイマーのイベントハンドラは同じスレッドになる。
</pre>

## 2019-11-09
<pre>
Inno Setupを使ってサービスをインストール、アンインストールする方法
https://stackoverflow.com/questions/16517974/inno-setup-installing-windows-services-using-sc-create
</pre>

## 2019-10-31
<pre>
・自身をスーパーユーザーにするには"sudo -i"を使用すればよい。感激！！！
</pre>

## 2019-10-30
<pre>
・Windows の Jenkins の Java.exe はJenkinsフォルダ下の"jre"にある。
</pre>

## 2019-10-25
<pre>
・MIRの場合、リモートデバッグは管理者権限で開かないといけない模様。
　Win7の開発マシンではOS起動時にbatでリモートデバッガを起動していた。

・MIRのデバッグマシンをCFからHDDに切り替えた時、共有フォルダにアクセスできなかった。
　net use /delete で前の共有を切ったのだが、エディタでログファイルを開いていたので
　OSがまだ別のユーザーで接続していると認識していた。
　エディタを閉じた後に、net use を使うと接続することができた。

・TeraTerm(32bitアプリ)で64bitマシンのCOMポート通信を試してみたができなかった。
  32bitマシンなら通信できるのだが。やはり、32bitマシンから64bitドライバーは操作できないのか？
</pre>

## 2019-10-24
<pre>
・HDMIケーブルを抜いて再接続したら、表示していたアプリケーションが消えた。
　どうやらPCが内部モニターを持っていて、メインモニターがそちらに切り替わったらしい。
　Win+Pを押すことでモニターの表示設定が画面に出てくるので、それをつかって表示モニターを切り替えることができた。
　その後、ディスプレイの設定で外部モニターをメイン画面に切り替えた。（たぶんこれで内部モニターは使わないはず）

・開発時の有効な署名がないドライバーを動作させる。
　管理者コマンドラインで次のコマンドを実行する。 "Bcdedit.exe -set TESTSIGNING ON"
</pre>

## 2019-10-21
<pre>
・MirCaptureNet.dllが起動しなかったのは、2010 Redistribution(x86)をインストールすることで回避できた。
・Redmineのプロジェクトごとの設定はトラッカーで決める。
・Redmineのワークフロー（ステータスの遷移を決めたもの）は権限ごとに処理が分けられているため、
管理者、担当者ごとにワークフローを作る必要がある。
</pre>

## 2019-10-18
<pre>
・MIR の gitリポジトリを gitLab に移行する作業の記録。
 0. 既存のローカルブランチを移行したかったが、ローカル独自のブランチもリモートにコピーされるので諦めた。
 1. gitLabにリポジトリを作成する。
 2. 既存のリモートリポジトリをローカルにクローンする。
 3. リモートのブランチをローカルにPULLする。(by Checkout)
 4. 手順に従って、ローカルリポジトリをgitLabにPUSHする。

・gitlabにpushするときにパスワードを要求され、ログイン時のパスワードを入力したが許可されなかった。
原因は./ssh/config のURLが<gitlabHost>しか記述されていなかったため。
EJP社からもアクセスできるように、リポジトリのURLにドメイン名も追加したことが原因。
./ssh/configに"<gitlabHost>.<domain>"の設定を追加することでsshキーが使用されるようになり、アクセス出来た。

・Jenkinsのビルドで、gitlabリポジトリのタグ付けに失敗した。
　ca-devintraをプロジェクトの開発メンバーに登録することで回避できた。jenkinsはca-devintraで実行されているため。

・mermaid というものが、markdownでシーケンス図を書けるらしい。
・VPLUSのテストプログラムを書きたい。（自動テストできるようなツール）
</pre>

## 2019-10-16
<pre>
・Newtonsoft.Jsonを使ったとき、デフォルト値（例えば0）でもJson出力したいときは下記のようにする。

  [JsonProperty(DefaultValueHandling = DefaultValueHandling.Populate)]
  public int Progress { get; set; }

・Robinの音声はVBRなのでビットレートは可変。
・エクスプローラーが表示する音声ビットレートはデータサイズから動画分を引き、残りを時間で割ったものと推測される。
　そのため、分割したファイルなどはソースが同一でも音声ビットレートは一致しないこともある。
</pre>

## 2019-10-15
<pre>
・MIRのWin10版で音割れする件だが、音声ビットレートを変更することで対応できた。
　コントロールパネル → サウンド → 再生 → スピーカー → 詳細 → 既定の形式
　変更前　32bit 48000Hz
　変更後　16bit 22050Hz

・メソッドを使ってテーブルから行データを取得し、そのデータを上書きコミットしたところ、上書きした内容が反映されなかった。
理由は行データを取得するメソッドで、usingを使用しているのでメソッドを抜けた時にはテーブルとの接続が消えているためと思われる。
メソッドを使わずに行データを取得し、その内容を上書きコミットすれば変更内容がテーブルに反映できた。
</pre>

## 2019-10-11
<pre>
・TurfWebApiでTsConviner.dllを利用するようにすると、単体テストが動作しなかった。
単体テストを64bitプロセスとすることで動作するようになった。TsConviner.dllが64bitモジュールだったので単体テストもそれに合わせる必要があった。
・TurfWebApiのPOSTメソッドでリクエストデータを取得することができなかった。
引数を[FromUri]と指定していたため。HTTPボディからデータを取得するには[FromBody]を指定する必要があった。
・GETメソッドでパラメータをint配列で指定したいときは、"?id=1&id=2"のように書く必要がある。
文字列型なら"?id=1,2"といった書き方が可能。
</pre>

## 2019-10-07
<pre>
MIRのWin10対応。
　サウンドドライバー、タッチパネルドライバーを更新。タッチパネルはOK。サウンドドライバーはPCのスペック不足でインストールできず。
</pre>

## 2019-09-30## 2019-10-01
<pre>
HiSpeedCameraアプリケーションの[File - New Camera - Interface]でUSB3.0か2.0の判断をしている。
どういう基準で行っているか正確には不明だが、USBの転送速度で行っているのではないかと推測される。
1. Spenaker SDK の SpinView.exe を実行して、カメラデバイスを選択する。
2. Featuresペインで「Grasshopper3 ...」> Transport Layer Control > Current Speed が
3. "High Speed"なら、USB 2.0と判断している。"Ultra Speed"ならUSB 3.0。
</pre>

## 2019-09-30
<pre>
next html (https://www.w3schools.com/html/html_blocks.asp)
</pre>

## 2019-09-28
<pre>
Remmina でRDP接続したWin10の画面が最低解像度だった。
WindowsがHDMI接続していないと最低解像度になるらしいので、HDMIエミュレータを購入しようと思ったが
Remmina でWindows10に接続するプロファイルを作成し、
解像度を「クライアントの解像度を使う」とすると、Ubuntuの解像度で開くようになった。
</pre>

## 2019-09-27
<pre>
VM WareのネットワークをNATからBRIDGEに変えるためには、いったんゲストOSをシャットダウンして
デバイスのネットワークアダプタを変更すること。
また、共有フォルダを設定したいときは、ゲストOSをサスペンドにして、「仮想マシンの設定を編集する」を選択すると
設定画面が表示される。
</pre>
<pre>
UbuntuからWindows10にリモートデスクトップできるようにした。
1. Windows10の固定IP設定。
　(DNSとデフォルトゲートウェイを設定しないとinternetに接続できなかった。会社とかではそんな必要なかったのだがなあ...）
2. Ubutu に Remmina をインストール
3. Remmina を開いて、RDP接続した。ドメインを入力しないと接続できなかった。
</pre>

## 2019-09-23
<pre>
Ubuntu（物理PC上）に別PCのWindowsからSSHアクセスする環境を整え中。  
まず、UbuntuにSSH-Serverをインストール。
それからWindowsにWindows Subsystem for Linux を使ってUbuntu18.0.4 LTSをインストール。
https://qiita.com/Aruneko/items/c79810b0b015bebf30bb#%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A
TeraTermも考えてみたが、puttyを入れるのが面倒だったので、今回の構成にした。

Ubuntuをインストール後、Ubuntu-Sererにpingが通ることを確認。
OpenSSH Clientを使うので、インストール。
その後、下記コマンドでアクセスすることができた。
$ssh <Ubuntu-Svr-IP>
</pre>
