---
title: "What does an earthquake do to home internet?"
date: "2026-12-11"
draft: true
tags: ["research", "measurement", "ripe-atlas", "earthquakes"]
---

Most earthquakes leave home internet alone. Of the 278 earthquakes of magnitude 6 or more since 2014 with RIPE
Atlas probes nearby, only a handful took homes offline, and when they did, the shaking was often not to blame.
Tokyo went dark in 2022 while barely shaking, because power plants 280 km away tripped. Venezuela lost a third of
its Internet in 2026 because a cable snapped under the sea. And a quake at night makes the Internet busier.

![Four earthquakes, seen from home internet connections](/img/earthquake-internet/lights.gif)

*Four earthquakes on the same clock. Each dot is a RIPE Atlas probe in a home or office, hollow while it is
disconnected. The red ring is the seismic wave leaving the epicentre. Probe positions as published by RIPE Atlas.
Coastlines: Natural Earth.*

<!--more-->

## Same method, with earthquakes

In the [lightning post](/posts/2026/lightning-internet/), I lined up RIPE Atlas disconnects with lightning strikes.
This time the event is an earthquake. USGS publishes every quake with its time to the millisecond and, for the big
ones, a **ShakeMap**, which gives how hard the ground shook at each place on a scale from 1 (not felt) to 10
(extreme). That number matters much more than the magnitude.

I took the 1,755 earthquakes of magnitude 6 or more since March 2014 and kept the 278 with at least five probes
within 300 km. For each probe, I checked whether it dropped in the next ten minutes.

## How hard the ground has to shake

![Share of homes offline within 10 minutes, by shaking intensity](/img/earthquake-internet/intensity.png)

*Share of probes that disconnect within 10 minutes of the quake, by the ShakeMap intensity at the probe. Lines are
95 % intervals. Grey: the same probes' normal rate, from the two hours before.*

Under light shaking, homes drop at exactly their normal rate. The curve only lifts off around intensity 5, where
dishes start to break. At 6–7, one home in ten goes offline, and above 7 it is more than one in four.

Some places hold up even then. In Hualien, Taiwan (M7.4, 2024), none of the 16 probes under very strong shaking
dropped, and neither did any of the 17 probes around Petrinja, Croatia (M6.4, 2020).

The bump at 4–5 is more surprising, since the ground barely moved there. Most of it comes from Tokyo.

## Three ways to go dark

### Shaken offline

An earthquake sends two waves. The fast one travels at about 6 km/s and arrives as a jolt, and the slower one, at
about 3.5 km/s, brings the real shaking.

Besides their connection log, Atlas probes ping the DNS root servers every four minutes and keep the results while
they are offline, which lets us time the drop more precisely. In Kathmandu (2015) and Christchurch (2016), 80–90 km
from the epicentre, the last answered ping left 19–26 seconds after the quake and the first failed one 27–37 seconds
after. The slow wave got there at about 25 seconds, so the homes dropped as soon as the shaking hit.

Wellington, 250 km away, went one and a half to three minutes after the quake, much later than the 70 seconds the
wave takes to get there. The Kaikōura earthquake unzipped about 180 km of faults towards Wellington for over a minute and a
half, so the city's worst shaking came from much closer, and much later.

Four of the six New Zealand probes that dropped had rebooted, so they had lost power. The networks around them
didn't even notice.

### The blackout from 280 km away

On 16 March 2022 at 23:36, a magnitude 7.3 off Fukushima shook Tokyo gently, at intensity 4. Two minutes later, one
in twelve home probes in Tokyo was gone.

The quake had tripped fourteen power plants up north, 6.5 GW in total. When the grid frequency fell, the grid cut
2.1 million households to protect the rest, which is what it is designed to do. Eight of the twelve probes
rebooted, while none of the 13 anchors, the probes in datacentres with backup power, dropped. Most homes were back
within two hours.

The Internet's monitors barely noticed. BGP didn't move, IODA's active probing of the Tokyo area dipped by 2–4 %,
and Cloudflare Radar's view of Japan stayed within its usual range. These monitors look at whole address blocks or
whole countries, and a block counts as up as long as one address in it answers.

Six Tokyo probes stopped answering pings 40 to 100 seconds after a magnitude 6.0
foreshock, two minutes *before* the big one. Japan's ministry of industry blames the 23:36 main shock, but TEPCO's
own press release blames "the earthquake that occurred at 11:34 PM", which is the foreshock. The probes agree with
TEPCO.

### The cable under the sea

On 24 June 2026, Venezuela had a magnitude 7.2 inland, near San Felipe, then half a minute later a 7.5 just off
the coast at La Guaira, next to Caracas. All of the country's international submarine cables but one come ashore
within 40 km of that second epicentre.

One of them, SAC, broke 1.8 km offshore. It carried about half of the country's international capacity and belongs
to two foreign carriers, Cirion and Sparkle. In BGP, every route that entered Venezuela through them vanished within
five minutes, which was 32 % of the country's address space.

![Venezuelan networks after the earthquake, seen by Cloudflare Radar](/img/earthquake-internet/venezuela.png)

*Cloudflare Radar HTTP requests per network in 15-minute bins, as a share of the same 15 minutes on the seven
previous days. Grey band: the range of those seven days. Red line: the M7.5. Public Radar API.*

How much each provider lost depended on how it reached the rest of the world. Movistar sent 91 % of its traffic
through Cirion, and it fell to almost nothing in the first quarter-hour. Fibex, a fibre-to-the-home provider, was
72 % through Cirion and fell just as hard. CANTV, the national operator, moved its routes to Colombia and other
cables and lost about 40 %, from local damage. Digitel, a mobile operator, barely moved.

Most of the home probes that dropped didn't reboot, so they still had power. Even the probes that stayed online
lost 7–10 % of their pings for four hours. The cable was repaired on 24 July, a month later.

## The biggest quakes since 2022

RIPE Atlas probes live with network enthusiasts, mostly in Europe, Japan and North America, so Turkey 2023, Morocco
2023 and Myanmar 2025 had almost none nearby. For the big quakes since 2022, I used country-wide traffic from
Cloudflare Radar and IODA instead, and compared it with how many people USGS estimates felt very strong shaking.

![Big earthquakes since 2022: people under very strong shaking vs national traffic lost](/img/earthquake-internet/league.png)

*47 earthquakes of magnitude 7 or more, or with an orange or red USGS alert, since 2022. Worst hour in the six
hours after the quake, against the same hour on the seven previous days. Cloudflare Radar NetFlows, whole country.
Grey band: how deep an ordinary day's worst hour goes. Exposure: USGS PAGER.*

Only 11 of the 47 quakes push national traffic past an ordinary day's dip, so millions of people under strong
shaking is not enough on its own.

Vanuatu tops the table with fewer than 100,000 people exposed. The December 2024 quake hit next to Port Vila, where
nearly all of the country's Internet is. National traffic fell to 16 % of normal and took eight days to come back.

Japan is the opposite case. Noto, Fukushima and Kumamoto each put a million people or more under very strong
shaking, and the national curve doesn't move. Radar's regional data, available since mid-2025, does show the drop,
with Kumamoto at 65 % for an hour. Kamchatka's M8.8 looks the same, with Russia at 99 % and the Kamchatka region at
41 %.

Turkey and Myanmar went different ways. Turkey's networks stayed up and its traffic was back in three and a half
days, while Myanmar lost about half of its traffic and Mandalay and Sagaing were still down two weeks later.
Morocco dropped 36 % for two hours while every network stayed reachable.

NASA's Black Marble satellite product records the Earth's lights every night at about 01:30, so I looked at the
same events from space.

![City lights before and after four earthquakes, seen from space](/img/earthquake-internet/nightlights.png)

*NASA Black Marble (VNP46A2) nightly radiance at 500 m, log scale, local nights. Grey: clouds. Each square is
about 100 km across.*

Antakya lost about 90 % of its light and was still at a third a week later. Mandalay went two-thirds darker and
its lights came back after three nights, while IODA still saw half of the region's Internet missing two weeks
later. Caracas had its lights on the night after the cable snapped, which matches the probes, most of which kept their power. Tokyo's lights were on
too, because by the time the satellite flew over, most homes were already back.

A national chart only moves when the damage hits the place where a country's Internet is concentrated, like Port
Vila for Vanuatu or the La Guaira coast for Venezuela.

## Night quakes bring more traffic

Some quakes bring traffic instead of taking it away.

![Traffic after a night quake and a day quake](/img/earthquake-internet/surge.png)

*Cloudflare Radar HTTP requests in 15-minute bins for the shaken region, as a share of the same 15 minutes on the
seven previous days. Grey band: how much each of those seven days moved. Local times.*

At 02:00 on 22 August 2026, a magnitude 5.8 shook Chiba, next to Tokyo, and within fifteen minutes the region was
sending 2.4 times its usual traffic. A magnitude 5.0 at 05:11 in Lisbon did the same, but one of the same size at
09:30 on a Saturday in Los Angeles left no trace.

Across 59 felt quakes, half of the night ones (22:00–06:00) pushed traffic above every day of the previous week,
against only 4 of the 32 daytime ones. Destructive quakes go the other way, and traffic falls.

Wikipedia is quick too. The English article on the 2023 Turkey earthquake was created 7 minutes and 26 seconds
after the shaking started.

## Timing the delay from the lightning post

In the [lightning post](/posts/2026/lightning-internet/), disconnects bunched up 75–105 seconds after a strike.
I guessed it was the probe's keepalive, but couldn't measure it. With earthquakes I can, because the pings fail as the
wave arrives and the log follows 75–90 seconds later, which matches.

## Wrapping up

Shaking alone rarely takes a home offline. It takes very strong shaking, and even then most connections hold.
When homes do go dark, the cause is often far from them, like power plants 280 km away or a cable 1.8 km offshore.
The monitors that watch whole countries or address blocks can miss it, and so can satellites. And a quake at night
can make the Internet busier.

A few caveats. Five earthquakes carry the RIPE Atlas story, and the probes sit mostly where quakes hurt least. Not
every cluster is caused by the quake either. Seven Tokyo probes dropped after another Fukushima quake in 2021, but
five were on the same small network, kept pinging through their "outage", and came back within five minutes, which
points to the provider rather than the grid. Radar's network traffic also dips five hours after the Venezuela
quake, but its web requests don't, and Colombia dips at the same time. I maintain the pipeline behind that data at
Cloudflare. I can't recall whether it had an outage at that moment, but it has had some in the past, so it's
possible. I left the dip out.

Everything here uses public data: [RIPE Atlas](https://atlas.ripe.net) connection logs, uptime and built-in
measurements, [USGS](https://earthquake.usgs.gov) ShakeMaps and PAGER, [RIPE RIS](https://ris.ripe.net),
[IODA](https://ioda.inetintel.cc.gatech.edu), [Cloudflare Radar](https://radar.cloudflare.com),
TeleGeography's [submarine cable map](https://www.submarinecablemap.com),
[Wikipedia](https://www.wikipedia.org)'s edit history and NASA's Black Marble night lights
([VNP46A2](https://doi.org/10.5067/VIIRS/VNP46A2.002), [Román et al. 2018](https://doi.org/10.1016/j.rse.2018.03.017)).
RIPE Atlas disconnects have been used to detect outages before
([Disco](https://clarinet.icube.unistra.fr/~pelsser/publications/Shah-disco-tma2017.pdf)), including homes going
dark while datacentres stayed up in
[Hurricane Irma](https://labs.ripe.net/Members/emileaben/insights-from-ripe-atlas-probe-disconnections), and
[Richter et al.](https://thunderping.cs.umd.edu/papers/imc18-outages.pdf) showed that block-level monitors miss
outages at the edge. I used Claude as a coding and analysis assistant throughout.
