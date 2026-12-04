---
title: Configure Deno
eleventyNavigation:
  key: Configure Deno
  parent: Deno
---

## Supported versions

| |
| --- |
| 2.9 |
| 2.8 |
| 2.7 |
| 2.6 |
| 2.2 |
| 2.1 |
| 1.46 |
| 1.45 |
| 1.43 |

You can change the default version in the administration interface, in **Environment > Deno**. For example, this
version runs when you start `deno`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

## Environment

Your Deno environment starts empty, with no preinstalled libraries.

## HTTP deployment

To deploy an HTTP application with Deno, create a *Deno* site in **Web > Sites**.

![](images/deno.png)

Specify the command that starts your Deno application—for example:

```sh
deno run --allow-env --allow-net /home/[account]/myapp/index.ts
```

> [!WARNING] Warning
> Your application must listen on the IP address and port shown under the *Command* field of the site configuration.
> You can use the `IP` (or `HOST`) and `PORT` environment variables.
