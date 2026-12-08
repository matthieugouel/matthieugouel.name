---
title: "Announcing nxthdr: A Non-Profit Platform for Internet Research and Education"
date: "2025-09-30"
tags: ["project", "NXTHDR"]
---

For the past year and a half, I have been building a small network for Internet research in my spare time. It is called [nxthdr](https://nxthdr.dev), and today it became an official French non-profit, an *association loi 1901*. nxthdr has its own autonomous system, connects to Internet exchange points in Europe, and runs probing servers from which you can send your own measurement packets and see the BGP routes at the same place. It does not try to replace RIPE Atlas or CAIDA Ark. It fills a few gaps they leave, and gives students an easy way in. All the data is in the public domain and all the code is open source.

![How the nxthdr platform fits together](/img/nxthdr/platform.webp)

*AS215011, the nxthdr network, announces one IPv6 prefix from its servers at Internet exchange points and another from its probing servers. A probing server sends the probes you define and gets the replies. With the shared anycast prefix, a reply can land on another server than the one that sent the probe. Probe replies, BGP updates and traffic samples all go into public datasets.*

<!--more-->

## Why another measurement platform?

When you study how the Internet works in practice, you usually need either (1) to run active or passive measurements, or (2) to run routing experiments.

**Passive** measurements observe what is already there. A key one is monitoring BGP announcements, and well-established platforms already do it: [RIPE RIS](https://www.ripe.net/analyse/internet-measurements/routing-information-service-ris/) and [RouteViews](https://www.routeviews.org/). **Active** measurements send packets of your own, and there are platforms for that too: [RIPE Atlas](https://atlas.ripe.net/) and [CAIDA Ark](https://www.caida.org/projects/ark/). Others, such as [MLab](https://measurementlab.net/), don't let you run measurements but publish open datasets for the community. So why build another one?

First, the active platforms are not always easy to get into. Ark provides data, but it is meant for long-term analysis, not real time. You can run your own measurements, but only after a manual onboarding and approval. Atlas gives you fresh and historical data and even a self-service interface, but measurements cost credits, and you earn credits by hosting an Atlas probe.

For newcomers, such as PhD or university students, that is a barrier to entry. And even with credits or access, a few limits remain:

- **The tools are standard ones**, mostly ping and traceroute. Testing a new measurement tool at scale is hard without special access or a partnership.
- **There is no BGP data at the probe.** That makes it hard, or impossible, to properly match a measurement with the BGP announcements seen by RIS or RouteViews.
- **Anycast measurements are basically impossible**, because the probes sit in many different networks and the platform does not control the source prefixes. It's a niche use case, but still.

## And for routing experiments?

Announcing a prefix to the Internet is not particularly hard, but it takes resources and time. You need an IP prefix, an autonomous system (AS) that holds it, and routers connected to the Internet to announce it from.

That's why many papers on routing rely on testbeds or simulations, and why students often learn BGP with GNS3, Mininet or Packet Tracer on their laptops.

There is at least one platform, [PEERING](https://peering.ee.columbia.edu/), that lets researchers announce prefixes to the Internet. But it is not self-service. And since it is not a measurement platform, running active measurements in sync with a routing experiment means carefully coordinating outside tools like Atlas or Ark.

![What existing platforms offer, and the gaps nxthdr targets](/img/nxthdr/comparison.png)

*What each platform offers on the points above. nxthdr covers the gaps but is far smaller: one AS, two probing locations, IPv6 only. The numbers of ASes for Atlas and Ark, and the 10,000-probe daily quota, come from the [comparison page](https://docs.nxthdr.dev/docs/reference/comparison/) of the nxthdr documentation.*

## What nxthdr is

Building a platform with thousands of probes around the world, like Atlas or Ark, is a huge job. So is getting into dozens of IXPs and finding IPv4 prefixes for large peering experiments. nxthdr is **not** meant to compete with these platforms on what they already do well. It aims at the specific gaps above, and at giving students a simple place to start.

We operate our own AS, [AS215011](https://www.peeringdb.com/net/36080), and several IPv6 prefixes. We have access to several IXPs in Europe (NL-IX, LocIX and FogIXP). Our servers there announce `2a06:de00:50::/44`, which we use for peering and experiments, and also to reach the nxthdr services themselves.

We also run probing servers in two countries for now, one in Paris and one in Atlanta. We control their source prefixes, and each one collects the BGP announcements it receives. They announce prefixes taken from `2a0e:97c0:8a0::/44`: one /48 unique to each server (unicast) and one /48 shared by all of them (anycast).

![How a probe's source address is built](/img/nxthdr/source-addresses.png)

*Every user gets a 32-bit ID, which is placed after a server's /48. That gives each user their own /80 on every server, with the last 48 bits free to use, for example to encode which server sent a probe in an anycast experiment.*

The probing servers run [saimiris](https://github.com/nxthdr/saimiris), our open-source probing agent. Instead of choosing between ping and traceroute, you write each probe yourself, with its target, ports, TTL and protocol (ICMP or UDP). Each user can send up to 10,000 probes a day.

On top of this infrastructure, which keeps growing, we are building self-service tools for customizable active and passive measurements and routing experiments:

- **Tools to build your own probing tools and experiments.**
- **Dashboards** to explore the measurement, BGP and traffic datasets.
- **Notebooks, tutorials and documentation** to help you learn and explore Internet research.

Routing experiments are not self-service yet. For now, if you want to run one, [get in touch](https://docs.nxthdr.dev/docs/reference/contact/).

## What it can't do (yet)

nxthdr is small and I want to be upfront about it. Our AS only announces IPv6 prefixes, so measurements are IPv6 only. There are two probing locations and a single source AS. Probes can be ICMP or UDP, not TCP. And measurement data is kept for 7 days. The [documentation](https://docs.nxthdr.dev) lists these limits, and they are the first things we want to work on.

## Three rules

**Open data.** All datasets are released into the public domain under the [PDDL license](https://opendatacommons.org/licenses/pddl/), with no restrictions, no delay and no authentication required.

**Open source.** Every application and every piece of infrastructure is open source. You can use them, contribute to them, or run your own instance.

**Radically transparent.** Our monitoring, roadmap and finances are public.

## Why a non-profit?

The future of the project depends on raising money to keep the infrastructure running and to grow it. Until now, the goal was to build a proof of concept and to support at least one research project and one university course.

Next, we want to join more IXPs and add more probing servers, so that more research projects, students and enthusiasts can use the platform.

If you'd like to support nxthdr, please write to [admin@nxthdr.dev](mailto:admin@nxthdr.dev).

## How to Cite

All nxthdr data is in the public domain, so citing it is not required. However, if you use the platform or its data in your research, we encourage you to acknowledge it for transparency and reproducibility:

```bibtex
@misc{nxthdr2024,
  title        = {{nxthdr}: An Open Platform for Internet Research},
  author       = {Matthieu Gouel},
  year         = {2024},
  howpublished = {\url{https://nxthdr.dev}},
  note         = {An open platform for Internet peering, measurements, and research collaboration},
}
```

More details, including a suggested acknowledgment text, are on the [How to Cite Us](https://docs.nxthdr.dev/docs/reference/citation/) page of the documentation.

---

**Update (December 2026):** the experiments of our CCS 2026 paper on [stealth BGP hijacks at IXP route servers](/posts/2026/ccs/) were run with nxthdr.
