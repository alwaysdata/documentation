---
title: Analyze HTTP processes
eleventyNavigation:
  key: Analyze HTTP processes
  parent: Customization
  order: 11
---

This feature lets experienced developers observe the behavior of their applications and improve their performance.

The process analysis produces a file that describes the operations that the process runs during a set period. The file
is named `analysis_[date]-[time].log` and is available at the root of your account. You can read it with
[SSH](/en/docs/web-hosting/remote-access/ssh/) or [FTP](/en/docs/web-hosting/remote-access/ftp/).

## 1. Start the analysis

The process analysis feature is available in **Advanced > Processes > Analyze processes**.
![Processes menu: list](images/admin-panel_processes-list.png)

![Analyze processes](images/admin-panel_processes-analysis.png)

- _PIDs_: list of the PIDs of the processes to audit, separated by spaces. If this field is empty, then the analysis
  covers all of the processes that respond to HTTP requests.
- _Analysis duration_: after the analysis starts, it runs for the set time, in seconds. Usually, 30 to 60 seconds are
  enough. The analysis works only if pages of your site are displayed. Leave enough time to display a few pages, but
  avoid recording too much data, which can make the result harder to read.
- _Interpret_: by default, the analysis result is the output of a `strace` [^1] call, which can be hard to read. If
  you enable this option, then the result is interpreted and filtered.
- _Slow operations_: if you enable this option, then only slow operations (lasting at least 1 ms) or important
  operations are displayed.

After the analysis starts, open the pages that you want to monitor in your browser during the analysis.

> [!NOTE]
> The PID of a process is displayed in the process table of the **Advanced > Processes** menu. Sometimes, no process is
> visible in this table. Processes appear after you visit a few pages of your website.

<!-- -->

> [!CAUTION] Warning
> The file that the analysis produces can contain sensitive data, such as passwords. We recommend that you delete it.

## 2. Understand the results

The result file contains one operation per line, like the following lines (shortened and truncated for readability):

```txt
5857 16:16:57.265015 0.029 ms Send data (MySQL) ("SELECT * FROM posts
                              WHERE posts.post_type = 'page' ORDER BY
                              posts.post_date DESC"...)
5857 16:16:57.265105 53 ms    Wait until being able to receive data (MySQL)
```

Each line contains the PID of the process that performed the operation, the time when the operation ran, its duration,
and the operation.

Here, a SQL query was sent to a MySQL server. Sending the query took only 0.029 ms, which is very fast. However, the
next line shows a 53 ms wait before the MySQL server was ready to send the response, which is much slower.

> [!NOTE]
> Not all results are this obvious. Often, no single operation is really slow, but their large number makes the site
> slow. In this case, run the analysis again with the **Slow operations** filter disabled.

## Imprecise operations

Sometimes, the analysis of a process starts while the process is already responding to an HTTP request. The analysis
tool can't interpret precisely the operations performed for the current request. In this case, look for the start of
a later request. You can usually find one with a line like this one:

```txt
73510 16:53:04.551317 1.08 s   Wait for incoming connection from socket...
```

[^1]: For more information, see [the strace tool](https://en.wikipedia.org/wiki/Strace).
