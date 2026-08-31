# Git共有開発環境セットアップガイド

## このフォルダを他PCと同期する手順

1. まず1台目でリモート（GitHub等）に公開（privateでも可）
2. 他PCで同じリポジトリをclone
3. 日常運用は以下で統一
   - `git status -sb` で状態確認
   - `git pull` で先に最新取得
   - `git add .` `git commit -m "メッセージ"`
   - `git push`

## おすすめ運用ルール
- `main` は常に公開ブランチ
- 個別作業は `feat/機能名` / `fix/不具合名` のブランチで
- push前に `git diff` と `git status` で最終確認

## 初回リモート接続（1回だけ）
1. リモート追加（まずはあなたのURLを1回だけ登録）
   - `git remote add origin <REMOTE_URL>`
2. main をoriginに紐付けてpush
   - `git push -u origin main`
3. 今回は初期として、PC内バックアップ先にも接続済み  
   - `git remote set-url origin file:///C:/Users/owner/Desktop/GIT/shared-git-repo-bare`
3. 以後は毎回
   - `git pull --ff-only`
   - 作業→コミット→`git push`

## 他PCでの復元（重要）
1. `git clone <REMOTE_URL>`
2. `cd <cloneしたディレクトリ>`
3. `git checkout main`
4. `git pull --ff-only`

## 事前確認
- 各PCで同じ改行設定とエディタ設定を使う（このリポジトリの `.editorconfig` が有効）
- 機密情報は `.` 始まりファイルなどに入れない（`.env` はgitignore対象）
