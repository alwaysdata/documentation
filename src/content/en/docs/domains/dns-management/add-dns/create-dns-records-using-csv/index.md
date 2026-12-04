---
title: Create multiple DNS records with CSV
eleventyNavigation:
  key: Create records with CSV
  parent: Add a DNS record
  order: 1
---

To add multiple DNS records in a single action, go to the **Domains > Details of [example.org] -  ⚙️ > DNS records >
Add multiple DNS records** menu.

![](images/menu.png)

The file to import must be in [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) format. You can create it
with spreadsheet software, such as Microsoft Excel or LibreOffice Calc. For example:

![](images/csv-creation.png)

The first line of the file must contain the field name of each column. The [API
documentation](https://api.alwaysdata.com/v1/record/doc/) lists all of the available options. Empty fields take their
default value.
