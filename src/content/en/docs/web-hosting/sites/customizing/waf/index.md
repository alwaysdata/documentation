---
title: Web application firewall (WAF)
eleventyNavigation:
  key: WAF
  parent: Customization
  order: 7
---

A [WAF](https://en.wikipedia.org/wiki/Web_application_firewall) examines each HTTP request to protect web
applications against various attack vectors and to limit infections. It can let a request through to the application.
If the WAF considers the request malicious, then it can block it, raise an alert, or log it.

![Path of an HTTP request through a WAF](images/waf.png)

alwaysdata uses the ModSecurity WAF and the free [OWASP ModSecurity Core Rule Set](https://coreruleset.org/) (CRS).

## Configure the web application firewall

In the administration interface, go to **Web > Sites > Edit the [site] - ⚙️ > WAF**.
![](images/admin-panel_add-site-waf.png)

### Available profiles

|Profile|Description|
|---|---|
|None|(default)|
|Basic|Strict compliance with the HTTP protocol|
||Detection of malicious bots|
|Strong|All of the rules of the Basic profile|
||Detection of remote code execution (RCE)|
||Detection of [cross-site scripting (XSS)](https://en.wikipedia.org/wiki/Cross-site_scripting) attacks|
||Detection of [SQL injection](https://en.wikipedia.org/wiki/SQL_injection)|
|Full|All of the rules of the Strong profile|
||Detection of PHP-related attacks|
||Detection of local file inclusion (LFI) attacks|
||Detection of [remote file inclusion (RFI)](https://en.wikipedia.org/wiki/File_inclusion_vulnerability) attacks|
|WordPress|All of the rules of the Full profile|
||WordPress-specific rules|
|Drupal|All of the rules of the Full profile|
||Drupal-specific rules|
|Nextcloud|All of the rules of the Full profile|
||Nextcloud-specific rules|
|Dokuwiki|All of the rules of the Full profile|
||Dokuwiki-specific rules|

> [!NOTE]
> A protection profile slightly increases the latency of HTTP request processing. This latency, of a few milliseconds,
> increases with the protection level.

### Exclude rules

Depending on your use case, the **WAF behavior can be too restrictive**. The WAF can also produce **false positives**
during its analysis. If you consider that its behavior isn't appropriate, then you can exclude some of the rules that
the analysis uses.

Specify only the **number of the rule to exclude**. You can find it in the Sites logs
(`/home/[account]/admin/logs/sites`). Example:

```log
[08/Jan/2019:11:09:19 +0100] [waf] - <attacker IP> "GET /?param=%22><script>alert(1);</script> HTTP/1.1" - 941100 | XSS Attack Detected via libinjection' with value: "><script>alert(1);</script>
[08/Jan/2019:11:09:19 +0100] [waf] - <attacker IP> "GET /?param=%22><script>alert(1);</script> HTTP/1.1" - 941110 | XSS Filter - Category 1: Script Tag Vector' with value: <script>
[08/Jan/2019:11:09:19 +0100] [waf] - <attacker IP> "GET /?param=%22><script>alert(1);</script> HTTP/1.1" - 941160 | NoScript XSS InjectionChecker: HTML Injection' with value: <script>
```

In this example, you can enter `941100`, `941110`, and `941160`.

> [!WARNING] Warning
> Add rules gradually, because the exclusion applies to the whole site. Excluding many rules can improve browsing in
> some cases, but it weakens protection in all other cases.

### Exclude paths

This type of exclusion **skips the analysis of pages that start with the specified path**. For example, if you enter
`/foo/`, then the analysis excludes `www.my-site.com/foo/` and its query strings, such as
`www.my-site.com/foo/?param=bar`. To also exclude `www.my-site.com/foo/bar` and `www.my-site.com/foo/script.php`, add a
_wildcard_: `/foo/*`. To match any single character—for example, one that changes regularly—use `?`.

So, to exclude `www.my-site.com/foo/barBaz/` from the analysis, where `foo` and `Baz` are any _strings_, the path to
exclude is `/*/bar?/`.

> [!TIP] Tip
> Consider a WordPress site with logs similar to the logs shown earlier. If browsing the administration interface of the
> blog triggers these rules, then you can exclude them permanently.
> However, the blog itself is then no longer protected against these attack attempts. In this case, it's better to
> exclude the path—for example, `/wp-admin/*`—so that the WAF doesn't analyze your operations in the administration
> interface.

You can't use _[query strings](https://en.wikipedia.org/wiki/Query_string)_ in these exclusions.

### Exclude IP addresses

You can exclude **trusted IP addresses**—specific addresses or address ranges—so that the WAF doesn't block some tools
or people.

For example, if you run [WPScan](https://wpscan.com/) on a WordPress site, then the WAF can block some of its requests.
Excluding rules or paths isn't effective, because WPScan requests many URLs. The solution is to exclude the HTTP server
that runs WPScan so that WPScan works normally.

> Icons: The Noun Project
