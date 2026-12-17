---
# メモのテンプレート（ファイル名が "_" で始まるため公開されません）
# コピーして例: my-memo.md のような名前で保存してください。
# ※ CTF の Writeup は Zenn に投稿する方針です。
title: "Laravelあれこれ"
description: "Laravelの基礎をまとめました"
date: 2026-12-18
tags: ["php","laravel","backend","programing","develop"]
category: "note"

---

## 導入時のエラー対策

- これを見ながらやってみる [https://e-penguiner.com/installation-of-laravel-and-its-test/](https://e-penguiner.com/installation-of-laravel-and-its-test/)
- IlluminateDatabaseQueryException…
    - `php -r "echo phpinfo();" | grep "php.ini"` で php.ini を探し
    「;extension=pdo_mysql」など DB 関連のコメントアウトを外し再起動
    - `php artisan migrate` でテーブルを適用する
    - `php artisan serve` で再実行
- To enable extensions, verify that they are enabled in your .ini files:...
    - `apt install php-xml`

## Laravelについて

- phpで書かれたフレームワーク
- DB連携やAPI操作など処理を行う Model
ユーザーに見せるレイアウトやデザインンを定義する View
2つの仲介をする Controller
から構成されている「MVCアーキテクチャ」が採用されてる
- `/routes/web.php` にルーティングを記述する

## Model

- モデルの作成: `php artisan make:models モデル名`

### マイグレーションの作成

1. `php artisan make:migration create_テーブル名_table` でテーブルを宣言
2. `/database/migrations` にマイグレーションファイルができるから `Schema::create()` にデータ項目や制限を設定(非null、連番など)
3. `php artisan migrate` でマイグレーションを実行すると DB に反映
- Model で扱う場合 Model 名がテーブル名の単数形なら自動で結びつく
- そうじゃない場合 `protected $table = 'テーブル名';` で使用を明示的に宣言

### マイグレーションファイルの設定

- `$table->型('項目名')->条件` のように記述

使用できる型

| 型 | 説明 | 例 |
| --- | --- | --- |
| `string` | 可変長文字列（VARCHAR） | `$table->string('name', 100);` |
| `text` | 長文テキスト（TEXT） | `$table->text('description');` |
| `integer` | 整数（INT） | `$table->integer('age');` |
| `bigInteger` | 大きな整数（BIGINT） | `$table->bigInteger('views');` |
| `float` | 浮動小数点 | `$table->float('price', 8, 2);` |
| `decimal` | 精度指定の小数 | `$table->decimal('price', 8, 2);` |
| `boolean` | 真偽値 | `$table->boolean('is_active');` |
| `date` | 日付（YYYY-MM-DD） | `$table->date('birthday');` |
| `dateTime` | 日時（YYYY-MM-DD HH:MM:SS） | `$table->dateTime('published_at');` |
| `timestamp` | タイムスタンプ | `$table->timestamp('created_at');` |
| `enum` | 列挙型 | `$table->enum('status', ['draft', 'published']);` |
| `json` | JSON形式 | `$table->json('options');` |
| `id()` | 自動インクリメントの主キー | `$table->id();` |

使用できる制約

| 制約 | 説明 | 例 |
| --- | --- | --- |
| `nullable()` | NULL許可 | `$table->string('nickname')->nullable();` |
| `unique()` | 一意制約 | `$table->string('email')->unique();` |
| `default()` | デフォルト値 | `$table->boolean('is_active')->default(true);` |
| `unsigned()` | 符号なし（整数型） | `$table->integer('views')->unsigned();` |
| `primary()` | 主キー | `$table->primary('id');` |
| `foreign()` | 外部キー | `$table->foreign('user_id')->references('id')->on('users');` |
| `index()` | インデックス | `$table->string('title')->index();` |

### シーダーファイル

## View

- ビューの作成: `/resources/views` に `ビュー名.blade.php` を作成

### bladeテンプレートについて

- HTMLタグが使える
- `処理...` とやると php を扱える
- ファイル参照は `asset('参照したいファイルのパス')`
- if, for なども使えるが endif, endfor などが必要
- `@extends('ファイル名')` として枠組みの使用が可能

## Controller

- コントローラーの作成: `php artisan make:controller コントローラー名`
    
    ※コントローラー名は "名前"+Controller が望ましい
    
- 定義するメソッド名をルーティングで使用する
- モデルと連携する場合は `use モデルのパス` で読み出す
- `view('表示するビュー', 引数となる連想配列)` でビューを読み出す