---
title: FFmpeg
eleventyNavigation:
  key: FFmpeg
  parent: Guides
  order: 1
---

[FFmpeg](https://www.ffmpeg.org/) provides tools to process audio and video streams.

This library causes heavy processing, so it isn't available by default on the Public Cloud.

> [!TIP] Tip
> If you own a [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/), contact our
> [support](https://admin.alwaysdata.com/support/add/). Our support installs FFmpeg globally on the server.

In this example, we use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- FFmpeg directory: `/home/[account]/ffmpeg/`

> [!NOTE]
> Adjust these values to your needs.

```sh
[account]@ssh:~/ffmpeg$ wget https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-amd64-static.tar.xz
[account]@ssh:~/ffmpeg$ tar -xJf ffmpeg-release-amd64-static.tar.xz --strip-components=1
[account]@ssh:~/ffmpeg$ rm ffmpeg-release-amd64-static.tar.xz
```

The binaries are available in the `/home/[account]/ffmpeg/` directory.

Take the [latest stable amd64 version available](https://johnvansickle.com/ffmpeg/).
