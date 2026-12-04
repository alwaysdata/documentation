---
title: Languages
eleventyNavigation:
  key: Languages
  parent: Web hosting
  order: 2
---

Find information about all of the technologies that our servers run:

* [.NET](/en/docs/web-hosting/languages/dotnet/)
* [Deno](/en/docs/web-hosting/languages/deno/)
* [Elixir](/en/docs/web-hosting/languages/elixir/)
* [Go](/en/docs/web-hosting/languages/go/)
* [Java](/en/docs/web-hosting/languages/java/)
* [Lua](/en/docs/web-hosting/languages/lua/)
* [Node.js](/en/docs/web-hosting/languages/nodejs/)
* [PHP](/en/docs/web-hosting/languages/php/)
* [Python](/en/docs/web-hosting/languages/python/)
* [Ruby](/en/docs/web-hosting/languages/ruby/)
* [Rust](/en/docs/web-hosting/languages/rust/)

You can also run other interpreters and languages with the [user program](/en/docs/web-hosting/sites/http-servers/user-program/).

## Versions

You can choose a major version of a language or a specific minor version.

If you choose a major version, then the system updates it automatically when a new minor version becomes available.
You get security and bug fixes automatically, and you keep full compatibility.

The default versions are the ones set in the **Environment** menu of the administration interface. To choose another
version, use the *Environment variables*. For sites, you can also choose the version in **Web > Sites**.

### Private Cloud

To limit disk space usage, language versions are **installed automatically on demand**.[^1]

To run the binary of a language—for example, `python`—run `python`. This command calls `/usr/bin/python`, which is a
*wrapper* for the right version of Python: the one that your environment defines.

The binaries are stored in `/usr/alwaysdata/[language]/[version]`. The directory of a version might not exist until you
call the binary of that version. So don't rely on `/usr/alwaysdata` to check whether a version is available. Instead,
use the following command:

```sh
alwrapper get_versions [language]
```

[^1]: Replace `[language]` and `[version]` with the name of the language and the version.
