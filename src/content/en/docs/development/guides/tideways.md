---
title: Tideways
eleventyNavigation:
  key: Tideways
  parent: Guides
  order: 1
---

[Tideways](https://tideways.com/) monitors PHP applications and helps you optimize them. Because of the specifics of our
infrastructure, the Tideways installation script doesn't work on our servers. Follow these steps instead.

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Tideways directory: `/home/[account]/tideways/`

> [!NOTE]
> Replace `[version]` and `[php_version]` with the correct information. Adjust the other values to your needs.

## Step 1: Download the agent and the daemon

```sh
[account]@ssh:~/tideways$ wget -O- https://s3-eu-west-1.amazonaws.com/tideways/extension/[version]/tideways-php-[version]-x86_64.tar.gz | tar -xz --strip-components=1
[account]@ssh:~/tideways$ wget -O- https://s3-eu-west-1.amazonaws.com/tideways/daemon/[version]/tideways-daemon_linux_amd64-[version].tar.gz | tar -xz --strip-components=0
```

[Download page](https://tideways.io/profiler/downloads)

## Step 2: Edit the php.ini file

Add the following line to the `php.ini` file (**Environment > PHP** or **Web > Sites > Edit the [site] - ⚙️ >
Configuration**):

```ini
extension = /home/[account]/tideways/tideways-[version]/tideways-php-[php-version].so
```

[Configuration documentation](https://support.tideways.com/documentation/setup/configuration)

## Step 3: Start the daemon

```sh
[account]@ssh:~/tideways$ chmod +x tideways-daemon_[version]/tideways-daemon
```

Create a [service](/en/docs/web-hosting/services/) with the following details:

- *Command*: `/home/[account]/tideways/tideways-daemon_[version]/tideways-daemon -address /home/[account]/tideways/tidewaysd.sock`
- *Working directory*: `/home/[account]/tideways/tideways-daemon_[version]/`
