---
title: Configure Ruby
eleventyNavigation:
  key: Configure Ruby
  parent: Ruby
---

Replace `[package]` and `[version]` with the name and version of the package to install.

## Supported versions

| |
| --- |
| 4.0 |
| 3.4 \| 3.3 \| 3.2 \| 3.1 \| 3.0 |
| 2.7 \| 2.6 \| 2.5 \| 2.4 \| 2.3 \| 2.2 \| 2.1 \| 2.0 |
| 1.9 \| 1.8 |

You can change the default version in the administration interface, in **Environment > Ruby**. For example, this
version runs when you start `ruby`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

## Error logs

Ruby runs behind [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/). You can view the error logs in the
`/home/[account]/admin/logs/uwsgi/[id].log` file, where `[id]` is the ID of your site, shown in **Web > Sites**.

The administration interface shows an extract of these logs (Logs - 📄).

## Binary to use

Always use `ruby` (or `/usr/bin/ruby`). Never use `ruby2.4` or any other command.

To use a version of Ruby other than the default one, set the `RUBY_VERSION` environment variable:

```sh
RUBY_VERSION=2.3 ruby
```

In your scripts, use `/usr/bin/ruby` as the *shebang*:

```ruby
#!/usr/bin/ruby
```

To force a specific version of Ruby, use the following *shebang*:

```ruby
#!/usr/bin/eval RUBY_VERSION=2.3 ruby
```

The other binaries included in Ruby (`gem`, `irb`, `ri`, and others) work the same way.

## Environment

Your Ruby environment starts empty, with no preinstalled libraries other than the standard library.

### Install a package

To install packages, use `gem`:

```sh
gem install [package]
```

Packages are installed in the standard `/home/[account]/.gem` directory, and Ruby adds them to the load path
automatically.

If you change the major version of Ruby, then you must reinstall the packages. For example, 2.3 and 2.4 are two
different major versions, but 2.3.1 and 2.3.0 have the same major version.

You can specify an exact version:

```sh
gem install [package] -v [version]
```

### Uninstall a package

```sh
gem uninstall [package]
```

### Use Bundler

If you use several separate Ruby applications, then we recommend [Bundler](http://bundler.io/), so that each
application has its own isolated environment. Bundler installs the packages listed in a *Gemfile* file.

```sh
bundle install
```

## HTTP deployment

To make a Ruby application available on the web, add a site in **Web > Sites** in the administration interface. We
provide the **Ruby Rack** type, which uses the [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/) web server.

![](images/ruby-rack.png)

* Type: choose *Ruby Rack*
* Application path: the path of your Rack application file

You can also fill in the following optional fields:

* Use Bundler
* Environment variables to set
* A specific Ruby version to use

To use another web server, run it as a [User program](/en/docs/web-hosting/sites/http-servers/user-program/) site.
