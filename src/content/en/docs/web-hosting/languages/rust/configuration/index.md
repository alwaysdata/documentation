---
title: Configure Rust
eleventyNavigation:
  key: Configure Rust
  parent: Rust
---

## Version

Rust is a compiled language, so you don't need it installed on alwaysdata to use it. However, we provide version 1.78,
which runs when you start `cargo`.

You can compile your programs elsewhere—for example, on your local computer.

## HTTP deployment

To deploy an HTTP application with Rust, create a
*[User program](/en/docs/web-hosting/sites/http-servers/user-program/)* site in **Web > Sites**.

![](images/user-program.png)

Compile the program and upload it to your account. Then, specify the command that starts your Rust application—for
example:

```sh
/home/[account]/myapp/hello
```

> [!WARNING] Warning
> Your application must listen on the IP address and port shown under the *Command* field of the site configuration.
> You can use the `IP` (or `HOST`) and `PORT` environment variables.
