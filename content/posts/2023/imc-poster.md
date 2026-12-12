---
title: "How do you query billions of traceroutes on one server?"
date: "2023-10-24"
tags: ["research", "poster", "imc2023"]
---

Measurement platforms like RIPE Atlas collect hundreds of millions of traceroutes a day, and analysing them at that scale means either writing your own programs or using proprietary systems that are not open to the public. MetaTrace is a free, open-source way to store and query them on a single server, built on the ClickHouse database. On one day of RIPE Atlas data (202 million traceroutes), it answers filtering queries 552 times faster than a multiprocessed Rust program, and it can filter a 6-year CAIDA Ark dataset of 6 billion traceroutes in 240 seconds. We presented it as a poster at ACM IMC 2023 in Montreal.

![How a materialized view speeds up a predicate query](/img/imc-metatrace/materialized-view.webp)

*The same query on two copies of the data. Orange rows match the question. In the main table they are spread everywhere, so the query has to read every block. The materialized view is sorted by the answer first, so all the matching rows sit together, and ClickHouse's index lets the query read only the two blocks that hold them.*

<!--more-->

## Why build this?

Traceroute datasets keep growing, and everyday questions about them ("what is the minimum RTT between these two hosts?", "which traceroutes cross this AS?") take time to answer at that scale. We also want to build *reactive* measurements, where we pick the next traceroutes from the results of past ones. For that we need fast queries over a lot of history.

Large operators and platforms already process billions of traceroutes with proprietary systems like BigQuery. We want to give the research community something open and free that runs on hardware a research group already has.

## Two kinds of queries

Most of what we compute on traceroutes, like the RTT between a source and a destination, or AS-level paths to study specific networks such as Tier 1s or CDNs, falls into two types of queries:

- **Aggregate queries** summarise the data, for example the minimum RTT over a set of traceroutes.
- **Predicate queries** return only the traceroutes that meet a condition, for example the ones that cross a particular AS.

## Why ClickHouse?

Traceroute data is written once and never modified, so we wanted a database built for fast reads. ClickHouse is designed for reads and aggregations, and functions like `groupArray` make complex aggregate queries easy to write. In our own setup it was faster than MySQL and PostgreSQL by orders of magnitude, even on simple queries. It is not necessarily the best tool for traceroutes, but it has served us reliably for several years, and its SQL-like language is easy to pick up.

## One row per reply

ClickHouse stores data by column, so the schema has one row per reply to a traceroute probe. Each row holds the fields of that probe and its ICMP reply (the probe's TTL, the address that replied, the RTT, and so on), plus the fields that identify the traceroute it belongs to, such as the flow identifier and the timestamp.

![A traceroute stored as one row per reply](/img/imc-metatrace/schema.png)

*Each reply becomes one row (a subset of the columns in the released code). The flow is the probe's ports and protocol, and it separates the paths of a load-balanced traceroute.*

Traceroute tools send TTL-limited probes and typically get ICMP replies back, so their results can be stored this way. A predicate query then loads only the columns it tests. To bring in other datasets, we also released [pantrace](https://github.com/dioptra-io/pantrace), which converts between common traceroute formats, including the MetaTrace one.

## Making it fast

ClickHouse reads data in blocks of rows, ordered by the table's *sorting key*. A good sorting key means fewer blocks to read and better compression. The main table is sorted by (source, destination, timestamp).

A table has only one sorting key, so it can't be ordered for every predicate. MetaTrace gets around this with ClickHouse **materialized views**, tables built from the result of a query, here sorted by (predicate, source, destination, timestamp). The predicate can be a set of columns, or the result of an aggregate query per traceroute. The matching traceroutes end up next to each other, and ClickHouse's index on the sorting key points the query straight at the blocks that hold them (the animation above). MetaTrace then fetches the full traceroutes from the main table with the matching keys, again through its index. In the released code, these sorted copies are implemented as ClickHouse projections. They do cost disk space. The poster calls the increase reasonable because the views are sorted and compress well, and even with them MetaTrace takes 25 % less space than the compressed JSON source data.

To attach metadata such as the AS number or the location of an IP address, MetaTrace uses ClickHouse **dictionaries**, radix trees that map IP prefixes to values. The tree can be parameterised by date, so each traceroute gets the metadata that was valid when it was run.

## How fast is it?

We tested MetaTrace on 202 million traceroutes from one day of RIPE Atlas.

![Query time of MetaTrace against alternatives](/img/imc-metatrace/speedups.png)

*Query time relative to MetaTrace on 202 million RIPE Atlas traceroutes, log scale. The predicate query selects traceroutes by reply IP address. On the aggregate query, MetaTrace and plain ClickHouse both take 11 seconds.*

- **Predicate queries**: selecting the traceroutes by reply IP address is 552 times faster than with a multiprocessed Rust program, and 3.4 times faster than the same data in ClickHouse without MetaTrace's optimizations.
- **Aggregate queries** are 62 times faster than the Rust program. MetaTrace processes the 202 million traceroutes in 11 seconds. Plain ClickHouse takes the same 11 seconds here because it uses the same sorting key, and the materialized views only help predicate queries.
- **Storage** is 25 % smaller than the compressed JSON source data.
- **Memory** peaks at 1.6 GB, on the aggregate query, and predicate queries stay under 80 MB. Loading the data peaks at about 5 GB.
- **Loading** the day into ClickHouse takes about an hour, the time of about six Rust queries, so it pays off once you run more than a handful of queries.

Performance scales linearly with the amount of data. On a single server, a predicate query over 6 years and 6 billion CAIDA Ark traceroutes takes 240 seconds.

This is a two-page poster abstract. The details of the setup, and the numbers for each query, are in the [technical report](https://hal.science/hal-04198068).

---

Paper: *Towards a Publicly Available Framework to Process Traceroutes with MetaTrace*

**Matthieu Gouel**, Omar Darwich, Maxime Mouchet, Kevin Vermeulen

Paper on ACM library: https://dl.acm.org/doi/abs/10.1145/3618257.3625001

Paper in Open Access: https://hal.science/hal-04218315v1/document

Technical report: https://hal.science/hal-04198068

Source code of MetaTrace: https://github.com/dioptra-io/metatrace

## How to cite

```bibtex
@inproceedings{gouel2023poster,
  title={Poster: Towards a Publicly Available Framework to Process Traceroutes with MetaTrace},
  author={Gouel, Matthieu and Darwich, Omar and Mouchet, Maxime and Vermeulen, Kevin},
  booktitle={Proceedings of the 2023 ACM Internet Measurement Conference (IMC '23)},
  pages={728--729},
  year={2023},
  address={Montreal, QC, Canada},
  publisher={ACM},
  doi={10.1145/3618257.3625001}
}
```
