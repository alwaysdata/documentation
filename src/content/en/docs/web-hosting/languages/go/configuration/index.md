---
title: Configure Go
eleventyNavigation:
  key: Configure Go
  parent: Go
---

## Version

Go is a compiled language, so you don't need it installed on alwaysdata to use it. However, we provide version 1.26,
which runs when you start `go`.

You can compile your programs elsewhere—for example, on your local computer.

## HTTP deployment

To deploy an HTTP application with Go, create a *[User program](/en/docs/web-hosting/sites/http-servers/user-program/)*
site in **Web > Sites**.

![](images/user-program.png)

Compile the program and upload it to your account. Then, specify the command that starts your Go application—for
example:

```sh
/home/[account]/myapp/hello
```

> [!WARNING] Warning
> Your application must listen on the IP address and port shown under the *Command* field of the site configuration.
> You can use the `IP` (or `HOST`) and `PORT` environment variables.
