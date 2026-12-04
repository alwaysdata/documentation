---
title: Docker
eleventyNavigation:
  key: Docker
  parent: Development
  order: 4
---

> [!WARNING] Warning
> [Docker](https://www.docker.com/) is available only on
> [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) environments.

Docker runs in [rootless](https://docs.docker.com/engine/security/rootless/) mode.

## Install Docker

After you [contact support](https://admin.alwaysdata.com/support/add/) to install Docker on the server, do the following
**for each account** that uses it:

- Run the following command in [SSH](/en/docs/web-hosting/remote-access/ssh/):

```sh
dockerd-rootless-setuptool.sh install
```

The command must return the following output:

```sh
[INFO] dockerd-rootless.sh needs to be started (e.g. by creating a service):
dockerd-rootless.sh

[INFO] Creating CLI context "rootless"
Successfully created context "rootless"
```

- Create a [service](/en/docs/web-hosting/services/):
  - *Command*: `dockerd-rootless.sh`

> The installation is complete. You can now use the `docker` command as usual.

## Use Docker

You can use Docker to run [sites](/en/docs/web-hosting/sites/), [services](/en/docs/web-hosting/services/), and
[scheduled tasks](/en/docs/web-hosting/tasks/), or directly in [SSH](/en/docs/web-hosting/remote-access/ssh/).

To run a site with Docker, use the [user program](/en/docs/web-hosting/sites/http-servers/user-program/) type and enter
your `docker run` command. Your Docker container must listen for HTTP on port `$PORT`—for example:

```txt
docker run -p $PORT:80 gitlab/gitlab-ee:latest
docker run -p $PORT:8080 jenkins/jenkins:lts-jdk11
```

To know exactly what to enter, see the documentation of your Docker image.

By default, Docker listens on the private IP addresses of the account. If Docker must be reachable directly from the
outside, then [specify the external IP address](https://docs.docker.com/engine/containers/run/#exposed-ports) with the
`-p` option.

> [!CAUTION] Warning
> **Our users are fully responsible for their Docker containers. alwaysdata provides no managed services or assistance
> for them.** In particular, Docker images usually include software such as Apache, PHP, MySQL, or Redis. Unlike
> applications that run without Docker, alwaysdata doesn't administer, configure, or monitor this software. For this
> reason, we strongly recommend that you use Docker only when you have a real need for it, and that you **always** ask
> our support for advice before you use a Docker image. In many cases, it's better to do without Docker—for example,
> use our [marketplace](/en/docs/development/marketplace/) or an [installation guide](/en/docs/development/guides/).
> You then benefit from alwaysdata managed services, better performance, and higher reliability.
