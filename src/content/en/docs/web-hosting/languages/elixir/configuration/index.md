---
title: Configure Elixir
eleventyNavigation:
  key: Configure Elixir
  parent: Elixir
---

## Supported versions

| |
| --- |
| 1.13 \| 1.14 \| 1.15 \| 1.16 \| 1.17 \| 1.18 |

You can change the default version in the administration interface, in **Environment > Elixir**. For example, this
version runs when you start `mix`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

## Binary to use

To use a version of Elixir other than the default one, set the `ELIXIR_VERSION` environment variable:

```sh
ELIXIR_VERSION=1.14 elixir
```

In your scripts, use `/usr/bin/elixir` as the *shebang*:

```elixir
#!/usr/bin/elixir
```

## Environment

Your Elixir environment starts empty, with no preinstalled libraries.

## HTTP deployment

To deploy an HTTP application with Elixir, create an *Elixir* site in **Web > Sites**.

![](images/elixir.png)

Specify the command that starts your Elixir application—for example:

```sh
mix /home/[account]/myapp/phx.server
```

> [!WARNING] Warning
> Your application must listen on IP address `::` and the port shown under the *Command* field of the site
> configuration, or use the IP and PORT environment variables.
