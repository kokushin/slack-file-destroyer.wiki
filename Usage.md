## 1. Slackへログイン

https://slack.com/signin

## 2. アクセストークンを取得

https://api.slack.com/custom-integrations/legacy-tokens

ファイルを整理したいチャンネルで「Create token」ボタンを押すとトークンを取得できる  
※取扱い注意

## 3. Slack File Destroyerへ入力

UsernameはSlack上のユーザーネームを入力、Access tokenは先程取得したトークンをコピペする

入力を確認したら「GET FILELIST」ボタンを押してファイルリストを取得する

## 4. ファイル選択して削除実行

削除したいファイルのチェックボックスにチェックを入れ、「DESTROY SELECTED FILE」ボタンを押すと削除が実行される

## 注意事項など

- アクセストークンは絶対に流出させないこと
- インターバルを設けていないので一度に指定するファイル数が多いと失敗する可能性大
- エラーメッセージやフォールバック処理がまだ実装できてないです、、
- あとXSSやCSRFなんかも対応できてないです、、
- なのでローカルで実行してください〜 `yarn start` からの `localhost:3000` で動きます