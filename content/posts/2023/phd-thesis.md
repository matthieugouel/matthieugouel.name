---
title: "Internet-Scale Route Tracing Capture and Analysis"
date: "2023-06-12"
tags: ["research", "thesis", "phd"]
---

Researchers map the Internet by sending traceroute probes and writing down which routers answer along the way. My PhD thesis is about doing this for the whole Internet, and then making sense of the data. With a platform called Iris and a learning algorithm called Zeph, we traced every load-balanced path from five machines and found 3 times more router addresses and 10 times more links than CAIDA's Ark for the same destinations, in less time. I also show that a widely used IP geolocation database can move up to 22 % of addresses by more than 40 km within three months, and I built MetaTrace to query billions of traceroutes on a single server. I defended the thesis at Sorbonne Université on 12 June 2023.

![The thesis follows the data: collect, add metadata, analyse](/img/phd-thesis/pipeline.webp)

*The thesis follows the path of the data. Zeph picks which /24 networks each agent probes, and Iris runs the traceroutes from five machines (Chapter 3). Iris's results, and traceroutes from other platforms such as RIPE Atlas and Ark, go into MetaTrace, which adds metadata such as the location and the network of each address (Chapter 4 looks at how stable that location data is) and answers questions over billions of traceroutes (Chapter 5).*

<!--more-->

## Tracing the Internet at scale

Traceroute sends packets with an increasing time-to-live. Each router that drops one of them replies, and the source learns one hop of the route. Repeat this towards every routed /24 network, from several places, and you get a map of the Internet at the IP level. These maps feed research on connectivity, performance, security and neutrality, and other datasets such as AS relationships, alias resolution and IP geolocation.

Recent tools such as Yarrp, Diamond-Miner and FlashRoute can trace towards every routed IPv4 prefix from one machine at more than 100,000 packets per second. That makes it possible to take snapshots of the topology much more often. But it raises three questions, which are the three parts of the thesis:

- How do you collect this data from many vantage points, without wasting probes? (Chapter 3)
- Analysing it needs metadata such as IP geolocation. Can you trust that metadata over time? (Chapter 4)
- How do you analyse billions of traceroutes plus their metadata, without a cluster? (Chapter 5)

Chapter 2 reviews the state of the art along the same path: traceroute tools and algorithms, measurement platforms, the metadata added to traceroutes (reverse DNS, geolocation, alias resolution, IP-to-PoP and IP-to-AS), and how the data is analysed. Our PAM 2020 tool [Limited Ltd.](/posts/2020/pam/), based on ICMP rate limiting, is among the alias resolution techniques it reviews.

## Chapter 3: Zeph and Iris

This chapter is the [Zeph & Iris paper](/posts/2022/ccr/) (ACM SIGCOMM CCR, January 2022, with a French version at CoRes 2022), written with Kevin Vermeulen, Maxime Mouchet, Justin P. Rohrer, Olivier Fourmaux and Timur Friedman.

![The IP-level graph of the Internet measured with Iris](/img/20220301CCR.png)

*Representation of the IP-level graph of the Internet measured with Iris (credits to [June Mouchet](https://june.bzh/)).*

**Zeph** decides which /24 prefixes each agent should probe. It works in cycles, and treats this as a reinforcement learning problem. Up to 90 % of an agent's budget can go to *exploitation*: re-probing the prefixes where the agent found the most links in the previous cycle, sorted with a greedy set-cover heuristic so that redundant directives are dropped. At least 10 % (ε = 0.1) is kept for *exploration*: random prefixes, which may also be probed by other agents. In practice, once redundant directives were dropped, exploitation used only about 10 % of the budget, yet it made 95 % of the node and 90 % of the link discoveries (in the 25 % budget run, Section 3.6.4). Ark, by contrast, splits the prefixes at random so that each one is probed by exactly one agent.

**Iris** is the platform that runs the measurements. A client sends a request to its REST API, workers drive the agents, results go through object storage into a ClickHouse database, and everything runs in Docker containers built from free software. It was designed to survive agents crashing or disappearing in the middle of measurements that last for days. It runs Diamond-Miner, Yarrp and ping, over IPv4 and IPv6.

We ran the evaluation from five Google Cloud zones (Hong Kong, Tokyo, Singapore, Zurich and São Paulo), each agent probing at 100,000 packets per second.

- **Learning helps.** With each agent probing 2.4 million of the 11.9 million routed /24 prefixes per cycle, with single-path traces, after ten cycles Zeph finds 18 % more nodes and 42 % more links than Ark's random split. Exploration alone does worse than Ark's split, so the gain comes from combining it with exploitation.
- **Learning also works with multipath tracing.** With Diamond-Miner and the same 2.4 million prefixes per agent and per cycle (out of 12 million), the number of nodes grows by 57 % and the number of links by 90 % between cycle 1 and cycle 10.
- **Half the probes are enough** (single-path Yarrp runs, with each agent probing 10 % to 100 % of the prefixes). Probing only 50 % of the prefixes from each agent still finds 98 % of the nodes and 95 % of the links of the exhaustive run, and ten cycles take 7.4 hours instead of 12.5.

![Zeph and Iris compared with Ark](/img/phd-thesis/zeph-vs-ark.png)

*Table 3.1: the tenth Zeph cycle against one Ark cycle over the same number of prefixes (12 million), and against Ark sending the same 12 billion probes.*

Over the same number of prefixes, Zeph and Iris take 20 % less time than Ark and find more than 3 times the nodes and 10 times the links. To send as many probes, Ark needs 45 days instead of 15 hours. It then finds 10 % more nodes, but still about half as many links.

## Chapter 4: how stable is IP geolocation?

This chapter is the [TMA 2021 paper](/posts/2021/tma/) and its [technical report](https://arxiv.org/abs/2107.03988), written with Kevin Vermeulen, Olivier Fourmaux, Timur Friedman and Robert Beverly.

To put traceroutes on a map, researchers look up addresses in a geolocation database, and MaxMind is by far the most cited one (Table 4.1). We found 58 papers that use it at nine systems, security and networking conferences from 2016 to 2020. Most of them (86 %) use it to obtain their results, but only 11 % give the date of the snapshot.

We collected 214 snapshots of the free version of MaxMind (GeoLite) from 2010 to 2019 and compared them, for three kinds of addresses: end users (from M-Lab), servers from top lists, and router interfaces (from CAIDA's ITDK and Diamond-Miner data). For the median pair of snapshots less than three months apart, 15 % of end-user addresses move more than 40 km, and up to 22 % for the worst pair.

![Coverage and location changes between MaxMind snapshots](/img/phd-thesis/geolocation-snapshots.png)

*Section 4.6.3, comparing 2019 snapshots. Left: the largest share of addresses that have a city in one snapshot but not in the other. Right: the share of addresses that move by more than 40 km, for the median pair of snapshots more than six months apart.*

Even two snapshots less than three months apart can differ in city coverage by up to 6 %, 11 % and 20 % for end users, servers and routers. For the median pair of snapshots more than six months apart, 28 % of end-user addresses move more than 40 km (roughly the size of a metropolitan area). Moves of more than 1,000 km are rare: less than 5 % of addresses.

Does it change published results? We reran the router geolocation accuracy study of Gharaibeh et al. (IMC 2017) with snapshots from the period when their ground truth was valid. With the snapshot closest to theirs we get results very close to theirs (46 % against about 47 % of routers within 40 km). In our reproduction the median error is 167 km. With other snapshots the median drops to between 40 and 57 km, and the snapshot that changes it most was taken only two months later. With medians of 40 to 57 km, the other free snapshots come close to the paid version they measured (30 to 40 km), so their conclusion that the paid version is more accurate may depend on the snapshot.

The chapter recommends looking up addresses at the time you measure them, publishing the snapshot date, and checking how sensitive your results are to the snapshot you picked. Geolocation work continued after the thesis, and I contributed to the [IMC 2023 replication paper](/posts/2023/imc-replication/).

## Chapter 5: MetaTrace

The MetaTrace part of this chapter later became the [MetaTrace poster at IMC 2023](/posts/2023/imc-poster/), with Omar Darwich, Maxime Mouchet and Kevin Vermeulen.

Platforms publish traceroutes in JSON, warts or CSV, and everyone writes their own scripts to read them. That is fine for thousands of traceroutes, not for billions. MetaTrace is a set of database design choices, implemented on ClickHouse:

- **One row per reply**, in a column-oriented table, so a query only reads the columns it filters on.
- **Sorted by (source, destination, time)**, which compresses well and lets aggregate queries stream one source–destination pair at a time.
- **One auxiliary table per field used in filters** (reply address, ASN, country...), sorted by that field, so that "every traceroute through AS X" is a fast lookup.
- **Metadata as just another column**, computed from IP-prefix dictionaries that can be swapped (for example to a better IP-to-AS mapping) without rewriting the main table.

I tested it on every RIPE Atlas traceroute from 12 June 2022: 202 million traceroutes and 7.4 billion replies, on 16 threads of one server.

![Query time for a predicate query](/img/phd-thesis/metatrace-query.png)

*Table 5.2: time to find every traceroute through a given IP address, in that day of RIPE Atlas data. BigQuery is shown for reference only, not as a like-for-like comparison.*

MetaTrace answers this query in 1.09 seconds, 552 times faster than a multiprocess Rust program and 3.4 times faster than the same database without auxiliary tables, while using less than 60 MB of memory. Computing the mean RTT of every source–destination pair takes 11 seconds. The data takes 52 GB with three auxiliary tables, against 77 GB for the compressed JSON (the later poster, measured against a slightly different JSON baseline, reports about 25 % less). Loading the data takes one hour, which is worth it when a study needs dozens of queries, as the one below did.

I then used it for two studies.

**Stars that hide whole networks.** A star is a hop that did not answer. When a router sometimes answers and sometimes doesn't (for example because of ICMP rate limiting), the star can remove an entire AS from the AS path. I compared consecutive RIPE Atlas anchor traceroutes, 15 minutes apart, and counted a missing AS hop only when the paths were otherwise identical, a RIPE RIS collector sat in an AS on the path before the star, and the collectors saw no BGP update for the destination. Even with these conservative rules, 9.7 % of IPv4 and 17.5 % of IPv6 source–destination pairs had at least one traceroute with a missing AS hop. The missing ASes range from Level 3 (20 % of the IPv4 cases) to small networks. Along the way, MetaTrace helped track down a bug in RIPE Atlas's anchor measurements, which RIPE has since fixed.

**Is the Internet getting flatter?** On 6 billion traceroutes from CAIDA's Ark prefix-probing dataset (2016 to 2021), I fitted a trend for each of the 9.7 million source–destination pairs measured every month over the period, instead of averaging over yearly snapshots. For the pairs with a clear linear trend (correlation above 0.4: 847 thousand pairs for path length, 820 thousand for Tier 1 networks), there is no clear direction: for both AS path length and the number of Tier 1 networks crossed, about as many paths have a rising trend as a falling one. Paths to hypergiants are the most stable. The result covers only the paths Ark's monitors see, so flattening may still happen elsewhere.

## Chapter 6: probing fast, but politely

The conclusion looks ahead. High-speed probing makes better maps, but it can load routers, trigger intrusion detection systems, and bias results when routers rate-limit their replies. I propose to call a ping or traceroute measurement *beneficent* if it minimises the rate-limit violations of the devices it probes. Each operator chooses its rate limit, and the rate limit can be measured. The chapter lays out the open problems: measuring the rate limit of millions of interfaces, telling rate-limiting losses from congestion or path changes, and scheduling traceroute probes when you don't know in advance which router will answer. This chapter was also published at CoRes 2023, and the work continued with Hugo Rimlinger in [Reconciling High Speed Probing with Ethical Probing](/posts/2023/conext/) at the CoNEXT 2023 Student Workshop.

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
