Welcome to the wadachi wiki!

# Version
asgiref==3.2.10  
Django==3.0.8  
pytz==2020.1  
sqlparse==0.3.1  

# How to run server
## リポジトリ をpull
`git pull`

## 仮想環境に入る
`source myvenv/bin/activate`

## マイグレーションを実行する
`python manage.py migrate`

## サーバを起動する
`python manage.py runserver`

---

スーパーユーザーを作る時は  
`python manage.py createsuperuser`

その後 `http://127.0.0.1:8000/admin/` をブラウザで開くと，ログインページが出てくる．  
困ったら[このページ](https://tutorial.djangogirls.org/ja/django_admin/)．


