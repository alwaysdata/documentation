---
title: Blackfire
eleventyNavigation:
  key: Blackfire
  parent: Guides
  order: 1
---

[Blackfire](https://blackfire.io) lets you test, debug, and optimize applications. It provides agents for several
languages. This guide describes how to install the _PHP and Python agents_.

In this example, we use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Blackfire directory: `/home/[account]/blackfire/`

> [!NOTE]
> Replace `<version>`, `[version]`, `<YOUR_SERVER_ID>`, and `<YOUR_SERVER_TOKEN>` with the correct values. Adjust
> these values to your needs.

## Step 1: Download the agent

```sh
[account]@ssh:~/blackfire$ wget https://packages.blackfire.io/debian/pool/any/main/b/blackfire-php/blackfire-agent_<version>_amd64.deb
[account]@ssh:~/blackfire$ dpkg -x blackfire-agent_<version>_amd64.deb .
```

[Download
page](https://blackfire.io/docs/up-and-running/installation?action=install&mode=full&location=local&os=manual&language=php):
take the 64-bit DEB package.

## Step 2: Configure the agent

```sh
[account]@ssh:~/blackfire$ cat << EOF > etc/blackfire/agent-prod
[blackfire]
; setting: server-id
; You can find your personal server-id at https://blackfire.io/my/settings/credentials
server-id=<YOUR_SERVER_ID>

; setting: server-token
; You can find your personal server-token at https://blackfire.io/my/settings/credentials
server-token=<YOUR_SERVER_TOKEN>

; setting: log-file
log-file=/home/[account]/blackfire/agent.log

; setting: log-level
; desc   : log verbosity level (4: debug, 3: info, 2: warning, 1: error)
; default: 1
log-level=1

; setting: memory-limit
; desc   : Sets the maximum allowed RAM usage (megabytes) when ingesting traces. Use 0 to disable
; default: 500
memory-limit=500

EOF
```

For more options, see [the Blackfire documentation](https://blackfire.io/docs/up-and-running/configuration/agent).

## Step 3: Start the daemon

Create a [service](/en/docs/web-hosting/services/) with the following details:

- _Command_: `/home/[account]/blackfire/usr/bin/blackfire --config=/home/[account]/blackfire/etc/blackfire/agent-prod`
- _Working directory_: `/home/[account]/blackfire`

## Step 4: Install the probes

### PHP

See [Blackfire for PHP](https://blackfire.io/docs/php).

#### Download

```sh
[account]@ssh:~/blackfire$ wget https://packages.blackfire.io/debian/pool/any/main/b/blackfire-php/blackfire-php_<version>_amd64.deb
[account]@ssh:~/blackfire$ dpkg -x blackfire-php_<version>_amd64.deb .
```

[Download
page](https://blackfire.io/docs/up-and-running/installation?action=install&mode=full&location=local&os=manual&language=php),
point D: take the 64-bit DEB package.

#### Edit php.ini (Environment > PHP)

```ini
extension = /home/[account]/blackfire/usr/lib/blackfire-php/amd64/blackfire-[version].so
```

For more options, see the [Blackfire documentation](https://blackfire.io/docs/php/configuration)—for example, to set
up a log:

```ini
blackfire.log_level = 1
# Log verbosity level (4: debug, 3: info, 2: warning, 1: error)
blackfire.log_file = /home/[account]/blackfire/blackfire-php.log
```

### Python

See [Blackfire for Python](https://blackfire.io/docs/python).

```sh
[account]@ssh:~$ python -m pip install blackfire
```

---

## Links

- [Documentation](https://blackfire.io/docs)
