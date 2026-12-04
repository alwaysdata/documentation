---
title: Create multiple email addresses using CSV
eleventyNavigation:
  key: Create addresses using CSV
  parent: Create an email address
  order: 2
---

To add multiple email addresses in a single action, go to the **Emails > Addresses > Add multiple email addresses**
menu.

![](images/menu.png)

The file to import must use the [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) format. You can create it
with spreadsheet software such as Microsoft Excel or LibreOffice Calc. Example:

![](images/csv-creation.png)

The first line of the file must contain the field name of each column. The [API
documentation](https://api.alwaysdata.com/v1/mailbox/doc/) lists all of the available options. Empty fields take the
default value.
