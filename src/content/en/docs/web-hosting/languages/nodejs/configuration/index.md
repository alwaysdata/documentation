---
title: Configure Node.js
eleventyNavigation:
  key: Configure Node.js
  parent: Node.js
---

Replace `[package]` with the name of the package to install.

## Supported versions

| |
| --- |
| 26 |
| 24 |
| 22 |
| 20 |
| 18 |
| 16 |
| 14 |
| 12 |
| 10 |
| 8 |
| 6 |

You can change the default version in the administration interface, in **Environment > Node.js**. For example, this
version runs when you start `node`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

> [!NOTE]
> Only **[LTS versions](https://nodejs.org/en/about/previous-releases)** are available.

## Binary to use

Always use `node` (or `/usr/bin/node`). `nodejs` doesn't work.

To use a version of Node.js other than the default one, set the `NODEJS_VERSION` environment variable:

```sh
NODEJS_VERSION=12 node
```

In your scripts, use `/usr/bin/node` as the *shebang*:

```js
#!/usr/bin/node
```

## Environment

Your Node.js environment starts empty, with no preinstalled libraries. To install packages, use `npm`:

```sh
npm install [package]
```

You can also use `npm` in global mode. It installs the packages in the `/home/[account]/.npm-packages` directory:

```sh
npm install -g [package]
```

## HTTP deployment

To deploy an HTTP application with Node.js, create a *Node.js* site in **Web > Sites**.

![](images/nodejs.png)

Specify the command that starts your Node.js application—for example:

```sh
node /home/[account]/myapp/index.js
```

> [!WARNING] Warning
> Your application must listen on the IP address and port shown under the *Command* field of the site configuration.
> You can use the `IP` (or `HOST`) and `PORT` environment variables.
