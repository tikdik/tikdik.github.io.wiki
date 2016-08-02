###ab
```
ab -n 100 -c 10 http://test.com/  #get －n表示请求数，－c表示并发数
ab -n 100 -c 10 -p ab.data -T 'application/json' http://test.com/  #post json
ab -n 100 -H “Cookie: Key1=Value1; Key2=Value2” http://test.com/  #需要登陆，记录下session

#结果如下
Concurrency Level:      10
Time taken for tests:   3.344 seconds
Complete requests:      100
Failed requests:        0
Total transferred:      36600 bytes
Total body sent:        38500
HTML transferred:       9000 bytes
Requests per second:    29.90 [#/sec] (mean)  吞吐量
Time per request:       334.432 [ms] (mean)
Time per request:       33.443 [ms] (mean, across all concurrent requests)
Transfer rate:          10.69 [Kbytes/sec] received
                        11.24 kb/s sent
                        21.93 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:       64   69   2.8     70      75    网络性能
Processing:   145  251  49.8    262     356    服务器性能
Waiting:      145  251  49.8    262     356
Total:        213  320  49.7    334     424    = connect + processing
```