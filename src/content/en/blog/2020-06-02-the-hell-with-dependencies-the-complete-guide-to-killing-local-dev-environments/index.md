---
title: "The seven circles of dependency hell: the ultimate guide to remote development"
description: "Remote development with VSCode"
date: 2020-06-02
authors: ["Matthias Dugué"]
---

Have you ever worked on a long-term project with many (often circular) dependencies, which ends up taking a whole day
to install locally, only to debug a small feature? Of course you have! We all know the moment when you put off a
debugging session just because you don't want to run the environment locally.

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExZTUwZ2V5YnEzNnp0OHZyM3BmYmc5ZDBldHhuMWRreDczdjM4MWtxeCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/9PTaAhwri56V2/giphy.gif)

Good news: there's another solution. With *remote debugging*, you can run your environment on your *staging*
servers[^1] and work on it from your IDE!

Web development ecosystems have changed a lot in recent years. Not only the *frameworks* and the tools, but often whole
environments. The most visible change in recent months is that most web developers adopted
[VSCode](https://code.visualstudio.com/) as their main IDE. It's based on JavaScript and backed by
[the Microsoft Open Source teams](https://github.com/Microsoft/vscode). It has improved stability, a real performance
gain, and a large community that provides *a lot* of extensions. It's probably the best choice for your daily tool.

The Microsoft development team provides a
[set of extensions that let you work on remote machines](https://code.visualstudio.com/docs/remote/remote-overview)
over different protocols, such as the venerable SSH! Our platform gives you
[SSH access by default](/en/docs/web-hosting/remote-access/ssh/), so you can take advantage of these extensions.

Fasten your seat belts, here is the complete guide!

## Prerequisites

First, you need [VSCode](https://code.visualstudio.com/) (obviously). Note that the *Remote Extensions* work only with
the [official version](https://code.visualstudio.com/Download), not with the *OSS* edition, because they use non-free
components. Install it with your usual package manager (on Linux), or download the version for your operating system.

You also need to enable key-based SSH access on your alwaysdata account. If you're not comfortable with this process,
see the [official documentation about how to use SSH keys](/en/docs/web-hosting/remote-access/ssh/use-keys/).

We recommend that you declare your hosts in an SSH configuration file, which is easier to use in VSCode. On your local
machine, create a `$HOME/.ssh/config` file with the following content:

```txt
Host alwaysdata
    User [alwaysdata-account]
    HostName ssh-[alwaysdata-account].alwaysdata.net
    IdentityFile ~/.ssh/id_ed25519
```

Replace `[ad-account]` with the name of your alwaysdata account, and set the path to your SSH private key according to
your local configuration.

On Windows, you may need to
[reference this configuration file](https://code.visualstudio.com/docs/remote/ssh#_remember-hosts-and-advanced-settings)
in the extension configuration.

To check that your SSH connection is ready, run `$ ssh alwaysdata` in your terminal. If you're connected to the
alwaysdata servers, you're ready!

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExNzNnYml4emt0aWMyNGRvMXFwNHVld3pod25mZmp4bjE2bnQ4ZGc3diZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/LcfBYS8BKhCvK/giphy.gif)

## On the server, from your couch

Start VSCode, go to the *Extensions* view (`Ctrl`+`Shift`+`X`), and install the
[Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) and
[Remote - SSH: Editing Configuration Files](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh-edit)
extensions.

Now, with the *Remote Explorer*, or with *Command Palette > Remote-SSH: Connect to Host* (`F1`), connect to the
`alwaysdata` host. After a while[^2], you're connected to the alwaysdata server. A green `SSH: alwaysdata` indicator in
the *Status Bar* tells you so. Let's test it with the *File > Open* command on a file or a folder: your explorer now
shows your remote environment! The console (`Ctrl`+`` ` ``) also opens on your remote environment.

Congratulations! You now work from your local IDE on your remote alwaysdata account, without any difference! You can
now start your *remote debugging session for your application*.

---

A quick word before you start: when you work remotely on our servers with the *Remote - SSH* extension, VSCode treats
the *remote* folder that you opened as the current workspace (as it does for local projects). To do so, it saves its
configuration files in the usual hidden `.vscode` directory at the root of your project. We strongly recommend that you
ignore this folder in your version control tool (for example, in `.gitignore`) and that you don't delete it from your
remote environment.

In this guide, the settings that we refer to are workspace settings, so VSCode saves them in this folder on the server.
The *Remote Explorer* remembers your remote workspaces, so you can quickly reopen them when you want to start a new
debugging session.

## JavaScript: one language to rule them all

To illustrate this guide, we chose to focus on a single language for both the *backend* and the *frontend*. This is
only an example, and you can work on any kind of architecture. Install the right debugger *plugin* in VSCode, and
you're good to go. Keep in mind that alwaysdata supports [all the languages that you want](/en/docs/web-hosting/languages/),
so choose the one that best fits your needs!

With our [marketplace](https://www.alwaysdata.com/en/marketplace/), you can deploy a wide range of web *frameworks*
directly from your account. In your administration interface, go to *Web > Sites*, click the *Install an application*
button, choose *Express.js* with the gear icon, and follow the installer instructions.

You now have an [Express.js](https://expressjs.com/) application! Click its URL to open a new window on your brand new
site. You see the famous `Hello World!` welcome message. Now let's use our local IDE to edit this project.

Note how the same codebase runs in different contexts: *development* and *production*. The site that you just opened
runs in *production*. We'll work on the same codebase, but we'll run it from the SSH access, in *development* mode. This
means that our changes don't affect the *production* version until you restart your site from your administration
panel.

This *production* versus *development* distinction applies only to languages with persistent processes, such as
Node.js, Python, or Ruby. Languages with a transient state, such as PHP, restart on each request, so your changes apply
immediately, and you don't need to restart your site.

In VSCode, open your remote workspace with the `alwaysdata` connection, and open the folder that the marketplace
installer just created. You're ready to develop!

Let's run our application in development mode: open the `package.json` file and add a `debug` script:

```json
{
  /* ... */
  "scripts" : {
    "debug": "NODE_ENV=development node app.js"
  }
  /* ... */
}
```

Our application [expects a PORT environment variable](/en/docs/web-hosting/languages/nodejs/configuration/#environment),
so let's run it from the integrated VSCode terminal: `PORT=3000 npm run debug`. A message tells you that your
application is ready. But you can't access the remote port from your local machine!

Fortunately, the VSCode *Remote Extension* lets you declare a local port to forward[^3] to your remote environment. In
the *Remote Explorer*, add a new port to the *Forwarded Ports* section. Enter `3000`. Now you can point your browser to
<http://localhost:3000> and access your remote application in debug mode!

To avoid entering the forwarded ports each time that you start a session, in your **local user preferences**, select
the *Remote: Restore Forwarded Ports* checkbox (or add `"remote.restoreForwardedPorts": true` to your local
`User/settings.json` file).

We can now run our application from VSCode and access it locally. Now let's see how to debug it!

## Run, fail, and then run again

### Go beyond the code

Let's run our application attached to the VSCode debugger. It lets you set breakpoints and inspect the *callstack*,
even remotely! Install the
[Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) extension. Also
edit the `debug` script to run it with inspect mode enabled:

```json
"debug": "NODE_ENV=development node --inspect=9321 app.js"
```

We attach the inspector to a nonstandard port to avoid any conflict, especially with the last part of this guide. Don't
worry about it for now.

Now we need a debug task that runs our application and attaches the debugger to it. Go to the currently empty *Run and
Debug* view (`Ctrl`+`Shift`+`D`). Click the *create a launch.json* link, and select *Node.js* in the selection panel.
VSCode creates a new `.vscode/launch.json` file in your remote environment (you can see it in your *Explorer*). Fill it
with the following configuration:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Server Debug Mode",
            "runtimeExecutable": "npm",
            "runtimeArgs": [
                "--scripts-prepend-node-path=true",
                "run-script",
                "debug"
            ],
            "port": 9321,
            "env": {
                "PORT": "3000"
            },
            "skipFiles": [
                "<node_internals>/**"
            ]
        }
    ]
}
```

This configuration contains the following settings:

- `runtimeExecutable`: we run the application through `npm`.
- `runtimeArgs`: this is our `debug` script. We also add `script-prepend-node-path` to avoid warnings about the path to
  the `node` executable in the file system, which is specific to the alwaysdata architecture.
- `port`: the port that we chose to attach the Node inspector to.
- `env`: the environment variables to pass, here the port that the Express.js application binds to.

We're now ready to run our application with the debugger. Start the debugger with the green arrow in the *Run* view
(or press `F5`). VSCode runs your *npm* debug script, and you can still access your application in your browser.

Now, open the `app.js` file, and set a breakpoint on the `res.send` line (6): click in the gutter, or press `F9` with
your cursor on the line. Reload your browser. Your application pauses just before it runs the `res.send` statement, and
you can analyze and debug your application from the *Run and Debug* view!

### Handy tools for busy developers

Unfortunately, restarting your application each time that you edit files is tedious. Let's set up server-side hot
reloading!

1. Install [Nodemon](https://www.npmjs.com/package/nodemon) in your project from the integrated terminal:
   `npm install --save-dev nodemon`.
2. Edit the `debug` script in the `package.json` file to start the application with `nodemon`:
   `NODE_ENV=development nodemon --inspect=9321 --exitcrash app.js`.
3. Edit the debugger configuration in the `launch.json` file: add the `"restart": true` option, so that the debugger
   reattaches each time that nodemon restarts the application.

```json
"name": "Server Debug Mode",
"restart": true
```

Run the debugger configuration again and reload your browser: you can access the application. Change the
`Hello World!` string and save the file. Your application reloads automatically, and the debugger reattaches. Reload
your browser: you get the new message!

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExdGs0bWZpNnAzanh4bDV3dXZsY2dsbGZ1NWV1N3NrZTg5cTc4cGdyZiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l41lUJ1YoZB1lHVPG/giphy.gif)

As developers, we're often lazy, so let's configure the browser to reload by itself when the server application
reloads:

1. Install [livereload](https://www.npmjs.com/package/livereload) in your project:
   `npm install --save-dev livereload connect-livereload`.
2. To inject the livereload script on the server side, your application must serve a valid HTML page. Let's add
   [Pug](https://www.npmjs.com/package/pug) as a *template* engine, and [Helmet](https://www.npmjs.com/package/helmet)
   to manage the CORS security headers of the pages that we serve: `npm install --save pug helmet`
3. Configure your application to use the *template* engine, and enable LiveReload when the app runs in *development*
   mode:

   ```js
   const path = require('path')
   const livereload = require('livereload')
   const connectLivereload = require('connect-livereload')
   const helmet = require('helmet')

   const LIVERELOAD_PORT=35729
   const app = express()

   app.use(helmet.contentSecurityPolicy({
     directives: {
       defaultSrc: ["'self'"],
       scriptSrc: ["'self'", `localhost:${LIVERELOAD_PORT}`, "'unsafe-inline'", "'unsafe-eval'"],
       connectSrc: ["'self'", `ws://localhost:${LIVERELOAD_PORT}`]
     }
   }))

   if (process.env.NODE_ENV
   &&  process.env.NODE_ENV === "development") {
     var livereloadServer = livereload.createServer()
     app.use(connectLivereload({
       port: LIVERELOAD_PORT
     }))
     livereloadServer.server.once('connection', () => {
       setTimeout(() => livereloadServer.refresh('/'), 100)
     })
   }
   app.set('view engine', 'pug')
   app.get('/', (req, res) => {
     res.render('index', {
       title: "Hello World!",
       message: "Hello World 😺 !"
     })
   })
   ```

4. Create a `views/index.pug` file at the root of your project:

   ```pug
   html
   head
       title= title

   body
       h1= message
   ```

5. In the *Forwarded Ports* section, add a new port to forward: `35729`. This port lets your browser access the
   livereload server.

Now, run the debugger configuration again. Reload your browser, which enables LiveReload mode (you see a *WebSocket*
request in the *Network panel*). Change the message sent to the template. When you save, the application restarts, the
debugger reattaches to it, and your browser reloads without any action from you!

## Debuggers everywhere

### All in one

VSCode offers a wide choice of extensions for a fully integrated experience. So why not run and control our test
browser directly from our IDE? It's time to install the
[Browser preview](https://marketplace.visualstudio.com/items?itemName=auchenberg.vscode-browser-preview) extension.

Let's create a debug configuration that runs the *Browser Preview*. In your `launch.json` file, add a new configuration
after the *Server Debug Mode* one:

```json
{
    "type": "browser-preview",
    "request": "launch",
    "name": "Browser Preview: Launch",
    "url": "http://localhost:3000"
}
```

Obviously, the browser preview is useless if the application doesn't run in the background. That's why we create a
*Compound* that starts both from our debugger. In the `launch.json` file, add a `compounds` entry right after the
`configurations` entry:

```json
"compounds": [
    {
        "name": "Client/Server",
        "configurations": ["Server Debug Mode", "Browser Preview: Launch"],
    }
]
```

Now, in your *Run and Debug* view, select the `Client/Server` configuration, and run it. Your application starts in
development mode with *Nodemon* and attached to the debugger, and a *Browser Preview panel* opens on the application
address[^4]. Until a fix is available, you can update the address manually to load your application in the preview
panel.

### Go go gadget!

We have a browser preview panel attached to the internal debugger. Let's see what we can do with it!

1. Create a `static/js/main.js` file at the root of your project, with the following content:

   ```js
   window.addEventListener('DOMContentLoaded', () => {
     document.querySelector('h1')
       .addEventListener('click', () => {
         alert("You didn't say the magic word!")
       })
   })
   ```

2. Update our `index.pug` to load a `main.js` script in the page:

   ```pug
   html
       head
           script(src="/js/main.js" defer)
   ```

3. Now, edit our `app.js` to serve static files:

```js
app.use(express.static(path.join(__dirname, 'static')))
```

If you start the application now, you can click the title and see the alert box in the VSCode notifications. But you
can't access the files in the debugger, because it must map these *assets* to the sources on the server.

Edit the `Browser Preview: Launch` entry in the `launch.json` file and add the *mapping* to the files:

```json
{
    "type": "browser-preview",
    "request": "launch",
    "name": "Browser Preview: Launch",
    "url": "http://localhost:3000",
    "pathMapping": {
        "/js/": "${workspaceRoot}/static/js/"
    }
}
```

Run the debug task again. Add a breakpoint in the `main.js` file. Click the title. Your script pauses, and you can
inspect the *callstack* from the integrated debug inspector!

Let's finish by also enabling live reload for *frontend* assets. Update the `app.js` file: add the LiveReload `watch`
statement after you create the `livereloadServer`:

```js
var livereloadServer = livereload.createServer()
livereloadServer.watch(path.join(__dirname, 'static'))
```

You can now edit the `main.js` file and see your browser reload automatically!

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExa2VvMnFteXBsb2g0MmRmeDRybGVyaDVsZnBjbHNpMGtmempkc2djaSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/GKrVGCgcUuKC4/giphy.gif)

It was a long journey and a long post, only to give you a few basics of **backend and frontend remote debugging**. It
lets you keep your code repository in your alwaysdata account, and it frees your local environment from a technical
layer that is hard to maintain.

You can run your code remotely in *development mode*, attach the *backend* to the local debugger, run your web
application in a browser container, and run a second debugger in parallel, attached to this integrated browser!

You can test and debug in a production-like environment with all the modern tooling that you expect. Even better: when
your debugging session ends, restart your *Site* from your alwaysdata administration panel, and your changes are live!

As mentioned before, the VSCode ecosystem provides debuggers for many modern languages, such as Python, Ruby, PHP, and
many others. You don't need to stick to JS: you can use this guide with any language that you host on your account.

We hope that this helps you improve your daily workflow. Do you want to learn more about advanced use cases for your
alwaysdata account? Tell us in the comments how we can help you unlock new levels in your daily tasks!

[^1]: Maybe provided by your DevOps teammates.
[^2]: During which VSCode installs the required components remotely and starts a remote development server in the background.
[^3]: VSCode relies on *SSH Port Forwarding* and needs the SSH server to have the [`AllowTCPForwarding` directive enabled](https://github.com/microsoft/vscode-remote-release/issues/92). At alwaysdata, we disable this feature for security reasons, but we found a way to make port forwarding work for VSCode without compromising security!
[^4]: Because of how compounds run, the browser preview may point to `about:blank` instead of <http://localhost:3000>. A workaround exists, based on the ability to run pre-tasks (see [the issue](https://github.com/auchenberg/vscode-browser-preview/issues/114)). Until a fix is available, you can update the address manually to load your application in the preview panel.
