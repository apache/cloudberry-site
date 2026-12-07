---
slug: introducing-apache-cloudberry-command-center
title: "Introducing Command Center for Apache Cloudberry"
description: "Command Center, a monitoring tool for Apache Cloudberry donated by the Yandex Cloud team, is now developed at apache/cloudberry-command-center. Come and join us."
authors: [asfcloudberry]
tags: [Announcement]
image: /img/blog/202612-Command-Center-for-Apache-Cloudberry.png
---

**Command Center for Apache Cloudberry (Incubating)** is now part of the Apache Cloudberry project. The codebase was donated by the Yandex Cloud team, and thanks to Leonid Borchuk for coordinating the donation. The code now lives at [apache/cloudberry-command-center](https://github.com/apache/cloudberry-command-center), and development continues there in the open.

<!-- truncate -->

## What it is

Command Center helps with the daily work of operating and monitoring Apache Cloudberry clusters, and gives users a visual tool to see what is happening in the cluster. With it you can:

- See live sessions and queries, including blocked and waiting sessions.
- Inspect a query's text, plan and runtime metrics across segments.
- Check CPU, memory, disk and spill per host.
- Cancel or terminate queries and sessions, and move queries between resource groups.
- Use the Web UI, or the gRPC, HTTP and CSV APIs.
- Optionally archive query history to files or ClickHouse.

It works together with the `gp_stats_collector` extension, which ships with Apache Cloudberry 2.2.0 and collects query telemetry inside the database. A Command Center agent runs on each host, and the coordinator agent aggregates the data for the whole cluster.

## How it got here

The donation was discussed on the dev mailing list in May 2026, accepted by a PPMC [vote](https://lists.apache.org/thread/mdb7cpdrvly99lpgccjwdyjs36xzly1g) in August, and cleared through the Incubator's [IP clearance](https://incubator.apache.org/ip-clearance/cloudberry-command-center.html) in September. In December the repository was imported to the ASF. Since then, we have added Apache license headers, contributor docs and CI, and renamed the project from its old `yagpcc` name.

Command Center has not had an Apache release yet. It is an early project, which makes this a good time to help shape it.

## Get involved

Everyone is welcome to join:

- **Try it and report problems.** [Open an issue](https://github.com/apache/cloudberry-command-center/issues/new/choose) for anything that breaks.
- **Tell us what you need.** Which views, metrics or alerts do you rely on every day? We have opened some [feature issues](https://github.com/apache/cloudberry-command-center/issues) to start the discussion; comment on them or open your own.
- **Contribute code, docs or design.** The agent is written in Go and the Web UI in React with TypeScript. See [CONTRIBUTING.md](https://github.com/apache/cloudberry-command-center/blob/main/CONTRIBUTING.md) to get started.

You can reach us through:

- Repository: https://github.com/apache/cloudberry-command-center
- Mailing list: https://lists.apache.org/list.html?dev@cloudberry.apache.org
- Discussions: https://github.com/apache/cloudberry/discussions
- Slack: https://join.slack.com/t/asf-cloudberry/shared_invite/zt-3um34r7hf-Sh~6jG6hVxlQJo1tbhK2sw
- Discord: https://discord.com/invite/GJrz3Fxf6y
