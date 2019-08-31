### Redis

## サーバー側
1. sudo apt install redis-server
2. sudo systemctl start redis-server
(ローカルで実行する時(Mac)：redis-server /usr/local/etc/redis.conf)

## コード側
1. encoding/json, github.com/garyburd/redigo/redisを
　　importに追加
2. Gopkg.tomlのあるディレクトリでdep ensureする(app側) 
   ※GOPATHはwebapp/go以下を設定しないと入ってくれない
3. redis.Dialでredis設定→deferでclose
4. redis.DoでSet&Get&Delete 構造体はjsonMarshalでエンコードしてから保存