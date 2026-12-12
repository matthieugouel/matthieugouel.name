---
title: "Can five machines map the internet in 15 hours?"
date: "2022-01-01"
tags: ["research", "paper", "ccr2022", "cores2022"]
---

To map the internet, you trace the routes that packets take from a few machines to every block of addresses. Tracing from more places finds more of the map, but much of the work gets repeated. Zeph is an algorithm that learns, cycle after cycle, which destinations each machine should trace, and Iris is the open-source platform that runs the traces. From five cloud machines tracing every load-balanced path, Zeph found, in its tenth 15-hour cycle, 3.3 million router addresses and 19.9 million links between them, about three times as many addresses and ten times as many links as one cycle of CAIDA's Ark platform over the same number of /24 prefixes (12 million). When both trace single paths from the same machines, Zeph finds 18 % more nodes and 42 % more links than Ark's way of splitting the work. The paper was published in ACM SIGCOMM Computer Communication Review in January 2022.

![How Zeph builds the next cycle of probing](/img/ccr-zeph-iris/zeph-loop.webp)

*A toy version of one Zeph cycle. Each agent traces routes towards as many /24 prefixes as its budget allows. Zeph keeps a small set of prefixes that together still cover every link found (greedy set cover, blue) and drops the rest. The freed budget goes to new random prefixes (orange), which two agents may share. In the paper's 25 % budget run, the kept prefixes filled only about 10 % of the budget (Sec. 6.4.1). Then Iris runs cycle 2, and its results decide cycle 3.*

<!--more-->

## Why trace from several places?

A route trace (traceroute) sends probes with increasing TTL towards a destination, and routers on the way usually answer with an ICMP Time Exceeded message. Stitch the answers together and you get the router addresses on the path (the **nodes**) and the hops between consecutive addresses (the **links**). Recent tools like Yarrp, Diamond-Miner and FlashRoute can trace towards every routed /24 prefix of the IPv4 internet from a single machine at more than 100,000 packets per second. Going that fast keeps the map from going stale as routes change.

Few machines can probe that fast. RIPE Atlas has more than 10,000 agents and Ark more than 110, but they are limited by their hardware or by operator policy. And probing from more vantage points does find more of the topology. So the question is how to split the work: which /24 prefixes should each agent trace, given that agents have different probing budgets and come and go?

Ark's answer is to spread the /24 prefixes uniformly at random over its agents, each prefix going to exactly one agent. We call that *constrained random allocation*.

## How Zeph picks prefixes

Most routing in the internet is fairly stable, so what an agent found last cycle is a good guide to what it will find next cycle. But routes do change, so some probing has to keep trying new things. That is the classic trade-off of reinforcement learning, and Zeph handles it in two steps at the start of every cycle:

- **Exploitation.** Zeph takes the results of the previous cycle, for the agents that are still available. Many links were found by several agents, or several times by the same one. Zeph ranks each agent's prefixes by how much they added to link discovery, using the Disk-Friendly Greedy algorithm of Cormode et al. (a fast approximation of greedy set cover for large datasets), and keeps a small set of prefixes that together still cover the links of the previous cycle. Prefixes that add little or nothing to that cover are dropped.
- **Exploration.** The rest of each agent's budget goes to random prefixes taken from all the routed /24 prefixes seen in Route Views. A fraction ε of every budget is always kept for exploration (ε = 0.1 in the experiments). Unlike in Ark, the same prefix can go to several agents, which we call *unconstrained random allocation*.

An agent that joins gets a full set of exploration prefixes. An agent that leaves simply drops out of the next cycle. Zeph only counts ICMP Time Exceeded replies, since the goal is to map routers, not end hosts. A link with an unanswered hop on one side, (a, null) or (null, b), also counts as a link.

## Iris, the platform underneath

Zeph does not send packets itself. It asks Iris to, through a REST API. Iris was built to run any measurement that needs agents spread around the world. At publication it offered Diamond-Miner, Yarrp and Ping, and it worked with IPv4 and IPv6.

![Iris architecture](/img/ccr-zeph-iris/iris-architecture.png)

*Iris, redrawn from Fig. 1 of the paper. Arrows start at the component that opens the connection. Every component runs in its own Docker container. The monitoring stack (Prometheus, Loki, Grafana) and its log and metric flows are omitted.*

A request goes from the API to the Redis message broker, which hands it to a free worker. The worker records the parameters in ClickHouse and asks the agents to probe. Each agent uploads its results to MinIO (an open-source S3 equivalent), and the worker pulls them from there into the database.

Zeph runs for days, so Iris has to survive failures. A crashed container restarts on its own and reads its state back from Redis. When an agent disconnects, Redis tells the workers, which stop waiting for it until it reconnects. If a worker fails, a new one picks up the measurement where it left off. On the data side, ClickHouse has held tables of up to 5 billion rows, and MinIO has handled result files of hundreds of gigabytes with Zeph. Everything is free and open-source software.

## Does the learning help?

We ran all experiments from five agents on the EdgeNet platform, hosted in Google Cloud zones in Hong Kong, Tokyo, Singapore, Zurich and São Paulo.

The first experiment compares allocation strategies on equal terms. Four strategies ran side by side for 10 cycles (Zeph, exploitation with Ark-style constrained random exploration, and constrained and unconstrained random allocation alone) in August 2021, from the same agents, each agent tracing single paths with Yarrp towards 2.4 million of the 11.9 million routed /24 prefixes per cycle, at 100,000 packets per second. A cycle took about 15 minutes.

After ten cycles, Zeph found **18 % more nodes and 42 % more links** than Ark's constrained random allocation. Exploration alone was not enough. Unconstrained random allocation on its own did worse than the constrained one, which found 12 % more nodes and 6 % more links at every cycle. Zeph's gain comes from combining exploitation with unconstrained exploration.

## A map in 15 hours

In the second experiment, Zeph and Iris ran at full capacity. From 22 to 28 January 2022, Zeph ran 10 cycles of multipath route traces with Diamond-Miner, which also finds the paths that load balancers split traffic over. Each agent got a budget of 2.4 million of the 12 million routed /24 prefixes from Route Views per cycle, probed at 100,000 packets per second. A cycle took 10 hours 12 minutes at cycle 1 and about 15 hours 15 minutes at cycle 10.

From cycle 1 to cycle 10, the number of nodes found per cycle grew by 57 % (1.2 million more) and the number of links by 90 % (9.4 million more). One agent crashed during cycle 4, which cut the links found in that cycle, but Zeph adapted and discoveries went up again in cycle 5.

![IP-level graph of the internet measured with Iris](/img/20220301CCR.png)

*Representation of the IP-level graph of the internet measured with Iris (credits to [June Mouchet](https://june.bzh/)).*

We then compared the tenth cycle with CAIDA's public Ark dataset (Table 1 in the paper):

![Zeph and Iris against Ark](/img/ccr-zeph-iris/zeph-vs-ark.png)

*Nodes and links found by the tenth Zeph cycle, by an Ark cycle over the same number of prefixes (12 million), and by Ark data covering the same 12 billion probes.*

Over the same number of prefixes, Zeph and Iris took 20 % less time than Ark (15 h 15 against 19 h 12) and found 3,288,325 nodes and 19,890,422 links, against 1,009,738 and 2,087,903. To send as many probes as Zeph, Ark needs 45 days. It then finds 10 % more nodes than one Zeph cycle, but about half the links.

## Smaller probing budgets

Next, we asked how much each agent can cut its budget before losing much of the map. In August 2021 we ran Zeph for 10 cycles with each agent probing 10 %, 25 %, 50 % or 75 % of the routed /24 prefixes, plus an exhaustive run in which every agent probed all of them (single-path Yarrp, 100,000 packets per second).

![Discoveries for different probing budgets](/img/ccr-zeph-iris/probing-budget.png)

*Nodes and links found by Zeph after 10 cycles, as a share of what the exhaustive run finds, and the time those 10 cycles took (Sec. 6.3.2). The paper gives no numbers for the 75 % run.*

With half the prefixes, Zeph found 98 % of the nodes and 95 % of the links of the exhaustive run, in 7.4 hours for 10 cycles instead of 12.5. Even with 10 % of the prefixes, it kept 87 % of the nodes and 71 % of the links.

## What does exploitation keep?

In the 25 % run, the prefixes that exploitation kept found more each cycle, from 739k nodes in cycle 2 to 921k in cycle 10 (+25 %), and from 1.2M to 1.9M links (+48 %). Exploitation accounted for 95 % of the nodes and 90 % of the links found.

We were surprised by how little budget it needed. Exploitation was allowed up to 90 % of each budget, but the prefixes it kept filled only about 10 %. We read this as a sign of how redundant internet paths are, and left finding the best value of ε for future work.

## Limits

- **Five vantage points, all in one cloud.** Every result comes from five Google Cloud agents. They used the standard network tier, which hands packets to the public internet as early as possible rather than carrying them on Google's own network.
- **The Ark comparison is between two different systems.** Zeph traced multipath routes from 5 agents, while Ark traces single paths from more than 110 vantage points. The single-path experiment, run from the same agents, is the one that isolates the allocation strategy.
- **One run per experiment.** Each experiment is a single 10-cycle run. The paper reports no repetitions and no variance.
- **IPv4 only.** Iris already supports IPv6, but extending Zeph to IPv6 is future work.

## Code and data

All the code is open source, and the results in the paper can be reproduced on commercial cloud instances with the Jupyter notebooks in the evaluation repository. At publication, Iris also ran as a production service, offering regular Zeph topology data to the research community and the ability to run your own measurements.

---

Paper: *Zeph & Iris map the internet: A resilient reinforcement learning approach to distributed IP route tracing*

**Matthieu Gouel**, Kevin Vermeulen, Maxime Mouchet, Justin P. Rohrer, Olivier Fourmaux, Timur Friedman

Paper on the ACM Digital Library: https://dl.acm.org/doi/10.1145/3523230.3523232
Paper in Open Access: https://hal.archives-ouvertes.fr/hal-03597580/document

French adaptation presented at CoRes 2022: https://hal.archives-ouvertes.fr/hal-03656974/document

Source code of Iris: https://github.com/dioptra-io/iris
Source code of Zeph: https://github.com/dioptra-io/zeph
Source code of the evaluation section of the paper: https://github.com/dioptra-io/zeph-evaluation

## How to cite

```bibtex
@article{10.1145/3523230.3523232,
  author = {Gouel, Matthieu and Vermeulen, Kevin and Mouchet, Maxime and Rohrer, Justin P. and Fourmaux, Olivier and Friedman, Timur},
  title = {Zeph \& Iris Map the Internet: A Resilient Reinforcement Learning Approach to Distributed IP Route Tracing},
  year = {2022},
  issue_date = {January 2022},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  volume = {52},
  number = {1},
  issn = {0146-4833},
  url = {https://doi.org/10.1145/3523230.3523232},
  doi = {10.1145/3523230.3523232},
  journal = {SIGCOMM Comput. Commun. Rev.},
  month = jan,
  pages = {2--9},
  numpages = {8},
  keywords = {active internet measurements, internet topology}
}
```
