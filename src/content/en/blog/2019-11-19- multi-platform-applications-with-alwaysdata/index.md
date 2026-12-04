---
title: "Multi-platform applications with alwaysdata"
description: "Use several languages or several versions of the same language"
date: 2019-11-19
authors: ["Matthias Dugué"]
---

Sometimes, our use cases require us to mix different technologies to run our applications. This use case has become so
common that it's at the core of the *microservices* architecture. We tend to mix technologies to get the most powerful
environment that they can offer.

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExZ3hsaTN4Zmt3MWVhZGpncmFjcmw5eXYzc244Z3Y1YXdkM2xua2ZvOCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/P4TqKx6NHyLnO/giphy.gif)

## Run different versions of the same interpreter

One of the most powerful features (and, unfortunately, one of the least known) of the alwaysdata architecture is the
**version switcher**!

alwaysdata has always aimed to provide you with a wide range of interpreters: *PHP*, *Python*, *Node.js*, *Ruby*,
*Erlang*, and even *Perl* are supported in your alwaysdata account. But sometimes you need a specific version. What if
you need to run an application that requires a minimum version? Let's say, *Node.js 10*? Your account is
*pre-provisioned* with a wide range of versions for each language. For example, *Node.js* comes with all of the
following versions (at the time of writing):

- 12.0.0
- 11.12.0
- 11.8.0
- 11.1.0
- 11.0.0
- 10.15.3
- 10.15.1
- 10.13.0
- 10.12.0
- 10.9.0
- 9.11.2
- 8.15.1
- 8.15.0
- 8.12.0
- 8.11.4
- 6.17.0
- 6.16.0
- 6.14.4

Wow. That's *a lot*!

So you can specify the version to use with the version switcher, as an *environment variable*:

```shell
$ NODEJS_VERSION=11.8.0 node --version
v11.8.0
```

You can also be less specific and stick to the latest *major release* of a given version:

```shell
$ NODEJS_VERSION=11 node --version
v11.12.0
```

The *version switcher* is available for **all** of the interpreters built into your account: `PYTHON_VERSION`,
`PHP_VERSION`, and more. To get a list of all available versions, go to the page of the language in your administration
panel: Environment > *[Language]*.

## Mix them all: the [Kresus](https://kresus.org) use case

Here is a practical case with the [Kresus](https://kresus.org) project. *Kresus* is a personal finance manager that can
connect to your online bank account through a dedicated library: [Weboob](http://weboob.org). Everything is
self-hosted because, as we already said, [privacy matters](/en/blog/2018-01-28-why-does-privacy-matter/).

But *Kresus* is written in *Node.js* and expects `node` >= 10, whereas *Weboob* is written in *Python* and requires
`python` >= 3. So let's mix them!

![Kresus: accounts view](images/kresus_view-all-accounts.png)

Use *SSH* to log in to your account, and create a directory to host the project:

```shell
mkdir ~/kresus
cd ~/kresus
```

### Install Weboob

Create a Python `virtualenv` for *Weboob* that hosts the library and its components:

```shell
$ PYTHON_VERSION=3 python -m venv ~/kresus/weboob
$ source ~/kresus/weboob/bin/activate
(weboob) $ pip install git+https://git.weboob.org/weboob/weboob.git
(weboob) $ weboob-config update
(weboob) $ deactivate
```

### Install Kresus

You are now ready to install the *Kresus* manager. First, install the `yarn` package manager, because *Kresus* uses it
for build tasks:

```shell
NODEJS_VERSION=12 npm install --global yarn
```

This is *another powerful feature* of the alwaysdata PaaS: even if you aren't `root`, you can install dependencies
**globally**! Thanks to our *wrapping* features, everything is isolated in your account, and your package managers
consider it a system tool!

Now install the project:

```shell
git clone https://framagit.org/kresusapp/kresus.git ~/kresus/app
cd ~/kresus/app
NODEJS_VERSION=12 npm install
NODEJS_VERSION=12 npm run build:prod
```

### Start the service

You are ready to run the service!

In your administration panel, create a [new site](/en/docs/web-hosting/sites/add-a-site/) in *Web > Sites > Add a
site*. Select a *Node.js* site and specify version `12.0.0`.

![Administration panel: Node.js site](images/Screenshot_2019-11-19-administration-alwaysdata.png)

The settings are defined as follows:

- Command: `node bin/kresus`
- Working directory: `kresus/app`
- Environment:
  `NODE_ENV=production HOST=[IP] KRESUS_DIR=/home/[username]/kresus/data KRESUS_PYTHON_EXEC=/home/[username]/kresus/weboob/bin/python KRESUS_SALT=[long random string]` <!-- markdownlint-disable-line MD013 -->

Make sure that you replace the following values:

- `IP`: the *IPv4* address on which the application must listen, shown under the *Command* field. This address is
  specific to each application, and Node.js tools usually expect the `HOST` environment variable to expose it (we are
  working on this).
- `username`: the name of your alwaysdata account
- `long random string`: a random string of at least 16 characters that *Kresus* uses to secure sessions.

You can also check the *Force HTTPS* option in the SSL tab to secure the connection.

Done! To start your application, visit the URL of the site. The first connection can take some time because of the
database initialization and the retrieval of the first bank account. Grab a coffee and be patient.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExangxZWhqMjlza296NGN1OGFxbHJyM254MnZ3eDZjeXBxbXd4NXpvdyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/687qS11pXwjCM/giphy.gif)

This is only a small example of the powerful features that we offer at alwaysdata.

In the coming weeks, we will migrate our platform to a new version and add a new feature to the *wrapping* layer, so
that you can access the version of your choice of any interpreter. The *version switcher* stays available, but you will
be able to use `node12` or `python3.7` directly instead of environment variables.

See you in a few weeks for these new features! In the meantime, [start your own *Kresus*
instance](https://www.alwaysdata.com/en/register/)!
