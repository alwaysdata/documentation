---
title: Services
eleventyNavigation:
  key: Services
  parent: Web hosting
  order: 5
---

You can define services, that is, generic programs that run 24/7 without any user interaction. Unlike a command that you
start manually with SSH, the system restarts these services automatically if they stop.

> [!WARNING] Warning
> This feature is available on [all of our paid plans](/en/docs/admin-billing/billing/choose-its-paas/).

You control these services in the **Advanced > Services** menu of the administration interface.

![](images/admin-panel_create-service.png)

These services can use ports `8300` to `8499` and the `services-[account].alwaysdata.net` hostname.

- [API reference](https://api.alwaysdata.com/v1/service/doc/)

## Use services

- The service must stay in the foreground, and not fork and exit[^1].
- To listen on a port, the service must bind to `::` in _IPv6_ and listen on a port between `8300` and `8499`.
- A log is created automatically in the `/home/[account]/admin/logs/services/` directory. It records the starts and
  stops of the service.
  - The administration interface shows an excerpt of these logs (**Logs** - 📄).
- To see the running processes, go to the **Advanced > Processes > Services** menu.
- A service restart sends the `SIGHUP` signal.
- If a service fails several times in a short time, then it's disabled automatically.
- By default, services use the language versions set in the **Environment** menu of the administration interface. To
  select another version, use the _Environment variables_.

In the optional _Monitoring command_ field, you can specify a command that checks that the service works. When this
command returns an error code, the service restarts. For example, the command can check that the service is reachable on
its port—here, for a service that uses port _8300_:

```sh
nc -z services-[account].alwaysdata.net 8300
```

> [!CAUTION] Warning
> There is no network filtering, so anyone can connect to your services. If necessary, make sure that your services
> have an authentication mechanism.

For [Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/) users:

- Services run on servers that are separate from the SSH and HTTP servers.
- Resource usage must stay reasonable.
- Services aren't reachable over IPv4, only over IPv6.

For [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users:

- Ports `8300` to `8499` are _not_ open to the outside. You can open them with a
  [firewall rule](/en/docs/technical-specifications/configure-firewall/).
- You can use other ports—for example, the default port of the application.

## Troubleshooting

- Services use the default language versions of the account, set in **Environment**. To use other versions, set them in
  the _Environment variables_ field.

## Examples

- [Mattermost](/en/docs/development/guides/mattermost/#service-launch)
- [Memcached](/en/docs/development/guides/memcached/#step-2-service-launch)
- [MongoDB](/en/docs/development/guides/mongodb/#service-launch)
- [Redis](/en/docs/development/guides/redis/#service-launch)

[^1]: For examples, see the ["simple" `systemd` service](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Type=).
