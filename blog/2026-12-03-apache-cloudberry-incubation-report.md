---
slug: apache-cloudberry-incubation-report-202611
title: "Apache Cloudberry Incubation Report - November 2026"
description: "2.2.0 is out, and we're starting the graduation discussion!"
authors: [asfcloudberry]
tags: [Incubation]
image: /img/blog/apache-cloudberry-incubation-report.png
---

:::note

This Cloudberry incubation report summarizes our major progress from August 2026 to October 2026. It is adapted from the [Apache Incubator Report November 2026](https://cwiki.apache.org/confluence/spaces/INCUBATOR/pages/462816298/November2026#cloudberry), with some modifications for readability.

:::

<!-- truncate -->

## Highlights

- **Apache Cloudberry (Incubating) 2.2.0 released.** Released on November 6 with more than 1,400 commits since 2.1.0, covering the core repository, `cloudberry-backup`, `cloudberry-pxf`, and `cloudberry-go-libs`. Thanks to Leonid Borchuk for serving as release manager. See the [release announcement](/blog/announce-apache-cloudberry-2.2.0).
- **Graduation discussion starting.** With 2.2.0 out, the community agreed to start the graduation discussion on the `dev@cloudberry` and `general@incubator` mailing lists.
- **New committer.** Alena Rybakina joined as a committer on November 6 for her work on ORCA and planner fixes, VACUUM statistics, and code reviews.
- **Cloudberry Command Center donation.** The donation vote passed on August 14 and IP clearance on September 7. The repository transfer to the ASF is in progress.

## Community

- **Activity.** From August to October, 183 pull requests from 31 authors were merged into the main repository, plus 69 more across the sub-repositories. More than 10 people made their first commit to the main repository. In total, 36 people from several organizations (including HashData, Yandex, ZTE, Alibaba, and Tantor Labs) and many individual contributors authored merged pull requests.
- **Open discussions and decisions.** The community held five public bi-weekly meetings, and all votes took place on public mailing lists. New technical proposals on GitHub Discussions and the dev list included Iceberg support in `datalake_fdw`, logical replication between clusters, VACUUM statistics, runtime filters, bundling pgvector, continuous SQLancer fuzzing, and vectorized execution as an extension. After discussion, `pxf_fdw` was moved out of the core and is now maintained in `cloudberry-pxf`.
- **Easier contribution.** Active contributors were added as repository collaborators so their pull requests can run CI without waiting for approval, and GitHub auto-merge was enabled for several repositories.
- **Responsible AI use.** The community discussed an AI-assisted experiment to rebase onto PostgreSQL 19, focusing on how to keep code quality and ownership clear.
- **Events.** Cloudberry had a booth with a live demo of the upcoming 3.0 at SmartData 2026 (Moscow, September 23), and Max Yang gave a Cloudberry talk at PGConf.Asia 2026 (November 17-18).

## Project

### Core

- **Main branch (upcoming 3.0):** Kicked off the 3.0 release discussion with a GitHub milestone to track the work. Highlights so far:
  - `datalake_fdw` Iceberg MVP in progress, with Parquet read and write through Arrow and S3 storage I/O merged.
  - ORCA parallel append and in-place UPDATE plans for append-optimized tables.
  - `pg_query_state` in `gp_stats_collector`, and vector, full-text, and hybrid search tools in the MCP server.
  - Many planner, executor, and security fixes, several of them found by fuzzing.
  - `pxf_fdw` and `gpmapreduce` removed from the core.
- **2.x stable branch:** Upgraded the PostgreSQL kernel to 14.10, backported upstream CVE fixes, and cherry-picked more than 75 commits from the main branch.

### Ecosystem

- **`cloudberry-pxf`:** Shipped with 2.2.0. Started PXF 3.0, which aligns its version with Cloudberry and moves to Java 17, Spring Boot 3.5, and Tomcat 10.
- **`cloudberry-backup`:** Shipped with 2.2.0. Added database filters to gpbackman, and CI now tests against both main and the 2.x stable branch.
- **Third-party tools:** WAL-G 3.0.9 was released. SQLancer now supports Cloudberry and has already found several long-standing bugs. CloudDM, BladePipe, LibreDB Studio, and Tabularis added Cloudberry support.

### Release, CI, and packaging

- The 2.2.0 release took three release candidates: RC1 and RC2 were cancelled to fix license compliance issues found in review, and RC3 passed both the PPMC and IPMC votes. Apache Cloudberry is now registered in the ASF export control (ECCN) matrix.
- Added CI for the gpMgmt Behave tests (which have already exposed and fixed bugs in several management utilities), WAL replication tests, and Ubuntu 26.04 LTS. Meson build support is ready for review.

### Website and documentation

- Added an AI documentation assistant and an "Open in ChatGPT / Claude" option on documentation pages.
- Launched the [sizing calculator](/sizing/) and the [Cloudberry Core Internals handbook](/core-internals/).
- Updated the documentation for 2.2.0 and added ecosystem pages for the new third-party tools.

## Maturity, Releases, and Committers

- **Maturity:** Nearing graduation.
- **Last release:** November 6, 2026 - Apache Cloudberry (Incubating) 2.2.0.
- **Last committer elected:** November 6, 2026 - Alena Rybakina.

---

## Join Us

Apache Cloudberry follows the principle of open and transparent governance. You can follow our [quarterly incubation reports](https://whimsy.apache.org/board/minutes/Cloudberry.html) to stay updated on key community events and project progress.

Get involved with the community:

* **GitHub**: [github.com/apache/cloudberry](https://github.com/apache/cloudberry)
* **Slack**: [Join our Slack workspace](https://join.slack.com/t/asf-cloudberry/shared_invite/zt-3um34r7hf-Sh~6jG6hVxlQJo1tbhK2sw)
* **Discord**: [Join our Discord server](https://discord.gg/GJrz3Fxf6y)
* **Mailing Lists**: [lists.apache.org/list.html?dev@cloudberry.apache.org](https://lists.apache.org/list.html?dev@cloudberry.apache.org)
* **Website**: [cloudberry.apache.org](https://cloudberry.apache.org)
