---
title: "Disasters and DRPs: the cloud when everything goes wrong"
description: "Why you need a disaster recovery plan"
date: 2021-03-18
authors: ["Matthias Dugué"]
---

The cloud is now an essential part of our digital lives, as we move toward edge-oriented architectures in the age of
IoT (Internet of (Terrible) Things) and 5G.

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHBidjd4NTY1c3BlMXh4Z25yZGw3OWx5NTN3MW54YmdpbGt2cDdndiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/81xwEHX23zhvy/giphy.gif)

Recently, the French hosting provider OVHCloud suffered an impressive loss with a [massive fire in one of its data
centers](https://www.numerama.com/tech/695843-le-terrible-incendie-chez-ovh-rappelle-lenjeu-de-la-redondance-pour-les-sites-web.html)
in Strasbourg. The fire destroyed a complete unit and damaged parts of another one. Beyond this specific event and the
responsibility of the provider that comes with it, many of our users asked questions about their own data hosted by
**alwaysdata**. Here are our answers about how we secure our cloud platform.

---

We posted a quick thread on [Twitter](https://twitter.com/alwaysdata/status/1369995609009180673) and
[LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:6775779122309287936) about the importance of preparing
for business continuity. This article is the extended version. It covers the topic from an operational angle, applied to
our position as a hosting provider. [Practical technical answers are in our
documentation](/en/docs/technical-specifications/drp/).

First, we have known OVHCloud for a long time now, as a leading player in hosting in France and Europe. They were also
our first hosting provider, before [we migrated to our own infrastructure several years
ago](/en/blog/2018-02-20-4-years-later-being-independent-feedback/). Because we work in the same field, the incident
impressed us, and we're glad to know that all of the team members and the firefighters who were on site are safe.

## Disaster recovery plan, a key to the future

A DRP (disaster recovery plan) is a document that describes the procedures to activate in an emergency. This document is
internal to your company because it's closely tied to your business: what are your threat models, and how do you plan
to face them to keep your business running, even when things go wrong?

As Octave Klaba, CTO of OVHCloud, said during the fire:

> We recommend to activate your Disaster Recovery Plan.

<https://twitter.com/olesovhcom/status/1369478732247932929>

But for many of their customers, it came as a surprise, as the reactions to the tweet show: what is a DRP, and how do we
activate it?

The truth is that you must prepare for the worst. It's [Murphy's law](https://en.wikipedia.org/wiki/Murphy%27s_law):

> Anything that can go wrong will go wrong.

The DRP is there to prevent your company from going under, sometimes for good. According to some studies, [companies that
suffer data loss don't recover in 93% of
cases](https://www.keepersecurity.com/blog/2019/07/24/cyber-mindset-exposed-keeper-unveils-its-2019-smb-cyberthreat-study/).
53% of them go out of business within two years after the incident. Update and test your DRP regularly, so that you can
face any situation, even the most desperate ones.

Like any other company, we have a DRP that helps us stay safe in this kind of situation. We're no exception to the rule,
especially when you trust us with the critical assets that run your business. As a cloud service provider, we run the
infrastructure that you rely on for your websites, applications, and services, all of them tied to *your data*.

The cloud is a central part of every organization, from SMBs (small and medium-sized businesses) to large groups,
schools, universities, and government institutions. It hosts emails, files, databases, tools, and more.

As a provider, we host much more than websites, and we must prepare to face any eventuality.

## I love it when a plan comes together

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExdHI3bHFqeGhvYXRrYzU5ZzE5N21pbGRyd3hiZXByc3BscHd5bXE0ciZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l3vR6aasfs0Ae3qdG/giphy.gif)

As a cloud service platform, **alwaysdata** manages several hundred servers. We're prepared for the worst, such as the
loss of power, of hardware, or (🤞) of a whole *data hall* or even an entire *data center*. To minimize risks, we made
several technical choices for our infrastructure:

1. **Hardware distribution**: our servers are hosted in several racks, all in different locations. A set of spare
   servers is ready to start in these racks. If hardware fails, we're ready to move services to other servers, even in
   another rack, to keep the service running.
2. **Availability**: even in case of major damage, we can move the service to other infrastructures and restore it
   quickly.
3. **Backup management**: we copy all of your data every day and keep the copies for 30 rolling days. These backups
   contain your files, databases, emails, configurations, and more. They're available in read-only mode from your account
   at any time. Because we [back up your data automatically](/en/docs/web-hosting/backups/), we can restore your content
   quickly after a disaster.
4. **Backup security**: to prevent a natural disaster from destroying everything, these backups are in a data center
   other than the production ones. This backup DC (data center) is geographically distant from the production units. A
   provider other than the one that hosts our production units operates it, so that it stays independent.
5. **DNS resilience**: the DNS (Domain Name System) architecture is as critical as the data. If a failure happens, we
   must keep this service running to route incoming traffic to new servers. So we host our name servers in different
   locations and with different providers, so that DNS stays available for updates and to keep traffic flowing.
6. **Permanent connection**: we're committed to staying independent of any provider, which reduces the risk of a SPOF
   (single point of failure). Four different ISPs (internet service providers) provide our internet access to absorb any
   traffic issue. Our cloud platform stays reachable, whatever the status of the ISPs.
7. **Network consolidation**: inside our data centers, we manage our global network infrastructure to give each server a
   backup network link. If the main network access is unavailable for any reason, we can move the connection to the
   secondary interface and restore the network immediately.
8. **Expertise**: we chose [Equinix](https://www.equinix.com/) data centers to host our production units. They're [known
   for their quality and
   experience](https://www.equinix.com/data-centers/design/standards-compliance/) in premium hosting worldwide. Our data
   centers have the best infrastructures and certifications for security and protection.
9. **Replication**: your services can have redundancy and scalability needs. We offer a [Gold plan with
   Catalyst](https://www.alwaysdata.com/en/offers/max/) that meets these constraints. Your servers are spread across
   geographically distant DCs (data centers), in redundant synchronized states. If a node fails, all traffic is instantly
   redirected to the other nodes, so that everything stays up and running.

### What could go wrong?

When everything is planned, you think that you're ready to face any situation. We have a solid architecture,
well-designed processes, and we choose qualified partners to support us. We're ready. And we're no exception.

In truth, all of the providers that had outages in the past, from AWS to OVHCloud, thought that they were as ready as we
are. The reality is that anyone can only be ready for the worst scenario that they can imagine. And that's where your
responsibility comes in.

We thought about all of the scenarios that could happen and that could carry a high level of risk. You must do the same
on your side, because you know your business and your service needs. During the last OVHCloud outage and the SBG2 fire,
OVHCloud was probably convinced that it was very well prepared, but many of its customers still lost their data. Some
because they didn't know that backing up their data was optional. Others because they chose not to pay this extra cost.

You must trust your provider, as we trust ours. But in the end, you must understand the scope of the service that you
buy. To protect you from a major disaster on your data and its consequences, we chose to include all of these safety
measures by default. That's exactly what makes [us a cloud provider (or a managed PaaS
provider)](/en/blog/2018-03-05-saas-paas-iaas-what-are-the-differences-and-what-does-it-matter/). Some users need it,
others don't. Your responsibility here is to choose an offer that matches your security needs.

## Be ready for anything

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExb2trOTBhNWZidzF3a2hjOXVmOGpjZjBrMzd3OGdxemJ3YWEwcW9uZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/26BRxBeok96wnAwpy/giphy.gif)

We saw that a DRP (disaster recovery plan) is a necessity to keep your business running. The choice of a provider that
meets your protection needs is closely tied to this DRP, but it doesn't release you from having one. Your data is
critical: you must have a plan in case of failure and choose your partners accordingly.

Because you know your business better than anyone, the choice of your providers is yours. You can choose to set up a DRP
that doesn't depend on a single provider, so that you can move quickly to a backup host in an emergency. Or you can
choose a partner that gives you the guarantees that you expect, so that you can stay focused on keeping your business
running.

There is no right choice. It's up to you to decide how you'll manage the crisis when it happens: will all of the actions
be on your side, or do you prefer to rely on the expertise and quality of your provider? You have the answer.

Be ready. Your data is the heart of your business. Protect it.
