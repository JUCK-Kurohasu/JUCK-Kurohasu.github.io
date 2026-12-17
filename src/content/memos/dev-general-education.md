---
# メモのテンプレート（ファイル名が "_" で始まるため公開されません）
# コピーして例: my-memo.md のような名前で保存してください。
# ※ CTF の Writeup は Zenn に投稿する方針です。
title: "エンジニアの基礎教養あれこれ"
description: "BEM記法・マジックナンバー等開発で使う教養をまとめました"
date: 2026-12-17
tags: ["General","Programing","Develop"]
category: "note"
---

ここでは
- BEM記法
- (ハンガリアン記法)
- マジックナンバー

を掲載しています。

### BEM記法とは

BEM記法は{Block,Element,Modifier}の３つに分割して命名する規則で保守性が高い。

**Block__Element--Modifier**のように命名する。

- **Block**
Blockは単体で意味を持つもの(例:card,headerなど)
- **Element**
ElementはBlock内に含まれている要素(例:item,titleなど)
- **Modifier
Block/Elementの細かな違いを記述**(例:large,activeなど)

ChatGPTに良い感じのフローを書いてもらいました

```
その要素は単体で意味・機能が成立する？
  ├─ YES → Block
  └─ NO
       ↓
       それは特定のBlockに属し、Blockがないと成立しない？
         ├─ YES → Element
         └─ NO
              ↓
              既存のBlockやElementのバリエーション・状態？
                ├─ YES → Modifier
                └─ NO → Blockとして再設計検討
```



### ハンガリアン記法
<details>
  <summary>気になる方はこちら</summary>

  プログラムを書くときに変数名・クラス名に型が分かるように接頭or接尾文字を追加する
  (正直今は「何を示しているか」を重視するためあまり使わない…)

  | 文字 | 意味 | 使用例 |
  | --- | --- | --- |
  | b または f | [論理型](https://ja.wikipedia.org/wiki/%E3%83%96%E3%83%BC%E3%83%AA%E3%82%A2%E3%83%B3%E5%9E%8B) | bDirtyFlag |
  | ch | 文字型 | chSeparator |
  | by | バイト型 (符号なし1バイト整数) | byGrayLevel |
  | n または i | [整数型](https://ja.wikipedia.org/wiki/%E6%95%B4%E6%95%B0%E5%9E%8B) (int, integer) | nPower |
  | l | 長整数 (long) | lDate |
  | u | 符号なし整数 | uiCount |
  | w | [ワード](https://ja.wikipedia.org/wiki/%E3%83%AF%E3%83%BC%E3%83%89)型 (WORD) | wLanguageCode |
  | dw | ダブルワード型 (DWORD) | dwSize |
  | fp または f | [単精度](https://ja.wikipedia.org/wiki/%E5%8D%98%E7%B2%BE%E5%BA%A6)[浮動小数点](https://ja.wikipedia.org/wiki/%E6%B5%AE%E5%8B%95%E5%B0%8F%E6%95%B0%E7%82%B9%E6%95%B0)型 | fpPrice |
  | db または d | [倍精度](https://ja.wikipedia.org/wiki/%E5%80%8D%E7%B2%BE%E5%BA%A6)[浮動小数点](https://ja.wikipedia.org/wiki/%E6%B5%AE%E5%8B%95%E5%B0%8F%E6%95%B0%E7%82%B9%E6%95%B0)型 | dPi |
  | p または lp | [ポインタ](https://ja.wikipedia.org/wiki/%E3%83%9D%E3%82%A4%E3%83%B3%E3%82%BF_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0))型 | lpDirectSound |
  | s | [文字列](https://ja.wikipedia.org/wiki/%E6%96%87%E5%AD%97%E5%88%97)型 | sPlayerName |
  | sz | [ゼロ終端](https://ja.wikipedia.org/wiki/Null#%E3%83%8C%E3%83%AB%E6%96%87%E5%AD%97)文字列型 | szFileName |
  | fn | [関数ポインタ](https://ja.wikipedia.org/wiki/%E9%96%A2%E6%95%B0%E3%83%9D%E3%82%A4%E3%83%B3%E3%82%BF)型 | fnCallback |
  | h | ハンドル型 | hThread |
  | hwnd または h | [ウィンドウハンドル](https://ja.wikipedia.org/w/index.php?title=%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6%E3%83%8F%E3%83%B3%E3%83%89%E3%83%AB&action=edit&redlink=1)型 ([Windows](https://ja.wikipedia.org/wiki/Windows)のみ) | hMainWindow |
  | g_ | [グローバル変数](https://ja.wikipedia.org/wiki/%E3%82%B0%E3%83%AD%E3%83%BC%E3%83%90%E3%83%AB%E5%A4%89%E6%95%B0) | g_iErrorCode |
  | c_ | 定数 (const) | c_nBufferSize |
  | s_ | 静的変数 (static) | s_pLookupTable |
  | m_ | [クラス](https://ja.wikipedia.org/wiki/%E3%82%AF%E3%83%A9%E3%82%B9_(%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF))のメンバー変数 | m_nLength |
  | C | [クラス](https://ja.wikipedia.org/wiki/%E3%82%AF%E3%83%A9%E3%82%B9_(%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF)) | CHoge |
  | tag | [構造体](https://ja.wikipedia.org/wiki/%E6%A7%8B%E9%80%A0%E4%BD%93)タグ | tagRECT |


</details>



### マジックナンバー

そのプログラムを書いた時点では製作者は数値の意図を把握しているが、他のプログラマーまたは製作者本人がマジックナンバーの意図を忘れたときに閲覧すると「この数字の意味はわからないが、とにかくプログラムは正しく動く。まるで魔法の数字だ」という皮肉を含む。
特定の値を使用する場合は1回だけの登場でも定数や列挙型に置き換える

```python
#Pythonを使って消費税込みの値段を計算

#悪い例
def calc_tax_bad(price):
    return price * 0.08  # ← 0.08 が何を意味しているのかわからない

#良い例
TAX_RATE = 0.08  # 消費税率（8%）
def calc_tax_good(price):
    return price * TAX_RATE
```

**参考文献:**

[CSS設計] 私のためのFLOCSSまとめ
****[https://qiita.com/takahirocook/items/01fd723b934e3b38cbbc](https://qiita.com/takahirocook/items/01fd723b934e3b38cbbc)