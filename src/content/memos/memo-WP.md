---
# メモのテンプレート（ファイル名が "_" で始まるため公開されません）
# コピーして例: my-memo.md のような名前で保存してください。
# ※ CTF の Writeup は Zenn に投稿する方針です。
title: "WP超基礎"
description: "WordPressの基礎をまとめました"
date: 2026-12-18
tags: ["WordPress","Programing","Develop"]
category: "note"

---

# WordPress

## 基本

### 起動まで

これを参考[https://coosy.co.jp/blog/docker-environment/](https://coosy.co.jp/blog/docker-environment/)<br>
`docker compose up -d`が成功してコンテナが立ち上がるとymlファイルを作ったディレクトリ内にWordPressや付随するもの諸々が作成されてる<br>
(シェル経由でファイル操作はできるけど、このままGUIによる操作はこちらから可能)

### オリジナルcssの適用(**WordPress 6.8.2**)

コンテナ内の`/var/www/html/wp-content/themes`が各テーマの構成のため、ここにフォルダを新規作成し、いろいろ書き込む
テーマ名が「SampleTheme」の場合、フォルダ内構成・内容はこんな感じ

```
SampleTheme
├style.css
└index.php
```

```css
/*
ThemeNmae:SampleTheme
Author:<作成者の名前>
Version:<バージョン名>
Description:<説明文>
*/
```

[https://webst8.com/blog/wordpress-theme-howto-make/](https://webst8.com/blog/wordpress-theme-howto-make/)
[https://tomiwa-tech.co.jp/blog/original-wordpress-theme/](https://tomiwa-tech.co.jp/blog/original-wordpress-theme/)
[https://www.trevo-web.com/tech/wpの自作テーマの基本ファイル構成のまとめ](https://www.trevo-web.com/tech/wp%E3%81%AE%E8%87%AA%E4%BD%9C%E3%83%86%E3%83%BC%E3%83%9E%E3%81%AE%E5%9F%BA%E6%9C%AC%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E6%A7%8B%E6%88%90%E3%81%AE%E3%81%BE%E3%81%A8%E3%82%81)

カレントディレクトリ参照がめんどくなるけど<img>で`./img/picture.png`を参照にするならこんな感じ

```php
<img src="<?php echo get_template_directory_uri(); ?>/img/picture.png">
```

## 各phpファイルに書く内容

### functions.php

基本的にcss呼び出しの宣言とかCDNの呼び出し、フォームと組み合わせて送受信などを記載する
(`wp_enqueue_xx()`で宣言すれば基本何でも使える)
後はユーザー関数として定義したいものを書いておけばOK

```php
<?php
function *ユーザー関数名(*あれば引数){
	...
}

function mytheme_enqueue_styles() {
    // テーマのメインCSS
    wp_enqueue_style('mytheme-style', get_stylesheet_uri());

    // FontAwesome（CDN版）
    wp_enqueue_style(
        'fontawesome',
        'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css',
        array(),
        '6.5.1'
    );
}
add_action('wp_enqueue_scripts', 'mytheme_enqueue_styles');

?>
```

### header.php

headerを記述、基本的に`<head>`と`<body>`の開始タグ+`<header>`を記述する。
`<head>`終了タグの直前に`<?php wp_head(); ?>`や`<body>`タグの内部に`<?php body_class(); ?>` を忘れずつける

```php
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
  <meta charset="<?php bloginfo('charset'); ?>">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <?php wp_head(); ?>
</head>

<body <?php body_class(); ?>>
<header>
	...
</header>
```

### footer.php

footerを記述、`<footer>`と`<body>``<html>`の終了タグを記述すればOK<br>
`</body>`の前に`<?php wp_footer(); ?>`を忘れず記述する

```php
<footer>
	...
</footer>

<?php wp_footer(); ?>
</body>
</html>

```

### index.php

Webページのトップ画面。`<body>`の中身を書き、必要に応じてheaderやfooterの呼び出しを行う

```php
<?php get_header(); ?>
<body>
	...
</body>
<?php get_footer(); ?>
```

### single.php

記事の表示に使われる。<br>
主に`<main>`の中身を記述し、こちらも必要に応じてheader/footerを呼び出す

```php
<?php get_header(); ?>
<main>
	...
</main>
<?php get_footer(); ?>
```

### 404.php

404(記事が見つからない時)ページを記述する。

## ビルトイン関数

| get_header() | header.phpを読み込み |
| --- | --- |
| get_footer() | footer.phpを読み込み |
| the_permalink() | 記事リンクを取得 |
| the_title() | 記事タイトルを取得 |
| the_excerpt() | 記事の要約の取得 |
| the_post_thumbnail() | サムネイルの取得 |
| get_the_category() | カテゴリーの取得 |

`WP_Query()`を使って記事の絞り込みなんかもできる

```php
WP_Query(
	'posts_per_page'=>*最大表示件数,
	'tag'=>*タグ名,
	'category_name'=>*カテゴリー名,
	# WP_Query()に設定できるパラメータはもっとあるけど、基本的にはここまで
);
```

```php
# 例:タグが'NEW'の記事タイトル・概要を最大３つまで出力する場合

function search_posts( $args = array() ) {
		#初期状態のパラメーター
    $defaults = array(
        'tag'            => '',
        'posts_per_page' => 5,
        'date_query'     => array(),
    );
    
    # $argsに設定されて無いパラメーターががあれば$defaultsのものを使う
    $args = wp_parse_args( $args, $defaults );
    $article_Query=new WP_Query( $args );
    if($article_Query->have_posts()){
			  #↓記事データがある間繰り返す
        while($article_Query->have_posts()){
            $article_Query->the_post();
            echo '<article>';
							the_title();
							the_excerpt();
            echo '</article>';
        }
    }else{
		    # 記事がない場合
        echo 'COMING SOON...';
    }
    #クエリ結果のリセット(これやらないと大変なことになる)
    wp_reset_postdata();
}

#呼び出し
search_posts(array('tag'=>'NEW','posts_pre_pages'=>3));
```

## Dockerで復元したいときは…

1. WordPressに付随しているmySQLのデータをエクスポートする(*.sqlがよさげ)
2. sqlファイルの23,24行目の`db_local`を`wordpress`に書き換える
(書き換えないと起動時に読み込んでくれない)
3. 起動時にマウントしてくれるようにdocker-compose.ymlを作成する
(以下は`db.sql`を読み込む場合の例)

```yaml
version: '3.8'

services:

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - ./db.sql:/docker-entrypoint-initdb.d/db.sql #初期起動時にdb.sqlを読み込む
      - ./mysql-data:/var/lib/mysql #データが消えないようにマウントを作成

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8080:80"
    volumes:
      - wp_data:/var/www/html
      - ./html/wp-content/themes:/var/www/html/wp-content/themes
      - ./html/wp-content/uploads:/var/www/html/wp-content/uploads
      #wordpress内のデータ・テーマ・アップロードした画像を使用
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress

  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: php-admin
    restart: always
    depends_on:
      - db
    ports:
      - 8000:80

volumes:
  db_data:
  wp_data:
  #ボリュームの使用を宣言(これでデータを使える)
```