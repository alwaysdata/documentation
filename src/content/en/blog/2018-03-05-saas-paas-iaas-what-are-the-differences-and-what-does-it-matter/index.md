---
title: "SaaS, PaaS, IaaS: what are the differences, and how do you choose?"
description: "An overview of different web hosting solutions"
date: 2018-03-05
authors: ["Matthias Dugué"]
---

People often ask us questions that are legitimate for anyone who doesn't know *alwaysdata*. One of the most frequent
ones is about price, which some find too high compared to offers that they see as competitors. This misunderstanding
comes from fundamental differences between these offers. So that you stop comparing apples and oranges, and because we
understand that it isn't obvious[^1], let's explain what we do at *alwaysdata*.

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExZG81bXNhcG5raXpoNnhxaTMxNW8xemlldnFscGtuMmh2NGtoMTBtdCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/cnFGWIkR5WTFXh4utQ/giphy.gif)

## What is the *Cloud*?

In *data centers*, you find servers[^2], network equipment (routers, *switches*), cables (many, many cables) to connect
them, and probably remote storage systems—for example, a
[SAN](https://en.wikipedia.org/wiki/Storage_area_network) (Storage Area Network).

If you need to make your applications available online[^3], you must push your code to these servers. Your users can
then access your application remotely.

To run your code, you need an infrastructure of complex tools, which must be available on your hosting. The reality is
that someone has to take care of these tools. And this is exactly what we do at *alwaysdata*: we don't only rent you a
machine or a space, we manage it for you.

## Behind the fog

As we said, servers-in-the-cloud are only computers. Let's see what we need to make them work.

*In short*: this section is quite dense. If you don't want to go into the details, I suggest that you skip to
[the next section](#infrastructure-platform-software-as-a-service-what-are-the-differences). To sum up: the *Cloud* is
server infrastructure in *data centers*, connected to the internet, on which a software layer must be installed to run
your own application.

### A *data center*

It might be obvious or not, but you need a place to install, plug in, and run the servers. The *data center* physically
hosts the machines, and provides everything that they need to run (power, controlled temperature, secure access, and
more).

### A network

You must connect the servers to the rest of the world, so a network infrastructure is essential. This means routers (to
connect to internet service providers), *switches* (to distribute the network to the machines), *firewalls*, DDoS
protection systems, probes, and more.

### Servers

Yes, it's obvious, but you need machines to rent them out. The servers are installed and configured to provide CPUs,
memory, storage space, maybe GPUs for intensive computing, and more. Different manufacturers can build them, with
different technical specifications (CPU models and architectures, amount of RAM, and more).

They are the raw power of the infrastructure.

### An isolation layer (virtualization or containerization[^4])

These are kernel-level solutions, or equivalent, that run virtual machines or containers on the physical machines[^5].
They give them access to the hardware resources (memory, CPU time or power, disk space, network, and more). These
technologies virtually isolate the accounts on the server. They give users more or less complete access to the system,
even though it isn't the physical machine.

### An operating system

It's the core of your machine. It can be GNU/Linux, a BSD, a Unix, Windows, or any server-oriented distribution. It's
the bridge between the hardware—even virtualized in an isolation layer—and the rest of the software layer, to which it
gives access to memory, CPU, network, and more. Without an OS, nothing can run.

### The software infrastructure

*Here we are*.

You need to run your code on your server, and this code depends heavily on *many* tools and libraries. These are
databases, servers (like an *HTTP* server), interpreters (like *Python*, *PHP*, *Node.js*, and others), maybe
*brokers*, cache solutions, indexers, and more. You also need remote access, through *SSH* or *FTP*, and maybe a
*versioning* system (probably *Git* or *Mercurial*) to manage deployment. You also need mail servers—not to host your
mailboxes, even though that's possible, but at least so that your application or your system can send alerts when a
problem occurs. You must secure the machine, and set up *firewalls* and banning systems to prevent attacks.

It's a large and complex technical stack that must be installed, configured, maintained, updated, and monitored. It
often comes with an administration interface for its configuration.

### Your application

Congratulations 🎉!

You finally have a working server. You can deploy your application, website, or solution to production, and provide
this service to your users.

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExdHFkbXZhcXp1MGNvYmswOXNpYjMyMTAzNm5hb2h1MzNoNXAwengyeCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l4pT0NtPSMV3pw6Lm/giphy.gif)

This is what's inside the cloud. Whatever service you want to run online, and whatever your hosting provider, the
technical stack stays close to this one, because these are the essential building blocks of a remote infrastructure.
This means that for any service that you want to run, you must take care of this stack, or find a partner who can take
care of it for you.

## Infrastructure, platform, software as a service: what are the differences?

As we just saw, the technical stack that your service needs is large, hard to build from scratch, and complex to
maintain. In recent years, the market has organized itself around different skills to provide these services. It's the
age of *as-a-service* offers. You can identify three kinds of offers that target different customers: *IaaS*, *PaaS*,
and *SaaS*. Fortunately, you can represent them as follows:

![IaaS vs PaaS vs SaaS diagram](images/iaas-paas-saas.png)

*As-a-service* offers are mostly marketing gift wrapping[^6] around jobs that have existed for a long time: sysadmins,
network architects, security experts, DevOps, and more. All of these people who run the machines in the basement to
guarantee the quality that you expect from your online services.

### IaaS

*Infrastructure-as-a-service* is a solution that gives minimal access to the structure. Your rental gives you access to
a remote machine, which can be physical or virtual. Your provider manages the *data center* (its own or that of its
subcontractor), network access, physical machines, routers, *switches*, storage, and the virtualization layer for VPSes.

- **what remains your responsibility**: you are responsible for the OS (which your hosting provider often supplies in a
  minimal version), its security, the technical stack, libraries, tools, and more. You can then deploy your
  application, configure it for production, and run it.
- **what you must plan for**: managing a server on your own is a heavy task. You must manage the whole system of your
  machines yourself. This also means 24/7 on-call duty, the salary costs—or time costs—of system and network
  administration, and the responsibility for security, backups, recovery when something goes wrong, and more. These
  skills are expensive. You must also manage the performance of the machines and the migration costs. It's a critical
  point of operation for which you alone are responsible.

Note: an *IaaS* provider can itself rely on another *IaaS* infrastructure—for example, by renting out VPSes on physical
infrastructure that it rents from another provider. Depending on your legal or technical constraints, make sure that
you check how your provider works.

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExb2E5anZuYjdxYXBrMGFnZ2V0OG5lcTlkNmowcjRnd3Jza3A4NmRkayZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/11wjBYmS9Q9jTa/giphy.gif)

### PaaS

*Platform-as-a-service* provides the infrastructure like *IaaS*, but also maintains the whole system stack: OS,
interpreters, libraries, databases, security, and more. It often provides a way to manage and configure the solution.
This can be a command-line tool, configuration files in your project, a specific versioned repository, or a web
interface for point-and-click access.

- **what remains your responsibility**: all that you have left to do is to configure your application for production
  and deploy it.
- **what you must plan for**: your provider takes on all of the management and administration costs of the
  infrastructure, system, network, and security. However, deploying your application is up to you, and your provider
  can't necessarily help you. Likewise, although system-level security is the responsibility of your provider, the
  security of your application remains yours. To put it simply: DevOps costs are on you.

### SaaS

*Software-as-a-service* is a more advanced approach where, as a user, you want to access an existing software solution
without deploying it. In this type of offer, your subscription gives you access to the service as a user. The provider
of the service uses its own infrastructure or platform, or that of a subcontractor. It's the main model of tech
start-ups.

- **what remains your responsibility**: for you as a user, these choices are transparent: you only access the
  application. Nothing more.
- **what you must plan for**: you can't access the server to adapt it to your needs. You are limited to using the
  application. This solution gives you remote access to an app or a service, like an app on your *smartphone*, and not
  much more. If you start to use many applications this way, your subscription costs can explode (multiplied by the
  number of users × the number of services). An offer of *PaaS* where you can deploy all of your applications is then
  probably a better fit.

So let's draw a little picture (I like little pictures) to sum it all up. Each little cloud shows each role that the
cost of your subscription includes and over which, by extension, you have no direct control:

![Diagram of the areas of responsibility for each type of XaaS offer](images/xaas_domains_of_responsibility_en.png)

## So what do you do at *alwaysdata*?

We are a *PaaS* provider. We [own our technical
infrastructure](/en/blog/2018-02-20-4-years-later-being-independent-feedback/), and we maintain for you the whole
system that you need to provide your service to your users. This applies both to our [dedicated
servers](https://www.alwaysdata.com/en/offers/max/) and to our [shared
hosting](https://www.alwaysdata.com/en/offers/plus/). From our point of view, there is no difference between our
offers. They use the same platform and the same infrastructure. The difference is that with dedicated servers, you are
alone on the instances, so you don't share resources with other users.

Since the start of *alwaysdata*, we chose not to be a basic *IaaS* provider for a simple reason: at the time, we
couldn't find a hosting offer that provided the features and flexibility that we needed. So we designed our own to offer
it to everyone. This is why you can't compare our offer with those of *IaaS* providers: we simply don't do the same job,
and we don't provide the same services, nor with the same quality.

*alwaysdata* gives you support for all interpreters available on the market, the ability to run any program in your
user space, to run background services, several SQL and NoSQL databases, full SSH access, and many other features! Even
on shared hosting, our features go far beyond those of competing solutions, which often provide only PHP support behind
a single Apache instance, with a MySQL database and no SSH access.

Performance and security are also at the heart of our design: we don't systematically rely on a virtualization layer
only to handle isolation—as is often the case elsewhere. Instead, we use the native features of the kernel and the OS to
isolate accounts. This system lets us provide you with high performance without compromising on security. Of course, we
use virtualization in some parts of the platform, but only when it's a deliberate design choice.

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExY21sb2FyY3BrZ3cxamI2OG4ydzhzbm1wY3YxdHpwZTAycWRsZWtvaCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o6Ztj8kicbFpujPGw/giphy.gif)

I hope that this article helped you better understand the differences between the hosting offers available to you. If
you don't know us yet, you should [give us a try](https://www.alwaysdata.com/en/register/) to see what a modern *PaaS*
offer should look like. Our goal, from the start, is still to give you the most comfortable environment possible to run
your applications!

---

[^1]: not the apples and oranges, I won't insult you like that—the new version of the website should be much clearer about this, but that's no reason to make you wait for the explanations
[^2]: which are computers, most of the time with large computing capacity
[^3]: I'll talk about the *serverless* paradigm in a future article, where we'll see that even this type of solution often involves—a server `¯\_(ツ)_/¯`
[^4]: here again, I'm preparing an article about the differences between virtualization, containerization, and isolation
[^5]: purists have probably already put my name on their blacklist after reading this. I hope that you forgive me for this shortcut: I try to keep my explanations short, and the difference between virtualization and containerization in a hosting context is beyond the scope of this article
[^6]: but gift wrapping matters, it's the promise of a lot of joy
