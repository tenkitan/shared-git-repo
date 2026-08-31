# Git development environment for multi-PC use

このリポジトリは複数PC間での開発環境共有・バックアップを前提にしています。

## 最短で始める
1. 最初に1台でクローン/作成したら、共通設定をそのまま使う
2. 他のPCでも同じリポジトリをclone
3. 変更は都度コミットし、`git push` / `git pull` で同期

## 推奨運用
- メイン：`main`（`master`でもOK。ここでは `main` を前提）
- 開発：`feat/xxx` `fix/xxx` などの短いブランチ名で作業
- 共有前：`git status` で未コミット変更を確認
- 毎日終了時：`git push`
- 切り替え前：`git pull`

## よく使うコマンド
- `git remote add origin <REMOTE_URL>` でリモートを登録
- `git status -sb`
- `git add . && git commit -m "..."`
- `git push -u origin main` （初回）
- `git pull --ff-only`
- `git log --oneline --decorate -n 20`

## トラブル時の対処
- コンフリクト発生時：差分を確認し、チーム方針に沿ってどちらかを優先
- `main` へ直接pushしない運用にすると取り戻しやすい

## 初回セットアップ（このフォルダでの完了手順）
1. リモートを追加  
`git remote add origin <REMOTE_URL>`
2. `main` を追跡ブランチとしてpush  
`git push -u origin main`
3. 他PCにクローン後は  
`git pull --ff-only` を毎回行ってから作業開始

※現在は同じPC内のバックアップ用として次を設定済みです（必要なら上書きしてください）  
`git remote set-url origin file:///C:/Users/owner/Desktop/GIT/shared-git-repo-bare`
