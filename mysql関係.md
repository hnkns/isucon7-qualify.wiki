# 最初にやること
## バージョン確認
5.7は最低限欲しい。
8使えるなら使ってもいいかも？
## 設定ファイルの編集
`/etc/my.cnf`
### slow_query
responseの遅いクエリのログ設定。
long_query_timeが閾値（秒）。
```
[mysqld]
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mysql-slow.log
long_query_time = 0.5 #slow query time
log-queries-not-using-indexes
```