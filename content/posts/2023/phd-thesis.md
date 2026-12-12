---
title: "Internet-Scale Route Tracing Capture and Analysis"
date: "2023-06-12"
tags: ["research", "thesis", "phd"]
---

Researchers map the Internet by sending traceroute probes and writing down which routers answer along the way. My PhD thesis is about doing this for the whole Internet, and then making sense of the data. Two of its results appear only here. A router that sometimes doesn't answer can hide a whole network from a traceroute: 9.7 % of IPv4 and 17.5 % of IPv6 source–destination pairs between RIPE Atlas anchors had at least one traceroute with a missing AS hop. And across 6 billion Ark traceroutes from 2016 to 2021, paths did not get clearly shorter or cross fewer Tier 1 networks. The rest of the thesis is the Zeph & Iris, IP geolocation and MetaTrace work, each with its own post. I defended the thesis at Sorbonne Université on 12 June 2023.

![The thesis follows the data: collect, add metadata, analyse](/img/phd-thesis/pipeline.webp)

*The thesis follows the path of the data. Zeph picks which /24 networks each agent probes, and Iris runs the traceroutes from five machines (Chapter 3). Iris's results, and traceroutes from other platforms such as RIPE Atlas and Ark, go into MetaTrace, which adds metadata such as the location and the network of each address (Chapter 4 looks at how stable that location data is) and answers questions over billions of traceroutes (Chapter 5).*

<!--more-->

## Tracing the Internet at scale

Traceroute sends packets with an increasing time-to-live. Each router that drops one of them replies, and the source learns one hop of the route. Repeat this towards every routed /24 network, from several places, and you get a map of the Internet at the IP level. These maps feed research on connectivity, performance, security and neutrality, and other datasets such as AS relationships, alias resolution and IP geolocation.

Recent tools such as Yarrp, Diamond-Miner and FlashRoute can trace towards every routed IPv4 prefix from one machine at more than 100,000 packets per second. That makes it possible to take snapshots of the topology much more often. But it raises three questions, which are the three parts of the thesis:

- How do you collect this data from many vantage points, without wasting probes? (Chapter 3)
- Analysing it needs metadata such as IP geolocation. Can you trust that metadata over time? (Chapter 4)
- How do you analyse billions of traceroutes plus their metadata, without a cluster? (Chapter 5)

## Stars that hide whole networks

A star is a hop that did not answer. When a router sometimes answers and sometimes doesn't (for example because of ICMP rate limiting), the star can remove an entire AS from the AS path.

I compared consecutive RIPE Atlas anchor traceroutes, 15 minutes apart, and counted a missing AS hop only when the paths were otherwise identical, a RIPE RIS collector sat in an AS on the path before the star, and the collectors saw no BGP update for the destination. Even with these conservative rules, 9.7 % of IPv4 and 17.5 % of IPv6 source–destination pairs had at least one traceroute with a missing AS hop. The missing ASes range from Level 3 (20 % of the IPv4 cases) to small networks. Along the way, MetaTrace helped track down a bug in RIPE Atlas's anchor measurements, which RIPE has since fixed.

## Is the Internet getting flatter?

On 6 billion traceroutes from CAIDA's Ark prefix-probing dataset (2016 to 2021), I fitted a trend for each of the 9.7 million source–destination pairs measured every month over the period, instead of averaging over yearly snapshots.

For the pairs with a clear linear trend (correlation above 0.4: 847 thousand pairs for path length, 820 thousand for Tier 1 networks), there is no clear direction. For both AS path length and the number of Tier 1 networks crossed, about as many paths have a rising trend as a falling one. Paths to hypergiants are the most stable. The result covers only the paths Ark's monitors see, so flattening may still happen elsewhere.

I ran both studies with MetaTrace (Chapter 5).

## The rest of the thesis, in short

**Chapter 2** reviews the state of the art along the same path: traceroute tools and algorithms, measurement platforms, the metadata added to traceroutes (reverse DNS, geolocation, alias resolution, IP-to-PoP and IP-to-AS), and how the data is analysed. Our PAM 2020 tool [Limited Ltd.](/posts/2020/pam/), based on ICMP rate limiting, is among the alias resolution techniques it reviews.

**Chapter 3, Zeph and Iris**, is the [Zeph & Iris paper](/posts/2022/ccr/) (ACM SIGCOMM CCR, January 2022, with a French version at CoRes 2022), written with Kevin Vermeulen, Maxime Mouchet, Justin P. Rohrer, Olivier Fourmaux and Timur Friedman. Zeph learns, cycle after cycle, which /24 prefixes each agent should probe, and Iris runs the measurements. From five Google Cloud zones, over the same number of prefixes, they took 20 % less time than Ark and found more than 3 times the nodes and 10 times the links.

**Chapter 4, how stable is IP geolocation?**, is the [TMA 2021 paper](/posts/2021/tma/) and its [technical report](https://arxiv.org/abs/2107.03988), written with Kevin Vermeulen, Olivier Fourmaux, Timur Friedman and Robert Beverly. Of 58 papers that use MaxMind at nine conferences from 2016 to 2020, only 11 % give the date of the snapshot, yet up to 22 % of end-user addresses move more than 40 km between two snapshots less than three months apart. Geolocation work continued after the thesis, and I contributed to the [IMC 2023 replication paper](/posts/2023/imc-replication/).

**Chapter 5, MetaTrace**, later became the [MetaTrace poster at IMC 2023](/posts/2023/imc-poster/), with Omar Darwich, Maxime Mouchet and Kevin Vermeulen. It is a set of database design choices on ClickHouse. On every RIPE Atlas traceroute from 12 June 2022 (202 million traceroutes and 7.4 billion replies), it finds every traceroute through a given IP address in 1.09 seconds, 552 times faster than a multiprocess Rust program.

**Chapter 6, probing fast, but politely**, looks ahead. High-speed probing makes better maps, but it can load routers, trigger intrusion detection systems, and bias results when routers rate-limit their replies. I propose to call a ping or traceroute measurement *beneficent* if it minimises the rate-limit violations of the devices it probes. Each operator chooses its rate limit, and the rate limit can be measured. The chapter lays out the open problems: measuring the rate limit of millions of interfaces, telling rate-limiting losses from congestion or path changes, and scheduling traceroute probes when you don't know in advance which router will answer. This chapter was also published at CoRes 2023, and the work continued with Hugo Rimlinger in [Reconciling High Speed Probing with Ethical Probing](/posts/2023/conext/) at the CoNEXT 2023 Student Workshop.

## What's released

Iris, Zeph, MetaTrace and the evaluation code are open source in the [dioptra-io GitHub organization](https://github.com/dioptra-io), and at the time of the thesis Iris also ran as a production service, offering regular topology data and the ability to run your own measurements to the research community.

---

**Matthieu Gouel**

PhD thesis, Sorbonne Université, defended on June 12, 2023. Supervised by Olivier Fourmaux and Timur Friedman. Jury: Clémence Magnien (president), Chadi Barakat and Cristel Pelsser (reviewers), Jordan Augé (examiner).

Thesis on HAL: https://theses.hal.science/tel-04164622

Thesis in Open Access: https://theses.hal.science/tel-04164622v1/file/GOUEL_Matthieu_these_2023.pdf

## How to cite

```bibtex
@phdthesis{gouel:tel-04164622,
  title = {Internet-Scale Route Tracing Capture and Analysis},
  author = {Gouel, Matthieu},
  url = {https://theses.hal.science/tel-04164622},
  number = {2023SORUS160},
  school = {Sorbonne Universit{\'e}},
  year = {2023},
  month = jun,
  doi = {10.70675/4f934bcdz4790z4754z9199z975e32ca7a23},
  hal_id = {tel-04164622},
}
```
