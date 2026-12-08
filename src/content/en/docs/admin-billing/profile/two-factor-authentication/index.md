---
title: "Administration interface: two-factor authentication"
eleventyNavigation:
  key: Two-factor authentication
  parent: Manage your profile
  order: 1
---

[Two-factor authentication](https://en.wikipedia.org/wiki/Multi-factor_authentication) _secures access to a portal_.
It verifies the identity of the person who logs in with _two methods_ in a row.

alwaysdata uses the [Time-based One-Time Password](https://en.wikipedia.org/wiki/Time-based_one-time_password) (TOTP)
algorithm: **an individual, single-use secret code is shared** between our database and the client authentication
applications.

To use it, go to **Profile** and enable _Two-factor authentication_.
![](images/profile-security.png)
You then get access to your personal codes: the secret code and the QR code.

You can then _set up your TOTP application_. The application returns a single-use security code that you enter at your
next logins to the administration interface. This security code changes every _30 seconds_, based on the time or a
counter.

> [!NOTE]
> If you lose your two-factor authentication, then send an email to _contact[at]alwaysdata.com_ to disable it.
> [We verify your identity](/en/docs/admin-billing/profile/admin-access-loss/#locked-out-by-two-factor-authentication).

<!-- -->

> [!NOTE]
> Two-factor authentication isn't compatible with OAuth login (with Google or Apple).

## OTP applications

- **[2FAS Auth](https://2fas.com/)**: [Google Play](https://play.google.com/store/apps/details?id=com.twofasapp)
  and [Apple Store](https://apps.apple.com/us/app/2fas-auth/id1217793794)
- **[EnteAuth](https://ente.io/auth/)**: [Google Play](https://play.google.com/store/apps/details?id=io.ente.auth),
  [Apple Store](https://apps.apple.com/us/app/ente-auth/id6444121398), and
  [F-Droid](https://f-droid.org/packages/io.ente.auth/)

---
Two-factor authentication is also available [for SSH](/en/docs/web-hosting/remote-access/ssh/ssh-two-factor-authentication/)
for users of the alwaysdata [Private Cloud offers](/en/docs/admin-billing/billing/private-cloud-prices/).
