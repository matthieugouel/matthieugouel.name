---
title: "Can ICMP rate limiting tell which addresses share a router?"
date: "2020-03-30"
tags: ["research", "paper", "pam2020"]
---

Traceroute shows the IP addresses of router interfaces, not the routers themselves, so to draw a map of routers you first have to work out which addresses sit on the same box. We built a tool, Limited Ltd., that does this by pushing a router just past its rate limit on ping replies and watching which interfaces start dropping replies at the same moments. On Internet2, whose routers are all Juniper, it found 68.4 % of the IPv6 address pairs that belong together, where Speedtrap, the only public IPv6 tool, found none. It made no false matches on either of the two test networks. We presented this work at PAM 2020, which was planned for Eugene, Oregon, and took place online.

![Two interfaces that share an ICMP rate limiter lose replies together](/img/pam-alias-resolution/rate-limit-aliases.webp)

*The vantage point sends ping probes to three interfaces. While all of them are probed slowly, every probe gets a reply. Then it probes s fast enough to empty its router's rate limiter (the blue bucket): s starts losing replies, and so does c₁, at the same moments, because it shares that limiter. c₂ sits on another router and keeps replying. Rates and loss levels are exaggerated: the real tool aims for 5 to 10 % loss on s.*

<!--more-->

## What is alias resolution?

A router has many interfaces, each with its own IP address. Traceroute only reports the address of the interface that answered, so the same router shows up under different addresses in different traces. Grouping those addresses into one set per router is called *alias resolution*. It turns a map of IP addresses into a map of routers, which is the level you need to study the topology of the Internet or to design protocols for it.

The usual approach is to probe the addresses and look for something in the replies that acts as a router's signature. The best-known tools use a counter. Midar, for IPv4, relies on routers that stamp replies with a shared IP ID counter that increases with every packet the router sends. Speedtrap, for IPv6, does the same with fragmentation IDs. Two addresses whose counters move in lockstep are on the same router.

That works only on routers that generate their IDs this way. Juniper routers, for example, don't produce monotonically increasing IPv6 fragmentation IDs, so Speedtrap can't resolve them. In IPv4, fewer and fewer routers use a shared, increasing IP ID, because it can be abused as a side channel. Of the methods listed in the paper, only four work for IPv6, and Speedtrap was the only one with a public tool.

## Interfaces that share a rate limiter

Routers limit how many ICMP messages (ping replies, error messages) they send per second, to protect their CPU. For IPv6, RFC 4443 requires every node to rate-limit the ICMPv6 error messages that it sends, and suggests a token bucket. In practice routers also limit Echo Replies, and the paper notes that all modern routers support ICMP rate limiting, with details that vary by vendor. A token bucket holds a fixed number of tokens and refills at a fixed rate. Each reply spends one token, and when the bucket is empty, replies are dropped.

On some routers, one bucket serves several interfaces. If you probe one interface fast enough to empty that bucket, the router also drops replies from the other interfaces that share it. So you probe one address, the *seed*, fast, probe the candidate addresses slowly at the same time, and see which candidates lose replies when the seed does.

Whether the bucket is shared depends on the vendor and on the message type. In the lab, a Juniper J4350 shared one limit across all its interfaces for Echo Reply, Destination Unreachable and Time Exceeded messages. A Cisco 3825 limited Time Exceeded and Destination Unreachable per interface, and only shared the limit for Echo Reply. That's why Limited Ltd. uses plain ping (Echo Request and Echo Reply).

## How Limited Ltd. works

It takes a set of addresses and repeats the following steps until every address has been placed in a set.

**1. Find the seed's rate.** Pick a random address as the seed. Probe it for 5 seconds at 64 packets per second, then pause for 5 seconds, and keep increasing the rate exponentially until 5 to 10 % of replies go missing. That range is high enough to stand out from random packet loss, and low enough to keep the load on the router small. If the loss overshoots, the tool runs a binary search between the last two rates for up to eight more rounds. The maximum is 32,768 packets per second. Across the thousands of IPv4 and IPv6 addresses in the training data, 90 % reached the target in fewer than 8 rounds, the limit kicked in below 2,000 packets per second for 80 % of IPv4 and 70 % of IPv6 addresses, and the binary search failed to reach the target loss rate for fewer than 1 %.

**2. Record loss traces.** Probe the seed at that rate while probing up to 50 candidates at 10 packets per second each. Even if all 50 were on the seed's router, that adds 500 packets per second, which is below the limit for 90 % of routers. (The largest alias set reported by Midar and Speedtrap has 43 interfaces.) Each address also gets a *control*: the last hop that responds before it on the path, found with Paris Traceroute and probed at 10 packets per second. If the control loses replies too, the loss is probably on the path and not caused by rate limiting.

**3. Compare the traces.** Losses at aliases line up in many different ways, and a simple correlation doesn't catch them all. So the tool extracts a few features from each trace and gives them to a classifier: the loss rate, a change point (the moment the trace's statistics change), the transition probabilities of a two-state loss model (how likely a loss is to follow a loss, and a reply to follow a reply), and the correlation between the seed's and the candidate's traces. The seed's trace is much longer, so the tool shortens it first:

![Aligning the seed's loss trace with a candidate's](/img/pam-alias-resolution/loss-trace-alignment.png)

*The example from Fig. 2 of the paper. The seed is probed four times as often as the candidate, so each group of four values in its trace is summed into one. The two traces then have the same length and can be correlated.*

**4. Refine.** To weed out candidates that matched by chance, the tool probes the alias set it just found again, and drops any candidate that isn't classified as an alias a second time. It repeats until the set stays the same over two rounds. That took the minimum of two rounds for 79 % of seeds, and at most three rounds for 98 %.

## Training the classifier

We had ground truth for only two networks, too few to cover the variety of routers on the Internet. So we ran multipath Paris Traceroute from PlanetLab Europe nodes towards random routable prefixes, which gave 25,172 IPv4 addresses in 1,671 ASes and 18,346 IPv6 addresses in 1,759 ASes. Midar and Speedtrap, both known for their low false positive rates, provided the pairs labelled "alias". For "not alias", we took pairs of addresses more than 6 hops apart in the same trace, since 99.9 % of the alias pairs that those tools find are fewer than 6 hops apart. That gave 2,277 IPv4 and 1,099 IPv6 alias sets.

We compared four classifiers from scikit-learn and chose a random forest with 500 trees. On our test set it had the highest precision and F1 score for IPv6 (0.992 and 0.782), and a precision of 0.990 for IPv4, close to the best (0.993, a multilayer perceptron). These are averages over ten random splits (Table 3 of the paper). No single feature dominates its decisions. The most important one is the candidate's loss rate, and the control's loss rate is among the top five, which suggests the classifier does tell rate limiting apart from other losses.

Because the labels come from Midar and Speedtrap, we used the evaluation to check whether the classifier can also find aliases that those tools miss.

## Does it find aliases the other tools miss?

We tested on two networks whose operators gave us their router configurations in 2019. Internet2 has 44 routers, all Juniper, with 6,577 IPv4 and 2,556 IPv6 alias pairs among the addresses that responded. Switch has 173 Cisco routers, with 4,912 IPv4 and 2,641 IPv6 alias pairs.

![Recall of Limited Ltd., Speedtrap and Midar on Internet2 and Switch](/img/pam-alias-resolution/recall.png)

*Share of the true alias pairs that each tool finds (Table 5 of the paper). Speedtrap is the reference for IPv6, Midar for IPv4. "Both together" combines the alias sets of the two tools. No tool made a single false match.*

- **IPv6 on Juniper.** On Internet2, Limited Ltd. found 68.4 % of the IPv6 alias pairs. Speedtrap found none: every fragmentation ID series that it collected was random or unresponsive, as earlier work on Speedtrap had reported for Juniper routers.
- **IPv6 on Cisco.** On Switch, the two tools found about as many pairs (38.5 % and 38.4 %), but not the same ones. Together they reach 77.2 %, slightly more than the sum, because merging alias sets that share an address links extra pairs.
- **IPv4.** Limited Ltd. found 80.0 % of the pairs on Internet2 against 67.3 % for Midar, and 49.9 % on Switch against 9.0 %. Only a third of the IPv4 addresses on Switch have increasing IP IDs, which explains Midar's low score there.

Limited Ltd. had a precision of 1.000 in all four cases, so every pair that it reported was a real alias.

## What does it cost?

Rate limiting kicks in at thousands of packets per second, so Limited Ltd. sends far more probes than the counter-based tools:

![Probe packets sent by each tool](/img/pam-alias-resolution/probing-cost.png)

*Probe packets sent to resolve each network. Log scale: Limited Ltd. sends about 30 to 120 times as many packets as Midar.*

The highest probing rate observed during the experiments was 34,000 packets per second, from one vantage point, during a 5-second round. We left making the tool cheaper for future work.

## Is it safe to push routers to their limit?

The rate limit exists to protect the router, so we checked what triggering it does.

- **Router CPU.** We ran the tool against routers of SURFnet and Switch while their operators watched the CPU, about one minute per run. On SURFnet's Juniper MX240 and MX204, the overhead was 4 % and 2 %, on the line card CPU and not on the routing engine. On Switch's Cisco NCS55A1 and ASR9001 there was no visible change. The smaller ASR-920 went up by as much as 29 %.
- **Lab test.** On our own old Cisco 3825 and Juniper J4350, configured with a limit of 1,000 ICMP packets per second, CPU peaked at 10 % (from 5 %) and 40 % (from 15 %) for 5 seconds at 2,048 packets per second. A TCP transfer through the routers kept its 537 Mb/s, and BGP updates stayed at 10 per second.
- **Other people's pings.** While the tool searches for the right rate, loss on the seed can reach 60 % for 5 seconds. On average, a single ping from someone else to that router has a 22 % chance of going unanswered while the router is probed at its highest rate. Midar has side effects too. Its UDP probes can exhaust the much lower limit on Destination Unreachable messages and make traceroute place the destination too far away. We saw this for 2,196 of 10,000 IPv4 addresses.

We probed from addresses whose WhoIs entries identify the institutions hosting them, ran a web page on each prober with an opt-out contact, and received no complaints.

## Code and data

The code for Limited Ltd. and the dataset were released with the paper on the PlanetLab Europe GitLab. The repositories now live on GitHub: [icmp-rate-limiting](https://github.com/dioptra-io/icmp-rate-limiting) and [icmp-rate-limiting-classifier](https://github.com/dioptra-io/icmp-rate-limiting-classifier).

---

Paper: *Alias Resolution Based on ICMP Rate Limiting*

Kevin Vermeulen, Burim Ljuma, Vamsi Addanki, **Matthieu Gouel**, Olivier Fourmaux, Timur Friedman, Reza Rejaie

Paper in Open Access: https://arxiv.org/pdf/2002.00252.pdf

Published version (Springer, LNCS 12048): https://doi.org/10.1007/978-3-030-44081-7_14

## How to cite

```bibtex
@inproceedings{vermeulen2020alias,
  title={Alias Resolution Based on ICMP Rate Limiting},
  author={Vermeulen, Kevin and Ljuma, Burim and Addanki, Vamsi and Gouel, Matthieu and Fourmaux, Olivier and Friedman, Timur and Rejaie, Reza},
  booktitle={Passive and Active Measurement (PAM 2020)},
  editor={Sperotto, Anna and Dainotti, Alberto and Stiller, Burkhard},
  series={Lecture Notes in Computer Science},
  volume={12048},
  pages={231--248},
  year={2020},
  publisher={Springer},
  doi={10.1007/978-3-030-44081-7_14}
}
```
