---
title: Postmortem analysis of how alwaysdata handled the PHP2Shell vulnerability
description: A look back at October 21, the day this vulnerability was published
date: 2026-10-26
authors: ["François Lesueur", "Cyril Baÿ"]
---

PHP2Shell is the combination of two PHP vulnerabilities [publicly announced on October 20, 2026 at 20:15
UTC](https://www.php.net/archive/2026.php#2026-10-20-1). The fix, first announced for October 21 at 14:00 UTC, was
finally released about thirty minutes earlier. For the general timeline, see the [Wikipedia
page](https://en.wikipedia.org/wiki/PHP2Shell).

This article doesn't go into the details of the vulnerabilities or the fixes. It retraces our day of October 21 as a
managed hosting provider, from the public announcement to the deployment of the fixes.

All times are UTC. French local time is UTC+2.

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExaGw2b3JqbWFic2MyczkxcGJxYjU1cGFwMW1xdGZqeTlnZ3ZwODNuaCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/ot3leal6z3nFJrJ3iD/giphy.gif)

## Awareness

We received many signals about the arrival of these vulnerabilities and their importance, in particular from mailing
lists and our monitoring. Very quickly, the team knew that it would mobilize on this topic, which would take top
priority.

At that point, very little information was available. The first source was the announcement on the official PHP
website, which stated the severity but contained no details. Because some bits of information had leaked, a few
independent analyses were published. Two of them helped us in particular.

We knew that the actual fixes wouldn't be released before mid-afternoon, so we looked for countermeasures that would buy
us some time. At that point, Cloudflare [reported](https://x.com/dok2001/status/2112811965735202970) that the first
attacks had already happened. As soon as the fixes were released, many attackers would study them to exploit them as
fast as possible, before systems were patched. In the age of AI-driven analysis, and given the number of potential
targets (all PHP sites), it wasn't unreasonable to think that much larger attacks would appear within a few tens of
minutes. So a temporary countermeasure, even a disruptive one, was vital at that point.
[AWS](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-identifies-php2shell-exploitation-prior-to-public-disclosure-in-madpot/)
has since confirmed this. It reported that it detected the first activity as early as October 17 (only on
[honeypots](https://en.wikipedia.org/wiki/Honeypot_(computing))), a first acceleration on the morning of October 21
(with the first clues), and then widespread use in the hours after the fixes were released.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExd3dqdnB1bno4dHd0anc4OXgwdWFsYmlqemx3aTlzaXY3bXFxb2VhOCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3nmrZ76aKP1Je/giphy.gif)

## First precautions

The first analysis that reached us was from [J4ck3LSyN](https://jackalsyn.com/posts/php-up-2026.html). The first
precaution was to set `session.upload_progress.enabled` to `Off`. The impact is very limited (only upload progress
bars), and we deployed it quickly (08:02 UTC). The analysis also mentioned blocking `multipart`, which we didn't do yet
at that point.

A second analysis was from [Vincent
Schmalbach](https://www.vincentschmalbach.com/cve-2026-109618-and-cve-2026-109619-what-you-should-do-now/). This
analysis, together with our monitoring, often pointed to `multipart`, and the core of the vulnerabilities was in the
handling of `multipart` in the PHP engine. So it became clearer that blocking `multipart` was probably necessary to stay
protected in the meantime.

The choice to block `multipart` (or not) was much harder. It blocks uploads for PHP sites, but also simple forms.
However, the alternatives were either to run the risk of a compromise (which seemed high to us, too high), or to shut
down the sites (which is clearly worse). We saw that organizations around the world chose among these three options, and
a number of sites were indeed shut down as a precaution. For our part, we decided to block `multipart` with an
`.htaccess` file:

```apache
<If "req('Content-Type') =~ /multipart/i">
    Require all denied
</If>
```

The second question was whether to block in the morning or to wait for the release time of the fixes. The risk would be
highest between the release of the fixes and the deployment of the updated versions on our side. We decided to block in
the morning (08:33 UTC), which had two advantages. First, even though the risk would be highest only after the release
of the fixes, attackers were probably already searching from the first clues, and first exploits could happen well
before (which has since been confirmed). Second, because the measure was disruptive and we have many European
customers, it let our support team handle issues during the business hours of these customers.

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExdDM1MXQ4NmZlNTh6NnkyejFjYXk2cWwxOHVseHNuOXlkY2lwcmwwdiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/z356CGNb47ECzIYAYO/giphy.gif)

## Support

As the morning went on, the support team received more and more requests. First, from customers who were worried about
the publication of these vulnerabilities, and who asked what they should do and what we had set up and would set up.
Then, from customers affected by the `multipart` block, who saw issues on their sites or on our webmail (which uses
PHP). The main administration interface doesn't use PHP, so it worked normally during the whole operation.

A first step was to publish an [operation status](https://status.alwaysdata.com/operation/494/detail/) that we could
refer customers to. We also reinforced the support team, so that it could answer each request quickly (a bit more than
5 times the usual volume of messages for the day). Each customer ticket received a personalized answer, generally within
10 minutes. We then followed up on these tickets with new answers when needed.

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExcGdrOW84bDY4MTZmbzB3ejhyZzB0ZWJ0MW5oejhsOGF4c2E5YjRrYyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/UE9JPTe7LySli/giphy.gif)

Customers had nothing to do on their side to stay protected: the `multipart` block was disruptive, but robust as far as
we could tell. Our priority was to prevent hacks. However, we offered to unblock each customer that this block affected
negatively, and we stressed the associated risks. Very few asked for it, and we could limit the unblocked IP addresses.

## Resolution

About thirty minutes before the announced time (13:34 UTC), PHP released the fixed versions. Language updates are
routine operations for us but, in this case, we wanted to fix all of the versions that we offer (and that customers can
therefore still use). This includes versions since PHP 4.4, although PHP only fixed versions since 8.2 (semi-official
fixes were finally released for version 7.4).

The backporting work then started. Starting from version 7.4, we iteratively fixed, applied, and reran the tests,
version by version. We finally managed to apply the fix to all versions down to 4.4, so to all of our versions. The only
thing left was to deploy all of these new versions.

After we updated the versions and ran the last tests, we lifted the `multipart` block and enabled
`session.upload_progress.enabled` again for everyone at the end of the day (16:02 UTC). Operations returned to normal.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExcWlqejEwNjJiODF2cmtoMzduMzBzeHZsbDU4OXh6eGFnbWZjcnBpYiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l0EoBVexxvaP88SSQ/giphy.gif)

## Timeline

* Announcement on the PHP website: October 20, 20:15 UTC
* Configuration of `session.upload_progress.enabled`: October 21, 08:02 UTC
* Block of `multipart` requests: October 21, 08:33 UTC
* Release of the patches by PHP: October 21, 13:34 UTC
* All patched versions deployed, restrictions lifted: October 21, 16:02 UTC
