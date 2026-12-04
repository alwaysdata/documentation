---
title: "Python 3.6, Ruby 2.4, and others"
description: "Overview of the 2017 software architecture"
date: 2017-01-24
authors: ["Cyril Baÿ"]
---

For a few days, new shared hosting accounts and dedicated servers have been running on our brand new *software*
infrastructure. What does it bring? Let's look under the hood.

## (Much) more recent versions

Our new infrastructure runs on the latest version of [Debian](https://www.debian.org/) (Jessie), which updates all of
the available software and libraries, from [git](https://git-scm.com/) or [Vim](http://www.vim.org/) to
[Apache](https://httpd.apache.org/) or [Java](https://java.com/). We also added software and languages, such as
[Go](https://golang.org/) or [R](https://www.r-project.org/).

But the core of the change is on the Python and Ruby side: we changed our package management so that it no longer
depends on the versions that Debian provides. This lets us offer:

- for [Python](https://www.python.org/), versions 3.6 to 3.3 and 2.7 to 2.4;
- for [Ruby](https://www.ruby-lang.org/), versions 2.4 to 1.8.7;
- for [PHP](http://php.net/), nothing changes: we already offered the latest version (7.1), and we also keep all
  versions since 5.2, and even 4.4 for (slightly) late adopters.

## Simpler package installation

For both Python and Ruby, package installation (with [pip](https://pip.pypa.io/) or [gem](https://rubygems.org/))
required some effort. This effort was minimal, but sometimes confusing for beginners. You had to specify an option
here, define an environment variable there, or create a file (`.bash_profile`) so that you could run the new commands
directly.

Now, **pip install** and **gem install** work directly, without any configuration. Even better: you don't even need to
add a path so that your applications find the libraries. It's automatic.

We also thought about PHP and its [PECL](https://pecl.php.net/) extensions: give the **ad_install_pecl** command (an
in-house script) the name of the PECL extension that you want to install. The command downloads, configures, and
compiles it. Then you only need to load the .so file from the *Environment > PHP* section of the alwaysdata
administration panel.

## A clean environment

Again, this mainly applies to Python and Ruby: until now, some libraries were installed globally on our systems,
including Django and Ruby on Rails. This caused some problems in practice, so we decided to remove them. You now start
with a clean environment, but as the previous section shows, installing libraries is now trivial.

## Python and Ruby sites powered by uWSGI

Apache handled *WSGI (Python)*, *Ruby Rack*, and *Ruby on Rails* sites (with [mod_wsgi](https://modwsgi.readthedocs.io/)
or [Passenger](https://www.phusionpassenger.com/)). [uWSGI](https://github.com/unbit/uwsgi), an application server with
several advantages, now handles them. This change is mostly transparent for our customers, but new options (all of
them optional) appear in the site configuration form:

- force a specific Python or Ruby version;
- the environment variables to define;
- the working directory;
- for Python, the *virtualenv* to use;
- for Ruby, use the *Gemfile* of the application.

## New languages soon

This new infrastructure paves the way for the support of new languages, especially to run web applications.
[Node.js](https://nodejs.org/) will probably be the first one, but others should follow fairly quickly.

## How can you benefit from it?

Right now, when you open a new shared hosting account or dedicated server. Existing customers must wait a little
longer: we are preparing the migration phase, which starts in the coming weeks, at the same time as the migration to
[our own hardware infrastructure](/en/blog/2014-02-17-alwaysdata-becomes-independent/) (for the oldest shared hosting
accounts). We will notify each customer by email in advance. Each customer will have:

- a documentation page that lists the major changes that can cause incompatibilities;
- tools to partially simulate their account on the new infrastructure.

The most daring customers can request a migration now with a ticket, but at their own risk, and without any way to
roll back. Needless to say, if you have anything in production, don't do it: wait for the official migration. If you
want thrills, try skydiving instead.

## What's next?

We designed this new infrastructure to be much more flexible than the previous one, so that we no longer end up with
aging software. We can't always offer the very latest versions as soon as they are released, for many reasons (lack of
hindsight on stability, blocking bugs, unavailable dependencies). However, this new flexibility will let us reduce the
wait for Python 3.7 and Ruby 2.5 to only a few days, for example!
