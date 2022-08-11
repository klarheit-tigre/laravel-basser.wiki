# 環境構築

任意のディレクトリでクローン

> git clone https://github.com/Messiah-KenTanaka/laravel-basser.git

※laradockが空なのでオーナーからコピー(オーナーにもらってね)

※.envもオーナーにもらってね

laradockディレクトリに移動

> $ docker-compose up -d

※postgresが起動できないエラーが出たら
ターミナルで

> sudo lsof -i :5432

> sodu kill -9 141  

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

laradockディレクトリで
> $ docker-compose exec workspace npm install

laravelディレクトリで

> npm run watch-poll

↑↑↑
または,laradockディレクトリで
> docker-compose exec workspace npm run watch-poll


※エラーコード500

laravelディレクトリの.env.exampleをコピー.envを作る
.envの

> DB_CONNECTION=mysql
> DB_HOST=127.0.0.1
> DB_PORT=3306
> DB_DATABASE=laravel
> DB_USERNAME=root
> DB_PASSWORD=

これを

> DB_CONNECTION=pgsql
> DB_HOST=postgres
> DB_PORT=5432
> DB_DATABASE=larasns
> DB_USERNAME=default
> DB_PASSWORD=secret

これに変更

※エラー No application encryption key has been specified.

laravelディレクトリで

> php artisan key:generate

### 予備

google api(グーグルアカウントでログイン機能)

beit.and.pear@gmail.comでログイン