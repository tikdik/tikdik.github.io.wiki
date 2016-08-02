###ab
```
ab -n 100 -c 10 http://test.com/  #get －n表示请求数，－c表示并发数
ab -n 100 -c 10 -p ab.data -T 'application/json' http://test.com/  #post json
```