---
title: RabbitMQ management plugin
eleventyNavigation:
  key: RabbitMQ management plugin
  parent: RabbitMQ
---

You can use the RabbitMQ [management plugin](https://www.rabbitmq.com/management.html) on the [Private
Cloud](/en/docs/admin-billing/billing/private-cloud-prices/). Only [management
access](https://www.rabbitmq.com/management.html#permissions) is available.

## Set up the plugin

Create a [Reverse proxy](/en/docs/web-hosting/sites/add-a-site/#configuration) site that points to
`https://localhost:15672`. Add the following lines to its vhost directives:

```txt
SSLProxyCheckPeerCN off
SSLProxyCheckPeerName off
```

You can log in with any of your RabbitMQ users.
