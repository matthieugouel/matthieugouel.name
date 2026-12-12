---
title: "Can you still geolocate an IP address down to the street?"
date: "2023-10-24"
tags: ["research", "paper", "imc2023"]
---

Two well-known papers from 2011 and 2012 claimed that the location of an IP address could be found down to the street, with a median error of 690 metres, and that millions of addresses could be located in a few months. We rebuilt both techniques with public tools only, and tested them on 723 servers whose locations are known. Neither claim holds on today's Internet with today's public measurement platforms. The street-level technique has a median error of 28 km, about the same as the classic method it builds on, and scaling up the other method takes far more measurements than RIPE Atlas can run. We presented this work at ACM IMC 2023 in Montréal, and released all the code and data.

![How latency-based geolocation works](/img/imc-geoloc-replication/cbg.webp)

*Constraint-based geolocation (CBG), the method both papers build on. Each vantage point pings the target, and since signals travel at most about 200 km per millisecond one way, each millisecond of round-trip time (RTT) means the target is at most 100 km away. Each RTT gives a circle the target must be in. The estimate is the centre of the overlap. With only distant vantage points the overlap is large and the estimate is off. One vantage point in the same city shrinks it to a small area. The geometry is illustrative, not from our data.*

<!--more-->

## Why replicate old geolocation papers?

IP geolocation, mapping an IP address to a place, is used everywhere in network research and in industry. Yet there is no public dataset that is accurate, complete and explainable. CAIDA's ITDK and RIPE IPMap only cover router addresses. Commercial databases cover everything but don't say how they work, and earlier studies showed that their city-level accuracy was overclaimed. Still, [58 papers at systems, security and networking conferences](/posts/2021/tma/) used MaxMind between 2016 and 2020.

We think one reason the field is stuck is that two papers seem to have solved it already. The *million scale* paper (Hu et al., IMC 2012) located 35 % of the routable IPv4 space (in 2012) in a few months. The *street level* paper (Wang et al., NSDI 2011) reported a median error of 690 m. With results like these, a new technique looks hard to publish. Neither paper came with code, and both were evaluated on the Internet of ten years earlier. So we replicated them: same methods, but new targets, new vantage points and public datasets.

## How latency-based geolocation works

Both papers start from two classic techniques. You send pings from *vantage points* (machines whose location you know) to the *target* IP address and measure the round-trip times.

- **Shortest ping** puts the target at the vantage point with the lowest RTT.
- **CBG** turns each RTT into a maximum distance, assuming signals travel at most at 2/3 of the speed of light. Each vantage point then draws a circle around itself, and the estimate is the centre of the area where all circles overlap (the animation above).

A vantage point 100 ms away gives a circle with a radius of 10,000 km, which says almost nothing. The circles that matter come from vantage points close to the target.

## Our setup

We used RIPE Atlas, the largest public measurement platform: more than 10,000 vantage points in 172 countries and 3,494 networks (ASes). As targets, we used the 723 RIPE Atlas anchors, because their locations are more reliable than those of regular probes. They sit in 441 cities, 96 countries and 561 ASes. We still checked them, and removed the anchors and probes whose RTTs to the anchors broke the 2/3 c limit (9 anchors, 96 probes).

The street level paper used Geonames to map coordinates to postal codes and find websites. Geonames is public but limited to 1,000 calls per hour and 20,000 per day, and we needed a median of 878 reverse-geocoding queries per target. So we replaced it with a local Nominatim instance (built on OpenStreetMap) and the Overpass API to find places with a website. All measurements ran between March and May 2023. They used hundreds of millions of RIPE Atlas credits, and were only possible thanks to an upgraded account with higher rate limits from the RIPE Atlas team.

## Can we locate millions of addresses in a few months?

The million scale paper's idea is that you don't need every vantage point. For each target, ping three responsive addresses in the same /24 (its *representatives*) from all vantage points, then keep only the ten with the lowest RTTs to geolocate the target. The original paper used 400 PlanetLab nodes and got a median error of 208 km using 2 % of the vantage points, against 231 km with all of them.

**The idea still works, even better than before.** With all 10,000 vantage points, the median error is 8 km. Even a single vantage point, the one with the lowest RTT to the representatives, places 62 % of the targets within 10 km, against 52 % with all vantage points. Having a vantage point nearby matters more than how many you have. When we remove, for each target, every vantage point closer than 40 km (roughly, the same city), the median error goes from 8 km to 120 km, and the share of targets within 40 km drops from 73 % to 6 %.

**The scaling does not.** Every vantage point still has to ping three representatives for every /24. The original authors' vantage points sent 500 packets per second. On RIPE Atlas, an anchor sends 200 to 400 packets per second on average, and a probe 4 to 12. So the algorithm cannot be deployed on RIPE Atlas as it is.

We changed it to run in two steps. First, a small set of vantage points spread over the globe pings the representatives. Then, from the region this gives, we keep one vantage point per AS and city, ping the representatives again, and use the one with the lowest median RTT. Accuracy stays the same, even with only 10 vantage points in the first step.

![Measurements needed by the vantage point selection](/img/imc-geoloc-replication/overhead.png)

*Pings needed by the vantage point selection for our 723 targets. The best trade-off is 500 vantage points in the first step: 2.88 million pings, 13.2 % of the 21.7 million the original algorithm needs.*

## Can we locate addresses down to the street?

The street level paper adds *landmarks*: websites of businesses, universities or government offices that are hosted on site, so their address on a map is also the server's location. It works in three tiers. Tier 1 runs CBG, with a speed of 4/9 c instead of 2/3 c, as in the original paper. Tier 2 samples points in that region, looks up nearby places with a website on a mapping service, and keeps those that pass tests for being locally hosted (zip code matches, no CDN, not listed in several zip codes). Traceroutes from vantage points to each landmark and to the target then give a delay between the two, and a new, smaller region. Tier 3 repeats this with a finer grid and maps the target to the landmark with the smallest delay.

Because we need a traceroute from each vantage point to every landmark (a median of 111 per target), we could not use all RIPE Atlas probes here: the vantage points are the 723 anchors, and tiers 2 and 3 only use the 10 closest to each target. In this setup, the median error is **28 km, against 29 km for the tier 1 CBG alone** (anchors only, at 4/9 c, so not the same setup as the 8 km above), and 690 m in the original paper. That is about 40 times worse, for two reasons.

**Most targets have no landmark at street level.** Only 65,325 of the 2,584,527 candidate websites passed the locally hosted tests (2.5 %). For 46 targets we found no landmark at all.

![Targets with a nearby landmark](/img/imc-geoloc-replication/landmarks.png)

*Targets with at least one landmark within a given distance. Grey: landmarks that passed the locally hosted tests. Blue: of those, landmarks within 40 km that the target (an anchor) can ping in under 1 ms. Numbers from Figure 5b of the paper. For the 116 targets within 1 km, the paper prints 17 % in its table and 19 % in its text; 116 of 723 is 16 %.*

Only 28 % of targets have a landmark within 1 km, which caps how many the landmark step can place at street level, since the last step maps the target onto a landmark. At city level the picture is better: 76 % of targets have a landmark within 40 km.

**The smallest delay does not lead to the closest landmark.** The technique relies on the measured delays keeping the same order as the real distances. Across targets, the median correlation (Pearson) between the two is 0.08, so almost none. The original authors explained the property by the paths sharing most of their links. Even for targets with at least two landmarks in the same AS, the correlation is only 0.39, and 0.19 in the same BGP prefix.

Part of the problem is the delay itself. It is computed by subtracting RTTs to the last router the two traceroutes share, but without knowing the reverse paths this is not reliable. For half of the targets, at least 28 % of the landmarks get a negative delay, which can't be used.

The technique is also slow with public tools. Our 723 targets took 753,428 queries to the mapping service, rate limited to about 8 per second, and 2,755,315 locally hosted tests. The median time to locate one target was 1,238 seconds (20 minutes) on a 32-core machine, against the 1 to 2 seconds the original paper estimated.

## How do commercial databases compare?

We compared CBG with all RIPE Atlas vantage points against two databases queried in May 2023, MaxMind's free version and IPinfo's free API.

![Targets located within 40 km](/img/imc-geoloc-replication/city-level.png)

*Share of our 723 targets located within 40 km of their real location. CBG uses all RIPE Atlas probes. The second bar is the same CBG after removing, for each target, every vantage point closer than 40 km: only 6 % of targets stay within 40 km.*

IPinfo did better than CBG on our targets, so we sent them our results and asked how. For 20 % of the targets, their own latency measurements alone gave an error of 42 km or less, and 137 km or less for 70 % (74 % and 87 % for CBG with all RIPE Atlas probes). They then refine with hints from DNS, WHOIS, geofeeds and other proprietary data. These numbers are specific to our targets, and IPinfo does not claim them for the whole Internet. This suggests that an Internet-scale public dataset is realistic if latency measurements from RIPE Atlas are combined with hints like these.

## Limitations

- **The targets are easy.** Anchors are well-connected servers, mostly in content, access and transit networks, and they typically don't suffer from last-mile delay. Targets in access networks that do would be harder to locate.
- **The coverage is uneven.** RIPE Atlas is denser in Europe, and 399 of the 723 targets are there. Better coverage does not always mean better accuracy, though: African targets did better than European ones.
- **IPv4 only.** The million scale algorithm needs responsive addresses in the target's /24, which is hard to find in IPv6. We left IPv6 for future work.
- **A replication, not a reproduction.** We used different targets, vantage points and mapping services than the original papers, and we had to guess how the street level paper computed its delays.

## A new baseline, and what's released

On our dataset, 73 % of targets can be located at city level (within 40 km) with both CBG and the street level technique, and 11 % within 1 km. No technique we tested can locate millions of addresses in a few months on RIPE Atlas. A new technique that clearly beats these numbers, on this dataset or another, should count as a real contribution.

We also take away three directions. Latency alone only works when there is a vantage point near the target, so we need techniques that infer locations in cities without one. Locally hosted websites still exist in the same city for 72 % of targets (after the latency check), but picking the right one needs better delay estimates. And splitting the vantage point selection into rounds, as in our two-step version, is one way to scale.

All the code and data are public, so the baseline can be re-run with better targets or vantage points.

---

Paper: *Replication: Towards a Publicly Available Internet scale IP Geolocation Dataset*

Omar Darwich, Hugo Rimlinger, Milo Dreyfus, **Matthieu Gouel**, Kevin Vermeulen

Paper on ACM library: https://dl.acm.org/doi/10.1145/3618257.3624801

Paper in Open Access: https://hal.science/hal-04215113/document

Source code of the evaluation section: https://github.com/dioptra-io/geoloc-imc-2023

## How to cite

```bibtex
@inproceedings{darwich2023replication,
  title={Replication: Towards a Publicly Available Internet Scale {IP} Geolocation Dataset},
  author={Darwich, Omar and Rimlinger, Hugo and Dreyfus, Milo and Gouel, Matthieu and Vermeulen, Kevin},
  booktitle={Proceedings of the 2023 ACM Internet Measurement Conference (IMC 2023)},
  year={2023},
  doi={10.1145/3618257.3624801},
  publisher={ACM},
  address={Montréal, QC, Canada}
}
```
