---
title: GitLab
eleventyNavigation:
  key: GitLab
  parent: Guides
  order: 1
---

[GitLab](https://about.gitlab.com/) is a software development platform with a wiki, issue tracking, code review, and
continuous integration and deployment.

You can install it on the **[Private Cloud: dedicated and Gold
servers](/en/docs/admin-billing/billing/private-cloud-prices/)**. The steps are as follows.

**The [PostgreSQL](/en/docs/web-hosting/databases/postgresql/) and [Redis](/en/docs/web-hosting/databases/redis/)
database management systems must be installed on the server.** If they aren't, [contact
support](https://admin.alwaysdata.com/support/add/).

You must install GitLab on an **empty account**. This example uses the following information:

- Account name: `[account]`
- Ruby version: `2.7`
- Node.js version: `14.17`

GitLab requires these versions. Set them in the **Environment** menu.

## Installation

1. In the **Databases > PostgreSQL** menu, create the PostgreSQL database and enable the `pg_trgm` and `btree_gist`
   extensions.

2. If you use a [RAM limit](/en/docs/technical-specifications/system-resources-alerts-and-limitations/) lower than
   10 GB, increase it in the **Advanced > Resources** menu.

3. Over [SSH](/en/docs/web-hosting/remote-access/ssh/), run the following commands at the root of the account:

```sh
npm install --global yarn

git clone https://gitlab.com/gitlab-org/gitaly.git -b 14-4-stable gitaly
cd gitaly/
mkdir ~/local
make git GIT_PREFIX=~/local/
export PATH=~/local/bin/:$PATH
cd
rm -fr ~/gitaly

git clone https://gitlab.com/gitlab-org/gitlab-foss.git -b 14-4-stable gitlab
cd gitlab/

cp config/gitlab.yml.example config/gitlab.yml
sed -i "s,/home/git/,/home/$(whoami)/,g" config/gitlab.yml
sed -i "s,# user: git,user: $(whoami)," config/gitlab.yml
sed -i "s,bin_path: /usr/bin/git,bin_path: /home/$(whoami)/local/bin/git," config/gitlab.yml
```

---
**Edit the `config/gitlab.yml` file**

```sh
nano config/gitlab.yml
```

In the *production > gitlab* section, change the following:

- the `host: localhost` line: enter the address that you want for the GitLab site—for example, the address of the
  account: `[account].alwaysdata.net`.
- the `email` paragraph: enter the email information that you want. For example:

```yml
email_from: [account]@alwaysdata.net
email_reply_to: [account]@alwaysdata.net
```

---

```sh
cp config/secrets.yml.example config/secrets.yml
chmod 0600 config/secrets.yml
mkdir -p public/uploads
chmod 0700 public/uploads

cp config/puma.rb.example config/puma.rb
sed -i "s,/home/git/,/home/$(whoami)/,g" config/puma.rb

git config --global gc.auto 0
git config --global repack.writeBitmaps true
git config --global receive.advertisePushOptions true
git config --global core.fsyncObjectFiles true

cp config/resque.yml.example config/resque.yml

cp config/database.yml.postgresql config/database.yml
```

---
**Edit the `config/database.yml` file**

```sh
nano config/database.yml
```

In the first section (production), replace the values of the `database`, `username`, `host`, and `password` keys with
those of your account. For example:

```yml
database: [account]_gitlab
username: [account]
password: "your password"
host: postgresql-[account].alwaysdata.net
```

The database is the one that you created at the start of this guide.

---

```sh
bundle config set --local deployment 'true'
bundle config set --local without 'development test mysql aws kerberos'
bundle install

bundle exec rake gitlab:shell:install RAILS_ENV=production

bundle exec rake "gitlab:workhorse:install[/home/$(whoami)/gitlab-workhorse]" RAILS_ENV=production

cd
git clone https://gitlab.com/gitlab-org/gitlab-pages.git
cd gitlab-pages
git checkout v$(<~/gitlab/GITLAB_PAGES_VERSION)
make

cd ~/gitlab
bundle exec rake "gitlab:gitaly:install[/home/$(whoami)/gitaly,/home/$(whoami)/repositories]" RAILS_ENV=production
~/gitlab/bin/daemon_with_pidfile ~/gitlab/tmp/pids/gitaly.pid ~/gitaly/_build/bin/gitaly ~/gitaly/config.toml >> ~/gitlab/log/gitaly.log 2>&1 &

bundle exec rake gitlab:db:configure RAILS_ENV=production

cp lib/support/init.d/gitlab ~/init
cp lib/support/init.d/gitlab.default.example ~/default
sed -i "s,/etc/default/gitlab,~/default,g" ~/init
sed -i 's,^exit$,[ "$2" = "-f" ] \&\& sleep infinity,g' ~/init
sed -i "s,app_user=\"git\",app_user=\"$(whoami)\"," ~/default
sed -i 's,-listenNetwork unix -listenAddr $socket_path/gitlab-workhorse.socket,-listenNetwork tcp -listenAddr [::]:8100,' ~/default

bundle exec rake gettext:compile RAILS_ENV=production
yarn install --production --pure-lockfile

bundle exec rake gitlab:assets:compile RAILS_ENV=production NODE_ENV=production
```

The last command requires a large amount of RAM. The amount depends on the number of cores. If you get errors at this
step, you might need to increase it.

## Create the service

Create a [service](/en/docs/web-hosting/services/) with the following details:

- *Name*: GitLab
- *Command*: `~/init restart -f`

## Create the site

Create a [site](/en/docs/web-hosting/sites/add-a-site/) with the following details:

- *Name*: GitLab
- *Type*: User program
- *Addresses*: the address that you entered in the config.yml file—in this example, `[account].alwaysdata.net`
- *Command*: `true`

This site must listen on port `8100`. To check the port, see the help text of the *Command* field. This is usually the
case, because it's the only site.

> [!NOTE]
> The username of the default account is *root*. You choose its password the first time that you log in to the site,
> and you can change its username later.
