---
title: Databases
eleventyNavigation:
  key: Databases
  parent: Web hosting
  order: 3
---

The database management systems (DBMS) that we offer are **fully managed** on all of our plans: we install, configure,
maintain, and secure your databases. You only handle the interactions between your applications and your databases.

- [MariaDB/MySQL](/en/docs/web-hosting/databases/mariadb/)
- [PostgreSQL](/en/docs/web-hosting/databases/postgresql/)
- [RabbitMQ](/en/docs/web-hosting/databases/rabbitmq/)

On Private Cloud plans:

- [ElasticSearch](/en/docs/web-hosting/databases/elasticsearch/)
- [Memcached](/en/docs/web-hosting/databases/memcached/)
- [Redis](/en/docs/web-hosting/databases/redis/)

> [!NOTE]
> For security reasons, you can create databases and database users only from the administration interface or from
> our [API](/en/docs/development/api/). A third-party application, such as phpMyAdmin, can't create them.

<!-- -->

> [!CAUTION] Warning
> You can't host **only** databases on the free plan.

## How it works

- Connections can be encrypted with SSL.
- Databases are accessible from the outside: their ports are open to the internet
  ([login details](/en/docs/technical-specifications/login-details/)).
  On the [Max plan](/en/docs/admin-billing/billing/private-cloud-prices/), you can close this access.

---

- API resources: [database](https://api.alwaysdata.com/v1/database/doc/), [database user](https://api.alwaysdata.com/v1/database/user/doc/)
- [Duplicate a database](/en/docs/web-hosting/databases/duplicate-database/)
