###ab
```
ab -n 100 -c 10 http://test.com/  #get －n表示请求数，－c表示并发数
ab -n 100 -c 10 -p ab.data -T 'application/json' http://test.com/  #post json

#结果如下
Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:       64   69   2.8     70      75    反映网络性能
Processing:   145  251  49.8    262     356    反映服务器性能
Waiting:      145  251  49.8    262     356
Total:        213  320  49.7    334     424    = connect + processing
```