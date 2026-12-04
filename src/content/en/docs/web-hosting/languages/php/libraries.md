---
title: Add a PHP library
eleventyNavigation:
  key: Add a PHP library
  parent: PHP
  order: 2
---

If you change a file in `/etc/ld.so.conf.d`, then you change the global configuration of the system. The alwaysdata
infrastructure doesn't support this change.

You have two options:

- Set the `LD_LIBRARY_PATH` environment variable to `/home/[account]/[library]`[^1]. Making sure that this variable is
  set in all cases can be difficult.

- Change the rpath directly in the `.so` file with the following command:

```sh
chrpath -r /home/[account]/[library]/ ~/[library]/[library].so
```

Each time this file loads, the `/home/[account]/[library]/` directory is used to resolve dependencies.

Then, add the path to the `.so` file in the `php.ini` file, in the **Environment** menu. For a custom `php.ini` file, go
to **Web > Sites** instead.

[^1]: Replace [account] and [library] with their names.
