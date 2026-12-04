---
title: Format HTTP logs
eleventyNavigation:
  key: Format HTTP logs
  parent: Customization
  order: 10
---

To customize the HTTP access logs, go to the **Logs** tab of your site in the **Web > Sites** menu. The logs are stored
in the `/home/[account]/admin/logs/http/` directory.

![](images/admin-panel_add-site-logs_standard.png)

## Format types

- The *Standard* format[^1]:

```txt
{request_hostname} {client_ip} - - [{completion_date:%d/%b/%Y:%H:%M:%S %z}] "{request}" {status} {response_size} "{referer}" "{user_agent}"
```

> Example:

```txt
blog.alwaysdata.com 198.51.100.42 - - [17/Feb/2022:14:19:01 +0100] "GET /2022/02/01/2022-au-rapport/ HTTP/2.0" 200 16634 "https://blog.alwaysdata.com/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:96.0) Gecko/20100101 Firefox/96.0"
```

- The *Advanced* format (default format):

```txt
{request_hostname} {client_ip} - - [{completion_date:%d/%b/%Y:%H:%M:%S %z}] "{request}" {status} {response_size} "{referer}" "{user_agent}" {protocol} {duration}
```

> Example:

```txt
blog.alwaysdata.com 198.51.100.42 - - [17/Feb/2022:14:19:01 +0100] "GET /2022/02/01/2022-au-rapport/ HTTP/2.0" 200 16634 "https://blog.alwaysdata.com/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:96.0) Gecko/20100101 Firefox/96.0" https 0.128109
```

> [!TIP] Tip
> To extract long requests, use the following command:
> `awk '{print $NF,$0}' /home/[account]/admin/logs/http/[date]/[file].log | sort -n | cut -f2- -d' '`

- The *Custom* format. To customize the format of log lines, use the **Format** field. This field accepts strings and
  the variables listed below.

![](images/admin-panel_add-site-logs_custom.png)

To display the value of a variable in the access log lines, use the `{variable_name}` syntax.

### Available variables

|Variables|Description|
|---|---|
|{client_ip}|IP address of the user who sent the request|
|{completion_date}|Date when the request was served [^2]|
|{duration}|Time taken to serve the request, in seconds|
|{peer_ip}|IP address of the peer that sent the request (a proxy, or the original user if there's no proxy)|
|{protocol}|Protocol scheme of the request (http, https, ws)|
|{referer}|Value of the [Referer](https://en.wikipedia.org/wiki/HTTP_referer) header sent with the request|
|{request}|First line of the request|
|{request_header}|Request headers [^3]|
|{request_hostname}|Hostname requested in the request|
|{request_method}|Method used in the request (GET, POST, and others)|
|{request_path}|Path requested in the request, including the query string|
|{request_protocol}|Protocol used in the request (HTTP/1.1, HTTP/2, and others)|
|{request_time}|Date when the request was received [^2]|
|{response_header}|Response headers [^3]|
|{response_size}|Size of the response in bytes, excluding HTTP headers|
|{ssl_version}|Version of the protocol used for the SSL connection|
|{status}|Status code of the response (200, 301, 404, 500, and others)|
|{user_agent}|Value of the [User-Agent](https://en.wikipedia.org/wiki/User-Agent_header) header sent with the request|

## Specific cases

To display the IP address of a user behind
[Cloudflare](https://support.cloudflare.com/hc/en-us/articles/200170986-How-does-Cloudflare-handle-HTTP-Request-headers-),
use `{request_header:cf-connecting-ip}`.

[^1]: [Combined Log Format with vhosts](https://httpd.apache.org/docs/2.4/logs.html)
[^2]: You can format it with the [strftime](https://docs.python.org/3.6/library/datetime.html?highlight=strftime#strftime-strptime-behavior) syntax.
*Examples: `{completion_date:%d/%b/%Y}` → 16/Jul/2018, `{completion_date:%H:%M:%S}` → 12:04:07*
[^3]: You can specify only one header. Examples: `{request_header:authorization}`, `{response_header:age}` (use with the [HTTP cache](/en/docs/web-hosting/sites/customizing/http-cache/))
