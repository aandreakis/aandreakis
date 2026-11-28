### Andreas Andreakis

Engineer and researcher working on **databases**, **data movement**, **Change-Data-Capture (CDC)**, and **distributed systems**. Previously platform engineering at Netflix, where I created [**DBLog**](https://netflixtechblog.com/dblog-a-generic-change-data-capture-framework-69351fb9099b) — the watermark-based incremental snapshot algorithm adopted by [Debezium](https://debezium.io/blog/2021/10/07/incremental-snapshots/) and [Apache Flink CDC](https://nightlies.apache.org/flink/flink-cdc-docs-stable/docs/connectors/flink-sources/mysql-cdc/).

**[aandreakis.com](https://aandreakis.com/)** · **[arXiv](https://arxiv.org/a/andreakis_a_1.html)** · **[Bluesky](https://bsky.app/profile/aandreakis.com)** · **[LinkedIn](https://www.linkedin.com/in/andreas-andreakis/)** · **[X](https://x.com/andreas0x)** · **[RSS](https://aandreakis.com/posts_feed)** · **[llms.txt](https://aandreakis.com/llms.txt)**

---

#### Writing

- **[Evolving from Pure CDC to Full Data Synchronization with DBLog-Based Incremental Snapshots](https://aandreakis.com/posts/evolving-from-pure-cdc-to-full-data-synchronization-with-dblog-based-incremental-snapshots)** *(Nov 2026)*
- **[A Verified Theoretical Basis for Incremental Snapshots in Debezium and Flink CDC](https://aandreakis.com/posts/a-verified-theoretical-basis-for-incremental-snapshots-in-debezium-and-flink-cdc)** *(Sep 2026)*
- **[Change-Data-Capture Doesn’t Solve Dual-Writes](https://aandreakis.com/posts/change-data-capture-doesnt-solve-dual-writes)** *(Aug 2026)*
- **[Snapshot-Equivalent Replay of a Live Table Without Taking a Full Snapshot](https://aandreakis.com/posts/snapshot-equivalent-replay-of-a-live-table-without-taking-a-full-snapshot)** *(Jun 2026)*
- **[I Vibe Coded My Old Netflix Project](https://aandreakis.com/posts/i-vibe-coded-my-old-netflix-project)** *(May 2026)*

#### Papers & Repositories

| Year | Paper | Repository |
| :--- | :--- | :--- |
| 2026 | [Extending DBLog-Based Incremental Snapshots to Handle Orphan Rows in CDC Pipelines](https://arxiv.org/abs/2611.10810) | [`dblog-orphan-rows-paper`](https://github.com/aandreakis/dblog-orphan-rows-paper) |
| 2026 | [Generalized DBLog: A Verified Contract for Interleaving Database Rows with a Change Log](https://arxiv.org/abs/2609.08160) | [`generalized-dblog-paper`](https://github.com/aandreakis/generalized-dblog-paper) |
| 2026 | [Machine-Checked Dual-Write Recovery from a Commit Log](https://arxiv.org/abs/2608.00501) | [`dual-write-recovery-paper`](https://github.com/aandreakis/dual-write-recovery-paper) |
| 2026 | [A Theoretical Study of DBLog: Certified Virtual Cuts for a Snapshot-Equivalent Replay of Live Databases](https://arxiv.org/abs/2605.31475) | [`dblog-theory-virtual-cuts-paper`](https://github.com/aandreakis/dblog-theory-virtual-cuts-paper) |
| 2020 | [DBLog: A Watermark Based Change-Data-Capture Framework](https://arxiv.org/abs/2010.12597) | [`dblog-impl`](https://github.com/aandreakis/dblog-impl) · [Overview](https://aandreakis.com/dblog-impl) · [Hydroscope TUI](https://aandreakis.com/dblog-impl/ops/tap-tui/docs) |

#### Talks

- **DBLog explained: the algorithm behind Incremental Snapshots in Debezium and Flink CDC** *(Oct 2026)* — [Video](https://www.youtube.com/watch?v=aJvqqiSM5qg)
- **A Verified Theoretical Basis for Incremental Snapshots in Debezium** *(Debezium Community Showcase, Ep. 1 · Oct 2026)* — [Video](https://youtu.be/o6XBwcXcO18?t=800) · [Slides (PDF)](https://github.com/aandreakis/generalized-dblog-paper/blob/main/talks/generalized-dblog-debezium-talk-2026-10-27.pdf)
