### form の GET/POSTの使い分け

検索はGET。更新はPOST。

### バリデーション

メンバーの属性に"presence"（存在すること）をtrueにする。

```
class User
  validates :password, [presence:true]
end
```

### データベースの更新

```
# rails consoleを起動
rails console

# レコード取得
user = User.find(<id>)

# 変更
user.age = 50

# 更新
user.save
```

### フォームからファイル名を取得する
image = params[:image]

### ファイルの保存

* Fileクラスのwriteメソッドを使用する。バイナリの場合はbinwrite。
```
# フォームからファイル名を取得する
image = params[:image]

# ファイルからデータをロードし、ファイルに保存する
"file.binwrite("public/images/#{@test.member}.jpg", image.read)
```

### 文字列中にプロパティを埋め込む処理

* #{@test.member} を使用する。
```
"public/images/#{@test.member}.jpg"
```

### データベースマイグレーション

1. マイグレーションファイルを作成する  
次のコマンドを実行すると、db/migrate/ にマイグレーションファイルが作成される。  
```
$ rails g migration <file_name>  
```
2. マイグレーションファイルにchangeメソッドを追加する。  
```
def change  
  # ここに内容を書く（カラム追加の例）
  add_column :<table>, :<column>, :<data type>
end
```
3. マイグレーションを実行する。  
```
$ rails db:migrate
```

### redirect_toとrenderの違い

* redirect_to  
HTTPリクエストをサーバーに送る。ブラウザはそこから返ってくるHTMLが表示される。  
呼び出したActionのインスタンス変数はViewでは使用できない。

* render  
Action内でViewを指定するメソッド。Actionのインスタンス変数はViewで使用できる。

### before_action を特定のアクションのみで実行する

* only を使用する。  
  before_action:hoge_method, {only:[:edit, :update]}


### 共通処理

* アクションが呼び出されるとき、before_action が必ず実行されるので、アクション共通で行いたい処理は before_action に処理をまとめる
* すべてのコントローラーで共通する処理は application_controller でまとめられる。（各コントローラーはapplication_controllerのは静なので）

### Get/Postの使い分け

* Get
  データベースを変更しない  

* Post
  データベースを変更する  
  セッション(session)を変更する  

### ページ移動しても情報を保持する

* セッション(session)を使用する  
  session[:user_id] = @user.id
  セッションはブラウザが保持する。

### ビューで使う変数

* @+変数名（例えば@email）

### find_byの使い方

* 引数はコンマでつなげて複数指定できる。  
* formの値はparams[]に入っている。  
@user=User.find_by(email: params[:email], password: params[:password])

### ルーティング

* Railsで指定URLから処理をコントローラーに飛ばすにはルーティングが必要  
ルーティングはroutes.rbに記述。  

### フォームの書きかた

* フォームを挿入するには erb に次のような記述を行う。  
  <%= form_tag("/hoge") do %>  
  <% end %>  

### Validate

* railsで項目が必ず存在することを保証するには次の処理を行う。
  1. モデルに次の行を追加する  
  validates:<DBの項目名>,{presence:true}  ※presence=存在すること

