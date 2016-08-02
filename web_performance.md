###概念
**吞吐率（Requests per second）**

概念：服务器并发处理能力的量化描述，单位是reqs/s，指的是某个并发用户数下单位时间内处理的请求数。某个并发用户数下单位时间内能处理的最大请求数，称之为最大吞吐率。
计算公式：总请求数 / 处理完成这些请求数所花费的时间，即
Request per second = Complete requests / Time taken for tests

**并发连接数（The number of concurrent connections）**

概念：某个时刻服务器所接受的请求数目，简单的讲，就是一个会话。

**并发用户数（The number of concurrent users，Concurrency Level）**

概念：要注意区分这个概念和并发连接数之间的区别，一个用户可能同时会产生多个会话，也即连接数。

**用户平均请求等待时间（Time per request）**

计算公式：处理完成所有请求数所花费的时间/ （总请求数 / 并发用户数），即
Time per request = Time taken for tests /（ Complete requests / Concurrency Level）

**服务器平均请求等待时间（Time per request: across all concurrent requests）**

计算公式：处理完成所有请求数所花费的时间 / 总请求数，即
Time taken for / testsComplete requests
可以看到，它是吞吐率的倒数。
同时，它也=用户平均请求等待时间/并发用户数，即
Time per request / Concurrency Level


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