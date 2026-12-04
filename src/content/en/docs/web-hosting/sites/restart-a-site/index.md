---
title: Restart a site
eleventyNavigation:
  key: Restart a site
  parent: Sites
  order: 10
---

Some changes take effect only after the program restarts. The program restarts in the following cases:

- When you click the **Restart** button
- When you make changes in the site form in **Web > Sites**:
  - When you add, edit, or delete an address
  - When you change an option of the site
- When you make changes in the **Environment** menu

![Restart button](images/site-restart.png)

These actions are also available through our [API](/en/docs/development/api/).

> [!NOTE]
> Each account has only one Apache server. When you restart a site that uses this web server (PHP, Redirection, Static
> files, and Custom Apache), all of the Apache sites of the account restart.

## Hot restart

There's no universal method to request a *hot restart*, during which no request is lost. So, by default, the system
sends a `SIGTERM`, which stops the process and starts it again. In this case, some requests can be lost.

For the *Apache* and *uWSGI* web servers, the system handles the signals that perform a hot restart.

For other programs, use the **Hot restart** field to set the signal to send to the application.

![](images/hot-restart-signal.png)

Examples:

- Ruby web server [Puma](https://github.com/puma/puma/blob/master/docs/restart.md)
