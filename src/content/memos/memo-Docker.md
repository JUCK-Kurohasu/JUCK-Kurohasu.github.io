---
title: "Docker超入門"
description: "Docker+docker-composeの使いかたをまとめました"
date: 2026-12-18
tags: ["Docker"]
category: "note"
---

## Dockerのインストール
https://docs.docker.com/get-docker/desktop/ インストールを行える。
- Dockerの基礎
- DockerFileの書き方
- docker-composeの書き方

を記載しました。
## DockerHubから
1. DockerHubよりイメージのインストール
`docker pull <イメージ名>
(e.g. docker pull ubuntu:latest)`
2. コンテナの初期設定＆起動(シェル起動,バックグラウンド実行)
`docker run -it -d -p <ホストのポート>:<コンテナのポート> --name <コンテナ名> <使用するイメージ>
(e.g. docker run -it -d -p 8080:80 --name ubuntu ubuntu:latest
→最新のubuntuを使って「ubuntu」コンテナを起動,localhost:8080にアクセスするとサービスに接続)`

## Dockerfileから

1. Dockerfileからイメージのインストール
(Dockerfileのあるディレクトリで実行、最後の「.」も忘れずに)
`docker build -t <イメージ名> .
(e.g. docker buildx build . -t test-dockerfile)`
2. コンテナの初期設定＆起動(`--rm`でコンテナ終了時にコンテナ自動的に削除)
`docker run --rm -p <ホストのポート>:<コンテナのポート> <コンテナ名>`

## 基本コマンド

- イメージのリストを出力
`docker images`

- コンテナのリストを出力
`docker ps`

- コンテナの起動

    `docker start <コンテナ名/コンテナID>`

    (e.g. `docker start ubuntu||docker start 81da128f80dd78f447f6c7f3af987db9026dddfb577920cff10b5a17dd3a269e`)

- コンテナのシェルに侵入

    `docker exec -it <コンテナ名> <シェル名>`

    (e.g. `docker exec -it ubuntu bash`)

- コンテナの停止

    `docker stop <コンテナID>`

    (e.g. `docker stop 81da128f80dd`)

- コンテナ削除

    `docker rm <コンテナID>`

    (e.g. `docker rm 81da128f80dd78f447f6c7f3af987db9026dddfb577920cff10b5a17dd3a269e`)

## 複数システムの設定

    docker-compose.ymlがdockerfileの代わりになるから記述
    <br>→`docker compose up -d`で初期設定
    <br>→`docker compose down`で全削除

**参考文献:**

[https://speakerdeck.com/cybozuinsideout/docker2020](https://speakerdeck.com/cybozuinsideout/docker2020)
[https://qiita.com/takusan64/items/4d622ce1858c426719c7](https://qiita.com/takusan64/items/4d622ce1858c426719c7)

[https://coosy.co.jp/blog/docker-environment/](https://coosy.co.jp/blog/docker-environment/)

## dockerfileについて

始めに`FROM`で使用するイメージを記述し、そのあとに色んな命令を記述する

1.`FROM`

使用するベースイメージを宣言

```docker
FROM <ベースイメージ名>

#ubuntu:latestを使う
FROM ubuntu:latest
```

2.`COPY`

Dockerコンテナ外のファイルをコンテナ内にコピー

```docker
COPY <ファイルorディレクトリ> <コピー先>

# ./sample.pyを/homeにコピー
COPY sample.py /home
```

3.`RUN`

`git clone`など環境構築のために実行したいコマンドを記述

```docker
RUN <実行したいコマンド>

#aptのアップデート＆アップグレード
RUN apt-get update && apt-get upgrade
```

4.`CMD`

作成したコンテナ内でコマンドを実行
(単体のコマンドを呼び出す、json形式で記述？)

```docker
CMD　["<コマンド名>","引数1",..."引数n"]

#アップデートを行う
CMD ["apt-get","update"]
```

5.`WORKDIR`

現在の作業場所を変更する(docker版lsみたいな)

```docker
WORKDIR <ディレクトリ名>

#/から/homeに作業場所を変更する
WORKDIR /home
```

6.実行時のオプションについて

runのオプションで`-v <ホスト上のパス>:<コンテナ上のパス>`とするとディレクトリのマウントが可能

例:カレントディレクトリにコンテナの/appをマウント→`-v $(pwd):/app`

## docker-composeについて

`services:`以降にサービス名やら構造を記述する(サービスだけ記載でも動きはする)<br>
(yml形式なのでインデントが重要)

```
基本構造:

version(任意)

services
├*サービス名
│　├image
│　├ports
│　└environmentなど...
│
├volumes(ストレージ)
│
└networks(ネットワークの設定)
```

1.`image`

使用するベースイメージを宣言

```yaml
image: <ベースイメージ名>

#mySQLの最新版をベースとして使用
image: mysql:latest
```

2.`ports`

ポートを開放し、他サービスと連携できるようにする

```yaml
ports: "<ホスト側のポート番号>:<Docker側のポート番号>"

#ホスト側の8080,Docker側の80番ポートを使用
ports: "8080:80"
```

3.`enviroment`

サービスの環境変数を設定

```yaml
enviroment: 
	<環境変数名>: <値>
	
#mySQLを例にroot用パスワード(root)と接続データベース(testdb)を設定
enviroment: 
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: testdb
```

4.`volumes`

データの保存先・データの使用を定義。<br>
大域でvolumesを使うとマウントの宣言、service内でやるとデータの読み込み・保存に使える

```yaml
#大域で宣言する場合
volumes:
	<ボリューム名>:
	
#db_dataというマウントの宣言
volumes:
	db_data:
```

```yaml
#service内で宣言する場合
volumes:
	- <ホスト側のパス>:<コンテナ側のパス>
	
services:
	image: mysql:8.0	
	#MySQLを例とする
	
	#MySQLの立ち上げ時に./db.sqlを読み込む	
	volumes:
		- ./db.sql:/docker-entrypoint-initdb.d/db.sql
		
	#/var/lib/mysql内のデータを./mysql-dataに保存する
	volumes:
		- ./mysql-data:/var/lib/mysql
```


※MySQLが初期設定用の`docker-entrypoint-initdb.d` をたまたま持っているだけで他サービスもあるわけではない。<br>
→基本的には`*.conf`や`*.d`特定のディレクトリを読み込ませて初期設定を行えばOK



5.`networks` 

サービス間のネットワークを設定できる(コンテナ内の疑似VLANみたいな？)<br>

設定しない場合全てのサービスで通信ができる(大域で「このネットワーク使います」宣言が必要)

```yaml
networks:
	<ネットワーク名>
	
#appにbackend・dbにbackend,monitoringネットワークを付与
services:
  app:
    image: myapp:latest
    networks:
      - backend
  db:
    image: mysql:8.0
    networks:
      - backend
      - monitoring

#ネットワーク使用を宣言
networks:
  backend:
  monitoring:  
```

### その他オプション

1. `restart`

コンテナが落ちたときに再起動するルールを指定

```yaml
restart: always        # 常に再起動
restart: unless-stopped  # 手動で止めるまでは再起動
restart: on-failure    # エラー終了時のみ再起動
```

2. `depends_on`

サービス間の起動順序を管理<br>
※「DBが起動して完全にReadyになったか」までは保証しないためアプリ側にリトライ処理を書くのが定石

```yaml
#dbが正常に起動準備完了したら立ち上げ
depends_on:
  - db
```

3. `command`  `entrypoint`

コンテナ起動時に実行するコマンドを上書きできる

```yaml
#起動時に"npm run dev"を実行
command: ["npm", "run", "dev"]
entrypoint: ["/docker-entrypoint.sh"]
```

4. `env_file`

環境変数を外部ファイルから読み込む

```yaml
env_file:
  - .env
```

5. `build`

Dockerfile から直接ビルドする場合に指定

```yaml
build:
  context: ./app
  dockerfile: Dockerfile.dev
  args:
    NODE_ENV: development
```

6. `healthcheck`

コンテナが「正常に動いているか」を監視

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:80"]
  interval: 30s
  timeout: 10s
  retries: 3
```

7. `extra_hosts`

`/etc/hosts` にエントリを追加

```yaml
extra_hosts:
  - "myapp.local:127.0.0.1"
```

8. `cap_add`  `cap_drop`

Linux のケーパビリティを追加・削除<br>
（例: コンテナで sysctl を使うときなど）

```yaml
cap_add:
  - NET_ADMIN
```

9. `ulimits`

コンテナごとのリソース制限

```yaml
ulimits:
  nofile:
    soft: 20000
    hard: 40000
```

10. `secrets`（特に本番で利用）

DBのパスワードなどを安全に渡す仕組み

```yaml
secrets:
  db_password:
    file: ./secrets/db_password.txt
