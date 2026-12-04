---
title: Use monitoring probes
eleventyNavigation:
  key: Monitoring probes
  parent: Customization
  order: 30
---

If you have a [dedicated server](/en/docs/admin-billing/billing/private-cloud-prices/), then you can schedule
monitoring probes to check that a website works correctly. If a probe detects a problem, then it sends an alert to our
team.

## Configuration

A probe has the following settings:

- Address: the exact address that the probe monitors, optionally with HTTP authentication
- Notification: when to trigger an alert and how to contact the person in charge of the application
- Response: a text to look for in the HTTP response. By default, the probe checks that the HTTP response has a 2xx
  status.

## Responsibility

If the application is responsible for the problem, then we charge for the interventions that probes trigger.

Examples (partial list):

- Any problem caused by incorrect use of the server by the user
- Abnormal behavior of the user's applications
- Any performance problem that doesn't come from a server or network malfunction
- Saturation of server resources by the user's applications
- Any network malfunction for which alwaysdata isn't responsible

> [!NOTE]
> A probe costs €10 per month, excluding VAT. Each intervention triggered by a failure that we aren't responsible for
> costs €100, excluding VAT.
