---
# メモのテンプレート（ファイル名が "_" で始まるため公開されません）
# コピーして例: my-memo.md のような名前で保存してください。
# ※ CTF の Writeup は Zenn に投稿する方針です。
title: "Reactあれこれ"
description: "Reactの基礎をまとめました"
date: 2026-12-18
tags: ["js","React","frontend","Programing","Develop"]
category: "note"

---


## main.tsx

```tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import "./index.css";
// import{ 呼び出すコンポーネント } from "定義されてるファイル" → コンポーネントの使用を宣言
import { App } from "./App";
import { Test } from "./test";
import { BrowserRouter, Route, Routes } from "react-router-dom";
// ↑ルーティング機能の使用宣言

createRoot(document.getElementById('root')!).render(
  // <div id="root"></div> の要素を取得
  <StrictMode>
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<App />} />
        <Route path="/test" element={<Test />} />
      </Routes>
    </BrowserRouter>
  </StrictMode>,
)
// ↑Route指定に関して path に URL 上のパス, element にコンポーネントのタグを挟む
```

この場合

- `/` が `./App.tsx` の `App` コンポーネントを参照
- `/test` が `./test.tsx` の `Test` コンポーネントを参照するルーティングになっている

## コンポーネント全般

```tsx
import { useState } from "react";
import { LinkButton } from "./components/link";
import "example.css";

export const App = () => {
  const title: string = "Hello World!";
  const [num, setNum] = useState(0);

  const increment = () => {
    setNum(num + 1);
    console.log(num);
  };

  return (
    <div className="App">
      <h1>{title}</h1>
      {num}回押しました。
      {/* ↓LinkButtonの呼び出し */}
      <LinkButton text="testに飛ぶボタン" link="/test" />
      <button type="button" onClick={increment}>
        押す
      </button>
    </div>
  );
}
```

```tsx
import { Link } from 'react-router-dom';
// ↑リンクのために必要

// タグが呼び出されたときに渡す引数のセット
type LinkButtonProps = {
  text: string,
  link: string
}

// LinkButtonPropsの型に沿ってLinkButtonが呼び出される
export const LinkButton = (props: LinkButtonProps) => {
  return (
    <div className="LinkButton">
      <Link to={[props.link](http://props.link)}>
        {props.text}
      </Link>
    </div>
  );
}
```

- cssを使う場合は `import "*cssのファイル名"` でいける
- クラスの使用にはHTMLと異なり `class="クラス名"` ではなく `className="クラス名"` と記述
- コンポーネントに `export` を記述すると他ファイルでも呼び出し可能
- `export` が記載されていれば `import from "コンポーネントのパス"` で呼び出せる
- 変数 or 関数の宣言には `const` を必ず入れる
- 引数を渡す場合は `tsx` 内に型を入れる
- `return()` に HTML+JSX を記述する
- FLOCSSのようなベストプラクティスが存在する
    - UI/入力フォームなど再利用する「components」
    - `index`, `about` のような各ページを定義する「pages」
    - ユーティリティを管理する「utils」
    - ディレクトリを作ってそこに `tsx` + `index.ts` を作成して管理
    - `ファイル名 = コンポーネント名` の原則（⇒ファイルにはそのコンポーネントのみ）
    - `.tsx` は `export default` を使う
    - `index.ts` は `export * from` のみ
    - 引数を渡したい場合は `コンポーネント名 + Props` を `tsx` 内で定義する

## React hooksあれこれ

[https://qiita.com/seira/items/f063e262b1d57d7e78b4](https://qiita.com/seira/items/f063e262b1d57d7e78b4) 
[https://qiita.com/Sicut_study/items/d4778cbe8b499570f79e](https://qiita.com/Sicut_study/items/d4778cbe8b499570f79e) を参照

- `useState()`はコンポーネント内における状態を設定できる
- `useCallback()`は引数にコンポーネント・依存配列を定義することで
依存配列の変化時のみ再生性が行われるようになる