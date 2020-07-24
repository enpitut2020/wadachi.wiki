### 1. 既存のローカルデータベース（db.sqlite3）を削除する
`rm db.sqlite3`
### 2. 再度migrationを実行する
`python manage.py makemigrations`  
`python manage.py migrate`
### 3. スーパーユーザー（管理者アカウント）を作り直す
`python manage.py createsuperuser`  
備考： ユーザー名・パスワードは簡単でOKです
### 4. 10080番ポートでサーバー起動！！
`python manage.py runserver 10080`

注意！  
ローカルデータベースを削除・新規作成したので、保存していたデータは消えてしまいます！
