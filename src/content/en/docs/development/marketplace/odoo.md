---
title: Odoo
eleventyNavigation:
  key: Odoo
  parent: Marketplace
  order: 2
---
In this example, you use the following information:

- Account name: `[account]`
- Odoo directory: `/home/[account]/odoo/`
- Odoo HTTP address: `[account].alwaysdata.net`
- Live Chat port: 8300 (you can use ports from 8300 to 8499)

> [!NOTE]
> Adjust these values to your needs.

## Live Chat

After you install Odoo from our [marketplace](/en/docs/development/marketplace/), follow these steps:

- In **Advanced > Services**, create the following [service](/en/docs/web-hosting/services/):

  - *Command*: `.venv/bin/python odoo-bin --config=.odoorc --http-port=8300 --proxy-mode`
  - *Working directory*: `/home/[account]/odoo/`
  - *Environment*: `PYTHON_VERSION=3.10`

- In **Web > Sites**, add a [site](/en/docs/web-hosting/sites/add-a-site/) of the **Reverse proxy** type with the
  following details:

  - *Address*: `[account].alwaysdata.net/websocket/`
  - *Remote URL*: `services-[account].alwaysdata.net:8300`
