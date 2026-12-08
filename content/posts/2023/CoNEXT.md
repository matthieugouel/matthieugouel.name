---
title: "Reconciling High Speed Probing with Ethical Probing"
date: "2023-12-08"
tags: ["research", "workshop", "conext2023"]
---

High-speed versions of ping and traceroute, like ZMap and Yarrp, let one machine send 100,000 packets per second or more into the Internet. We measured what happens to traceroute results when you probe faster. Routers protect themselves by answering only so many probes per second, so more of them stay silent: going from 100 to 100,000 packets per second, the share of traceroute hops (destination, TTL pairs) that never got an answer in five rounds rose from 25 % to 31 % in IPv4, and in IPv6 from 44 % to 59 % at only 15,000 packets per second. We argue that triggering this protection is a sign that the probing is too fast to be ethical. We presented this work at the CoNEXT 2023 Student Workshop in Paris.

![Probing faster than a router's rate limit](/img/conext-ethical-probing/rate-limit.webp)

*Schematic: as the prober speeds up, the router answers every probe until it reaches its rate limit (dashed line). Past that point it keeps replying at the limit and drops the rest (orange area). Each dropped reply shows up as a `*` in the traceroute.*

<!--more-->

## Where do the stars come from?

Traceroute sends probes with increasing TTL (time to live), and each router along the path answers with an ICMP message. When a router doesn't answer, the traceroute tool prints a `*`, so these gaps are called **stars**. Unless the router is configured never to answer, a star is often due to **ICMP rate limiting**: routers cap how many ICMP replies they send per second, mainly to defend themselves against DDoS attacks. The faster you probe, the more routers should hit that cap. We wanted to see whether that intuition holds.

## Does probing faster really cost replies?

We ran cycles of route tracing measurements towards 10,000 randomly selected destinations, in IPv4 and in IPv6. At each probing rate we ran five rounds and counted, for every (destination, TTL) pair, how many of the five got an answer. In IPv4 the rate went from 100 pps (packets per second) to 100,000 pps. IPv6 turned out to be more sensitive, so we stopped at 15,000 pps.

The effect is clearest at the bad end, the pairs that never answered in any of the five rounds:

![Pairs that never answered, at the slowest and fastest rates](/img/conext-ethical-probing/never-answered.png)

*Share of (destination, TTL) pairs that failed to respond in all five rounds, at 100 pps and at the fastest rate tested for each protocol.*

Counted as stars, going from 100 to 100,000 pps gives about 14 % more stars in IPv4. In IPv6, 15,000 pps is already enough for 11 % more. The two aren't measured at the same rate, but they show that IPv6 interfaces are sensitive to lower rates.

## Would the usual metrics notice?

Not really. Averaged over the five IPv4 rounds, run with Yarrp, the number of stars stays flat up to 10,000 pps and rises sharply above it, but the numbers of distinct interfaces and ASes discovered barely move:

![Stars, interfaces and ASes across probing rates](/img/conext-ethical-probing/stars-vs-rate.png)

*Mean per IPv4 Yarrp round, relative to 100 pps. Stars go from 15,832 to 18,535. Unique interfaces (15,548 to 15,425) and ASes (2,023 to 2,027) stay flat. Rates are not to scale. Table 1's means give +17 % stars; the paper's introduction reports 14 %.*

Interface and AS counts are the metrics usually used to judge topology discovery, so this degradation goes unnoticed. That is likely because traceroute paths overlap a lot, and because rate limiting lowers an interface's response rate rather than shutting it down, so it still answers some probes.

## Where is the line?

The question is whether the benefits of probing fast outweigh the risks enough to call it ethical. Partridge and Allman's guidelines for network measurement say that a single probe to an IP address is at most a slight harm, while "a persistent high-rate series of probes to a given IP address may well be viewed as both an attack and cause serious harm". They leave "high-rate" open.

We propose a concrete answer for high-speed probing: **if it triggers ICMP rate limiting, it is high-rate**. Rate limiting exists to defend routers, so triggering it may mean we are overloading the network or a device, or at least probing above the rate an operator meant to allow. Even when the router itself is fine, the lost replies can degrade other people's measurements too, such as those of other researchers and network administrators.

And if an interface has no rate limit configured? We recommend scheduling probes so that no interface receives more than a set number of packets per second. That threshold could vary per interface and per operator. The paper suggests that 50 pps might be a conservative upper bound. It cites [prior work by some of us](/posts/2020/pam/) (Vermeulen et al., PAM 2020) for two points: very few interfaces rate limit at that rate, and it should cost routers a negligible amount of CPU.

## What this paper is and isn't

It is a two-page workshop paper meant to raise awareness. It doesn't build an ethical prober; instead, it opens the discussion on what one should respect. The measurements cover 10,000 destinations, and the 50 pps bound comes from prior work rather than from new experiments.

---

Hugo Rimlinger, Kevin Vermeulen, **Matthieu Gouel**, Olivier Fourmaux, Timur Friedman

Paper on ACM library: https://dl.acm.org/doi/abs/10.1145/3630202.3630232

Paper in Open Access: https://dl.acm.org/doi/pdf/10.1145/3630202.3630232

Earlier French paper on the same topic, presented at CoRes 2023 (Gouel et al.): https://hal.science/hal-04090683v1/document

## How to Cite

```bibtex
@inproceedings{rimlinger2023probe,
  title={To Probe or Not to Probe? Reconciling High Speed Probing with Ethical Probing},
  author={Rimlinger, Hugo and Vermeulen, Kevin and Gouel, Matthieu and Fourmaux, Olivier and Friedman, Timur},
  booktitle={Proceedings of the CoNEXT Student Workshop 2023},
  pages={19--20},
  year={2023},
  publisher={ACM},
  address={Paris, France},
  doi={10.1145/3630202.3630232}
}
```
