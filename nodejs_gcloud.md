**language:** node.js

**article:** N/A

**nanos version:** 0.1.25

**date:** 05/04/20

**tested by:** ian eyberg

```
eyberg@dtest:~$ ab -c 10 -n 1000 http://35.236.46.77/
This is ApacheBench, Version 2.3 <$Revision: 1757674 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking 35.236.46.77 (be patient)
Completed 100 requests
Completed 200 requests
Completed 300 requests
Completed 400 requests
Completed 500 requests
Completed 600 requests
Completed 700 requests
Completed 800 requests
Completed 900 requests
Completed 1000 requests
Finished 1000 requests


Server Software:
Server Hostname:        35.236.46.77
Server Port:            80

Document Path:          /
Document Length:        12 bytes

Concurrency Level:      10
Time taken for tests:   0.229 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      113000 bytes
HTML transferred:       12000 bytes
Requests per second:    4367.48 [#/sec] (mean)
Time per request:       2.290 [ms] (mean)
Time per request:       0.229 [ms] (mean, across all concurrent requests)
Transfer rate:          481.96 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.2      0       3
Processing:     0    2   2.3      1      14
Waiting:        0    1   2.0      1      12
Total:          1    2   2.3      2      14

Percentage of the requests served within a certain time (ms)
  50%      2
  66%      2
  75%      2
  80%      2
  90%      5
  95%      7
  98%     11
  99%     12
 100%     14 (longest request)
```