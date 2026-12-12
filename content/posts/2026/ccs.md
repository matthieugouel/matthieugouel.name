---
title: "Can an IXP member hijack traffic without BGP monitors noticing?"
date: "2026-11-16"
tags: ["research", "paper", "ccs2026"]
---

A regular member of an Internet exchange point can steal traffic meant for another network, pass it on so nothing breaks, and stay invisible to the public BGP collectors that hijack detection relies on. It only takes two features that exchange points deploy on purpose. We ran these attacks, carefully, at three large exchange points. At each one, at least 73 % of the announced prefixes were potentially vulnerable. We presented this work at ACM CCS 2026 in The Hague. We ran the experiments with [nxthdr](/posts/2025/nxthdr/), the non-profit research network I run.

![A path-hiding hijack at an IXP route server](/img/ccs-ixp-hijacks/path-hiding.webp)

*The victim V excludes two peers from its announcement (✕), which is a normal thing to do at a route server. The attacker A, a regular member that also receives V's route, announces the same prefix only to those two peers. Their traffic (dashed) now goes through A, which hands it back to V over the exchange's switch so nothing breaks. The peers that feed public BGP collectors never get A's route.*

<!--more-->

## How IXP route servers work

At an Internet exchange point (IXP), hundreds of networks plug into the same switch to exchange traffic. Instead of setting up a BGP session with every other member, most of them use one session with the IXP's **route server**, which collects everyone's routes and passes them on. Route servers also let members choose who gets their routes, with BGP communities. `0:ASN` means "don't send this to that network", and `0:RS` combined with `RS:ASN` means "send it only to that network". These communities are widely used.

Route servers also run the usual filters: IRR checks, RPKI origin validation, prefix length limits, bogon filters. Every attack below gets through all of them (the subprefix ones only where the ROA allows more specifics).

## Feature 1: the fix for path hiding

Say the route server has two routes to a prefix, and the best one excludes you. A route server that keeps a single best route would then send you nothing at all, even though the second route was fine for you. This is called *path hiding*. RFC 7947 described fixes in 2016. One of them is for the route server to pick a best route *separately for each member*, after applying the exclusions. One IXP told us its members had asked for exactly this, after a large transit provider's selective announcements left them with no route to some prefixes.

As a side effect, several routes to the same prefix can now coexist at the route server, each one going to a different set of members. An attacker can use that in two ways:

- **Excluded peers.** When the victim excludes some peers, the attacker announces the same prefix only to those peers (the animation above). The only route they get from the route server now goes through the attacker, and nobody else sees a change.
- **Shorter AS path.** When the victim's route reaches the route server with a long AS path (it crosses at least two other networks before reaching the route server, or the victim prepends), the attacker announces the same prefix with the shorter path `[A, V]`. The origin is still V, so RPKI says the route is valid. Members that break ties on AS-path length pick the attacker's route.

In both cases the attacker also excludes every member that would pass the route on to a RouteViews or RIPE RIS collector. Those members keep the legitimate route, so the collectors see nothing unusual.

## Feature 2: two route servers that don't talk to each other

IXPs typically run at least two route servers for redundancy, and members typically connect to all of them. When the route servers are independent, an attacker can send a *different* malicious route through each one:

![One malicious route per route server](/img/ccs-ixp-hijacks/two-route-servers.png)

*Through one route server, the attacker sends a more specific /24 to the members that would not leak it to a collector. Through the other, it sends the same /24 tagged NO_EXPORT to the members that would leak it and honour NO_EXPORT, so they use the route but don't pass it on.*

The second half is the subprefix + NO_EXPORT attack from *Global BGP attacks that evade route monitoring* (Birge-Lee et al., PAM 2025). At an IXP you can't read the documentation of hundreds of peers to find out who honours NO_EXPORT, so we measured it. We announced a test prefix with and without the community, pinged 5 million addresses, and checked which peers' customers lost their route. Splitting the attack over two route servers reaches 41 % to 51 % of the peers that receive it, against 6 % to 15 % for the NO_EXPORT half alone.

## Staying invisible

Detection systems look in two places, and these attacks avoid both.

- **The control plane.** Every malicious route either avoids the members that feed public collectors, or carries NO_EXPORT so they don't pass it on. We checked with BGPStream after each announcement and excluded any peer that still leaked the route. Once tuned this way, no collector saw our malicious routes.
- **The data plane.** The attacker doesn't drop the traffic. It rewrites the destination MAC address to the victim's and sends it back across the IXP switch, so the victim keeps its connectivity. When the victim announces the prefix only at that IXP, the detour adds almost no latency, which also defeats latency-based detectors like HiDe.

## Trying it for real

We ran the experiments at three large IXPs, two in Europe and one in the Americas, between January and April 2026. We ran them with [nxthdr](/posts/2025/nxthdr/), the non-profit platform for Internet research and education I started. I built it for this kind of research, which needs a real network that joins real IXPs as a regular member. At each IXP we got VMs on the IXP LAN with the usual paperwork: a legal entity, an ASN and an AS-SET. At one IXP, the only check on our AS-SET was that it be "up to date". At the other two we went through a contact, but nothing we used needed privileged access. To pass the IRR filters, we added the victim's ASN to the attacker's AS-SET. We own two ASNs and a /23, so one VM played the victim and the other the attacker, and we only ever hijacked our own prefix. All three IXPs implement path-hiding mitigation, and every attack worked at all three.

Then we measured how far the malicious routes spread, by pinging one responsive address in each of 5 million /24 networks and checking which replies came back through the attacker's interface:

![ASes that adopt the malicious route](/img/ccs-ixp-hijacks/attack-surface.png)

*ASes whose traffic we attracted while invisible to public collectors: the subprefix + NO_EXPORT attack alone, against a /24 through one route server and the same /24 with NO_EXPORT through the other.*

Sending a /24 through one route server and the same /24 tagged NO_EXPORT through the other gets 28 % to 366 % more ASes to adopt our route than the subprefix + NO_EXPORT attack alone. At the first European IXP, that is 5,725 ASes and about 957 million users behind them. The shorter-AS-path attack works even on prefixes that can't be subprefix-hijacked (a /24, or a strict ROA maxLength), and it still pulled traffic from 1,558 ASes there.

## How many prefixes are exposed?

We then looked at the best route for every prefix on the three route servers and checked whether it meets the conditions for at least one of our attacks. It may be tagged with exclude or include communities. It may arrive with an AS path longer than two. Or its ROA may allow more specifics.

![Fraction of potentially vulnerable prefixes](/img/ccs-ixp-hijacks/vulnerable-prefixes.png)

*Prefixes announced at each IXP that meet the conditions of two prior attacks, and of at least one of ours. "Potentially" because a better route elsewhere can still win. At IXP-EU-2 we have no figure for the excluded-peers attack, so 73 % leaves it out.*

Between 73 % and 90 % of prefixes are potentially vulnerable to at least one attack, against at most a third for prior attacks. Some of them are sensitive. Hundreds of government websites in the IXPs' own countries sit in vulnerable prefixes, and local users reach them through the IXP.

## Catching it at the MAC layer

The attacker's trick, sending traffic back over the IXP switch, also gives it away. Best practice, followed by all three IXPs we tested, is to only let a member's port send frames with its own MAC address. So a victim can ping each peer from its own prefixes, and look at the source MAC address of the replies.

![Detecting interception with source MAC addresses](/img/ccs-ixp-hijacks/mac-detection.png)

*If peer 4 has adopted the attacker's route, its reply to V goes to A first, and A forwards it. The reply then arrives with A's MAC address instead of 4's.*

We ran this for three days at the three IXPs, pinging every peer once a minute. Across thousands of peers we saw 0, 1 and 138 MAC changes. All 138 were triaged automatically from the route server's looking glass, and the single one left was a peer switching to its provider. Even in the worst case, where every member probes every peer for every vulnerable prefix, the total is 660 Mb/s, which is small for a multi-Tb/s IXP.

## What IXPs can do

We disclosed everything to the three IXPs. All three agreed these are real threats with no easy fix, and two started looking at deploying our recommendations:

- **Show every route in the looking glass**, not only the best one, so a malicious route is always visible. Alice-LG already has the option.
- **Peer the route servers with public collectors**, so announcements that exclude collector feeders still show up.
- **Don't forward exclude and include communities to members**, which makes vulnerable prefixes harder to find.
- **Limit or flag routes with many communities.** Staying invisible took an average of 146 to 198 exclude communities per route in our experiments, against 10.8 communities of any kind on an average route.
- **Prefer bilateral routes** with a higher local preference, when you also peer with someone outside the route server.
- **Deploy ASPA.** If both IXP peers around the attacker publish ASPA objects, and members validate, the injected AS path is rejected.

One IXP suggested writing a best current practice RFC for full route visibility in looking glasses.

---

Paper: *Exploiting Vulnerabilities at IXP Route Servers to Perform Stealth BGP Hijacks*

Gabby Rimlinger, Joaquim Pereira, **Matthieu Gouel**, Olivier Fourmaux, Timur Friedman, Pedro Marcos, Ronaldo A. Ferreira, Cristel Pelsser, Kevin Vermeulen

Paper in Open Access: https://hal.science/hal-05728062/document

## How to cite

```bibtex
@inproceedings{rimlinger2026exploiting,
  title={Exploiting Vulnerabilities at IXP Route Servers to Perform Stealth BGP Hijacks},
  author={Rimlinger, Gabby and Pereira, Joaquim and Gouel, Matthieu and Fourmaux, Olivier and Friedman, Timur and Marcos, Pedro and Ferreira, Ronaldo A. and Pelsser, Cristel and Vermeulen, Kevin},
  booktitle={Proceedings of the 2026 ACM SIGSAC Conference on Computer and Communications Security (CCS 2026)},
  year={2026},
  organization={ACM}
}
```
