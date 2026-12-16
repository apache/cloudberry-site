---
title: "Apache Cloudberry 2026 Review: A Modern Kernel, Two Releases, and the Road to Graduation"
description: "Looking back at Apache Cloudberry in 2026: the PostgreSQL 16 kernel, releases 2.1.0 and 2.2.0, seven new committers, a growing ecosystem, and the start of the graduation discussion."
source: https://cloudberry.apache.org/blog/apache-cloudberry-2026-review
---

# Apache Cloudberry 2026 Review: A Modern Kernel, Two Releases, and the Road to Graduation

2026 was the year Apache Cloudberry (Incubating) went from building its foundation to running at full pace.

The community shipped two Apache releases, merged the PostgreSQL 16 kernel into the `main` branch, welcomed seven new committers and one new PPMC member, accepted the donation of a new satellite project, and, by the end of the year, began the discussion about graduating from the Apache Incubator.

This post looks back at the year across the project, the community, and the ecosystem, and at what comes next.

<!-- truncate -->

## 2026 at a Glance

| Milestones | Description |
|---|---|
| Apache releases | 2 ([2.1.0](/blog/announce-apache-cloudberry-2.1.0) in April, [2.2.0](/blog/announce-apache-cloudberry-2.2.0) in November) |
| PostgreSQL kernel | `main` moved from 14.4 to **16.9**; the 2.x stable branch moved from 14.4 to **14.15** |
| New committers | 7 |
| New PPMC members | 1 |
| Public bi-weekly meetings | 20, starting January 30 |
| New satellite project | [Command Center](/blog/introducing-apache-cloudberry-command-center), donated by the Yandex Cloud team |
| Incubation maturity | From "Community building" to **"Nearing graduation"** |

## Releases: Two Apache Releases, Four Components

### Apache Cloudberry 2.1.0 (April)

[Apache Cloudberry 2.1.0](/blog/announce-apache-cloudberry-2.1.0) was released on April 14, the project's second Apache release. It was also the first Apache release for two important components, `cloudberry-pxf` and `cloudberry-backup`, and the first time the community provided convenience RPM and DEB packages.

Highlights included the experimental UDP2 interconnect protocol, an MCP server for connecting Cloudberry to LLM-based tools, LZ4 compression for PAX, fast `ANALYZE` for append-optimized tables, ORCA improvements such as CTE pruning, and the completed move from `greenplum_path.sh` to `cloudberry-env.sh`. Thanks to Dianjin Wang for serving as release manager.

### Apache Cloudberry 2.2.0 (November)

[Apache Cloudberry 2.2.0](/blog/announce-apache-cloudberry-2.2.0) followed on November 6 with more than 1,400 commits since 2.1.0. It was the widest release so far, with coordinated releases of the core database, PXF, Backup, and, for the first time, `cloudberry-go-libs`. Thanks to Leonid Borchuk for serving as release manager.

2.2.0 brought:

* **Tracking upstream PostgreSQL:** the 2.x kernel moved from PostgreSQL 14.4 to 14.10, one minor release at a time, with 41 CVE fixes that 2.1.0 does not have.
* **Six new extensions:** `diskquota`, `gp_stats_collector`, `gp_relsizes_stats`, `reject_partition_fullscan`, `try_convert`, and `yezzey`.
* **Query processing and observability:** intra-segment parallel table scan in ORCA, parallel Hash Full Join and Right Join, AQUMV for multi-table joins, and new interconnect statistics views.
* **Platforms and packaging:** Rocky Linux 8, 9, and 10 and Ubuntu 22.04 and 24.04, all tested in CI; automated DEB and RPM builds for x86_64 and ARM64; and relocatable RPMs that let several major versions live side by side.
* **Ecosystem components:** `pxf_stat_activity` and Java 17 support in PXF; `gpbackman` and `gpbackup_exporter` in Backup.

The 2.2.0 cycle needed three release candidates: RC1 and RC2 were cancelled to fix license compliance issues found during review, and RC3 passed both the PPMC and IPMC votes. This is the Apache release process working as intended, and the lessons learned are now captured in the release runbook for future release managers.

## The Kernel: PostgreSQL 16 Lands on `main`

The largest engineering effort of the year was the PostgreSQL kernel upgrade:

* **`main` moved to PostgreSQL 16.9 (June).** Started in 2025, the upgrade absorbed more than 5,730 upstream commits from PostgreSQL 15 and 16, and was the first major kernel upgrade driven by a broad group of community contributors since the project joined the Incubator. See the [announcement](/blog/postgresql16-for-apache-cloudberry-202606) for what it brings.
* **The 2.x stable branch tracks PostgreSQL 14 minor releases.** Instead of waiting for the next major upgrade, the 2.x line moves one minor release at a time and cherry-picks security fixes as they are published. It is now at PostgreSQL 14.15. Special thanks to PPMC member [@reshke](https://github.com/reshke) for the sustained effort behind this work.
* **Next releases.** The community has started planning **Apache Cloudberry 3.0**, the first release based on the PostgreSQL 16 kernel, and has also started the discussion of **Apache Cloudberry 2.3** on the stable line.

## Beyond the Kernel: What's Cooking on `main`

Work on the `main` branch, which will become 3.0, moved forward in many areas:

* **Lakehouse:** an Iceberg MVP for `datalake_fdw`, with Parquet read and write through Arrow and S3 storage I/O merged.
* **Optimizer and executor:** ORCA parallel append, in-place `UPDATE` plans for append-optimized tables, and a long list of planner and executor correctness fixes.
* **Observability:** `pg_query_state` support in `gp_stats_collector`, and work on detailed VACUUM statistics.
* **AI:** vector, full-text, and hybrid search tools in the Cloudberry MCP server.
* **Quality:** [SQLancer](https://github.com/sqlancer/sqlancer) now supports Cloudberry and has already found several long-standing bugs.
* **Build system:** Meson build support is ready for review, alongside the existing autoconf build.
* **A leaner core:** `pxf_fdw` moved to `cloudberry-pxf`, and legacy code such as `gpmapreduce` and `gppc` was removed from the core.

New proposals discussed on the dev mailing list and GitHub Discussions also included logical replication between clusters, runtime filters, bundling pgvector, and vectorized execution as an extension.

## Community: More People, Shared Responsibility

### New committers and PPMC members

In 2026, the PPMC welcomed seven new committers:

* [Rose Duan](/blog/welcoming-rose-duan-as-a-new-apache-cloudberry-committer)
* [Xiaoyu Liu](/blog/welcoming-xiaoyuliu-as-a-new-apache-cloudberry-committer)
* [Nikolay Antonov](/blog/welcoming-nikolayantonov-as-a-new-apache-cloudberry-committer)
* Robert Mu
* [Anton Kurochkin](/blog/welcoming-anton-kurochkin-as-a-new-apache-cloudberry-committer)
* [Liu Shengsong](/blog/welcoming-liushengsong-as-a-new-apache-cloudberry-committer)
* [Alena Rybakina](/blog/welcoming-alena-rybakina-as-a-new-apache-cloudberry-committer)

In April, [Leonid Borchuk was elected to the PPMC](/blog/welcoming-leonid-borchuk-as-a-new-apache-cloudberry-ppmc-member) for his work on incubation reports, community meetings, code review, and project direction.

The new committers come from different organizations and countries and work on different parts of the project: the kernel, the optimizer, PXF, Backup, Go tooling, and ecosystem integrations. This diversity is exactly what a healthy Apache community needs.

### Contributors

To make contributing easier, active contributors were added as repository collaborators so their pull requests run CI without waiting for approval, and GitHub auto-merge was enabled for several repositories.

We hope to see more contributors grow into committers and PPMC members in the coming year. Code, reviews, documentation, testing, release work, and community outreach all count. If you are interested, the [contribution guide](/contribute) is a good place to start.

### Open communication

* **Bi-weekly community meetings.** Started on January 30, the public [bi-weekly meetings](/community/bi-weekly-meetings) became a regular place to coordinate releases, kernel work, testing, ecosystem projects, and governance. The community held 20 meetings in 2026, with minutes and recordings published for everyone.
* **New real-time channels.** After the previous Slack workspace became unavailable, the community set up a [new Slack workspace and a Discord server](/blog/moving-forward-new-slack-workspace-and-discord-server). The mailing lists remain the primary channel, and all votes took place on public mailing lists.
* **Responsible AI use.** The community discussed guidelines for using AI tools responsibly, including AI-assisted code review, while following ASF copyright and attribution expectations and keeping code ownership clear.

## Events: Meeting Users Around the World

Cloudberry community members shared the project at events in Asia and Europe throughout the year:

* **Apache Cloudberry Meetup, Shenzhen** (January), with 30+ attendees.
* **Apache Cloudberry Meetup, Moscow**, with public recordings and an article on Habr that brought new user feedback.
* **PGConf.dev 2026**, with two community members as speakers.
* **[Community Over Code Asia 2026](/blog/apache-cloudberry-at-community-over-code-asia-2026)** (Beijing, August 7–9): seven Cloudberry sessions, a booth, and an in-person community gathering on incubation, graduation, and community development.
* **Saint Highload 2026**, with a session on PAX by Leonid Borchuk.
* **SmartData 2026** (Moscow, September 23): a Cloudberry booth with a live demo of the upcoming 3.0.
* **PGConf.Asia 2026** (November 17–18): a Cloudberry talk by Max Yang.

## Ecosystem: Growing Around the Database

### A new satellite project: Command Center

In May, the Yandex Cloud team proposed donating Command Center, a monitoring tool for Cloudberry clusters. The PPMC accepted the donation in August, IP clearance completed in September, and in December the code was imported to [apache/cloudberry-command-center](https://github.com/apache/cloudberry-command-center). Command Center works with the `gp_stats_collector` extension shipped in 2.2.0 to show live sessions, query plans and metrics, and per-host resource usage. See [Introducing Command Center for Apache Cloudberry](/blog/introducing-apache-cloudberry-command-center) to get involved.

### Apache Cloudberry satellite projects

* **`cloudberry-pxf`:** first Apache release with 2.1.0; Java 17 and 21 support, `pxf_stat_activity`, Testcontainers-based tests for ClickHouse, Oracle, MS SQL Server, and S3, and the start of PXF 3.0 with Spring Boot 3.5 and Tomcat 10. In November, the new `pxf-iceberg` plugin was merged, giving PXF users a PXF-native way to read and write Apache Iceberg tables, with Hive Metastore and REST catalogs, filter pushdown, and partitioned tables. It complements the FDW-based Iceberg work in `datalake_fdw`.
* **`cloudberry-backup`:** first Apache release with 2.1.0; migration to GitHub Actions, Go 1.25, `gpbackman` for managing backups, and `gpbackup_exporter` for Prometheus monitoring.
* **`cloudberry-go-libs`:** completed ASF compliance work and shipped its first release with 2.2.0, giving downstream tools such as WAL-G a versioned dependency.

### Third-party tools and integrations

Following the upstream-first approach, more tools now work with Cloudberry out of the box:

* **[WAL-G](https://github.com/wal-g/wal-g)** added PAX incremental backups and released 3.0.9.
* **[Odyssey](https://github.com/yandex/odyssey)** 1.5.1 was released, with Cloudberry support documented on the website.
* **[SQLancer](https://github.com/sqlancer/sqlancer)** added Cloudberry support for automated bug finding.
* **CloudDM, BladePipe, LibreDB Studio, and Tabularis** added Cloudberry support.
* Community members developed **Kubernetes operators** for Cloudberry.
* Collaboration with **[Apache MADlib](https://madlib.apache.org/)** on native Cloudberry support continued.

## CI, Packaging, and Developer Experience

A lot of important work happened behind the scenes:

* **Broader test coverage.** Testing was one of the biggest investments of the year. Many test suites that existed in the source tree but never ran in CI now run on every pull request, adding more coverage across SQL regression tests, TAP tests, unit tests, gpMgmt Behave tests (on single-host and multi-host clusters), SQLancer fuzz testing, and assert-enabled debug builds.
* **More platforms.** CI was consolidated from per-OS workflows into matrix-based Rocky Linux and Ubuntu workflows, now covering Rocky Linux 8, 9, and 10 and Ubuntu 22.04, 24.04, and 26.04 LTS.
* **Packaging.** A source-release-based workflow builds convenience packages for the core, PXF, and Backup.
* **Code cleanup.** Legacy and unused code is being removed step by step, such as `gpmapreduce` and `gppc`, to keep the codebase easier to maintain.
* **Build.** Better macOS build portability.
* The Go toolchain moved to 1.25 across the development images and Go-based repositories.

## Website and Documentation

The website kept improving for users and contributors:

* [PXF documentation](/pxf/) now lives on the Cloudberry website.
* New pages: [Powered by](/powered-by), project history, What's New in Apache Cloudberry, backward-incompatible changes from Greenplum 6.x, the extension modules reference, the upgrade guide within 2.x, and the bi-weekly meetings page.
* New tools: the [sizing calculator](/sizing/) and the [Cloudberry Core Internals handbook](/core-internals/) for developers who want to understand the database internals.
* AI-friendly docs: an Ask AI documentation assistant, "Open in ChatGPT / Claude" options, and `llms.txt` for AI assistants.
* The site was upgraded to Docusaurus 3.10.2 and Node 24.

## On the Road to Graduation

In the August incubation report, the project marked itself as **"Nearing graduation"** for the first time. With 2.2.0 released, the community agreed to start the graduation discussion on the `dev@cloudberry` and `general@incubator` mailing lists. To track the progress in the open, the community keeps a [Graduation Checklist](/community/graduation-checklist).

Looking at where the project stands today:

* three Apache releases since entering the Incubator, with a release process that is documented and repeatable;
* eleven committers and one PPMC member added since entering the Incubator, from several organizations;
* open decision-making through mailing lists, public votes, and public bi-weekly meetings; and
* a growing set of satellite projects and ecosystem integrations.

There is still work to do, and the community will keep working with our mentors and the Incubator to meet every requirement.

## Looking Ahead to 2027

Here are some of the things the community plans to work on next:

* **Apache Cloudberry 3.0**, the first release on the PostgreSQL 16 kernel, together with the stabilization and performance work around it.
* **Apache Cloudberry 2.3 and continued 2.x maintenance**, so users on the stable line keep getting fixes.
* **New capabilities**, such as Iceberg support in `datalake_fdw`, more parallel execution, better observability, and AI-related features.
* **Satellite projects:** PXF 3.0 and the first Apache release of Command Center.
* **Graduation**, by continuing the discussion with the Incubator and growing a diverse, sustainable community.

## Thank You

None of this would have happened without our contributors, committers, PPMC members, mentors, users, event organizers, and everyone who joined a discussion, filed an issue, reviewed a pull request, or gave a talk. Thank you for making 2026 a great year for Apache Cloudberry.

We look forward to building 2027 together with you.

## Stay Connected

Apache Cloudberry follows the principle of open and transparent governance. You can follow our [quarterly incubation reports](https://whimsy.apache.org/board/minutes/Cloudberry.html) to stay updated on key community events and project progress.

Get involved with the community:

* **GitHub**: [github.com/apache/cloudberry](https://github.com/apache/cloudberry)
* **Bi-weekly meetings**: [cloudberry.apache.org/community/bi-weekly-meetings](/community/bi-weekly-meetings)
* **Slack**: [Join our Slack workspace](https://join.slack.com/t/asf-cloudberry/shared_invite/zt-3um34r7hf-Sh~6jG6hVxlQJo1tbhK2sw)
* **Discord**: [Join our Discord server](https://discord.gg/GJrz3Fxf6y)
* **Mailing Lists**: [lists.apache.org/list.html?dev@cloudberry.apache.org](https://lists.apache.org/list.html?dev@cloudberry.apache.org)
* **Website**: [cloudberry.apache.org](https://cloudberry.apache.org)
