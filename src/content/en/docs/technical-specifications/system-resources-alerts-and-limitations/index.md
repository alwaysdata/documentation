---
title: "System resources: alerts and limits"
eleventyNavigation:
  key: System resources
  parent: Technical specifications
  order: 8
---

> [!NOTE]
> This feature is available only on [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices) environments.

In the **Resources** menu, you can configure system resources, such as disk space, CPU, or memory:

![](images/admin-panel_resources.png)

- *Disk space limit*: the maximum limit that an account can reach at any given time. If the account reaches this limit,
  expect downtime.

- *CPU limit*: the maximum limit that an account can reach at any given time. If the account reaches this limit, expect
  slowdowns or downtime.

- *RAM limit*: the maximum limit that an account can reach at any given time. If the account reaches this limit, the
  system automatically kills a process, which isn't necessarily the one that uses the most memory.

You can manage these three limits at the *server* level or at the *account* level. Account values **take precedence**
over server values.

- *RAM threshold*: the threshold at which the system runs the script described below.

- *Command to run when the RAM threshold is exceeded*: the command or script that the system runs when the account
  reaches the threshold. This prevents the system from killing a random process.
