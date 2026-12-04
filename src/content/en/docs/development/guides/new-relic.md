---
title: New Relic
eleventyNavigation:
  key: New Relic
  parent: Guides
  order: 1
---

[New Relic](https://newrelic.com/products/application-monitoring) monitors applications and helps you optimize them. It
provides agents for several languages. This guide describes how to install the **PHP and Python agents**.

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`

> [!NOTE]
> Replace `[newrelic-last-version]`, `[version]`, and `REPLACE_WITH_LICENSE_KEY` with the correct information. Adjust
> the other values to your needs.

## PHP

Because of the specifics of our infrastructure, the New Relic installation script doesn't work on our servers. Follow
these steps instead.

- New Relic directory: `/home/[account]/newrelic/`

### Private Cloud

#### Step 1: Download the agent

```sh
[account]@ssh:~/newrelic$ wget -O- https://download.newrelic.com/php_agent/release/[newrelic-last-version]-linux.tar.gz | tar -xz --strip-components=1
```

[Download page](https://download.newrelic.com/php_agent/release/)

#### Step 2: Edit the php.ini file

Add the following lines to the `php.ini` file (**Environment > PHP**):

```ini
extension = /home/[account]/newrelic/agent/x64/newrelic-[version].so
newrelic.license = "REPLACE_WITH_LICENSE_KEY"
newrelic.enabled = true
newrelic.loglevel = "info"
newrelic.logfile = "/home/[account]/newrelic/php_agent.log"
```

For more options, see the `/home/[account]/newrelic/scripts/newrelic.ini.template` file.

#### Step 3: Start the daemon

Create a [service](/en/docs/web-hosting/services/) with the following details:

- *Command*: `/home/[account]/newrelic/daemon/newrelic-daemon.x64 -f --logfile /home/[account]/newrelic/daemon/log`
- *Working directory*: `/home/[account]/newrelic`

### Public Cloud

#### Step 1: Download the agent

```sh
[account]@ssh:~/newrelic$ wget -O- https://download.newrelic.com/php_agent/release/[newrelic-last-version]-linux.tar.gz | tar -xz --strip-components=1
```

[Download page](https://download.newrelic.com/php_agent/release/)

#### Step 2: Edit the php.ini file

Add the following lines to the `php.ini` file (**Environment > PHP**):

```ini
extension = /home/[account]/newrelic/agent/x64/newrelic-[version].so
newrelic.license = "REPLACE_WITH_LICENSE_KEY"
newrelic.enabled = true
newrelic.loglevel = "info"
newrelic.logfile = "/home/[account]/newrelic/php_agent.log"
newrelic.daemon.location="/home/[account]/newrelic/daemon/newrelic-daemon.x64"
```

For more options, see the `/home/[account]/newrelic/scripts/newrelic.ini.template` file.

## Python

New Relic is a Python module that you install like any other module. If the application uses a `virtualenv`, then
install New Relic in that `virtualenv`.

### Step 1: Install the agent

```sh
[account]@ssh:~$ python -m pip install newrelic
[account]@ssh:~$ newrelic-admin generate-config REPLACE_WITH_LICENSE_KEY newrelic.ini
```

### Step 2: Edit the application configuration

Add the following lines to the `.py` file of the application:

```txt
import newrelic.agent
newrelic.agent.initialize('/home/[account]/newrelic.ini')
```

---

## Links

- [Documentation](https://docs.newrelic.com/docs/new-relic-solutions/new-relic-one/install-configure/configure-new-relic-agents/#apm-config)
