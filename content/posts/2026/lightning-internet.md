---
title: "Does lightning knock home internet offline?"
date: "2026-12-07"
tags: ["research", "measurement", "ripe-atlas", "lightning"]
---

When lightning hits within 3 km of a home, the chance that its internet connection drops in the next ten minutes goes up about four times. That is about one disconnect for every hundred close strikes. Most of them show up at the same moment, about 90 seconds after the flash. I found this by combining two open datasets, RIPE Atlas probes in people's homes and the lightning strokes recorded by the Finnish Meteorological Institute.

![A day of lightning over the Nordic and Baltic countries](/img/lightning-internet/storm.webp)

*6 June 2019: 47,980 ground strokes recorded by FMI cross the region in 24 hours (yellow dots), and 119 RIPE Atlas probes in the region disconnect (grey circles). Eight of those disconnects came within 3 km and 10 minutes of a strike (red pulses). To protect the hosts, disconnects are drawn at the centre of a cell about 50 km wide, and only where a cell holds at least three probes. Lightning: FMI open data (CC BY 4.0). Map: Natural Earth.*

<!--more-->

## Two datasets that were never meant to meet

**RIPE Atlas** is a network of small measurement devices ("probes") that volunteers plug into their home routers. Each probe keeps a connection open to a RIPE Atlas controller, and RIPE publishes a log of every time that connection goes up or down. With thousands of probes logging since 2010, this is one of the best public records of when home internet connections drop.

**Lightning location networks** record each stroke with its time (to the microsecond), its position (often to a few hundred metres) and its peak current. Most of this data is commercial, but the Finnish Meteorological Institute publishes stroke-level data for the whole Nordic and Baltic region as open data, and the Swedish SMHI does the same for Sweden.

Put the two together and you can ask a simple question: when lightning strikes near a probe, does the probe disconnect?

That storms take home connections down is not new. ThunderPing pinged US home addresses during severe-weather alerts for eight years, and [Residential links under the weather](https://doi.org/10.1145/3341302.3342084) (SIGCOMM 2019) showed that thunderstorms cause more dropouts than heavy rain for every link type. But its weather came hourly from the nearest airport, its failures were seen every 11 minutes, and the paper leaves the cause open: wind, power cuts, or lightning. Stroke-level lightning data and a probe that logs its disconnects to the second allow a much closer look.

## The idea: line every strike up at zero

A single disconnect during a storm proves nothing. Connections drop all the time, and storms come with rain, wind and power cuts. So instead of looking at storms one by one, I took every time a ground stroke landed near a probe after at least an hour without any. I call that an *episode*. Then I lined all the episodes up so that the stroke is at time zero, and counted disconnects before and after.

Between 2012 and 2026, in 54–72° N, 2.5–33.5° E, there are 34,298 such episodes within 3 km of a home probe (2,110 different probes), and many more at larger distances. Here they all are at once:

![Every strike within 10 km of a home probe, stacked on the centre](/img/lightning-internet/composite.webp)

*Each grey dot is one home that had a strike within 10 km, drawn at its real distance from the strike but at a random angle, so no probe can be located. The clock runs from ten minutes before the strike to ten minutes after. Orange flashes are disconnects. The centre looks busier partly because close strikes are sampled more densely, so the chart at the bottom is the one to read: it shows disconnects per 1000 strikes within 3 km, and it fills in as the clock runs.*

Before the strike, homes drop at a low, steady rate. After it, the rate jumps, and for about 30 seconds around +90 s it shoots up.

## The 90-second spike

Here is the same data as a plain histogram, with strikes 10–20 km away for comparison:

![Disconnects per 1000 strikes, per 15 s, around the strike time](/img/lightning-internet/spike.png)

*Disconnects per 1000 strikes in 15-second bins. Orange: strike within 3 km. Black line: strike 10–20 km away.*

Within 3 km, the 10 minutes after a strike have **4.3 times** as many disconnects as the hour before (95 % interval 3.8–4.9), and 10.7 times as many as fair weather for the same probes. That is about **10 extra disconnects per 1000 close strikes**. Strikes 10–20 km away barely do anything.

Most of the excess sits in a spike between 75 and 105 seconds. Why would a home go offline 90 seconds after lightning, rather than at once?

It does go offline at once. We just hear about it later. The probe keeps its SSH session to the controller alive by sending a keepalive every 60 seconds (`ServerAliveInterval 60` in the probe software). If the probe or its modem dies at the strike, the controller only notices the silence after one or two missed keepalives:

![Why the disconnect is logged 60 to 120 seconds after the strike](/img/lightning-internet/keepalive.png)

*The probe sends a keepalive every 60 s. A failure at the strike is noticed one or two keepalives later, so it lands 60–120 s after the strike in the log.*

So the spike is what you would expect from equipment failing *at the instant of the strike*. A wind gust, a falling tree or a spreading power cut would not line up with one particular stroke to within 30 seconds, across thousands of independent storms. I inferred the 60–120 s delay from the probe's configuration rather than measuring it. The controller-side timeout is not documented, and unplugging a probe a few times would settle it.

## Is it the lightning, or just the storm?

This was the question I worried about most. Lightning comes with strong winds, heavy rain and power cuts, all of which can take a connection down. Here is why I think the lightning itself matters.

**The effect fades with distance.** The closer the strike, the bigger the jump.

![Rate ratio by distance from the strike](/img/lightning-internet/distance.png)

*Disconnect rate in the 10 minutes after the strike divided by the rate in the hour before, by distance. Lines are 95 % intervals.*

**Stronger strikes do more damage.** Strikes of 40 kA or more cause about twice as many extra disconnects as weak ones.

![Extra disconnects by peak current](/img/lightning-internet/current.png)

*Extra disconnects per 1000 strikes within 3 km, by peak current of the strike.*

**Better-located strikes give a bigger effect.** If the effect were only "a storm is around", it would not care how precisely we know where the stroke landed. It does: strokes located to 0.5 km or better give a ratio of 6.8 at 0–1 km, against 4.1 for the others. So the exact distance to the stroke matters.

**The spike ignores the wind.** The 90-second spike is the same on calm and gusty storm days (3.6 vs 3.1 per 1000), and it is still there when the close stroke is the only one within 10 km. When I compare near and far homes at the same storm intensity (same stroke density, same gusts), near homes still have 3.6 times the excess of homes 3–10 km away. Without that matching the ratio is 5.4, so about a third of the near/far gap is the storm and the rest is the lightning.

The slower part of the excess, outside the spike, could still partly come from storm cores. The weather data I have (ERA5 gusts) is too coarse to resolve them. On weather radar, the whole effect is concentrated in the strongest parts of storms, which is where the lightning is anyway.

## How do homes fail?

**Fibre doesn't save you.** I expected copper lines (DSL, cable) to be much worse than fibre, because copper carries surges in from outside. They are somewhat worse, but fibre homes are hit too.

![Extra disconnects by access technology](/img/lightning-internet/access.png)

*Extra disconnects per 1000 strikes within 3 km, by access technology (from probe tags and network operator). Lines are 95 % intervals. Wireless is driven by a few probes.*

The strike doesn't need to come down the internet line. It can come in through the power grid, or be induced in the house wiring, and take the router, the modem or the probe down.

**It's equipment, not people.** I thought some disconnects might be people unplugging their gear when a storm comes. If so, there should be fewer at night (people asleep) and reconnects should bunch up at the end of the storm. Neither happens.

**It's single homes, not neighbourhood power cuts.** Only 14 % of the post-strike disconnects have a neighbouring probe within 5 km going down at the same time, against 12 % in fair weather. Each home fails on its own.

**About half are reboots.** Probes report their uptime. After a close strike, about half of the disconnects come with a probe reboot (power lost, even briefly), against about a quarter in fair weather. The other half keep running but lose their link: the modem or the line went down.

**Some don't come back.** Probes that never reconnect within a week are 52 times more frequent after a close strike than in fair weather. That's 12 probes, likely fried.

## Caveats

This only covers the Nordic and Baltic countries, where open stroke-level lightning data exists, and RIPE Atlas hosts are probably better equipped than the average household. Probe locations are set by hand and only approximate, there is no open archive of power cuts to check against, and the 60–120 s detection delay is inferred rather than measured. If you host a probe in a thunderstorm area and want to help measure it, I'd love to hear from you.

Everything here uses public data: RIPE Atlas connection logs, FMI and SMHI lightning strokes, ERA5 reanalysis and EUMETNET OPERA radar. No probe identifier or location appears in this post. I used Claude as a coding and analysis assistant throughout.
