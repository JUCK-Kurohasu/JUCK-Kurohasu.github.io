---
# メモのテンプレート（ファイル名が "_" で始まるため公開されません）
# コピーして例: my-memo.md のような名前で保存してください。
# ※ CTF の Writeup は Zenn に投稿する方針です。
title: "Git+GitHubの使い方"
description: "Git+GitHubの使い方を簡単にまとめました"
date: 2026-12-18
tags: ["Git","GitHub"]
category: "note"
---
## 基本コマンド

- ディレクトリ全体をgit監視下にする

    `git init`

- ファイルをgit管理下に追加

    `git add <ファイル名>`

    (e.g. `git add readme.md`)

- メッセージ付きでコミットする

    `git commit -m <"コミットメッセージ">`

    (e.g. `git commit -m "readme.mdを追加してみた"`)

- コミットログの確認

    `git log`

- 作業ディレクトリの状態やステージング状態を出力

    `git status`

- 変更の取り消し

    `git restore <対象>`

    (e.g. `git restore readme.md`)

- コミット直後に戻る

    `git reset --hard <コミットのハッシュ値>`

    (e.g. `git reset --hard 78576f466af59f197728690b2049d341471c4c98`)

    ※ハッシュ値は`git log`で確認できる

- ローカルブランチ(分岐)の一覧を確認する

    `git branch`

- 新しくブランチを作成する

    `git branch <ブランチ名>`

- ブランチの切り替え

    `git switch <ブランチ名>`

- ブランチの結合

    `git merge <ブランチ名>`

- git管轄下から完全に外す

    →.gitigonoreに相対パスでファイル名を記述

- コミットから一時的に退避

    `git stash save <"何かメモの一言">`

    (一覧の表示は`git stash list`)

- 退避の解除/削除

    `git stash/drop apply stash@{退避の数値}`

    (退避の数値は`git stash list`で確認できる)

- コミット履歴の変更

    `git rebase -i <変更するコミットの範囲の中で一番新しいコミットのid>~<そのコミットから何個まで含めるか>`

※.gitconfigのカスタマイズで少し便利になったり...
- [alias]→コマンドに別名をつける
- [core]→デフォルトのものを設定

## githubとの連携

- githubリポジトリのクローン

    `git clone <リポジトリのリンク>`

    (e.g. `git clone https://github.com/torvalds/linux.git`)

**新規のローカルリポジトリをプッシュ**

```bash
mkdir [repository-name]          # ローカルリポジトリのディレクトリ作成
cd [repository-name]
git init                         # ローカルリポジトリの作成（初期化）
git add README.md                # ローカルリポジトリにREADME.mdファイルの作成
git commit -m "first commit"     # README.mdファイルを作成した時点でコミット
git branch -M main               # ローカルに新規ブランチ「main」を作成
git remote add origin [URL]      # ローカルリポジトリとリモートリポジトリの連携
git push -u origin main          # ローカルコミットされた内容をリモートにpush
```

**既にあるローカルリポジトリをプッシュ**

```bash
cd [repository-name]         # 既にあるローカルリポジトリに移動
git remote add origin [URL]  # ローカルリポジトリと、リモートリポジトリとの連携
git branch -M main           # ローカルに新規ブランチ「main」の作成
git push -u origin main      # ローカルコミットされている内容をリモートにpush
```

※最近はorigin→masterになってる？

**2回目以降のpush**

```bash
git add <変更を加えたいファイル>
git commit -m <"コミットメッセージ">
git push
```

- リモートリポジトリの情報を出力

    `git remote -v`

- githubのリポジトリを更新

```bash
git commit -m <"コミットメッセージ">	#まずローカルのコミットが必要
git push origin main	#ローカルの「origin」リポジトリをリモートの「main」リポジトリにプッシュ
```

## チーム開発の手引き
チーム開発なのに本番に全部プッシュしようもんなら大変なことになる…
[https://qiita.com/ysk91_engineer/items/f7676f2a7cde7251132b](https://qiita.com/ysk91_engineer/items/f7676f2a7cde7251132b) ←これ参考に

1. 開発環境を整える

    `git clone リポジトリ` でクローンしておく(更新する場合は`git pull`で最新の状態にできる)

2. ブランチの作成

    `git checkout -b ブランチ名`で編集用のブランチを作成

    ※追加する内容によって分かりやすく名前を変える場合が多く
    - 機能追加:「feature/機能名」
    - 修正:「fix/修正内容」
    とすると分かりやすい
    
3. 変更を加える＆コミット

    ファイル・フォルダを変更したら`git add`と`git commit -m “メッセージ”` でコミット
4. プッシュ＆プルリクエストを書く

    `git push origin ブランチ名`でプッシュしたのち、GitHubの方でPR(プルリクエスト)を書く

    (どんな変更をしたのか、どこを見てほしいのか、などを記述)

    ※プルリクエストのタイトルも
    - 機能追加:「update: 追加内容」
    - 修正:「fix: 修正内容」
    とすると分かりやすい



1. mainブランチに戻り、編集用のブランチを削除

    `git checkout デフォルトのブランチ名`で戻り、`git fetch`,`git pull origin デフォルトのブランチ名`で最新のものに戻す

    `git branch -D ブランチ名`でローカル内のブランチを消す

    ※デフォルトのブランチ名は`main`もしくは`develop`が多い
