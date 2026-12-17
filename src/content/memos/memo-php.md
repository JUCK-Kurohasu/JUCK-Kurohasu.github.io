---
# メモのテンプレート（ファイル名が "_" で始まるため公開されません）
# コピーして例: my-memo.md のような名前で保存してください。
# ※ CTF の Writeup は Zenn に投稿する方針です。
title: "phpあれこれ"
description: "phpの基礎をまとめました"
date: 2026-12-18
tags: ["php","programing","develop"]
category: "note"

---



```php
//フルでphpなら

<?php
  phpコード...
?>
//htmlと組み合わせるなら
<?php 命令...?>
```

//と#で1行コメント,/**/で複数行コメントアウトが出来る

変数宣言には「$変数名」とする(例: `$name`,`$isdark`)<br>
動的型付け言語のため型の明記はいらない

通常の「インデックス配列」と呼び出されたら別のものを出す「連想配列」の2種類がある


```php
// 連想配列の例

$person = ["name" => "JUCK", "age" => 20]; // 連想配列
echo $person["name"]; // JUCK
```

htmlの呼び出しを行う関係で{}を使わなくてもプログラムの作成ができる

```php
<命令文>:
...
end<命令文>;

// 例:
if($x==0):
	echo "xは0";
endif;
```

### 条件分岐

```php
//if分岐
if(条件1){
    条件1の処理...
}elseif(条件2){
    条件2の処理...
}else{
    それ以外の処理...
}

if(条件A):
    条件Aの処理...
}elseif(条件B){
    条件Bの処理...
}else{
それ以外の処理...
}
endif;

//switch分岐
switch(変数)
{
case 値A:
　値Aの時の処理...
break;

case 値B:
　値Bの時の処理...
break;

...

default:
    全てに一致しない場合の処理...

}
```

### ループ

```php
// forループ
for(初期設定;繰り返す条件;繰り返した後の処理){
    ループ中の処理...
}

for(初期設定;繰り返す条件;繰り返した後の処理):
    ループ中の処理...
endfor;

foreach(配列 as 変数名){
    何かしらの処理...
}

foreach(配列 as 変数名):
    何かしらの処理...
endforeach;

// whileループ
while(条件式){
    条件式を満たしている間繰り返す処理...
}

while(条件式):
    条件式を満たしている間繰り返す処理...
endwhile;
```

### 関数

```php
//定義:
function 関数名(引数){
 処理...
 return 戻り値;
}

//呼び出し:
関数名(引数);

//例:
function outname($name)=echo $name;
outname("hogefuga");
//->「hogefuga」と出力される
```

### オブジェクト指向

```php
//定義:
class クラス名{
    プロパティ定義...(public $text,private numberなど)
public function __construct(引数){
    インスタンス作成時の処理...
}

メソッド定義...(public function Show(){...}など)

}

//呼び出し:
new クラス名();	//インスタンス作成
インスタンス->プロパティ=値;//プロパティに値を代入
インスタンス->メソッド(引数);//メソッド呼び出し
```

※継承する場合はクラス名の後に`extends <親クラス>`を記載する<br>
(例:carクラスを継承したtrackクラス→`class track extends car`など)