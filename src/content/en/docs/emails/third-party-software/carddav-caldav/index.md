---
title: Use CardDAV and CalDAV
eleventyNavigation:
  key: Use CardDAV and CalDAV
  parent: Third-party software
  order: 1
---

Each email address has its own address book and calendar. Users can access and manage them from the software of their
choice, and from several applications at the same time.

|Service|Hostname|
|---|---|
|CardDAV (address book)|carddav-[account].alwaysdata.net|
|CalDAV (calendar)|caldav-[account].alwaysdata.net|
||Login: **email address** and its **password**|

Sharing is *not* available.

## Webmail

The address book is available in the **Contacts** menu, and the calendar in the **Calendar** menu.

The system converts the groups that you create into independent vCards. This makes synchronization with other CardDAV
clients easier.

### Import your address book

Roundcube can import addresses from [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) or
[vCard](https://en.wikipedia.org/wiki/VCard) files. Go to **Contacts > Import**.

![](images/roundcube_contact_import.png)

## Set up applications

### Mozilla Thunderbird

#### Address book

Go to **Address Book > New Address Book > Add CardDAV Address Book**.

![](images/thunderbird_carddav.png)

#### Calendar

Go to **Calendar > New Calendar > On the Network > Find Calendars**.

![](images/thunderbird_caldav.png)

### DAVx5 (Android app)

Go to **Add account ➕​ > Login with URL and user name**.

![](images/davx5.png)
