---
title: Configure Lua
eleventyNavigation:
  key: Configure Lua
  parent: Lua
---

## Supported versions

||
|---|
|5.4|
|5.3|
|5.2|
|5.1|

The default version is Lua 5.4. For example, this version runs when you start `lua`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

## Binary to use

To use a version of Lua other than the default one, use `lua5.X`.

## Environment

[LuaRocks](https://luarocks.org/) and [LuaJIT](http://luajit.org/) are preinstalled.

## HTTP deployment

To deploy an HTTP application with Lua, create a *[User program](/en/docs/web-hosting/sites/http-servers/user-program/)*
site in **Web > Sites**.

![](images/user-program.png)

Specify the command that starts your Lua application—for example:

```sh
lua5.1 /home/[account]/myapp/start-server.lua
```

> [!WARNING] Warning
> Your application must listen on IP address `::` and the port shown under the *Command* field of the site
> configuration, or use the IP and PORT environment variables.
