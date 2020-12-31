## 1/1

* Docker compose のインストールでSSLエラー

  次のコマンドを実行（※ sudo -Eオプションをつけている）
```
sudo -E curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

  次のエラーメッセージが表示された。  
```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   651  100   651    0     0   2679      0 --:--:-- --:--:-- --:--:--  2668
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.haxx.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

curl -k (証明書の検証をオフにする)オプションを追加することで回避。（推奨はされないと思う)  
```
sudo -E curl -k -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

* curlのproxy  
  .bashrcに下記内容を追加。（必要かどうかは不明）
```
$ export http_proxy=http://proxy.example.com:8080　
$ export https_proxy=http://proxy.example.com:8080
```

* E: ロック /var/lib/dpkg/lock が取得できませんでした。-open(11:リソースが一時的に利用できません）の回避

```
$ sudo rm /var/lib/dpkg/lock
```

参考)https://marginalia.hatenablog.com/entry/2019/07/03/133854 

* docker run hello-worldがダウンロードできない  
  /etc/systemd/system/docker.service.d/にhttp-proxy.conf, https-proxy.confを追加する。  
  ファイルの内容は次の通り。  
```
[Service]
Environment="HTTP_PROXY=http://proxy_address:port/"
```
  設定後、Dockerのリロードを行う。
```
sudo systemctl daemon-reload
sudo systemctl restart docker
sudo docker run hello-world
```
参考)https://ichinari.work/docker_proxy_20190729

## 12/22

* Ubuntu 18.04 LTSでapt-getできない。  
  /etc/apt/apt.conf.d/ にプロキシ設定ファイルを書いても、apt-getで接続エラーが出る。

```
エラー:1 http://jp.archive.ubuntu.com/ubuntu bionic InRelease                 
  jp.archive.ubuntu.com:80 (160.26.2.187) へ接続できませんでした。接続がタイムアウトしました
```
  原因はsudoが環境設定を引き継いでくれいないため。  
  sudo -E apt-get update でパッケージをアップデートできた。  
  https://qiita.com/showsuzu/items/9ee031208d38ff8ac889#comments  

  もしくは /etc/sudoers.d にproxyにプロキシ設定を保存する方法もある。  
  ```
  Defaults env_keep="http_proxy"
  Defaults env_keep+="https_proxy"
  ```
  https://qiita.com/katoken-0215/items/18f9b8553f8ad4117d79  
  
* VirtualBox Guest Additions in Ubuntuがインストールできない。  
  GCCなどが必要なので  build-essential をインストールする。  
  ```
  sudo apt install build-essential dkms linux-headers-$(uname -r)
  ```
  デスクトップに表示されているCDアイコンをダブルクリック。  
  ファイラーが開くので「ソフトウェアの実行」をクリックしてインストール。  

## 12/01

* ssh-agentの利用
  gitlabに公開鍵を登録してgit-cloneしてもパスワードを聞かれた。  
  sshにすればパスワードは聞かれないと思ったのに...  
  原因はssh-agentが秘密鍵を登録していなかったため。  
  $ ssh-add ~/.ssh/gitlab_rsa を実行することで、パスワードを聞いてこなくなった。  
　秘密鍵登録時にアクセス権が緩すぎるといわれたら、sudo chmod で次のように設定する。  
  ~/.ssh : 700  
  ~/.ssh/gitlab_rsa : 600  

## 10/09

* Windowsの共有フォルダにおいたSQLiteデータベースが編集できない  
  "byte range block"という機能が問題になるらしい。（要調査）  
  編集できるようにするには、mountするときnobrlオプションをつけると良い。
  ```
  sudo mount.cifs -o 'vers=2.0,username=USER,password=PWD,nobrl' //共有フォルダ /mnt/hoge
  ```

## 10/08

* mountしたユーザーを調べる  
  fuser -b /mnt/hoge  

* sudo でアカウント入力をさせない方法  
  vi sudo を使う  
  https://qiita.com/RyodoTanaka/items/e9b15d579d17651650b7

## 10/07

* UbuntuからWindows10の共有フォルダをマウントする際の注意  
基本的にはmount.cifsでできるが、versionを指定する必要があった。
  ```
  sudo mkdir /mnt/hoge
  sudo mount.cifs -o 'vers=2.0,username=USER,password=PWD' //共有フォルダ /mnt/hoge
  ```

## 9/30

* Gitのリモートブランチは"git push origin --delete branch-name"で削除できる。
* Gitのリベースはリベースしたいブランチをチェックアウトした後、"git rebase branch-name"でできる。

## 9/25

* 構造体の初期化
  * W：C++の構造体はコンストラクタを書くことでメンバーを初期化できる。
  ```
  struct Sample
  {
    string hoge;

    Sample()
    {
        hoge = "init member";
    };
  ```

## 9/23

* C++をC型APIに変換する
  * W：ヘッダだけでなくソースコードにも"extern C"が必要。
  ```
  extern "C" int ConvSrcToDst(char* src, char* dst, int srcLen, int dstLen)
  {
  }
  ```
* C++からC#にバッファを渡す
  * W：C#側でバッファを用意して、C++側で値を設定してもらう。型としてはInt Ptrを使用する
  * W：バッファはAllocCoTaskMem()を使って確保する
  ```
  System.IntPtr src = Marshal.AllocCoTaskMem(Marshal.SizeOf(typeof(char)) * length);
  System.IntPtr dst = Marshal.AllocCoTaskMem(Marshal.SizeOf(typeof(char)) * length);
  Marshal.Copy(orgData, 0, src, length);
  int covertedLen = ConvSrcToDst(src, dst, length, length);
  Marshal.Copy(dst, covertedData, 0, convertedLen);
  Marshal.FreeCoTaskMem(src);
  Marshal.FreeCoTaskMem(dst);
  }
  ```


## 9/20

* Redmine verup
  * Y：プラグインのインストール
  * W：プラグインのフォルダ名は変更が必要になることが多い。各プラグインのReadme.MDを参照
  * W：redmineのみ再起動するときは "sudo docker restart <container name> "

* Redmine View-Csutomizeプラグインのインストール
  * Y：View-Csutomizeのダウンロード(Gitリポジトリからzip取得）
  * Y：プラグインのフォルダ名を変更"redmine-view-customize-master"⇒"view_customize"
  * Y：Readme.MDのインストール指示書に従い、インストール
  ```
  bundle install --without development test
  bundle exec rake redmine:plugins:migrate RAILS_ENV=production
  ```
  * Y：コンテナは再起動せずに、redmine再起動

* Redmine verup
  * Y：mysqlコンテナでデータベースのリストア
  ```
  mysql.exe" -u redmine -p -D Redmine --default-character-set=utf8 < [file]
  ```
  * Y：Redmineコンテナのマイグレーション
  * W：マイグレーションしないとプロジェクトページへの遷移などでエラーになる。

  ```
  rake generate_secret_token     // 秘密鍵の生成
  set RAILS_ENV=production       // 環境の設定
  rake db:migrate                // マイグレート
  rake redmine:load_default_data // デフォルトデータの登録
  ```

* Docker
  * W：Dockerのコンテナにログインするコマンドは次の通り。
  ```
  sudo docker exec -it <container_name> bash
  ```

* MySql
  * W：ログインは次のコマンド
  ```
  mysql -u <user> -p  // userは指定がなければrootとする
  ```
  * W：MySqlの文字コードを調べるのは次のコマンド
  ```
  show variables like 'character%';
  ```
  * W：MySqlおよびRedmineでを日本語対応するにはdocker-component.ymlのdb側に次の設定を追加
  ```
  db:
    # 日本語を取り扱えるようにする
    command: mysqld --character-set-server=utf8 --collation-server=utf8_unicode_ci
    volumes:
      # Redmineで日本語入力できるようにする
      - /redmine/conf/mysql/my.cnf:/etc/mysql/conf.d/my.cnf

  /// my.conf
  [mysqld]
  character-set-server=utf8
  collation-server=utf8_general_ci

  [client]
  default-character-set=utf8
  ```

## 9/19

* Redmine
  * W：管理者でログイン。初期アカウントとパスワードは"admine/admin"

* MySql
  * Y：データベースフォルダの存在する場所を調べた
  * W：mysql > select @@datadir; でフォルダがわかる

## 9/18

* VSCode
  * Y：コンソールアプリのデバッグ時にコンソールから文字入力できるようにした。
  * W：ターミナルにはいくつか種類があり、デフォルト（internalConsole）ではコンソールから入力することができない。
  * W："externalTerminal"を使うと、デバッグ終了時にキー入力が要求される。
  * W："integratedTerminal"を使うと、デバッグ終了時にキー入力が要求されない。

* QT
  * Y：素のWidgitアプリをビルドすると"Cannot find -lGL"が出たので、libGL.soにシンボリックリンクを通した。
  ```
    sudo ln -s /usr/lib/x86_64-linux-gnu/mesa/libGL.so.1 /usr/lib/x86_64-linux-gnu/libGL.so
  ```
  * W：Ubuntu16.04ではlibGLは次のディレクトリにある。"/usr/lib/x86_64-linux-gnu/mesa"

* VSCode
  * Y：VSCodeでCtrl+Shift+Bでビルドが一発で実行できるように設定変更した
  * W：task.jsonのgroup内にビルドがデフォルト動作であることを設定すれば良い
  ```
            "group": {
                "kind": "build",
                "isDefault": true  // Ctrl+Shift+Bで実行
            },
  ```

## 9/17

* MIRAI
  * Y：検査情報をJSONに変換
  * W：文字列の""をJSON出力したくないときは、プロパティの規定値を""にし、デフォルト値を出力しないようにすればよい。
  * W：プロパティの規定値を設定するのは.netの機能。(System.ComponentModel)
  ```
  using System.ComponentModel;
  class Hoge
  {
    [DefaultValue("")]
    public string Property {get; set;}
  }

  void Serialize()
  {
      JsonSerializerSettings settings = new JsonSerializerSettings()
      {
           DefaultValueHandling = DefaultValueHandling.Ignore
      };
      string content = JsonConvert.SerializeObject(this, Formatting.Indented, settings);
  }
  ```

* MIRAI
  * Y：検査情報をプロパティに設定
  * W：System.Reflecttionを使えばメンバー一覧を取得したり、型を調べることができる。
  * W：Generic型を使えば色々と異なる型ごとに同じようなメソッドを作らなくても良い。（まだ理解が浅いけど)
  ```
        // プロパティ操作
        PropertyInfo [] propertyInos = typeof(StudyObjectCommon).GetProperties();
        foreach(PropertyInfo property in propertyInos)
        {
            // 文字列で調べているけど、もう少しスマートにならない？
            if(property.PropertyType.ToString() == "System.Int32")
            {
                property.SetValue(this, ParseGen<int>("100", (int)property.GetValue(this)));
            }
        }

        /// <summary>
        /// 文字列を指定の方に変換する
        /// </summary>
        public static object ParseGen<T>(string str, object org)
        {
            var conv = System.ComponentModel.TypeDescriptor.GetConverter(typeof(T));
            if (conv.CanConvertFrom(str.GetType()) == false)
            {
                return org;
            }
            return conv.ConvertFromString(str);
        }

        /// <summary>
        /// 文字列をenumに変換する
        /// </summary>
        public static TEnum ParseGenEnum<TEnum>(string str, TEnum org) where TEnum : struct
        {
            object result;
            if (Enum.TryParse(org.GetType(), str, false, out result))
            {
                return (TEnum)result;
            }
            return org;
        }

  ```
## 9/16

* MIRAI
  * Y：XMLから検査情報取得
  * W：XmlWriterは制御コード(1B)を出力できない。XmlTextWriterはできていたのだが...

* MIR
  * Y：原因追及のための情報提供依頼

* Redmine
  * Y：公式dockerをダウンロードして実行
  * W：Bitnami RedmineはMySqlを使ったドキュメントがなかった。（なので公式に変更）
  * W：docker run の-pオプションでポートマッピングを実現できる。
  * T：MySqlコンテナを使ったRedmineの実行

## 9/15

* VMware仮想ディスクタイプ
  * Y：ダイナミックから固定に変更
  * W：vmware-vdiskmanager.exe を使用。
  ```
  >vmware-vdiskmanager.exe -r src.vmdk -t 2 dst.vmdk
  ```

## 9/15

* MIRAI
  * Y：検査開始コマンド仕様変更

* MIRAI
  * Y：開発関連フォルダ内のファイルの置き場書が分かりにくかったのでフォルダ構成整理

* MIR
  * Y：NexusImageImporterの表示順調査
  * W：面倒くさがらずに試験データをきちんと作る
  * W：V2 Clientは表示順の値を使って表示している
  * T：メールを書く速度を上げる（抜けなくできているか？）

* Docker
  * Y：bitnami redmineダウンロード

## 9/14

* MIRAI
  * Y：XMLからワークリストを読み込んで辞書に登録
  * W：XmlTextReaderよりXmlReaderが推奨されていた
  * W：XmlTextWriterもXmlWriterに変更する

* MIRサポート (#22808)
  * Y：障害再現実験⇒再現しない。
  * Y：ログがないので調べようがない⇒推測で回答。
  * Y：高澤さんに連絡。
  * W：上司に早めに相談するに限る。

* MIRAIドキュメントフォルダ整理
  * Y：フォルダ整理案を提示
  * W：実際に整理する前にドキュメントで提示したほうが良い  
  * T：実行前に資料を作る。どうしてそうしたのか説明できるようにしておく。  

* Windows10 Update (1809⇒1909)
  * Y：アップデートに失敗するので再起動。
  * W：トラブルシューティングツールを利用すると失敗の原因がわかる。  
  * W：VMWare 12はブラックリストに登録されているアンインストールしないとアップデートできない。 
  * T：VMware.exe ⇒ MyVmware.exeに変更してる。⇒状況変化なし。
  * T：VMWare仮想イメージをHyper-Vで使えないか調査。

* DICOMログファイル調査
  * Y：ログレベルをデバッグに変更してログを確認。
  * W：デフォルトのログレベルはデバッグ。dcmの出力先もログ設定で変える。
  * T：特になし。

* MIRサポート(#22772)
  * Y：MPPSの設定無効。当該フォルダ削除。


## 9/2

* iconv.soのインストール
1. ホームページからソースをダウンロード(https://www.gnu.org/software/libiconv/)
2. ビルド
```
$ ./configure --prefix=/usr/local
$ make
$ make install  //sudoをつけたほうが良い？
```
3. 設定を編集して再読み込み
```
# vi /etc/ld.so.conf
/usr/local/lib
# ldconfig
```
4. バージョン確認
```
$ iconv --version
```

## 8/26

* log4netで日付フォルダにログを出力する  
```
<param name="File" type="log4net.Util.PatternString" value="C:\log\Info\%date{yyyyMM}\Info.log" />
```

* Gpartedによるパーティションサイズ変更  
qiitaに書く予定

## 8/18

* MIRの配信  
rtsp://xxx.yyy.zzz.fff/video1  

* リモートデスクトップにCtrl+Alt+Delを送信  
Ctrl+Alt+End  

## 8/11

* NTPのレジストリ  
https://www.atmarkit.co.jp/ait/articles/1207/12/news146_4.html  
* サービスの遅延開始  
https://qastack.jp/superuser/285653/what-does-delayed-start-do-in-startup-type-for-a-windows-service  

## 8/4

* Outlookがプロファイル読み込み中で止まる  
https://answers.microsoft.com/ja-jp/msoffice/forum/all/office365/dc7189b8-4336-45ee-9e43-a9b6810d920a  
結局、再起動で直った。
* VSCodeのデバッグ設定  
指定フォルダに移動して "$ code ."を実行。画面右下に設定を追加するかどうかの通知が出るので、Yesを押して作成する。  
https://www.atmarkit.co.jp/ait/articles/1709/01/news034.html
* パフォーマンスモニタの拡張DLLの作り方  
https://www.keicode.com/windows/how-to-use-perfmon.php  
拡張DLLが読み込まれてなくてもプログラムの動作には影響ない。パフォーマンスデータの取得ができないだけ。  
* イベントログの抑制  
http://dcx.sap.com/1101/ja/dbadmin_ja11/suppressing-database-dbengine1111.html
レベルでの抑制はできるようだが特定のイベントログを抑制することはできないようだ。

## 8/3

* Visual Studio 2019 for Remote Debub  
https://docs.microsoft.com/en-us/visualstudio/debugger/remote-debugging-dotnet-core-linux-with-ssh?view=vs-2019  
* VSCode for RemoteDebug  
https://dev.classmethod.jp/articles/vs-code-remote-development-ec2/  
* sysmain.dllが見つからない  
https://www.windowsphoneinfo.com/threads/windows-10-build-1903-event-1023-failure-to-load-sysmain-dll.213348/  
https://answers.microsoft.com/en-us/windows/forum/all/windows-10-build-1903-event-1023-failure-to-load/f6ce2150-3ea7-4671-adc7-3532562d79d1  

## 7/29

### dotnet cliによるソリューション作成
* ソリューションを作成する "$ dotnet new sln --name Example"
* プロジェクトを作成する（クラスライブラリ） "$ dotnet new classlib --name ClassLib"
* プロジェクトを追加する "$ dotnet sln add ClassLib"
* ソースを追加する プロジェクトフォルダにファイルを追加する
* ソリューションをビルドする "$ dotone build Example"
* クラスライブラリの単体テストを追加する "dotnet new mstest -o ClassLibTest"
* 単体テストプロジェクトをソリューションに追加する "dotnet sln add ClassLibTest/ClassLibTest.csproj"
* 単体テストがターゲットプロジェクを参照するように設定する "dotnet add ClassLibTest/ClassLibTest.csproj reference ClassLib/ClassLib.csproj"
* テストを書く
* 単体テストを実行する "$dotnet test ClassLibTest/ClassLibTest.csproj"
* 単体テストをデバッグする  
テストメソッドの上に[Debug Test]と記載されているので、それをクリックする。  
以下、まだ不明  
左サイドバーの[Run]をクリックする。  
左ペイン上部にデバッグ用のドロップダウンがでないときは ソリューションフォルダを再度開く。  
するとデバッグ用の設定を行ってよいかと問われるので[yes]を選択する。

### その他
* CapsをCtrlに設定する  
https://linux.just4fun.biz/?Ubuntu/Caps-Lock%E3%82%AD%E3%83%BC%E3%82%92Ctrl%E3%82%AD%E3%83%BC%E3%81%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95#f7ad8ddf

## 7/28

### Linux開発環境作成時に行ったこと(readme.pdfに記載されていないこと）
* ホーム以下のフォルダを英語に変更する  
https://qiita.com/taiko19xx/items/d1a001bfc25245b91354  
何もダウンロードしないうちに行った方がよい。  
* DNSの設定（インターネットに接続できなかったので）  
/etc/resolvconf/resolvconf.d/base に "nameserver 8.8.8.8"を追記。  
https://unix.stackexchange.com/questions/128220/how-do-i-set-my-dns-when-resolv-conf-is-being-overwritten/163506#163506
* クローム  
ssl証明書はファイルをダブルクリックでインポートする。
* QT  
インストール先はHPからたどり着けなかったのでバージョン番号を指定する。  
http://download.qt.io/official_releases/qt/5.12/5.12.8/  
* .NetCore3.1  
ドキュメントに記載のあったwgetでは接続エラーが出てうまくダウンロードできなかった。  
ブラウザでダウンロードすると保存できた。  
https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb

## 7/23

### OSKサイズ変更
* https://docs.microsoft.com/ja-jp/windows/iot-core/develop-your-app/onscreenkeyboard
* https://dobon.net/vb/dotnet/process/movewindow.html
* http://sh-yoshida.hatenablog.com/entry/2018/02/01/012846  
※アプリケーションを管理者権限で動かしていないとウインドウサイズを変更できない。
* https://www.isunshare.com/windows-10/change-touch-keyboard-size-in-windows-10.html

### Redmine関連情報
* https://www.redmine.org/projects/redmine/wiki/RedmineUpgrade
* https://dev.mysql.com/doc/refman/8.0/en/creating-database.html
* https://qiita.com/8amjp/items/784a664aa3eac05ab03a
* https://qiita.com/naoki_mochizuki/items/3fda1ad6594c11d7b43c
* https://www.redmine.org/projects/redmine/wiki/RedmineInstall#Step-10-Logging-into-the-application
* https://qiita.com/bezeklik/items/b5c39136a8db23e2e81c
* https://github.com/suer/redmine_export_with_journals
* https://suer.hatenablog.com/entry/20101003/1286120294
* https://qiita.com/teneye/items/7384bfc16df62050c437
* https://qiita.com/hatorijobs/items/c503840c13672e12d188
* https://qiita.com/shouta-dev/items/5f59c130abb10eb895ea
* https://satsumahomeserver.com/blog/3612

### MySql関連情報
* http://cloudcafe.tech/?p=1413
* https://qiita.com/catatsuy/items/9fdf4423d5f4885b9bf9
* https://qiita.com/kiyodori/items/7281a5bdcfbcbbe03c68
* https://qiita.com/shukan0728/items/d48936928e5ac7aaf7b2
* https://qiita.com/tas6/items/ec7e23278ee2b40aad79
* https://www.atmarkit.co.jp/ait/articles/1903/06/news009_2.html

### Docker関連時情報
* https://qiita.com/aminosan000/items/ef8778cbd880aa6e655c
* https://qiita.com/neko-neko/items/de8ea13bbad32140de87
* https://qiita.com/kkkkkkkkkk1005/items/b39302812a7ce26d70f0
* https://docs.docker.com/engine/reference/commandline/cp/#:~:text=The%20docker%20cp%20utility%20copies,from%20STDIN%20or%20to%20STDOUT%20.
* https://qiita.com/gita/items/fd461299d35e3b89769f
* https://qiita.com/YumaInaura/items/3432cc3f8a8553e05a6e
* https://qiita.com/gologo13/items/7e4e404af80377b48fd5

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