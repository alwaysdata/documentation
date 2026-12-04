---
title: Block visits with GeoIP
eleventyNavigation:
  key: Block visits with GeoIP
  parent: Guides
  order: 1
---

[MaxMind DB](https://www.maxmind.com/en/geoip2-services-and-databases)[^1] is a GeoIP
[Apache](/en/docs/web-hosting/sites/http-servers/configure-apache/) module that locates a user based on their IP
address.

## Installation

From the root of the account, run the following commands in [SSH](/en/docs/web-hosting/remote-access/ssh/):

> [!NOTE]
> Take the [latest available version of `mod_maxminddb`](https://github.com/maxmind/mod_maxminddb). Adjust these
> commands to your needs.

```sh
mkdir mod_maxminddb
cd mod_maxminddb/
wget https://github.com/maxmind/mod_maxminddb/releases/download/1.2.0/mod_maxminddb-1.2.0.tar.gz
tar xf mod_maxminddb-1.2.0.tar.gz
cd mod_maxminddb-1.2.0/
./configure --with-apxs=/usr/alwaysdata/apache/latest/bin/apxs && make
cp ./src/.libs/mod_maxminddb.so ~/
cd
rm -fr mod_maxminddb
```

Then, in the **Web > Configuration** menu of the administration interface, add:

```apache
LoadModule maxminddb_module /home/[account]/mod_maxminddb.so
```

Finally, create an account on the MaxMind interface to get one of their databases:
[free](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data?lang=en) or
[paid](https://www.maxmind.com/en/geoip2-databases), depending on your needs.

## Uses

### Block specific countries

In this example, we use the free database, which we put at the root of the account, and we block China and the United
States.

At the top of an `.htaccess` file at the root of the site, add:

```apache
MaxMindDBEnable On
MaxMindDBFile COUNTRY_DB /home/[account]/GeoLite2-Country.mmdb
MaxMindDBEnv COUNTRY_CODE COUNTRY_DB/country/iso_code

SetEnvIf COUNTRY_CODE CN BlockCountry
SetEnvIf COUNTRY_CODE US BlockCountry

Deny from env=BlockCountry
```

### Allow only specific countries

In this example, we use the free database, which we put at the root of the account, and we allow only France.

At the top of an `.htaccess` file at the root of the site, add:

```apache
MaxMindDBEnable On
MaxMindDBFile COUNTRY_DB /home/[account]/GeoLite2-Country.mmdb
MaxMindDBEnv COUNTRY_CODE COUNTRY_DB/country/iso_code

SetEnvIf COUNTRY_CODE FR AllowCountry

Deny from all
Allow from env=AllowCountry
```

[^1]: You can also use MaxMind DB for geographic marketing. MaxMind also provides city databases.
