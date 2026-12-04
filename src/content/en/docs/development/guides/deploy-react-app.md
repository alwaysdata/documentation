---
title: Deploy a Create React App application
eleventyNavigation:
  key: Deploy a React application
  parent: Guides
  order: 1
---

In production, an application built with [React](https://reactjs.org/) consists mainly of static _assets_.

The development cycle uses Node.js to serve the pages and views from an HTTP server, with the convenience of
development tools such as _hot reloading_. However, production doesn't need Node.js. [A web
server](https://create-react-app.dev/docs/deployment) is enough:

> Set up your favorite HTTP server so that a visitor to your site is served index.html, and requests to static paths
> like /static/js/main.[hash].js are served with the contents of the /static/js/main.[hash].js file.

## On the _alwaysdata_ side

Create a [Static files](/en/docs/web-hosting/sites/http-servers/static-files/) site that points to the directory of
your choice—for example,
`www/my-app`.

## On the development side

First, in your `package.json` file, add an entry [that gives the build the final _URL_ of your project in
production](https://create-react-app.dev/docs/deployment/#building-for-relative-paths). For example:

```json
"homepage": "https://[account].alwaysdata.net/my-app"
```

In your local development environment, run the _build_ task. If you used a tool such as [Create React
App](https://create-react-app.dev) to initialize your project, this task is available with the _npm_ command
`npm run build`. This command generates the static _assets_ in a `build` directory.

Then deploy the _build_ output to the directory that you set when you created the site—for example, with
[_rsync/SSH_](/en/docs/web-hosting/remote-access/ssh/):

```sh
rsync -rz --mkpath build/ [account]@ssh-[account].alwaysdata.net:www/my-app
```
