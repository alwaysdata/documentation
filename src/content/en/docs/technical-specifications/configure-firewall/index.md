---
title: "Private Cloud: configure the firewall"
eleventyNavigation:
  key: Configure the firewall
  parent: Technical specifications
  order: 7
---

You manage the firewall in the server's **Firewall** menu.

## Rules

In this menu, you can find, create, and adjust your firewall rules.
![](images/admin-panel_list-rules.png)

If you have several rules, the highest rule takes precedence over the others.

- [API resource](https://api.alwaysdata.com/v1/firewall/doc/)

### Add a rule

To add a rule, choose the following:

- the protocol: [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) or
  [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)
- the rule type: ACCEPT, DROP (reject without notifying the sender), or REJECT
- the direction: inbound or outbound
- the IP addresses or hosts: IP addresses or URLs
- the ports
- the IP version

If you leave *Hosts* and *Ports* empty, then the rule applies to all of them, unless a higher rule says otherwise.

![Add a rule](images/admin-panel_add-rule.png)

You can label each rule (**Annotation**). You can also add a label directly in the rules with the `#` character.

> [!NOTE]
> To specify all ports, leave the field empty or enter the range `0:65535`.

## Firewall bans

This menu lists the IP addresses that are currently banned and the services that they are banned from.
![List of current bans](images/admin-panel_list-bans.png)

If you're blocked from a service, check this menu. If your IP address is banned, then delete it and add the required
rule.

> [!TIP] Tip
> By default, a ban lasts 10 minutes and occurs after about 50 failed connection attempts.

## Services

In this menu, you can automatically open or close the ports of known features—for example, FTP, emails, SSH, or
databases. You then don't need to create the rule yourself.

> [!NOTE]
> If you close the MySQL and PostgreSQL ports, then you can still use the tools that connect to them from our servers:
> [phpMyAdmin](https://phpmyadmin.alwaysdata.com/) and [phpPgAdmin](https://phppgadmin.alwaysdata.com/).

## Examples

### Prevent your own IP address from being blocked on any inbound port

|Label|Value|
|---|---|
|Protocol|TCP/UDP|
|Type|ACCEPT|
|Direction|Inbound|
|Hosts|\<your IP address>|
|Ports|\<leave empty>|
|IP version|IPv4, IPv6, or IPv4 and IPv6 (depending on the IP addresses that you enter)|

![](images/rule-example-accept.png)

### Block external access to the MySQL port

|Label|Value|
|---|---|
|Protocol|TCP/UDP|
|Type|REJECT|
|Direction|Inbound|
|Hosts|\<leave empty>|
|Ports|3306|
|IP version|IPv4 and IPv6|

![](images/rule-example-reject.png)
