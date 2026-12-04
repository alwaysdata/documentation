---
title: Prepare for a traffic peak
eleventyNavigation:
  key: Prepare for a traffic peak
  parent: Customization
  order: 3
---

Do you expect a TV or radio appearance to bring more visits, and you aren't sure that your site can handle the load?
Before the event, you can take the following actions:

- **Isolate the site** in its own account: resources are shared at the account level, so the site doesn't affect other
  sites.
- Enable the **[HTTP cache](/en/docs/web-hosting/sites/customizing/http-cache/)** in the administration interface, an
  application-level cache with [Memcached](/en/docs/development/guides/memcached/),
  [Redis](/en/docs/development/guides/redis/), or any other software cache, or both.
- Switch to the most recent language versions possible to improve performance.
- Redirect to a **[static page](/en/docs/web-hosting/sites/http-servers/static-files/)**: static pages use far fewer
  resources, so they're faster to return.

To observe the behavior of your application, you can also run a **load test**—for example, with `ab`.

## Example with `ab`

We want to know whether our commercial site can handle 300,000 visits per day.

*The following test sends 100 requests to the home page, 10 at a time in parallel.*

```sh
$ ab -c 10 -n 100 https://www.alwaysdata.com/fr/
This is ApacheBench, Version 2.3 <$Revision: 1843412 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking www.alwaysdata.com (be patient).....done


Server Software:        nginx
Server Hostname:        www.alwaysdata.com
Server Port:            443
SSL/TLS Protocol:       TLSv1.2,ECDHE-RSA-AES128-GCM-SHA256,2048,128
Server Temp Key:        X25519 253 bits
TLS Server Name:        www.alwaysdata.com

Document Path:          /fr/
Document Length:        77003 bytes

Concurrency Level:      10
Time taken for tests:   7.538 seconds
Complete requests:      100
Failed requests:        52
   (Connect: 0, Receive: 0, Length: 52, Exceptions: 0)
Non-2xx responses:      52
Total transferred:      3938476 bytes
HTML transferred:       3893588 bytes
Requests per second:    13.27 [#/sec] (mean)
Time per request:       753.754 [ms] (mean)
Time per request:       75.375 [ms] (mean, across all concurrent requests)
Transfer rate:          510.27 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:       83  112 100.2    101    1099
Processing:    36  576 942.6    227    5045
Waiting:       36  503 933.3     99    5044
Total:        121  688 952.5    329    5179

Percentage of the requests served within a certain time (ms)
  50%    329
  66%    464
  75%    822
  80%    870
  90%   2131
  95%   2648
  98%   4845
  99%   5179
 100%   5179 (longest request)
```

The important information is `Requests per second:    13.27 [#/sec] (mean)`.

300,000 visits in 10 hours (a short day) is 8.3 requests per second. So the current configuration can handle the load.

- [`ab` documentation](https://httpd.apache.org/docs/2.4/programs/ab.html)

## Links

- Two external load testing services:
  - [Loader.io](https://loader.io/)
  - [K6](https://k6.io/)
