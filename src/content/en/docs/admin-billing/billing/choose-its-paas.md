---
title: Which offer should I choose?
eleventyNavigation:
  key: Choose your hosting plan
  parent: Billing
  order: 1
---

The alwaysdata hosting offer is a
[Platform as a Service (PaaS)](https://en.wikipedia.org/wiki/Platform_as_a_service)[^1]: it provides the infrastructure
(data center, network, physical machines, and more) and the system stack (operating system[^2], interpreters, libraries,
databases, security, and more). Users only handle the deployment, security, and updates of their applications.

alwaysdata offers several types of environments:

| Name | | Description |
| --- | --- | --- |
| [Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/): Free and Plus offers | | Hosting account spread across several servers that host hundreds of users |
| | | Guaranteed intervention time: 1 hour, guaranteed recovery time: 4 hours, availability rate: 99.7% |
| [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/): Max offers | Dedicated | Physical server reserved for a single user |
| | | Isolation per account at no extra cost |
| | | Guaranteed intervention time: 15 minutes, guaranteed recovery time: 1 hour, availability rate: 99.9% |
| | Gold | Physical server reserved for a single user, **replicated** in another data center |
| | | Isolation per account at no extra cost |
| | | Guaranteed intervention time: 15 minutes, guaranteed recovery time: 1 hour, availability rate: 99.95% |

All of these offers include an unlimited number of sites, domains, databases, email addresses, and other items.

---

|Services||Public Cloud|Private Cloud||
|---|---|---|---|---|
||||**Dedicated**|**Gold**|
|Support|Tickets|✔️|✔️|✔️|
||[Urgent tickets](/en/docs/admin-billing/urgent-ticket/)|❌|✔️|✔️|
||Phone|❌|✔️|✔️|
|Websites|Configurable HTTP server|✔️|✔️|✔️|
||[Marketplace](/en/docs/development/marketplace/)|✔️|✔️|✔️|
||[Let's Encrypt SSL](/en/docs/web-hosting/sites/ssl-tls/lets-encrypt/)|✔️|✔️|✔️|
||[HTTP cache](/en/docs/web-hosting/sites/customizing/http-cache/)|✔️|✔️|✔️|
||[WAF](/en/docs/web-hosting/sites/customizing/waf/)|✔️|✔️|✔️|
||[Visit statistics](/en/docs/web-hosting/analytics/)|✔️|✔️|✔️|
||[Monitoring probes](/en/docs/web-hosting/sites/customizing/use-probes/)|❌|✔️|✔️|
||Optimization advice|❌|✔️|✔️|
|Languages|[PHP](/en/docs/web-hosting/languages/php/)|✔️|✔️|✔️|
||[Python](/en/docs/web-hosting/languages/python/)|✔️|✔️|✔️|
||[Ruby](/en/docs/web-hosting/languages/ruby/)|✔️|✔️|✔️|
||[Node.js](/en/docs/web-hosting/languages/nodejs/)|✔️|✔️|✔️|
||[Java](/en/docs/web-hosting/languages/java/)|✔️|✔️|✔️|
||[Rust](/en/docs/web-hosting/languages/rust/)|✔️|✔️|✔️|
||[Deno](/en/docs/web-hosting/languages/deno/)|✔️|✔️|✔️|
||[Elixir](/en/docs/web-hosting/languages/elixir/)|✔️|✔️|✔️|
||[Lua](/en/docs/web-hosting/languages/lua/)|✔️|✔️|✔️|
||[Go](/en/docs/web-hosting/languages/go/)|✔️|✔️|✔️|
||[Any other language](/en/docs/web-hosting/languages/)|✔️|✔️|✔️|
|Databases[^3]|[MariaDB (MySQL)](/en/docs/web-hosting/databases/mariadb/)|✔️|✔️|✔️|
||[PostgreSQL](/en/docs/web-hosting/databases/postgresql/)|✔️|✔️|✔️|
||[RabbitMQ](/en/docs/web-hosting/databases/rabbitmq/)|✔️|✔️|✔️|
||[Memcached](/en/docs/web-hosting/databases/memcached/)|❌|✔️|✔️|
||[Redis (or Valkey)](/en/docs/web-hosting/databases/redis/)|❌|✔️|✔️|
||[ElasticSearch (or OpenSearch)](/en/docs/web-hosting/databases/elasticsearch/)|❌|✔️|✔️|
||Others|❌|On request, after review by our technical team|On request, after review by our technical team|
|Emails|Customizable configuration|✔️|✔️|✔️|
||[Filtering with Sieve scripts](/en/docs/emails/incoming-emails/use-sieve-scripts/)|✔️|✔️|✔️|
||[Mailing lists](/en/docs/emails/mailing-lists/)|✔️|✔️|✔️|
||[SMTP queue](/en/docs/emails/outgoing-emails/smtp-queue/)|❌|✔️|✔️|
||[SMTP relay](/en/docs/emails/outgoing-emails/smtp-relay/)|❌|✔️|✔️|
|Remote access|[FTP](/en/docs/web-hosting/remote-access/ftp/)|✔️|✔️|✔️|
||[SFTP](/en/docs/web-hosting/remote-access/sftp/)|✔️|✔️|✔️|
||[SSH](/en/docs/web-hosting/remote-access/ssh/)|✔️|✔️|✔️|
||[WebDAV](/en/docs/web-hosting/remote-access/webdav/)|✔️|✔️|✔️|
|Backups[^4]||✔️|✔️|✔️|
|Other|[API](/en/docs/development/api/)|✔️|✔️|✔️|
||[Scheduled tasks](/en/docs/web-hosting/tasks/)|✔️|✔️|✔️|
||Services[^5]|✔️|✔️|✔️|
||[Firewall management](/en/docs/technical-specifications/configure-firewall/)|❌|✔️|✔️|
||[Docker](/en/docs/development/docker/)|❌|✔️|✔️|
||[VPN](/en/docs/development/vpn/)|❌|✔️|✔️|
||Database replication|❌|On request|✔️|
||Real-time data replication|❌|❌|✔️|

You can upgrade to a higher offer for free. To change your Public Cloud plan, use the _Subscriptions_ tab. To move to
another environment, contact [support](https://admin.alwaysdata.com/support/add/).

> [!NOTE]
> A well _optimized_ application has the same performance on any type of environment. However, _fewer_ users on a
> server bring more **stability** and **comfort**, because other users no longer cause performance variations.

[^1]: So users don't have root privileges and can't use `sudo`. You can install many services directly at the account level. [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users can ask support for the services that can't be installed this way.
[^2]: Our infrastructure is based on the Debian operating system.
[^3]: Databases **managed** by alwaysdata. You can also install databases with [services](/en/docs/web-hosting/services/). In this case, alwaysdata doesn't manage these services. On the Private Cloud, database management systems are installed on request and can be added after the server installation.
[^4]: Daily [backups](/en/docs/web-hosting/backups/), directly accessible in the account. Depending on the offer, they're kept for up to 30 rolling days.
[^5]: [Generic programs](/en/docs/web-hosting/services/) that must run 24/7. This feature is available from the Small plan.
