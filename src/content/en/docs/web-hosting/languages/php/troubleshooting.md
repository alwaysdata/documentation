---
title: Troubleshooting
eleventyNavigation:
  key: PHP troubleshooting
  parent: PHP
  order: 99
---

## mod_fcgid: can't apply process slot

The Apache log (`/home/[account]/admin/logs/apache/`) returns this error message when the number of PHP processes
reaches its limit at a given time. This limit *depends on your plan*[^1]. New connections then wait for a PHP process to
become available.

To restart the site quickly, restart it in **Web > Sites**. However, this fix is only "artificial" and temporary. To
find the cause, [analyze the processes](/en/docs/web-hosting/sites/customizing/analyze-processes/) or use PHP profiling
services such as [New Relic](https://newrelic.com/products/application-monitoring), [Tideways](https://tideways.com/),
or [Blackfire](https://blackfire.io/).

There can be many causes: lack of optimization, an unreachable external resource, session problems, and others.

### Locked sessions

Each time a PHP session starts, PHP creates a file (`session.save_path`) that holds all of the session information, and
assigns an ID to the session. When a user comes back, they provide this ID, which lets `session_start()` retrieve their
session data. Each time `session_start()` runs, it locks the session file with `flock`.

This lock can cause problems when two PHP processes try to access the same PHP session at the same time. To avoid
concurrency issues, the second process must wait for the first one to finish before it runs. As a result, the site can
become slow or even unavailable.

The analysis of your HTTP processes returns the following:

```sh
$ strace -f -p1821543 -p1822026
Process 1821543 attached
Process 1822026 attached
[pid 1821543] flock(8, LOCK_EX <unfinished ...>
[pid 1822026] flock(8, LOCK_EX
```

> [!TIP] Tip
> For more information and solutions to fix these problematic sessions, see this
> [documentation](https://ma.ttias.be/php-session-locking-prevent-sessions-blocking-in-requests/). To limit the time
> during which the session is locked, call `session_start()` as late as possible and `session_close()` as early as
> possible.

If *absolutely necessary*, you can set the `session.disable_locking` configuration option to `1` to disable all *locks*.
**WARNING**: this setting can **corrupt sessions** and cause other problems.

## Error messages

### Fatal error: Allowed memory size of 268435456 bytes exhausted

You reached the 256 MB limit, which is the default value of `memory_limit` in PHP. To increase this value, change the
`php.ini` settings in **Environment > PHP**, or for the site in **Web > Sites > Edit the [site] - ⚙️**.

## Use different versions over SSH

To use a PHP version or a PHP configuration over SSH other than the one set in **Environment > PHP**, use the following
commands:

```sh
export PHP_VERSION=<version>
export PHPRC=/path/to/php.ini
```

For the `php.ini` file, you can also use the following command:

```sh
php -c /path/to/php.ini
```

The `php.ini` files are available as read-only files in the `/home/[account]/admin/config/php/` directory.

[^1]: The limits are as follows: 2 on Free, 8 on Small, 16 on Medium, 32 on Large, and 64 on X-Large.
