# 環境構築

任意のディレクトリでクローン

> git clone https://github.com/Messiah-KenTanaka/laravel-basser.git

laradockが空なのでオーナーからコピー(オーナーにもらってね)

### データベースの作成
laradockディレクトリで以下コマンドを実行
> $ docker-compose exec workspace psql -U default -h postgres

Password for user default: 

> secret

> default=# create database larasns;

> default=# \q

### マイグレーションの実行
laradockディレクトリで以下コマンドを実行
> $ docker-compose exec workspace php artisan migrate

