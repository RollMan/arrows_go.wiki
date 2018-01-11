usetu dakenohouga omosirokunai?  
  
- total: hostが置くべきfoodsの合計数
- current: hostがすでに置いたfoodsの合計数
- tlimit: 前のfoodが消えて次のfoodが出現するまでの残り時間
- grabbed: スコア(取ったfoodの数)
  
### todo
画面遷移のステートマシンを別のクラスに分けたい

```
+--------+            +--------------------------+
|  start |   -------> |  cnt down for game start |
+--------+            +--------------------------+
    ^                           |
    |                           v
    |                 +-----------------+
    |                 |       game      |
    |                 +-----------------+
    |                           |
    |                           v
 +-------+            +-----------------+
 |wait op|<-----------| display score   |
 |player |            +-----------------+
 +-------+

```

# host 
- foodを取られたらscore をインクリメント
- game.ENDの時もJSONおくる
- game.ENDの時の画面
- food の出現条件変える

# guest 
- game.ENDの時の画面


