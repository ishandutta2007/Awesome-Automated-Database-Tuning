<p align="center">
  <img src="assets/banner.svg" alt="Awesome Automated Database Tuning" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Database-Tuning/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Automated-Database-Tuning?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Automated Database Tuning

> **Top Automated Database Tuning, AI/ML Knob Optimizers, Index Advisors, SQL Query Analyzers & Database Observability Tools** 🌟 Star this repository if you find it useful! 🌟

A curated, SEO-friendly directory of the best **open-source automated database tuning software**, **AI/ML-driven database configuration & knob optimizers** (OtterTune alternatives), **automatic index advisors & hypothetical index testing engines** (Dexter / HypoPG / pganalyze alternatives), **SQL query optimizers & execution plan visualizers** (EverSQL alternatives), **full-stack database observability platforms** (Percona PMM / Postgres Exporter), and **commercial SaaS database tuning platforms** for **PostgreSQL, MySQL, MariaDB, MongoDB, and TimescaleDB**.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [📇 Automated Index Advisors & Hypothetical Index Testing Engines](#-automated-index-advisors--hypothetical-index-testing-engines)
  - [🤖 ML-Driven Database Configuration & Knob Auto-Tuners](#-ml-driven-database-configuration--knob-auto-tuners)
  - [🔍 SQL Query Optimizers, Rewriters & Execution Plan Visualizers](#-sql-query-optimizers-rewriters--execution-plan-visualizers)
  - [📊 Full-Stack Open-Source Database Performance Monitoring & Observability](#-full-stack-open-source-database-performance-monitoring--observability)
  - [🧹 PostgreSQL & MySQL Performance Diagnostic, Bloat & Vacuum Toolkits](#-postgresql--mysql-performance-diagnostic-bloat--vacuum-toolkits)
  - [🚀 Database Load Testing, Replay & Benchmarking Suites](#-database-load-testing-replay--benchmarking-suites)
- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

> All repositories below are sorted by GitHub Stars_Count (descending).

### 📇 Automated Index Advisors & Hypothetical Index Testing Engines

* [SOAR (SQL Optimizer And Rewriter - Xiaomi)](https://github.com/XiaoMi/soar) [![Stars](https://img.shields.io/github/stars/XiaoMi/soar?style=social&color=white)](https://github.com/XiaoMi/soar/stargazers) - Open-source automated SQL quality inspection, query rewriting, and index recommendation engine for MySQL and MariaDB.
* [SQLAdvisor (Meituan)](https://github.com/Meituan-Dianping/SQLAdvisor) [![Stars](https://img.shields.io/github/stars/Meituan-Dianping/SQLAdvisor?style=social&color=white)](https://github.com/Meituan-Dianping/SQLAdvisor/stargazers) - Open-source SQL index optimization tool for MySQL that parses SQL ASTs and analyzes table cardinality to output optimal index recommendations.
* [Dexter](https://github.com/ankane/dexter) [![Stars](https://img.shields.io/github/stars/ankane/dexter?style=social&color=white)](https://github.com/ankane/dexter/stargazers) - Automatic index advisor for PostgreSQL that analyzes slow query logs and `pg_stat_statements` to recommend and test optimal indexes using HypoPG.
* [HypoPG](https://github.com/HypoPG/hypopg) [![Stars](https://img.shields.io/github/stars/HypoPG/hypopg?style=social&color=white)](https://github.com/HypoPG/hypopg/stargazers) - Essential open-source PostgreSQL extension adding support for hypothetical/virtual indexes so tuning tools can evaluate `EXPLAIN` plans without disk or CPU overhead.
* [Index Advisor (Supabase)](https://github.com/supabase/index_advisor) [![Stars](https://img.shields.io/github/stars/supabase/index_advisor?style=social&color=white)](https://github.com/supabase/index_advisor/stargazers) - Open-source PostgreSQL extension that analyzes arbitrary SQL queries and recommends indexes to minimize startup and total execution costs.
* [pg_qualstats](https://github.com/powa-team/pg_qualstats) [![Stars](https://img.shields.io/github/stars/powa-team/pg_qualstats?style=social&color=white)](https://github.com/powa-team/pg_qualstats/stargazers) - PostgreSQL extension collecting statistics on predicates (`WHERE` and `JOIN` clauses) to automatically identify missing single-column and composite indexes.

### 🤖 ML-Driven Database Configuration & Knob Auto-Tuners

* [MySQLTuner](https://github.com/major/MySQLTuner-perl) [![Stars](https://img.shields.io/github/stars/major/MySQLTuner-perl?style=social&color=white)](https://github.com/major/MySQLTuner-perl/stargazers) - Widely adopted open-source Perl diagnostic script that inspects MySQL, MariaDB, and Percona Server metrics to recommend buffer pool, cache, and connection tuning adjustments.
* [pgtune](https://github.com/le0pard/pgtune) [![Stars](https://img.shields.io/github/stars/le0pard/pgtune?style=social&color=white)](https://github.com/le0pard/pgtune/stargazers) - Classic open-source PostgreSQL configuration calculator generating tuned `postgresql.conf` parameters based on hardware specs and workload type.
* [OtterTune (Open-Source Core)](https://github.com/cmu-db/ottertune) [![Stars](https://img.shields.io/github/stars/cmu-db/ottertune?style=social&color=white)](https://github.com/cmu-db/ottertune/stargazers) - Pioneering open-source automatic database management system developed at CMU using machine learning (Gaussian Process Regression) to tune PostgreSQL and MySQL configuration knobs.
* [Tuning-Primer](https://github.com/BMDan/tuning-primer.sh) [![Stars](https://img.shields.io/github/stars/BMDan/tuning-primer.sh?style=social&color=white)](https://github.com/BMDan/tuning-primer.sh/stargazers) - Open-source shell script analyzing MySQL status variables to provide actionable memory and query cache tuning recommendations.
* [timescaledb-tune](https://github.com/timescale/timescaledb-tune) [![Stars](https://img.shields.io/github/stars/timescale/timescaledb-tune?style=social&color=white)](https://github.com/timescale/timescaledb-tune/stargazers) - Official CLI tool for tuning PostgreSQL and TimescaleDB configuration parameters (`postgresql.conf`) based on available system memory and CPU cores.

### 🔍 SQL Query Optimizers, Rewriters & Execution Plan Visualizers

* [Bytebase](https://github.com/bytebase/bytebase) [![Stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers) - Open-source database DevSecOps and schema migration platform featuring automated SQL review rules to catch unindexed queries and anti-patterns before production.
* [SQLGlot](https://github.com/tobymao/sqlglot) [![Stars](https://img.shields.io/github/stars/tobymao/sqlglot?style=social&color=white)](https://github.com/tobymao/sqlglot/stargazers) - No-dependency Python SQL parser, transpiler, and rule-based optimizer capable of rewriting and simplifying complex analytical SQL queries across 20+ dialects.
* [Yearning](https://github.com/cookieY/Yearning) [![Stars](https://img.shields.io/github/stars/cookieY/Yearning?style=social&color=white)](https://github.com/cookieY/Yearning/stargazers) - Open-source MySQL SQL audit and query optimization platform offering automated syntax checks, index suggestions, and slow query review workflows.
* [Apache Calcite](https://github.com/apache/calcite) [![Stars](https://img.shields.io/github/stars/apache/calcite?style=social&color=white)](https://github.com/apache/calcite/stargazers) - Industry-standard open-source dynamic data management framework featuring a cost-based SQL query optimizer and relational algebra engine.
* [PEV2 (Postgres Explain Visualizer 2 - Dalibo)](https://github.com/dalibo/pev2) [![Stars](https://img.shields.io/github/stars/dalibo/pev2?style=social&color=white)](https://github.com/dalibo/pev2/stargazers) - Open-source web visualization tool that turns verbose PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` JSON/text output into interactive flamegraphs and bottleneck highlights.

### 📊 Full-Stack Open-Source Database Performance Monitoring & Observability

* [Postgres Exporter (Prometheus)](https://github.com/prometheus-community/postgres_exporter) [![Stars](https://img.shields.io/github/stars/prometheus-community/postgres_exporter?style=social&color=white)](https://github.com/prometheus-community/postgres_exporter/stargazers) - Official open-source Prometheus exporter for scraping granular PostgreSQL internals, buffer cache hit ratios, and lock contention metrics.
* [MySQLd Exporter (Prometheus)](https://github.com/prometheus/mysqld_exporter) [![Stars](https://img.shields.io/github/stars/prometheus/mysqld_exporter?style=social&color=white)](https://github.com/prometheus/mysqld_exporter/stargazers) - Official open-source Prometheus exporter for MySQL and MariaDB server metrics, InnoDB buffer pool stats, and query throughput.
* [Percona Monitoring and Management (PMM)](https://github.com/percona/pmm) [![Stars](https://img.shields.io/github/stars/percona/pmm?style=social&color=white)](https://github.com/percona/pmm/stargazers) - Best-of-breed open-source database observability, Query Analytics (QAN), and tuning platform for PostgreSQL, MySQL, MongoDB, and Valkey.
* [pgwatch](https://github.com/cybertec-postgresql/pgwatch) [![Stars](https://img.shields.io/github/stars/cybertec-postgresql/pgwatch?style=social&color=white)](https://github.com/cybertec-postgresql/pgwatch/stargazers) - Flexible, self-contained open-source PostgreSQL metrics monitor and Grafana dashboard suite for tracking slow queries, locks, and bloat.
* [PoWA (PostgreSQL Workload Analyzer)](https://github.com/powa-team/powa) [![Stars](https://img.shields.io/github/stars/powa-team/powa?style=social&color=white)](https://github.com/powa-team/powa/stargazers) - Open-source PostgreSQL performance tool collecting `pg_stat_statements`, `pg_qualstats`, and wait events to provide automated index suggestions and workload dashboards.

### 🧹 PostgreSQL & MySQL Performance Diagnostic, Bloat & Vacuum Toolkits

* [pgHero](https://github.com/ankane/pghero) [![Stars](https://img.shields.io/github/stars/ankane/pghero?style=social&color=white)](https://github.com/ankane/pghero/stargazers) - Open-source performance dashboard for PostgreSQL highlighting slow queries, missing indexes, duplicate indexes, unused indexes, and vacuum health.
* [pgBadger](https://github.com/darold/pgbadger) [![Stars](https://img.shields.io/github/stars/darold/pgbadger?style=social&color=white)](https://github.com/darold/pgbadger/stargazers) - Ultra-fast open-source PostgreSQL log analyzer generating comprehensive HTML performance reports, slow query histograms, and checkpoint bottlenecks.
* [pg_repack](https://github.com/reorg/pg_repack) [![Stars](https://img.shields.io/github/stars/reorg/pg_repack?style=social&color=white)](https://github.com/reorg/pg_repack/stargazers) - Open-source PostgreSQL extension that removes table and index bloat online without holding heavy exclusive locks like `VACUUM FULL`.
* [pt-query-digest (Percona Toolkit)](https://github.com/percona/percona-toolkit) [![Stars](https://img.shields.io/github/stars/percona/percona-toolkit?style=social&color=white)](https://github.com/percona/percona-toolkit/stargazers) - Essential open-source command-line tool for analyzing MySQL, PostgreSQL, and MongoDB slow query logs to rank top resource-consuming queries.

### 🚀 Database Load Testing, Replay & Benchmarking Suites

* [sysbench](https://github.com/akopytov/sysbench) [![Stars](https://img.shields.io/github/stars/akopytov/sysbench?style=social&color=white)](https://github.com/akopytov/sysbench/stargazers) - Scriptable multi-threaded open-source benchmark tool for evaluating OLTP database throughput and latency under tuned configurations.
* [BenchBase (formerly OLTPBench)](https://github.com/cmu-db/benchbase) [![Stars](https://img.shields.io/github/stars/cmu-db/benchbase?style=social&color=white)](https://github.com/cmu-db/benchbase/stargazers) - Multi-DBMS open-source SQL benchmarking framework supporting TPC-C, TPC-H, YCSB, and Wikipedia workloads.
* [pgreplay-go](https://github.com/gocardless/pgreplay-go) [![Stars](https://img.shields.io/github/stars/gocardless/pgreplay-go?style=social&color=white)](https://github.com/gocardless/pgreplay-go/stargazers) - Open-source PostgreSQL log replay utility for reproducing production query workloads against staging instances to validate index and knob changes.

---

## 🌐 Sector Overview & Market Dynamics

The **Database Performance Monitoring and Tuning** market is valued at approximately **$2.0B–$2.2B** (2025) for dedicated database performance monitoring systems—and **$3.1B–$3.8B** across broader database monitoring software—projected to grow at an **11%–13% CAGR** through the early 2030s.

The sector is **moderately to highly fragmented** (not a winner-take-all market), split across four distinct layers: cloud-native APM/observability giants (Datadog, Dynatrace), hyperscaler native tooling (AWS Performance Insights, Azure Monitor), dedicated enterprise DBA vendors (SolarWinds, Redgate, Quest), and specialized AI-driven tuning/index-advisor platforms (pganalyze, Aiven/EverSQL).

---

## ☁️ SaaS / Hosted Platforms

> Sorted by company size (revenue / valuation) descending.

| Platform | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[MongoDB Atlas Performance Advisor](https://www.mongodb.com/products/platform/atlas-database)** | ~$2.94B TTM revenue / ~$25B–$27B market cap | **Flex:** ~$8/mo ($0.011/hr)<br>**Dedicated M10:** ~$57/mo ($0.08/hr) | **Free Forever (M0):** 512 MB storage, shared vCPU/RAM, ~100 ops/sec, no automated backups | Built-in database tuning engine in MongoDB Atlas that monitors slow queries in real time and recommends optimal indexes and schema improvements. |
| **[SolarWinds Database Performance Monitor (DPM)](https://www.solarwinds.com/database-performance-monitor)** | ~$300M+ annual revenue / ~$4.4B PE buyout valuation | **$142/database/mo** (billed annually) | **30-day free trial:** Full-featured SaaS trial; no permanent free tier | SaaS database performance monitoring and tuning solution providing per-second query response analytics across MySQL, PostgreSQL, MongoDB, and Redis. |
| **[EverSQL (Aiven AI Database Optimizer)](https://www.eversql.com)** | $100M+ ARR / $3B valuation (Aiven) | **Legacy standalone:** ~$29/mo<br>**Continuous AI:** Included in Aiven platform plans | **Free Forever:** Free manual single-query optimization; Aiven free DB tier capped at 1 CPU, 1 GB RAM, 1 GB storage, 20 max connections | AI-powered SQL query optimizer and automated index advisor for PostgreSQL, MySQL, MariaDB, and AWS Aurora that rewrites slow queries automatically. |
| **[OtterTune (Commercial / Enterprise)](https://ottertune.com)** | $14.6M total funding / ~$48M implied Series A valuation | **$110/database instance/mo** (Standard plan) | **30-day free trial:** Complimentary Standard tier trial (per-instance & schedule limits); no permanent free tier | AI-powered database optimization service leveraging machine learning to automatically tune PostgreSQL and MySQL knobs, indexes, and autovacuum settings. |
| **[pganalyze](https://pganalyze.com)** | ~$880K est. ARR (bootstrapped) | **$149/mo** (Production, 1 server)<br>**$399/mo** (Scale, up to 4 servers) | **14-day free trial:** Full cloud trial; no permanent free tier | Comprehensive PostgreSQL performance monitoring and automated tuning platform offering Index Advisor, EXPLAIN plan insights, vacuum monitoring, and query optimization. |

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Database-Tuning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Database-Tuning&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Automated Database Tuning**! 🙏

If this curated list helped you discover a tool, optimize a slow query, or tune your production database:
- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your engineering team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source database tuning tools, index advisors, or SaaS platforms.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
