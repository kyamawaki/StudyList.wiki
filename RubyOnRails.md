### redirect_toとrenderの違い


### find_byの使い方

* 引数はコンマでつなげて複数指定できる。  
* formの値はparams[]に入っている。  
@user=User.find_by(email: params[:email], password: params[:password])
