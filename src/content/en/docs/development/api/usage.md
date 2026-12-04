---
title: Use the API
eleventyNavigation:
  key: Use the API
  parent: API
  order: 1
---

## Authentication

```sh
curl --basic --user APIKEY: https://api.alwaysdata.com/v1/account/
```

Your tokens are available in the **[Profile](/en/docs/admin-billing/profile/tokens/)** menu.

> [!CAUTION] Warning
> When you use your tokens, add a colon (`:`) after the key. The colon indicates that no password is required.

<!-- -->

> [!TIP] Tip
> The number of API requests is limited. For more information, see [Rate limit](#rate-limit).

### Related resources

To access resources related to a specific user or account, specify that user or account when you authenticate. Use one
of the following parameters:

* **account**: the account that you want to access. For example, use it if you have several accounts and want to access
  a resource of one of them.
* **customer**: if you have permissions on another user, then specify the email address of that user.

For example, access the FTP users as follows:

```sh
curl --basic --user "APIKEY account=[account]:" https://api.alwaysdata.com/v1/ftp/
```

## Format

The supported formats are as follows:

* [JSON](https://www.json.org/) (default)
* [XML](https://en.wikipedia.org/wiki/XML)
* [HTML](https://en.wikipedia.org/wiki/HTML) (response only)

You can specify the format in the URI:

```sh
curl --basic --user APIKEY: https://api.alwaysdata.com/v1/account/?_format=xml
```

Or with the HTTP header:

```sh
curl --basic --user APIKEY: --header 'Accept: application/xml' https://api.alwaysdata.com/v1/account/
```

## HTTP headers

| HTTP header | Description | Default value |
| --- | --- | --- |
| alwaysdata-synchronous | Runs requests in synchronous mode | no |

## Rate limit

The number of actions per minute is limited as follows:

* 10 requests per minute
* 50 requests per minute for authenticated users
* 250 requests per minute for *safe* methods such as `GET`
