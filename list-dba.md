# Awesome MariaDB for DBAs

A curated list of awesome MariaDB resources, maintained by [Vettabase](https://vettabase.com) and sponsored by the [MariaDB Foundation](https://mariadb.org/).

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) Inspired by the `awesome-*` trend on GitHub.

This list is intended for Database Administrators. There are lists intended for other audiences. See [README.md](README.md).

## Contents

- [Articles and Videos](#articles-and-videos)
- [Ansible](#ansible)
- [Benchmarks](#benchmarks)
- [Chef](#chef)
- [Backups](#backups)
- [Containers](#containers)
- [High Availability](#high-availability)
- [Monitoring](#monitoring)
- [Sharding](#sharding)
- [Schema Versioning](#schema-versioning)
- [Security](#security)
- [Toolkits](#toolkits)
- [User Interfaces](#user-interfaces)

See the [key](#key) for explanations of the terms used in this list.

## Articles and Videos

* [Arch Linux MariaDB documentation](https://wiki.archlinux.org/title/MariaDB) - Includes post-install tasks and common problems resolution.
* [Introduction to Data Replication With MariaDB Using Docker Containers](https://dzone.com/articles/introduction-to-data-replication-with-mariadb-usin)
* [Customizing MariaDB Docker Images](https://hackernoon.com/customizing-mariadb-docker-images)
* [How to run Mariadb in Docker and Connect Remotely](https://www.youtube.com/watch?v=OabTOPOU2RU) (video)
* [How to Install & Use MariaDB with PHP](https://www.seidengroup.com/php-documentation/using-mariadb-with-php/) on IBM i
* [Everything You Need to Know About Replication Filters in MySQL and MariaDB](https://genexdbs.com/everything-you-need-to-know-about-replication-filters-in-mysql-and-mariadb/)
* [MariaDB semi-sync replication using containers](https://mariadb.org/mariadb-semi-sync-replication-using-containers/)
* [Is Galera trx_commit=2 and sync_binlog=0 evil?](https://mysqlquicksand.wordpress.com/2019/09/11/is-galera-trx_commit2-and-sync_binlog0-evil/)
* [InnoDB Durability](https://lists.mariadb.org/hyperkitty/list/discuss@lists.mariadb.org/thread/SY6YIADSASGFSGHFD2Z35WMU4KOLRAWE/#DVEELBZWT4FCMJBV6SRPVD3EHIE5PCG5) - mailing list discussion
* [Is InnoDB Buffer Pool big enough?](https://vettabase.com/is-innodb-buffer-pool-big-enough/) and [Can we shrink InnoDB Buffer Pool?](https://vettabase.com/can-we-shrink-innodb-buffer-pool/)
* [MariaDB connection ID](https://www.fromdual.com/mariadb_connection_id)
* [Database load balancing for MySQL and MariaDB with ProxySQL](https://severalnines.com/resources/whitepapers/database-load-balancing-for-mysql-and-mariadb-with-proxysql/)
* [Load-balancing MariaDB with ProxySQL](https://tnorbert.com/posts/load-balancing-mariadb-with-proxysql)
* [InnoDB deep dive: commit phase](https://medium.com/@arbaudie.it/innodb-deep-dive-commit-phase-20e9022e98d5)
* [Distributed, Multi-Database Transactions Involving MariaDB and PostgreSQL](https://vettabase.com/distributed-multi-database-transactions-involving-mariadb-and-postgresql/)
* [Setup A HA Galera Cluster On Debian / Ubuntu In 9 Easy Steps](https://www.techaddressed.com/tutorials/setup-ha-galera-cluster/)

**OS-Specific Articles**

* [How to install MariaDB on NetBSD?](https://www.librebyte.net/en/data-base/how-to-install-mariadb-on-netbsd/)

## Automation

Platforms and tools to automate MariaDB deployments.

### Ansible

Modules and collections:

- [Community.Mysql](https://docs.ansible.com/ansible/latest/collections/community/mysql/index.html) - This is the community MySQL collection distributed with Ansible. It works with MariaDB, but you need to be careful not to use MySQL-specific features. MariaDB-specific features are not supported.

Roles:

- [ansible-role-mariadb](https://github.com/fauust/ansible-role-mariadb) - This high quality role is used by the MariaDB Foundation for testing.
- [bertvv/ansible-role-mariadb](https://github.com/bertvv/ansible-role-mariadb) - Another production-grade role that removes unsafe defaults and handles configuration files in a completely dynamic manner.

Articles:

- [Automating MariaDB server Deployment and Database configuration with Ansible](https://meheraskri.medium.com/automating-mariadb-server-deployment-and-database-configuration-with-ansible-b5ebcc339ec3)
- [Creating dynamic configuration files with Ansible](https://vettabase.com/creating-dynamic-configuration-files-with-ansible/) - This article shows how to use Ansible and a Jinja template to automate the MariaDB configuration files creation.

### Chef

- [MariaDB Cookbook](https://supermarket.chef.io/cookbooks/mariadb) - Maintained by [Sous Chefs](https://www.sous-chefs.org/)

### Nomad

Articles:

- [MariaDB Galera Cluster with Hashicorp Nomad and Consul Connect](https://medium.com/@ituoga/mariadb-galera-cluster-with-hashicorp-nomad-and-consul-connect-5028af8364c0)

### Puppet

- [puppet-mariadb](https://github.com/NeCTAR-RC/puppet-mariadb) - Fork of PuppetLabs MySQL module, which supports MariaDB and Galera on RedHat and Debian
- [puppet-galera](https://github.com/markt-de/puppet-galera) - Manage MariaDB Galera Cluster or Percona XtraDB Cluster. Supports Galera Arbitrator. Supports both systemd and xinetd.

### Misc Automation Articles

- Video: [MariaDB features that all devops should know](https://www.youtube.com/watch?v=8lH7cDX0_a8&ab_channel=MariaDBFoundation)
- [How to Schedule Queries in MariaDB](https://www.getgalaxy.io/learn/glossary/how-to-schedule-queries-in-mariadb)

## Backups

**Tools**

| Project                                                               | MariaDB Support                      | License / Platform                        | Description           |
|-----------------------------------------------------------------------|--------------------------------------|-------------------------------------------|-----------------------|
| [Backup Manager](https://fromdual.com/fromdual-backup-manager-bman)   | YES                                  | Proprietary                              | Supports many types of backups. By FromDual. |
| [Databasement](https://github.com/David-Crty/databasement)            | YES                                  | [MIT](https://github.com/David-Crty/databasement/blob/main/LICENSE) | Self-hosted backup manager with web UI. Schedule, backup, and restore MySQL, PostgreSQL, MariaDB, SQLite & Redis to S3, SFTP, or local storage. |
| [maria-back-me-up](https://github.com/sapcc/maria-back-me-up)         | YES                                  | [Apache License 2](https://github.com/sapcc/maria-back-me-up/blob/master/LICENSE) | Incremental dumps on Kubernetes. Supports archival. |
| [mariadb-backup](https://mariadb.com/docs/server/server-usage/backup-and-restore/mariadb-backup/mariadb-backup-overview)        | YES                                  | Distributed with MariaDB                  | Online physical backups. |
| [mariabackup-script](https://github.com/paskinator/mariabackup-script)  | YES                                | [GPL3](https://github.com/paskinator/mariabackup-script/blob/main/LICENSE)    | Wrapper script for Mariabackup. Handles failed backups. |
| [mariadb-dump](https://mariadb.com/docs/server/clients-and-utilities/backup-restore-and-import-clients/mariadb-dump)               | YES                                  | Distributed with MariaDB                  | Logical backups of data and/or schema. |

**Articles**

- [Using MariaDB's binary log to restore a database after overwriting with old backup](https://orville.thebennettproject.com/articles/how-to-use-mariadb-10-binlog-to-restore-database/)
- [Backing up MariaDB Temporal Database](https://stackoverflow.com/a/57186022/9445059) (StackOverflow answer)

## Benchmarks

In this sections you'll find benchmarking tools to run some benchmarks by yourself, and links to authorative benchmarks made by others.

### Benchmarking Tools

We only include benchmarking tools with explicit support to MariaDB, because benchmarking requires a deep understanding of the tested technology.

| Project                                        | License / Platform                                                           | Notes     |
| ---------------------------------------------- | ---------------------------------------------------------------------------- | --------- |
| [HammerDB](https://www.hammerdb.com/)          | [GPL 3](https://github.com/TPC-Council/HammerDB/blob/master/LICENSE)         |           |
| [TAF-Perl](https://github.com/MariaDB/TAF)     | [GPL 2+](https://github.com/MariaDB/TAF/blob/main/LICENSE)                   |           |

**Videos and Articles on Benchmarking Tools**

- [Best practice benchmarking: Evaluating MariaDB performance - Steve Shaw - MariaDB Server Fest 2021](https://www.youtube.com/watch?v=cdNNKOrnd8I)
- [TAF: Deep Dive — A Deterministic Framework for Database Benchmarking](https://www.youtube.com/watch?v=DwCCNQ8w0R4)
- [A coffee with… Jonathan Miller, creator of TAF-Perl](https://www.youtube.com/watch?v=3_ZgUtCjSgc)

### Benchmarks

- [Sysbench on a medium server: MariaDB is faster than MySQL](https://smalldatum.blogspot.com/2024/07/sysbench-on-medium-server-mariadb-is.html), by Mark Callaghan
- [The Insert Benchmark: MariaDB, MySQL, small server, cached workload, some concurrency](https://smalldatum.blogspot.com/2024/04/the-insert-benchmark-mariadb-mysql_21.html)
- [MariaDB Performance : Openssl and wolfssl](https://kumar-mysql.blogspot.com/2026/05/mariadb-performance-openssl-and-wolfssl.html), by Amrendra Kumar
- [Consumer TPC-C Analysis on TideSQL v4.5.0, MyRocks and InnoDB in MariaDB v11.8.6 using HammerDB](https://tidesdb.com/articles/consumer-tpc-c-analysis-tidesql-v4-5-0-myrocks-mariadb-v11-8-6/), from TidesDB website
- [db-pairs-benchmark: PostgreSQL, MariaDB, ClickHouse, DuckDB and SQLite alone and in pairs, under equal CPU and memory budgets](https://github.com/GoldenEmperor1177/db-pairs-benchmark), by Rion Bora

## Containers

### Docker

- [mariadb image](https://hub.docker.com/_/mariadb) - Official image, maintained by MariaDB Foundation.
- [yobasystems/alpine-mariadb](https://github.com/yobasystems/alpine-mariadb) - MariaDB image based on Alpine Linux.
- [linuxserver/mariadb](https://hub.docker.com/r/linuxserver/mariadb) - Maintained by LinuxServer. Different configuration choices compared to the official image, for example the query cache is enabled on demand, rather than disabled. Supports customization via LinuxServer Docker mods.
- [mariadb-container](https://github.com/sclorg/mariadb-container) - Dockerfiles with a focus on OpenShift usage, but suitable for general use.

### Kubernetes

- [mariadb-operator](https://github.com/mariadb-operator) - Maintained by MariaDB plc.
- [Bitnami Galera Helm chart](https://artifacthub.io/packages/helm/bitnami/mariadb)

Articles:

- [MariaDB database clusters on Kubernetes - Pengfei Ma - MariaDB Server Fest 2020](https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-backup-restore-data-mariadb-galera-kubernetes-index.html) (video)
- [Bitnami package for MariaDB Galera](https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-app-doc/apps-charts-mariadb-galera-index.html)

## High-Availability

Resources about MariaDB replication and Galera cluster, as well as proxies and other tools that are useful in the high-availability environment.

| Project                                                                | MariaDB Support   | License / Platform |
|------------------------------------------------------------------------|-------------------|--------------------|
| [ClusterControl](https://docs.severalnines.com/docs/clustercontrol/)   | Yes               | Open Core          |
| [go-mysql](https://github.com/go-mysql-org/go-mysql)    | [YES](https://github.com/go-mysql-org/go-mysql/blob/master/mysql/const.go) | [MIT](https://github.com/go-mysql-org/go-mysql/blob/master/LICENSE) |
| [Replication Manager](https://signal18.io/products/srm)                | 10.0+             | GPL / Proprietary  |

**High-Availability Articles**

- MariaDB Galera:
  - [Pt 1: Installing a MariaDB Galera Cluster on Ubuntu 24.04](https://vettabase.com/installing-a-3-node-mariadb-galera-cluster-on-ubuntu-24-04-mariadb-galera-pt-1/)
  - [Pt 2: Deploying garbd (Galera Arbitrator Daemon)](https://vettabase.com/deploying-garbd-galera-arbitrator-daemon-mariadb-galera-pt-2/)
- [MariaDB Innovation: InnoDB-Based Binary Log](https://mariadb.org/mariadb-innovation-innodb-based-binary-log/)

### Proxies

In the list below, SQL-aware means that a proxy understands SQL statements, and is able to perform tasks like read-write splitting.

- [ProxySQL](https://proxysql.com/) - Open source, widely used proxy with full support for MariaDB. SQL-aware.
- [MariaDB MaxScale](https://mariadb.com/docs/maxscale) - Source available proxy maintained by MariaDB plc. SQL-aware.
- [HAProxy](https://www.haproxy.org/) - Open source, TCP proxy. Not SQL-aware.
  - [haproxy-galera](https://github.com/matthanley/haproxy-galera) - MariaDB Galera health check script for HAProxy.

**Proxy Articles**

- [MariaDB MaxScale 21.06 now released as GPL](https://mariadb.com/resources/blog/mariadb-maxscale-21-06-now-released-as-gpl/)

## Sharding

The following projects are either sharding components or sub-components that be used to create a sharding solution. There is no "out of the box" solution. Internal or database native options require your application to be aware and even manage the shards. External solutions will require bespoke backup and monitoring tooling for where the database shards are hosted across several servers.

| Project                                                             | MariaDB Support | License / Platform | Notes   |
|---------------------------------------------------------------------|-----------------|--------------------|---------|
| [MaxScale](https://mariadb.com/docs/maxscale/maxscale-archive/archive-of-2x.xx-versions/mariadb-maxscale-25-01/mariadb-maxscale-25-01-routers/mariadb-maxscale-2501-maxscale-2501-schemarouter) | YES         | Proprietary        | A query and connection router that is part of Maxscale. |
| [ProxySQL](https://proxysql.com/documentation/how-to-setup-proxysql-sharding/) | YES  | GPLv3              | Sharding in ProxySQL by User, Schema or Data. Sharding is based on rules which pattern match on incoming queries. |
| [Spider](https://mariadb.com/docs/server/server-usage/storage-engines/spider)                         | YES             | GPLv2              | A storage engine for table definition shards and connections to split tables among several servers. |

## Monitoring

| Project                                                             | MariaDB Support                                             | License / Platform                                         | Notes   |
|---------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------|---------|
| [Datadog](https://docs.datadoghq.com)                               | YES but see [known limitations](https://docs.datadoghq.com) | Proprietary in-premise or cloud                                                      |         |
| [Dolphie](https://github.com/charles-001/dolphie)                   | YES                                                         | [GPL3](https://github.com/charles-001/dolphie/blob/main/LICENSE) | [6]  |
| [golang-mariadbconsole](https://github.com/luiscontrerasdo/golang-mariadbconsole)  | YES                                          | [GPL3](https://github.com/luiscontrerasdo/golang-mariadbconsole/blob/main/LICENSE)   |         |
| [Monyog](https://webyog.com/product/monyog/)                        | YES                         | Proprietary   | [1] |
| [New Relic](https://newrelic.com)                                   | [YES](https://newrelic.com/instant-observability/mariadb)   | [Cloud](https://newrelic.com/pricing) |  |
| [PMM](https://docs.percona.com/percona-monitoring-and-management/)  | YES                                                         | [AGPL3](https://github.com/percona/pmm/blob/main/LICENSE) or cloud   | [2]     |
| [Prometheus MySQL Exporter](https://github.com/prometheus/mysqld_exporter)  | YES                           | [Apache 2](https://github.com/prometheus/mysqld_exporter/blob/main/LICENSE)   | 
| [Releem](https://releem.com/)                                       | YES                                                         | Proprietary in-premise or cloud                                                      |         |
| [SolarWinds](https://www.solarwinds.com/)                           | YES                                                         | Proprietary in-premise or cloud                             |         |
| [SolidPing](https://github.com/fclairamb/solidping) | YES | [AGPL3](https://github.com/fclairamb/solidping/blob/main/LICENSE) or cloud | [7] |
| [Splunk](https://www.splunk.com/)                                   | YES                                                         | Proprietary in-premise or cloud                             |         |
| [SSM](https://shatteredsilicon.net/mysql-monitoring-ssm/)           | YES                                                         | ?                                                | [3]     |
| [StatsD](https://github.com/statsd/statsd)                          | YES                                                         | [MIT](https://github.com/statsd/statsd/blob/master/LICENSE)   | [5]
| [Zabbix](https://www.zabbix.com/)                                | YES                         | [AGPL3](https://github.com/zabbix/zabbix/blob/master/COPYING)   | [4]

**Notes**

1. See their article: [MariaDB Monitoring](https://webyog.com/monitoring-mysql-and-mariadb-servers/).
2. See the [online demo](https://pmmdemo.percona.com).
3. PMM v1 fork.
4. See [agent gathering MariaDB metrics](https://www.zabbix.com/integrations/mysql)
5. Integrations between StatsD and MariaDB:
   - [Via Telegraf](https://www.influxdata.com/integrations/statsd-mariadb/);
   - [mysql-statsd](https://github.com/db-art/mysql-statsd)
6. Dolphie is a TUI that, by default, only connects metrics when a user is connected. Each user has her own shell, and every shell has independent recordings.
7. Availability monitoring only, not server metrics. The MySQL/MariaDB check opens a connection, pings the server, then runs a query you configure (default `SELECT 1`, but any read query works) and records the connect and query latency. It alerts when the connection or the query fails; it can run from several regions and from private networks through agents.

**Articles**

- [Monitoring MySQL, Percona Server, and MariaDB with the Elastic Stack](https://www.elastic.co/blog/monitoring-mysql-percona-server-and-mariadb-with-the-elastic-stack)
- Splunk: [Monitoring MariaDB and MySQL](https://community.splunk.com/t5/Community-Blog/Monitoring-MariaDB-and-MySQL/ba-p/703731)
- [Running Zabbix with MariaDB and Galera Active/Active Clustering](https://blog.zabbix.com/running-zabbix-with-mariadb-and-galera-active-active-clustering/31104/)

## Schema Versioning

| Project Name                                            | MariaDB Support | License / Platform |
| ------------------------------------------------------- | --------------- | ------------------ |
| [ByteBase](https://www.bytebase.com/)                   | [10.7+](https://www.bytebase.com/docs/introduction/supported-databases/) | Open source, proprietary, cloud |
| [ChronoVoyage](https://pypi.org/project/chronovoyage/)  | YES | MIT |
| [Flyway](https://flywaydb.org/)                         | [5.1, 10.11](https://documentation.red-gate.com/flyway/flyway-cli-and-api/supported-databases/mariadb) | [Apache 2](https://github.com/flyway/flyway/blob/main/LICENSE.txt) |
| [Liquibase](https://www.liquibase.com/)                 | [PARTIAL](https://www.liquibase.com/databases/mariadb-server) | [Proprietary](https://www.liquibase.com/pricing) or [Apache 2](https://github.com/liquibase/liquibase/blob/master/LICENSE.txt) |
| [migrate](https://github.com/golang-migrate/migrate)    | YES             | [MIT](https://github.com/golang-migrate/migrate/blob/master/LICENSE) |
| [Prisma Migrate](https://github.com/prisma/prisma)      | YES             | [Apache 2](https://github.com/prisma/prisma/blob/main/LICENSE) |
| [SchemaSmith](https://github.com/Schema-Smith/SchemaSmith) | 10.2+ | Source available ([SSCL v2.0](https://github.com/Schema-Smith/SchemaSmith/blob/main/LICENSE)) |
| [Skeema](https://www.skeema.io/)                     | [10.1+](https://www.skeema.io/docs/requirements/) | [Proprietary](https://www.skeema.io/download/) or [Apache 2](https://github.com/skeema/skeema/blob/main/LICENSE) |

## Security

**Tools**

| Project Name                                            | MariaDB Support | License |                                                           | Notes |
| ------------------------------------------------------- | --------------- | ------- |-----------------------------------------------------------|-------|
| [Acra](https://github.com/cossacklabs/acra)             | 10.3+           | [Apache2](https://github.com/cossacklabs/acra/blob/master/LICENSE)  | Database protection suite with field level encryption and intrusion detection. |
| [Can It Drop?](https://github.com/yz-tools/canitdrop)   | [YES](https://github.com/yz-tools/canitdrop#what-it-can-miss) | [MIT](https://github.com/yz-tools/canitdrop/blob/main/LICENSE) | Command-line tool that shows whether the account of an AI agent can change or delete data. Tested with seven MariaDB versions from 10.4 to 13.1. |
| [myldapsync](https://pypi.org/project/myldapsync/)      | YES             | GPL     | Synchronise MariaDB users with users in an LDAP directory. |
| [myanon](https://github.com/ppomes/myanon)              | YES             | [BSD-3-Clause](https://github.com/ppomes/myanon/blob/main/LICENSE.md) | Streaming anonymizer for MySQL/MariaDB dump files. Reads mysqldump from stdin, writes anonymized version to stdout. |
| [SecuRich](http://www.securich.com/)                    | YES             | [GPL2](https://github.com/darrencassar/securich/blob/master/COPYING.txt)  | Stored procedures library with user management and role implementation. Unmaintained, but useful with old MariaDB versions. |

**Articles**

- [Monitoring MariaDB Security with Wazuh](https://www.linkedin.com/pulse/monitoring-mariadb-security-wazuh-luis-contreras/)
- [Enforcing strong passwords for MariaDB users](https://vettabase.com/enforcing-strong-passwords-for-mariadb-users/)
- [Enabling Kerberos (MIT and AD) authentication for MariaDB Database Server](https://docs.cloudera.com/cdp-private-cloud-base/latest/installation/topics/cdpdc-enable-kerberos-mariadb.html)
- [MariaDB with Active Directory authentication via PAM module](https://techblog.jeppson.org/2017/12/mariadb-active-directory-authentication-via-pam-module/)

## Storage Engines

<!-- INCLUDE storage-engines -->
Legacy engines are not included in this list.

| Storage Engine    | Description                                                           | Notes
| ----------------- | --------------------------------------------------------------------- | -----
| [InnoDB](https://mariadb.com/docs/server/server-usage/storage-engines/innodb)    | Transactional engine, supports all MariaDB features.                  | Default.
| [MyRocks](https://mariadb.com/docs/server/server-usage/storage-engines/myrocks)  | Use RocksDB inside MariaDB. Transactional.  |
| [TideSQL](https://tidesdb.com/reference/tidesql/)                                | Use TidesDB inside MariaDB. Transactional.                            | 3rd party, not included.
| [VIDEX ](https://mariadb.com/docs/server/server-usage/storage-engines/videx-storage-engine) | What-if query optimisation analyses.                                  |
| [ARCHIVE](https://mariadb.com/docs/server/server-usage/storage-engines/archive)  | High compression rate, high insertion speed, append-only, no indexes. |
| [Aria](https://mariadb.com/docs/server/server-usage/storage-engines/aria)        | Crash-safe but not transactional.                                     |
| [BLACKHOLE](https://mariadb.com/docs/server/server-usage/storage-engines/blackhole)  | Similar to `/dev/null`, all inserted data disappear. |
| [CONNECT](https://mariadb.com/docs/server/server-usage/storage-engines/connect)  | Read and write data to heterogeneous external data sources.           |
| [MEMORY](https://mariadb.com/docs/server/server-usage/storage-engines/memory-storage-engine)  | Keeps data in-memory only.                                            |
| [OQGRAPH](https://mariadb.com/docs/server/server-usage/storage-engines/oqgraph-storage-engine) | Works with graph data.                                                |
| [SEQUENCE](https://mariadb.com/docs/server/server-usage/storage-engines/sequence-storage-engine) | Virtual tables that return a sequence of numbers.                     |
| [S3](https://mariadb.com/docs/server/server-usage/storage-engines/s3-storage-engine)  | Archive data to S3. Tables can still be queries.                      |
| [SphinxSE](https://mariadb.com/docs/server/server-usage/storage-engines/sphinx-storage-engine) | A bridge to the Sphinx database.
| [SPIDER](https://mariadb.com/docs/server/server-usage/storage-engines/spider)    | Shard data across MariaDB instances.    |
<!-- END INCLUDE -->

## Toolkits

| Project                                                                              | MariaDB Support                | License           | Language                   | Description   |
|--------------------------------------------------------------------------------------|--------------------------------|-------------------|----------------------------|---------|
| [common_schema](https://github.com/shlomi-noach/common_schema)                       | YES                            | [GPL2](https://github.com/shlomi-noach/common_schema/blob/master/LICENSE)                                                                                                                                                     | Stored Procedures          | A library of stored procedures for DBAs. Includes a parser for its own language, QueryScript, and a debugger. |
| [myflames](https://github.com/vgrippa/myflames)                                      | YES                            | [CDDL-1.0](https://github.com/vgrippa/myflames/blob/master/LICENSE)                                                                                                                                                           | Python                     | Visualizes MariaDB `ANALYZE FORMAT=JSON` (and MySQL `EXPLAIN ANALYZE FORMAT=JSON`) as interactive SVG flame graphs, bar charts, treemaps, and Visual Explain diagrams. Includes an advisor panel with tuning suggestions. Stdlib-only, no external dependencies. |
| [Percona Toolkit](https://www.percona.com/software/database-tools/percona-toolkit)   | YES                            | [GPL2](https://github.com/percona/percona-toolkit/blob/3.x/COPYING)                                                                                                                                                           | Perl                       | A set of Perl scripts for MariaDB and MySQL administration.
| [SQLAxe](https://github.com/djberube/sqlaxe/) | MySQL | [MIT](https://github.com/djberube/sqlaxe/blob/main/LICENSE) | Python | Tool to manipulate SQL files. Based on SQLGlot, that currently doesn't support any MariaDB specific syntax. |
| [ReliaDB EXPLAIN Analyzer](https://github.com/Mughees52/mysql-explain-analyzer) | YES | [MIT](https://github.com/Mughees52/mysql-explain-analyzer/blob/main/LICENSE) | TypeScript (Vue 3) | Browser-based MariaDB and MySQL EXPLAIN visualizer with issue detection, index recommendations, and query rewrites. Supports MariaDB ANALYZE table and JSON formats. 100% client-side. |
| [RowSafe](https://github.com/rowsafe/rowsafe) | NOT VERIFIED | [Apache 2](https://github.com/rowsafe/rowsafe/blob/main/LICENSE) | Go | CLI for MariaDB health checks, session and index diagnostics, and configuration recommendations. |
| [VIDEX](https://github.com/bytedance/videx) | [MariaDB](https://github.com/bytedance/videx/issues/1#event-19390857570) | [GPL2, MIT](https://github.com/bytedance/videx/blob/main/LICENSES.md) | MariaDB plugin + Python | The Disaggregated, Extensible [VI]rtual in[DEX] Engine for What-If Analysis. |

## User Interfaces

<!-- INCLUDE user-interfaces -->
**GUIs**

| Project Name                                                                | MariaDB Support                                 | Platforms             | Licence    | Notes |
|-----------------------------------------------------------------------------|-------------------------------------------------|-----------------------|--------------------|-------|
| [Beekeeper Studio](https://www.beekeeperstudio.io/)                         | [YES](https://beekeeperstudio.io/db/mariadb-client)  | Linux, MacOS, Windows | BOTH               | [4]   |
| [Database Workbench](https://www.upscene.com/database_workbench/) | [NOT VERIFIED](https://www.upscene.com/database_workbench/database-development-tool-for-mysql-and-mariadb)  | Windows               | Proprietary         |       |
| [DataGrip](https://www.jetbrains.com/datagrip/)                             | [YES](https://www.jetbrains.com/datagrip/features/) | Linux, MacOS, Windows | Proprietary     |       |
| [DBeaver](https://dbeaver.io/)                                              | [NOT VERIFIED](https://dbeaver.com/databases/)  | Linux, MacOS, Windows | BOTH               |       |
| [dbForge Studio for MySQL](https://www.devart.com/dbforge/mysql/studio/)    | YES                                             | Windows               | Proprietary         |       |
| [dbForge Edge](https://www.devart.com/dbforge/edge/features.html)           | YES                                             | Windows               | Proprietary         |       |
| [DbVisualizer](https://www.dbvis.com/)                                      | [YES](https://www.dbvis.com/database/mariadb/)  | Native: Linux, Windows; JVM: Linux, MacOS, Windows | BOTH               |       |
| [Harlequin](https://harlequin.sh/)                                          | MySQL                                           | Python                | Open Source          |       |
| [HeidiSQL](https://www.heidisql.com/)                                       | YES                                              | Windows               | Open Source         |       |
| [LibreOffice Base](https://www.libreoffice.org/discover/base/)              | [NOT VERIFIED](https://www.libreoffice.org/discover/base/) | Linux, MacOS, Windows | Open Source      | [1]   |
| [Navicat](https://www.navicat.com/)                                         | [YES]([https://www.navicat.com/en/products/navicat-for-mysql-feature-matrix](https://navicat.com/en/products/navicat-for-mariadb))   | Linux, MacOS, Windows | Proprietary |       |
| [ocelotgui](http://ocelot.ca/)                                              | YES                                             | Linux                 | Open Source          |       |
| [OpenOffice Base](https://www.openoffice.org/product/base.html)             | [MySQL](https://www.openoffice.org/product/base.html) | Linux, MacOS, Windows | Open Source           | [2]   |
| [Seqora](https://seqora.dev/)                                               | [YES](https://seqora.dev/guide/other-engines/)  | MacOS, Windows        | Proprietary         | [4]   |
| [OrcaQ](https://github.com/cin12211/orca-q)                                 | [YES](https://github.com/cin12211/orca-q)                   | Linux, MacOS, Web     | [MIT](https://github.com/cin12211/orca-q/blob/main/LICENSE) |       |
| [Sequelpro](https://www.sequelpro.com/)                                    | PARTIAL                                         | MacOS                 | Open Source                  | [3]   |
| [SQLPro Studio](https://www.sqlprostudio.com/)                              | NOT VERIFIED                                    | MacOS, Windows, iOS   | Proprietary |       |
| [SQLyog](https://webyog.com/product/sqlyog/)                                | NOT VERIFIED                                    | Windows               | Proprietary         |       |
| [TablePlus](https://tableplus.com/)                                         | [NOT VERIFIED]([https://dbeaver.com/databases/](https://docs.tableplus.com/))  | Linux, MacOS, Windows, iOS | Proprietary      |       |
| [Toad Edge](https://toadworld.com/)                                         | NOT VERIFIED                                    | MacOS, Windows, Jenkins plugin | Proprietary |       |
| [Valentina Studio](https://valentina-db.com/)                               | [NOT VERIFIED](https://valentina-db.com/en/database-management) | Linux, MacOS, Windows      | Proprietary  |       |
| [VisuaLeaf](https://visualeaf.com/database/mariadb/)                        | [YES](https://mariadb.com/docs/server/clients-and-utilities/graphical-and-enhanced-clients/visualeaf) | Linux, MacOS, Windows | Proprietary |       |
| [whodb](https://github.com/clidey/whodb)       | YES | Go                         | [Apache 2](https://github.com/clidey/whodb/blob/main/LICENSE) |  |

Notes

1. LibreOffice Base is a generic data visualization frontend. To learn how to use it with MariaDB, see the [MariaDB KB](https://mariadb.com/docs/server/clients-and-utilities/graphical-and-enhanced-clients/libreoffice-base).
2. Apache OpenOffice is the project from which LibreOffice was originally forked. LibreOffice became more popular over time, so consider LibreOffice Base as well. OpenOffice Base does not support MariaDB. However it supports MySQL and ODBC drivers, so in practice it should work with MariaDB for standard use cases.
3. At the time of writing, MariaDB support is only mentioned in the `README.md` file. A quick [search on GitHub](https://github.com/search?q=repo%3Asequelpro%2Fsequelpro%20mariadb&type=code) shows that this support is currently limited to version identification, some permissions and a TODO note.
4. Seqora has a free edition and a paid Pro edition. It is tested against MariaDB 11.4. MariaDB's `SEQUENCE` objects get their own folder and page, separate from `AUTO_INCREMENT` counters, and query plans are read from `ANALYZE FORMAT=JSON`. It does not read MariaDB's column histograms yet, so the inspector shows no column statistics on MariaDB.
4. Beekeeper Studio displays MariaDB-specific column types such as UUID and INET6, and these columns can be created by typing the type name. The type dropdown currently suggests MySQL types only.

**Web Interfaces**

| Project Name                                                                | MariaDB Support                                 | Platforms             | License            | Notes |
|-----------------------------------------------------------------------------|-------------------------------------------------|-----------------------|--------------------|-------|
| [Adminer](https://www.adminer.org/)                                         | NOT VERIFIED                                    | PHP                   | Apache2 or GPL2    |       |
| [Express Admin](https://github.com/simov/express-admin/)                                   | YES                                             | NodeJS                | [MIT](https://github.com/simov/express-admin/blob/main/LICENSE)    | [1] |
| [LibreDB Studio](https://github.com/libredb/libredb-studio)                 | [YES](https://github.com/libredb/libredb-studio/blob/main/docs/providers/mysql.md#11-mariadb-and-the-other-mysql-protocol-engines) | Node.js               | [MIT](https://github.com/libredb/libredb-studio/blob/main/LICENSE) | [2] |
| [phpMyAdmin](https://www.phpmyadmin.net/)                                   | YES                                             | PHP                   | [GPL2](https://github.com/phpmyadmin/phpmyadmin/blob/master/LICENSE)                |    |
| [Prisma Studio](https://www.prisma.io/studio)                               | YES                                           | Node.js               | [Apache 2](https://github.com/prisma/prisma/blob/main/LICENSE)           |  |

1. Express Admin is a NodeJS tool for easy creation of administrative interfaces, data entry forms and data visualisation MariaDB and other databases.
2. LibreDB Studio is a self-hosted SQL IDE that runs in the browser. It was tested against MariaDB 12.3, including the `PACKAGE` and `SEQUENCE` object types that MySQL does not have. Its server metrics come from `performance_schema`, which MariaDB ships disabled, so those figures stay empty until it is enabled.

**TUIs**

| Project Name                                                                | MariaDB Support                                 | Platforms             | License  |
|-----------------------------------------------------------------------------|-------------------------------------------------|-----------------------|--------------------|
| [DBCrust](https://github.com/clement-tourriere/dbcrust)                     | YES                                             | Rust                  | [MIT](https://github.com/clement-tourriere/dbcrust/blob/main/LICENSE) |
| [mycli](https://www.mycli.net/)                                             | YES                                             | Python                | Open Source        |
| [usql](https://github.com/xo/usql)                                          | [YES](https://github.com/xo/usql?tab=readme-ov-file#supported-database-schemes-and-aliases)                                    | Linux, MacOS, Windows | [MIT](https://github.com/xo/usql/blob/master/LICENSE) |       |

**Pagers**

The mentioned TUIs can use any pager to visualise the results of long queries. But it's worth mentioning that at least one specific page for MariaDB and MySQL exists.

| Project Name                                                                | MariaDB Support                                 | Platforms             | License  |
|-----------------------------------------------------------------------------|-------------------------------------------------|-----------------------|--------------------|
| [mypager](https://github.com/romuald/mypager)                               | YES                                             | Perl                  | [Apache 2](https://github.com/romuald/mypager/blob/master/LICENSE) |
<!-- END INCLUDE -->

## Key

<!-- INCLUDE key -->
Meaning of the terms used in this list.

### MariaDB Support

Some of the sections include resources that were created for MySQL, or for both MariaDB and MySQL. The extent of MariaDB support is not always optimal. For those resources, we indicate the MariaDB support level as follows:

- `YES`: The documentation states that the resource fully supports MariaDB, or full support was verified. A statement like "Supports MySQL/MariaDB" is not considered a proof of full MariaDB support, because the author might assume that what works on MySQL will work on MariaDB equally well.
- `MySQL`: Officially supports MySQL, but not MariaDB.
- `NOT VERIFIED`: Officially supports MySQL and MariaDB but we do not know whether full support for MariaDB is implemented.
- `PARTIAL`: We are aware of relevant bugs or missing features.

If you disagree about a project's MariaDB Support indication, please report a bug.

### License

The license column might need a better name.

- `Cloud` - Available as a cloud service.
- `Proprietary` - Source is available, but software is not Open Source.
- `Open Source` - The license is [approved by OSI](https://opensource.org/licenses).
- For software that uses a single, open source, well-known license we sometimes indicate the license name.

For non-cloud software, we ancourage you to verify the license where relevant. Indicating a specific license is usually a simplification, because an application could be distributed with multiple licenses, or it might include libraries that use different licenses.
<!-- END INCLUDE -->


---

Copyright 2024 2025 2026 Vettabase Ltd and contributors.

Awesome MariaDB list is licensed under [CC BY-SA 4.0 license](https://creativecommons.org/licenses/by-sa/4.0/).
