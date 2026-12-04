---
title: Enable SSH two-factor authentication
eleventyNavigation:
  key: Enable SSH two-factor authentication
  parent: SSH
  order: 7
---

> [!NOTE]
> This feature is available only on [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) environments.

To install the `google-authenticator` tool[^1], [contact support](https://admin.alwaysdata.com/support/add/).

After `google-authenticator` is installed on the server, enable two-factor authentication for each account:

1. Connect to your account with [SSH](/en/docs/web-hosting/remote-access/ssh/).

2. Create a new secret key:

    - for [TOTP](https://en.wikipedia.org/wiki/Time-based_One-Time_Password) verification:

    ```shell
    google-authenticator -tDfuw 3
    ```

    - for [HOTP](https://en.wikipedia.org/wiki/HMAC-based_one-time_password) verification:

    ```shell
    google-authenticator -cfuw 3
    ```

The script returns the following items:

- a QR code and the new secret key, to enter in your password generator app[^2]
- several emergency codes, to keep on your side

For TOTP verification, enter the code returned by your app.

> The installation is complete, and SSH two-factor authentication is now enabled.

[^1]: Although [Google develops it](https://github.com/google/google-authenticator-libpam/), this tool is a **generic** and **open source** [OTP](https://en.wikipedia.org/wiki/One-time_password) tool. It never communicates with Google servers.
[^2]: Examples of apps: [FreeOTP](https://freeotp.github.io/) - [Android](https://play.google.com/store/apps/details?id=org.fedorahosted.freeotp), [iOS](https://itunes.apple.com/us/app/freeotp-authenticator/id872559395?mt=8), and [F-Droid](https://f-droid.org/packages/org.fedorahosted.freeotp) ([GitHub](https://github.com/freeotp)) | Google Authenticator - [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) and [iOS](https://apps.apple.com/us/app/google-authenticator/id388497605).
