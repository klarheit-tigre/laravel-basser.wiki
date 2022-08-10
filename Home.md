# 環境構築

任意のディレクトリでクローン

> git clone https://github.com/Messiah-KenTanaka/laravel-basser.git

laradockが空なのでオーナーからコピー(オーナーにもらってね)

laradockディレクトリに移動

> $ docker-compose up -d

※dockerのposegres_1のみ起動してもすぐ停止する場合
https://zenn.dev/psyles37/scraps/e273a18af17e57

docker-compose.ymlファイルの
> volumes:
>    - ${DATA_PATH_HOST}/postgres:/var/lib/postgresql/data

これを

> volumes:
>    - ${DATA_PATH_HOST}/postgres:/var/lib/postgresql

これに変更すると起動できる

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

localhostにアクセス
※下記のエラーが出た場合
Fatal error: require(): Failed opening required '/var/www/html/public/../vendor/autoload.php' (include_path='.:/usr/local/lib/php') in /var/www/html/public/index.php on line 24

laravelディレクトリで
> composer install

laravelディレクトリで

> npm run watch-poll