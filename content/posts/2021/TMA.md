---
title: "Does the MaxMind snapshot you pick change your results?"
date: "2021-09-14"
tags: ["research", "paper", "tma2021"]
---

Many research papers look up where IP addresses are with MaxMind, a geolocation database that publishes a new snapshot every week, and very few say which snapshot they used. Between two snapshots taken less than three months apart, up to 22 % of addresses move by more than 40 km, the size of a metropolitan area. When we redid a published study on router geolocation, the snapshot closest to the original gave a median error of 167 km in our reproduction, and almost every other snapshot from its measurement period gave 40 to 57 km. We presented this work at TMA 2021, held online.

![Weekly snapshots of the same geolocation database disagree](/img/tma-geoloc-stability/snapshots.webp)

*An illustration, not data. Each dashed circle has a 40 km radius, around where week 1 puts an address. In later weekly snapshots, some addresses jump far away (orange), some disappear from the database (?), and some appear that week 1 did not have. We measured both kinds of change, movement and coverage, across real MaxMind snapshots.*

<!--more-->

## Who uses geolocation databases, and how?

Nothing in an IP packet says where its sender is, so researchers rely on commercial databases that map address blocks to a country, a city or coordinates. We first searched four digital libraries (ACM, IEEE, arXiv and Springer) for three common databases. MaxMind comes up in 171, 373, 96 and 162 papers respectively. NetAcuity and IP2Location come up in 10 or fewer. MaxMind is the most popular by an order of magnitude, so we focused on it, and more precisely on its free version, GeoLite, which is downloadable as a weekly snapshot.

Then we read every paper that uses MaxMind at nine systems, security and networking conferences between 2016 and 2020. There are 58 of them. MaxMind is used at country level (53 %) and at city level (37 %), mostly for end users (38 %) and servers (49 %), less for routers (9 %). In 86 % of the papers it is part of the method that produces the results, not only a comparison point. Only 11 % say which snapshot they used.

## How do you compare two snapshots?

We expand every prefix of a snapshot into its individual addresses and compare snapshots address by address, with two measures:

- **Coverage difference.** The share of addresses that have a location in one snapshot but not in the other (a Jaccard distance). Zero means both snapshots cover the same addresses.
- **Distance.** For each address present in both, the distance between its two locations. Most addresses don't move at all, so to rank pairs of snapshots we use the mean of the logarithm of these distances, which keeps a few 20,000 km jumps from drowning out moves of about 100 km.

We collected 214 MaxMind snapshots from January 2010 to December 2019, and kept one per month so they are evenly spread in time. MaxMind's prefixes split, merge and overlap from one snapshot to the next, so we stored all of them in a Patricia trie (a tree of prefixes) built on the longest prefixes ever seen. We don't use anything after 2019, because MaxMind's licence became more restrictive in January 2020.

We also looked at three kinds of addresses separately, since papers use MaxMind for all three:

- **End users**: 6.7 million addresses that ran an M-Lab speed test in 2019.
- **End host infrastructure** (web, DNS and other servers): 26,231 addresses present in every 2019 daily top list.
- **Routers**: 730,000 addresses found in both CAIDA's ITDK and our Diamond-Miner topology datasets.

## Does it change from one year to the next?

![Change in maximum distance per /24 between 2018 and 2019](/img/20210914TMA.png)

*The whole IPv4 address space on a Hilbert map, where nearby addresses stay close together. For each /24 we take the largest distance between two locations MaxMind gave it in 2018, do the same for 2019, and colour the block by the absolute difference between the two years (the legend's "MAX distance" scale applies to that difference). Blue: about the same in both years. Orange and red: the two years differ by more than about 1,000 km. Black: no location.*

Over all of IPv4, location changes are everywhere, and they often differ from one year to the next. Some registry blocks moved by more than 1,000 km in 2018 and not at all in 2019. A block of Level3 addresses had a maximum distance of 20,000 km in 2018 and did not move in 2019. Some addresses that had coordinates in 2018 lost them in 2019. Looking at the maps for all ten years, we could not see a clear trend toward more or less movement.

## How different are two snapshots a few weeks apart?

To see what picking one snapshot over another does to a study, we compared all pairs of 2019 snapshots that are less than 3 months apart, 3 to 6 months apart, and 6 to 12 months apart.

![Coverage difference and movement between pairs of 2019 snapshots](/img/tma-geoloc-stability/stability.png)

*Left: the largest city-level coverage difference between two 2019 snapshots, for pairs less than 3 months and 6 to 12 months apart. Right: the share of addresses that move by more than 40 km, for the median pair of snapshots more than six months apart.*

**Coverage.** At country level, there was no difference between snapshots: almost every address has a country. At city level, even two snapshots less than three months apart differ by up to 6 % of end users, 11 % of servers and 20 % of routers. For routers, half of these pairs differ by more than 12 %. Six to twelve months apart, it goes up to 9 %, 17 % and 30 %. The total coverage stays about the same over time, so this is churn, not growth.

**Movement.** For the median pair of snapshots less than three months apart, 15 % of end-user addresses move by at least 40 km. The paper reports up to 22 % within a three-month window. More than six months apart, 28 % of end users, 8 % of servers and 18 % of routers move by more than 40 km. End users move the most. Moves of more than 1,000 km are rare, under 5 % of addresses in every class.

A 40 km move can take an address out of its metropolitan area. So the result of a city-level study can depend on the week its snapshot was downloaded.

## Does it change published results?

We took a study from IMC 2017 by Gharaibeh et al., *A look at router geolocation in public and commercial databases*, which measures how far several databases place routers from where they really are. Its ground truth is public: 16,586 router interfaces whose location was inferred from latency or DNS names. The authors only say they accessed the databases in early July 2016, and they could not tell us the exact snapshot when we asked. So we picked the closest one as our reference. With it, we get the same results as the original paper: for example 46 % of routers within 40 km of the ground truth, against about 47 % in their figure.

The ground truth was collected and validated between May 2016 and September 2017, so any snapshot from that period would have been a reasonable choice. We recomputed the error with each of them, and ranked them by how much their results differ from the reference (with a Kolmogorov-Smirnov test, which measures the gap between two distributions):

![Median error with different snapshots](/img/tma-geoloc-stability/case-study.png)

*Median distance between MaxMind's location and the ground truth for the router interfaces of the 16,586-address ground truth that each snapshot places in a city. Grey: the snapshot closest to the original study. Orange: snapshots from the same measurement period, at the 5th to 100th percentile of difference from the reference.*

The median error goes from 167 km with the reference to between 57 km and 40 km with the snapshots at the 5th to 100th percentiles. The most different snapshot was taken only two months after the reference. The 5th percentile one was taken a month later, the 25th percentile one nine months later. So MaxMind did not simply get better over time for these routers. The reference snapshot is the outlier: almost every other snapshot from the period lands between 40 and 57 km. The median is also fragile here, because the reference distribution is nearly flat between 40 and 100 km (46 % to 49 % of routers), so moving a few percent of addresses shifts it a lot.

This affects one of the study's conclusions. From the original figure we read that the paid version of MaxMind has a median error between 30 and 40 km. With several other free snapshots from the measurement period, the median error is 40 to 57 km, close to the paid version. So "the paid version is more accurate than the free one" depends on which free snapshot you compare against.

Coverage changes too. The study only counts routers that MaxMind places in a city. Among snapshots less than three months from the reference, 30 % differ from it by more than 10 % of the addresses. Further apart, the difference reaches 30 %. With a different snapshot, the study would have measured its accuracy on a noticeably different set of routers.

## Limits

We don't know why the locations change. MaxMind's methods are proprietary, so some changes may be real (an address block reassigned somewhere else) and others artefacts of how the database is built. We only studied IPv4 and the free version of MaxMind, and most results here are on 2019 snapshots. The ten-year study is in the [technical report](https://arxiv.org/abs/2107.03988).

## What the paper recommends

- **Say which snapshot you used**, with its date, or how you did the lookups.
- **Look up addresses when you measure them**, for example through an API, instead of with one snapshot for a long campaign.
- **Check how sensitive your results are**: run them on a few snapshots from your measurement period, and look closely at the addresses that move a lot.

MaxMind does not provide its old snapshots, so we offered ours to other researchers on request.

---

Paper: *IP Geolocation Database Stability and Implications for Network Research*

**Matthieu Gouel**, Kevin Vermeulen, Olivier Fourmaux, Timur Friedman, Robert Beverly

Paper in Open Access: https://dl.ifip.org/db/conf/tma/tma2021/tma2021-paper2.pdf
Technical report: https://arxiv.org/abs/2107.03988

{{< youtube lz0nf-bdrF4 >}}

## How to cite

```bibtex
@inproceedings{tma21geostable,
  author = {Gouel, Matthieu and Vermeulen, Kevin and Fourmaux, Olivier and Friedman, Timur and Beverly, Robert},
  title = {{IP} Geolocation Database Stability and Implications for Network Research},
  booktitle = {Proceedings of the Network Traffic Measurement and Analysis Conference (TMA)},
  month = sep,
  year = {2021},
  url = {https://dl.ifip.org/db/conf/tma/tma2021/tma2021-paper2.pdf}
}
```
