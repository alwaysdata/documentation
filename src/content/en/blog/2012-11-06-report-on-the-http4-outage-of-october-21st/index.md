---
title: "Report on the http4 outage of October 21"
description: "Incident postmortem"
date: 2012-11-06
authors: ["Cyril Baÿ"]
---

On Sunday, October 21, the http4 server was unavailable from 1:02 AM to 10:17 AM (UTC+2). This article looks back at
this unusually long outage: what happened in detail, what we will do so that it doesn't happen again, and a
clarification about redundancy.

## What happened

On Saturday, at 4:51 PM, we found the http4 server completely frozen. We restarted it, and then monitored the
situation—the logs gave no clue. A freeze can come from a hardware or a software problem; at that point, we couldn't be
sure of the cause.

At 10:01 PM, the problem occurred again. This time, the logs let us identify the cause with certainty: hardware (a
failing motherboard). So we scheduled the replacement of the motherboard with our provider for early in the night, at
1:00 AM.

At 1:02 AM, the server was taken offline to replace the motherboard. Usually, this kind of operation takes less than 30
minutes.

After the motherboard replacement, the server didn't boot. All of the RAM was replaced, which fixed this problem. Second
anomaly: the network card (Intel 10Gb) displayed the following in a loop:

```log
ixgbe 0000:04:00.0: eth0: Reset adapter
ixgbe 0000:04:00.0: eth0: detected SFP+: 0
```

The rest of the system worked well, and the kernel behaved normally. So the technician tried to identify the cause of
the problem. Among other things, the technician:

- checked the cabling;
- checked the switch configuration;
- replaced the network card with an identical model;
- put the old network card back;
- put the old motherboard back;
- put the new motherboard back;
- updated the BIOS of the motherboard;
- updated the firmware of the network card.

None of this worked. The technician then decided to set up a new server with an identical configuration as an
emergency measure, and to insert the disks of our server into it. This didn't fix the problem either.

One important detail: only our own Linux kernel (the one that we compile and maintain, with our own configuration) had
the bug. The standard kernel of our provider worked correctly, which seems to rule out a hardware or cabling problem.
However, our kernel had worked perfectly on this server until then, which makes the outage even more mysterious.

Finally, shortly before 10:00 AM, a senior technician found a slightly different network card model (still an Intel
10Gb), which finally fixed the problem.

## Reduce the risks in the future

The original problem—the network card that suddenly stops working—remains a mystery. It could come from a
particularly erratic bug in the kernel driver, for example. You can't protect yourself against this kind of anomaly,
which is fortunately very rare.

However, this is the first time in 6 years that we have faced a server outage this serious. We can draw several
conclusions from it.

### Prefer servers from the most common ranges

Our provider (OVH, in this case) offers servers in different ranges. The http4 server, from early 2010, belongs to the
top range, which has even more protections than more standard servers (for example, a dual power supply or 10 Gb/s
network connections).

From experience (we have servers from all ranges), we see that:

- the theoretically higher hardware reliability of high-end servers isn't significantly different from the reliability
  of other ranges;
- the fleet of high-end servers of our provider is much smaller than the fleet of other servers. As a result, and
  according to our subjective and limited experience:
  - these servers seem more likely to be affected by some types of "rare" bugs (hardware, routing): the more users a
    piece of equipment has, the faster its bugs are detected and fixed;
  - (level 1) technicians deal with these servers less often, so they have less experience with them overall. This
    experience is valuable when an urgent problem occurs;
  - the chance that a ready-to-use replacement server is available is lower.

All things considered, the reliability of high-end servers tends to be lower than the reliability of other ranges,
paradoxically. So we will gradually stop using these servers (on shared hosting, http4 and http6 are affected).

*If http4 had been on a standard-range server, the mysterious network card bug might have been discovered and fixed
before it affected us. Also, backup servers would probably have been available faster.*

### Make sure that our servers can boot with the kernel of our provider

Our provider lets you use its own precompiled Linux kernels. We don't use them for many reasons, including the
impossibility of choosing the version, applying patches, or changing the configuration.

Because of these limitations, we won't start to use the standard kernels of our provider. However, in an emergency, we
should at least be able to boot our servers with them, if only to help with debugging.

In practice, the changes to the configuration of our servers are minimal.

*If we had been able to boot http4 on the kernel of our provider, the server would have been available again much
faster, even if some nonessential features had been disabled.*

### Access data quickly in rescue mode

When a problem occurs, you can boot the servers in rescue mode (boot through TFTP or NFS). The system then doesn't use
the hard disks at all, which in theory guarantees that rescue mode is available even when a configuration problem
occurs.

We will now have our own backup server (*spare*). If a serious hardware or software problem can't be fixed quickly, we
can then boot the affected server in rescue mode, and then export its data partition to the backup server. The backup
server then takes over from the failed server, which we can debug calmly afterward. We successfully simulated this
switchover in the last few days.

### Level 2 technicians, 24/7

Currently, level 2 technicians aren't always present every night. In this case, the outage happened on a Sunday, and
the level 2 technicians didn't arrive before 10:00 AM. Our provider told us that it is working on this point and is
currently hiring many people, with the goal of having level 2 technicians 24/7.

## What about redundancy?

Until recently, our servers had redundancy in Ireland, with [DRBD](http://www.drbd.org/) technology. This real-time
redundancy, set up since the start of alwaysdata, aimed to work around serious failures (hardware, network) that could
last a long time, by switching over to the backup datacenter. Why didn't this switchover happen?

After several years with this redundancy, we gradually started to disable it on some servers, for the following
reasons:

- the stability isn't good enough. DRBD caused hangs and crashes on the primary server too often, despite frequent
  updates. The [changelog](http://git.drbd.org/?p=drbd-8.4.git;a=blob;f=ChangeLog;hb=HEAD) shows that each new version
  fixes fairly serious bugs. We use DRBD in a WAN mode that isn't the most common one, which could explain the relative
  instability;
- in 6 years, we had never had an exceptional outage that justified a switchover to the backup datacenter (the http4
  outage is the very first one). This is good news: it means that the stability of our main provider is very good;
- redundancy has a cost:
  - (fairly low) on the IO performance of the servers,
  - (significant) on the complexity of our architecture,
  - (low) financial;
- the fewer chances you have to switch over to the secondary datacenter in real conditions, the higher the risk that
  something goes wrong on the day you must do it, despite simulations.

The conclusion is clear: redundancy never helped us, but it caused outages several times. This is undoubtedly a
paradox: redundancy lowered the average availability.

However, you can wonder why we didn't use redundancy during smaller outages (30 minutes or more):

- first, small outages with a hardware or network cause (the only ones that a switchover could eliminate) are very
  rare. Of the 64 outages listed since we have had our [service status page](https://status.alwaysdata.com), only 3
  lasted more than 30 minutes and could have been eligible for a switchover to the secondary server;
- the switchover isn't instant: the secondary server must take over, and above all, the DNS records must be updated. In
  practice, for HTTP, it takes about 30 minutes for most new connections to reach the new IP address;
- as a result of the previous point, the switchover can be counterproductive. If you decide to switch over after a
  30-minute outage, but the outage is fixed 5 minutes later, then you must switch back to the primary server. In the
  end, it would have been better to do nothing. And most outages that last more than 30 minutes last less than 60
  minutes;
- the switchover has a risk of split-brain if you can't make sure that the primary machine is out of service. This
  makes the switchover fairly risky during a network outage, for example.

In the end, even if the http4 outage justified a switchover (long outage, server out of service), we stand by our
decision to stop redundancy.

We made one mistake, though: we should have publicly announced the end of this redundancy, even if it was partial (some
servers still have redundancy enabled now). This is now done.

### Other forms of redundancy in the future?

Although we stop redundancy through DRBD now, we might move toward other forms of redundancy in the future—for example,
database replication or systematic file system synchronization. However, the goal wouldn't only be to improve
availability, but also to offer other benefits, for example in terms of performance.

Note that the removal of real-time redundancy has nothing to do with backups, which we still make daily and keep for 30
days.

## Conclusion

We apologize to our customers for this exceptional outage. Affected customers can open a ticket to request a full
refund for the month of October, as our [terms and conditions](https://www.alwaysdata.com/en/terms-and-legal/) state.

We remain committed to providing the best possible availability, even on a shared environment. This is a daily
challenge, given the great flexibility that we offer (for example, you can open an account without paying, and run any
process on your account).

Promising that there will never be a major outage again would be unrealistic: nobody can guarantee that. What we
promise is full transparency, [during the incident](https://status.alwaysdata.com/operation/64/detail/) and after, with
concrete measures to prevent it from happening again. And answers to your questions, if you have any.
