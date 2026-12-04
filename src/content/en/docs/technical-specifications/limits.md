---
title: Limits
eleventyNavigation:
  key: Limits
  parent: Technical specifications
  order: 12
---

|Item|Limit|
|---|---|
|**HTTP**||
|Request duration|None|
|Request and response size|None|
|Concurrent connections|None|
|Concurrent instances of a site|1, including during a restart|
|[Idle time](/en/docs/web-hosting/sites/misc/#idle-time) before a site stops|30 minutes by default, configurable|
|**Processes**||
|Delay between `SIGTERM` and `SIGKILL`|30 seconds|
|Outbound connection ports|No filtering|
|**[Scheduled tasks](/en/docs/web-hosting/tasks/)**||
|Minimum interval|1 minute|
|Run time|None|
|Concurrent runs of the same task|1|

Resources (CPU, memory, and disk space) depend on the offer: [Public
Cloud](/en/docs/admin-billing/billing/public-cloud-prices/) or [Private
Cloud](/en/docs/technical-specifications/system-resources-alerts-and-limitations/).

- [Execution environment](/en/docs/technical-specifications/execution-environment/)
