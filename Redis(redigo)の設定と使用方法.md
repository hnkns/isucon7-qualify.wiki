### Redis

## サーバー側
1. sudo apt install redis-server
2. sudo systemctl start redis-server
(ローカルで実行する時(Mac)：redis-server /usr/local/etc/redis.conf)
3. redis-cli → CONFIG SET loglevel "debug" でログレベル変更
4. 

## コード側
1. encoding/json, github.com/garyburd/redigo/redisを
　　importに追加
2. dep ensureする(app側) 
   ※GOPATHはwebapp/go以下を設定しないと入ってくれない
3. redis.Dialでredis設定→deferでclose
4. redis.DoでSet&Get&Delete 構造体はjsonMarshalでエンコードしてから保存