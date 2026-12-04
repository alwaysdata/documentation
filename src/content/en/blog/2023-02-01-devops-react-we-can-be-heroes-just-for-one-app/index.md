---
title: 'DevOps React: "We can be heroes, just for one app"'
description: "Deploy a Create React App application"
date: 2023-02-01
authors: ["Matthias Dugué"]
---

In a front-end ecosystem that keeps getting more advanced, with more and more *frameworks* and ever more demanding
*tooling*, you can sometimes end up in an awkward situation: how do you manage a reliable and efficient deployment? Here
is a textbook case with **Create React App**. Let's go!

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExeHJsN2c4ZWs2YXB5MDFuYnpvNjB1NmJrMXQ2OWcyYzN1dnd3d2F6biZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o6MbsFDtuAOwPdBxC/giphy.gif)

> [!NOTE] Terminology
> This guide uses two environments:
>
> - *Local*: run these commands in your local development environment (probably your laptop).
> - *Server*: run these commands in your hosting account. At **alwaysdata**, you can log in with *SSH* to run them.
>
> If you host at **alwaysdata**, `<account>` in paths and URLs refers to your account name. For example, if your
> account name is `superman`, replace `<account>` with `superman`.

## What is *Create React App*?

Maybe you missed the last few years of front-end development, or maybe you feel a bit lost in your first steps with
*React*. Here is a quick reminder: **React** is a *JS/TypeScript* framework that gives you a development environment for
your websites and web applications. I insist on the front-end part: even though you can use *React* with some
server-side rendering, its main use case is to generate front-end *assets*: *HTML, CSS, JavaScript*. Nothing more.

Because a *React* app is only a set of static files, you don't need a complex back-end architecture to serve your
front end. No *Node.js* server, nothing. A simple HTTP web server is enough. As the [*Create React App* deployment
documentation](https://create-react-app.dev/docs/deployment/) says:

> Set up your favorite HTTP server so that a visitor to your site is served `index.html`, and requests to static paths
> like `/static/js/main.<hash>.js` are served with the contents of the `/static/js/main.<hash>.js` file.

A word about *Create React App*. *React* is a framework for building web applications, but setting up all of its
tooling can be complex. So tools that wrap all of this logic appeared to make things easier for you.

## Dev vs. prod

Start this tutorial by creating a new *React* application with *Create React App*. In your local environment, run the
following commands:

```shell
npx create-react-app my-app
cd my-app
```

Congratulations, here is your first working *React* application (and you didn't write any code!). *Create React App*
generated the base files, and installed the modules that you need to develop and build your project.

Build? Yes! Your front-end application isn't served directly to your customers: it must be transpiled to JavaScript.
*Create React App* gave your project two commands:

- `npm start`: this is your development command. It starts a web server on your machine, so that you can work on your
  application comfortably (with *hot reloading* and more).
- `npm run build`: this is the *transpilation* command. It produces the static *assets* that you then deploy on the
  server.

Now on the server side: in your *alwaysdata* administration interface, create a new site of the **Static files** type,
with the following information:

- address: `<account>.alwaysdata.net/my-app`
- working directory: `www/my-app/build`

![Create the "Static files" site](images/en_create-static-files.png)

Because this directory doesn't exist yet, create it from your local environment with *SSH*:

```shell
ssh <account>@ssh-<account>.alwaysdata.net mkdir -p www/my-app/build
```

## Manual deployment: the quick and simple option

The server side is ready to receive your *React* site! Now deploy it.

First, set the final *URL* of your project in the `package.json` file, so that the *build* task generates the *assets*
with the correct file paths. Add the following entry:

```json
"homepage": "//<account>.alwaysdata.net/my-app"
```

From your local environment, run the *build* task:

```shell
npm run build
```

You get a `build` directory that contains your static assets. To deploy them, use *rsync* over *SSH*:

```shell
rsync -rz build <account>@ssh-<account>.alwaysdata.net:www/my-app
```

Go to the address of your site, and admire the first production release of your application!

## Automated deployment from GitHub: the pro solution

This manual deployment works perfectly, but the burden is on you. Every time that you want to deploy your project, you
must run the *build* task, and then deploy the files with *rsync* over *SSH*.

Time for *DevOps*: automate the process with *GitHub webhooks*!

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExbWNzenpscW4ybTlydGo5NnR2azdoZXUzOWZseDZtbmk1Nm1zb2w1cyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xT9DPCU60mRbtGw7Ys/giphy.gif)

### *Webhooks*, the automagic link

With *webhooks*, *GitHub* notifies your site that a new version is available each time that you push new *commits* to
the `main` branch.

To do so, your *alwaysdata* account needs a *webhook* service that runs the deployment task for you. The
[adnanh/webhook](https://github.com/adnanh/webhook/) project does the job very well. Log in to your account with *SSH*,
and install it:

```shell
$ mkdir webhook
$ wget -O- https://github.com/adnanh/webhook/releases/download/2.8.0/webhook-linux-amd64.tar.gz \
  | tar -xz --strip-components=1 -C webhook
```

Then, in your *alwaysdata* administration interface, create a new site of the **User program** type with the following
information:

- address: `<account>.alwaysdata.net/webhook`
- working directory: `webhook`
- command: `./webhook -port $PORT -hooks ./hooks.yaml -logfile webhook.log`
- also select the *Force HTTPS* and *Exclude the path* checkboxes.

![Create the "User program" site](images/en_create-user-program.png)
![Force HTTPS](images/en_force-ssl-site.png)
![Exclude the path](images/en_trim-path-site.png)

### *GitHub*, the Central Perk

Now on the *GitHub* side, set up a new repository for your project. [Create it as
usual](https://github.com/new), with the name of your project.

![Create a "my-app" GitHub repository](images/en_github-create-repo.png)

Then go to *Settings* to add a new *webhook* to your server:

- payload URL: `https://<account>.alwaysdata.net/webhook/hooks/deploy`
- secret: *a random password*
- content-type: `application/json`

![Add a webhook in the GitHub repository](images/en_github-add-webhook.png)

### Our little robot

Your *GitHub* repository is set up. It now sends requests to your *webhook* server on new events, such as `git push`.
The only thing left is to automate the deployment.

Log in with SSH, and create the `webhook/hooks.yaml` file to configure your *webhooks*:

```yaml
- id: deploy
  execute-command: /home/<account>/webhook/deploy.sh
  command-working-directory: /home/<account>
  pass-arguments-to-command:
    - source: payload
      name: repository.name
    - source: payload
      name: repository.clone_url
    - source: payload
      name: head_commit.id
  trigger-rule:
    and:
      - match:
          type: payload-hmac-sha1
          secret: <github_webhook_secret>
          parameter:
            source: header
            name: X-Hub-Signature
      - match:
          type: value
          value: refs/heads/main
          parameter:
            source: payload
            name: ref
```

*Note*: replace the values of `<account>` and `<github_webhook_secret>` in this configuration. When you're done,
[restart the *webhook* site](https://admin.alwaysdata.com/site/) in the administration interface.

This `deploy` *webhook* defines the action to run on a *GitHub* notification. It calls the `webhook/deploy.sh` script
with several parameters, only for a *push* to the `main` branch.

The only missing part is the deployment script itself, which the *webhook* server runs on notification. This script
performs the following tasks:

1. Clone the repository in a temporary directory.
2. Fetch the latest version that *GitHub* sent in its notification.
3. Run the *build* task.
4. Clean up everything afterward.

With *SSH*, add the `webhook/deploy.sh` script to your server account:

```shell
#!/bin/bash

NAME=$1
URL=$2
COMMIT=$3

CLONE_DIR=$(mktemp -d)
DEST_DIR=${HOME}/www/${NAME}

mkdir -p ${DEST_DIR}

git clone --bare ${URL} ${CLONE_DIR}
git --work-tree ${DEST_DIR} --git-dir=${CLONE_DIR} checkout --force ${COMMIT}
npm --prefix=${DEST_DIR} install
npm --prefix=${DEST_DIR} run build
rm -rf ${CLONE_DIR}
```

*Note*: make the file executable with the `chmod +x webhook/deploy.sh` command.

You're there! Now let everything run. Go back to your local environment, and add the *GitHub* repository to your project
before you push the main branch:

```shell
git remote add origin https://github.com/<gh_name>/my-app.git
git push -u origin main
```

This push triggers the notification through the *webhooks*. After the server on the *alwaysdata* side receives it, the
server runs the deployment script, and your site is updated. To check that everything went well, read the
`webhook/webhook.log` file on the server.

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExOXNtcnMwNXVkZW9xNWp1MDB0NTk5aTZjOThodjY4cmh1a3liOHppcyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/6HOkD1pSCne4E/giphy.gif)

Make changes to your site, push them to *GitHub*, reload your site at `http://<account>.alwaysdata.net/my-app`, and
admire the result! You have nothing left to do to manage your deployments.

## The right *PaaS* is the one that suits you

You don't need solutions such as *Netlify* or *Heroku* to manage the **DevOps** part of your deployments. These
platforms offer many handy tools for your production releases, such as atomic deployments, but nothing forces you to use
them.

Here, we set up a simple solution to automate the deployment of static front-end applications to your *alwaysdata*
account, without third-party tools. Because our deployment tool is independent of the application itself, you can use
it right now to deploy other projects: in another *GitHub* repository, configure a *webhook* that points to the same
*endpoint* with the same `secret`, and watch your deployments happen on their own in your `www` directory.

You're now free to adapt the solution to more complex cases: migration tasks, database updates, atomic *builds* to
prevent service interruptions during redeployment. The list is long. Get typing 🤓!
