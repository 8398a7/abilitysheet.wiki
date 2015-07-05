# Branch体制

master->全く弄らない，PRによってのみ変更される  
develop->開発用基本ブランチ，基本的に他ブランチのマージを受け付ける  

develop->masterへのPRは基本的に8398a7以外は行わない．

## 他ブランチ

issueを作成し，それに紐づく形でブランチをdevelopから切る．
例えば，ユーザ一覧が表示できないバグが有り，  
まずissueを作成し，そのissue番号が10だった場合．
```
git checkout develop
git pull origin develop
git checkout -b 10_bug_user_list
```
のように，先頭にissue番号をつけ，snakecaseでブランチの概要を記述する．  
この形でブランチを切り，作業を進め，developにPRを送る．

