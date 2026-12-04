---
title: Configure .NET
eleventyNavigation:
  key: Configure .NET
  parent: .NET
---

## Supported versions

| |
| --- |
| 10.0 |
| 8.0 |
| 6.0 |
| 5.0 |

You can change the default version in the administration interface, in **Environment > .NET**. For example, this
version runs when you start `dotnet`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

> [!NOTE]
> Major versions of .NET alternate between long-term support (LTS) and standard-term support (STS), according to [their
> release lifecycle](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core#lifecycle). Only **LTS
> versions** are available. Each one becomes available after Microsoft supports its General Availability (GA) release.

## Environment

Your .NET environment starts empty, with no preinstalled libraries.

## HTTP deployment

To deploy an HTTP application with .NET, create a *.NET* site in **Web > Sites**.

![](images/net.png)

Specify the command that starts your .NET application—for example:

```sh
dotnet run --urls "http://$IP:$PORT"
```

> [!WARNING] Warning
> Your application must listen on the IP address and port shown under the *Command* field of the site configuration.
> You can use the `IP` (or `HOST`) and `PORT` environment variables.
