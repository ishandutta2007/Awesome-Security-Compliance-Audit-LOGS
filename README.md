<p align="center">
  <img src="assets/banner.svg" alt="Awesome Security & Compliance Audit Logs Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-bleeviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Security-Compliance-Audit-LOGS"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Security-Compliance-Audit-LOGS?style=flat-square&color=gold" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Compliance-Audit-LOGS

## 🔍 Top Security & Compliance Audit Logs Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Immutable Audit Logging, Tamper-Evident Log Storage, Linux/Kubernetes & Database Audit Collectors, Log Routing & Redaction Pipelines & Forensic Search*  

**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security & Compliance Audit Logs**. These systems capture, normalize, cryptographically verify, archive, and search high-integrity audit logs across cloud APIs, identity providers, Kubernetes clusters, operating systems, databases, and SaaS apps—satisfying **SOC 2, ISO 27001, HIPAA, PCI-DSS, and GDPR** audit requirements.

**Open-source emphasis**: This section is heavily expanded with major active projects for cryptographic immutable log ledgers, OS/Kubernetes/database audit collectors, high-throughput log ingestion & PII-redaction pipelines, scalable open-source log storage engines, and compliance evidence platforms — ideal for security engineers, compliance auditors, SREs, and DevSecOps teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Log Management** market is valued at approximately **$3.7B–$4.4B** (projected to reach **$8.5B–$10B** at an 11%–15% CAGR), while the broader **Security Audit & Compliance** market spans **$9.8B–$14.4B** (and **$22B+** when including enterprise SIEM/security analytics). Overall, the sector is **moderately-to-highly fragmented** with low concentration: while hyperscalers and major cybersecurity/observability incumbents capture large enterprise budgets, organizations routinely combine multiple specialized tools across cloud-native data lakes, open-source collectors, and continuous compliance automation platforms.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CloudTrail](https://amazon.com)** | Foundational AWS governance and auditing service logging every API call and management event across AWS accounts with SHA-256 log file integrity validation. | ~$160B+ annualized revenue run rate (AWS segment) | $2.00 per 100,000 additional management events; $0.10 per 100,000 data/network events | Forever free: 1st copy of management events to S3 + 90-day Event History in console |
| **[Palantir Foundry (Audit Logs & Data Governance)](https://palantir.com)** | Enterprise platform audit logging recording every data access event, Ontology action, permission change, and user session with strict lineage and compliance governance. | ~$375B–$420B market cap (~$8.5B 2026E revenue) | ~$250,000/yr (estimated enterprise contract starting point) | Free Developer Tier (hard-coded resource/capacity limits for learning & experimentation; no self-serve enterprise trial) |
| **[CrowdStrike Falcon LogScale](https://crowdstrike.com)** | High-speed, index-free log management platform engineered for real-time ingestion and sub-second forensic querying across petabytes of security and audit logs. | ~$250B–$270B market cap (~$4.8B FY26 revenue) | ~$5.95/GB ingested (marketplace/add-on rate) | 15-day Falcon platform free trial (Community Edition discontinued) |
| **[Datadog Log Management & Audit Trail](https://datadoghq.com)** | Cloud-scale log observability and governance platform featuring Logging Without Limits™, sensitive data scanner redaction, archival to object storage, and organization audit trails. | ~$4.3B TTM revenue (NASDAQ: DDOG) | $0.10/GB ingested + $1.06/million events (3-day retention indexing) | 14-day full-platform free trial (no credit card); no permanent free tier for Log Management |
| **[Okta System Log](https://okta.com)** | Comprehensive identity audit log stream recording every authentication event, MFA challenge, SSO assertion, policy update, and administrative privilege change. | ~$32B market cap (~$3.0B annual revenue) | $6/user/month (Starter Suite, billed annually; ~$1,500/yr minimum) | 30-day free trial (no credit card required) |
| **[Splunk Enterprise & Splunk Cloud](https://splunk.com)** | Industry-standard log management and security analytics platform providing WORM-compliant immutable log buckets, cryptographic integrity checks, and forensic SPL search. | $28B acquisition valuation by Cisco (~$4.2B revenue) | ~$1,800/yr per GB/day ingested | 14-day free trial (Splunk Cloud, up to 5 GB/day); 60-day free trial (Splunk Enterprise); permanent Free License capped at 500 MB/day (no auth/alerting) |
| **[Vanta](https://vanta.com)** | Automated trust and compliance platform continuously aggregating audit logs, access reviews, and system change records across cloud and identity providers for SOC 2 and ISO 27001. | $4.15B valuation (~$400M ARR) | ~$14,000/yr (Essentials plan, 1–20 employees, 1 framework) | No self-serve free trial or free tier (guided demo/POC via sales only) |
| **[Drata](https://drata.com)** | Continuous security and compliance automation platform collecting immutable audit evidence, infrastructure change logs, and access control records in real time. | $2.0B valuation (~$150M+ ARR) | ~$7,500–$10,000/yr (Foundation plan, <50 employees, 1 framework) | No self-serve free trial or free tier (guided demo via sales only) |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log analytics and compliance platform delivering PCI-DSS, HIPAA, and SOC 2 audit log reporting, tamper-evident archiving, and anomaly alerting. | $1.7B take-private valuation (~$250M–$300M+ revenue) | $0/GB ingest (Cloud Flex Credit model; billed by scan volume) | 30-day full-access free trial (or 14-day sandbox trial with sample data; no credit card) |
| **[Panther](https://panther.com)** | Cloud-scale security logging and Detection-as-Code platform ingesting CloudTrail, Okta, and SaaS audit logs into normalized, queryable security data lakes. | $1.4B valuation (~$55M–$57M revenue) | $50,000/yr per 1 TB/month ingestion (1-yr retention) | No self-serve free trial or free tier (guided demo via sales only) |

---

## 🔓 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[MinIO (`minio/minio`)](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance S3-compatible object storage supporting SEC 17a-4(f) compliant immutable WORM retention buckets for tamper-proof long-term audit log archival.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source Identity and Access Management (IAM) featuring built-in login/admin audit event logs and identity event listeners.

- **[Grafana Loki (`grafana/loki`)](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, label-indexed open-source log aggregation system ideal for retaining high-volume Kubernetes, application, and cloud audit logs in object storage.

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered OS instrumentation logging user logins, sudo commands, process executions, and host configuration changes.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  High-performance, Rust-based open-source log and observability platform storing massive audit log volumes cost-effectively on S3-compatible object storage.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, Rust-based observability data pipeline for collecting, transforming, redacting PII, and routing audit logs across sinks.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source zero-trust infrastructure access platform generating structured JSON audit logs and full session recordings across SSH, Kubernetes, databases, and web apps.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform featuring File Integrity Monitoring (FIM), auditd log ingestion, and pre-built PCI-DSS, GDPR, HIPAA, and SOC 2 compliance views.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native identity infrastructure with an immutable, event-sourced audit trail for every authentication and administrative action.

- **[Logstash (`elastic/logstash`)](https://github.com/elastic/logstash)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  
  Server-side log processing pipeline with rich Grok/JSON parsing filters and multi-destination audit log routing.

- **[Bytebase (`bytebase/bytebase`)](https://github.com/bytebase/bytebase)** [![GitHub_Stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers)  
  Database DevOps and CI/CD platform maintaining searchable database audit logs of every schema migration, SQL query execution, and data export.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Apache 2.0 open-source search and log analytics suite featuring built-in compliance audit logging, fine-grained RBAC, field masking, and S3 searchable snapshots.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated runtime security and audit engine streaming real-time Kubernetes API Audit Logs and Linux syscall events for compliance and threat detection.

- **[immudb (`codenotary/immudb`)](https://github.com/codenotary/immudb)** [![GitHub_Stars](https://img.shields.io/github/stars/codenotary/immudb?style=social&color=white)](https://github.com/codenotary/immudb/stargazers)  
  Lightweight, high-speed open-source immutable database built with cryptographic Merkle tree verification—purpose-built for tamper-proof compliance audit logs.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  Lightweight, high-throughput log processor and forwarder for Linux, containers, and Kubernetes audit logs.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Scalable open-source log management platform supporting structured audit log pipelines, role-based access control, retention policies, and compliance reporting.

- **[OpenTelemetry Collector (`open-telemetry/opentelemetry-collector`)](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-agnostic telemetry pipeline for receiving, processing, and exporting structured audit logs alongside traces and metrics.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Modern open-source GRC platform (Vanta/Drata alternative) centralizing compliance evidence, audit trails, risk assessments, and control mappings for SOC 2 and ISO 27001.

- **[Google Trillian (`google/trillian`)](https://github.com/google/trillian)** [![GitHub_Stars](https://img.shields.io/github/stars/google/trillian?style=social&color=white)](https://github.com/google/trillian/stargazers)  
  Open-source transparent, highly scalable, and cryptographically verifiable append-only log backed by Merkle trees (powering Certificate Transparency and Sigstore).

- **[pgAudit (`pgaudit/pgaudit`)](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Official open-source PostgreSQL Audit Extension providing detailed session and object-level audit logging required for financial, healthcare, and government compliance.

- **[Sigstore Rekor (`sigstore/rekor`)](https://github.com/sigstore/rekor)** [![GitHub_Stars](https://img.shields.io/github/stars/sigstore/rekor?style=social&color=white)](https://github.com/sigstore/rekor/stargazers)  
  Open-source immutable, tamper-resistant transparency log storing cryptographic metadata and attestations for software build, release, and deployment audit trails.

- **[Open Cybersecurity Schema Framework (`ocsf/ocsf-schema`)](https://github.com/ocsf/ocsf-schema)** [![GitHub_Stars](https://img.shields.io/github/stars/ocsf/ocsf-schema?style=social&color=white)](https://github.com/ocsf/ocsf-schema/stargazers)  
  Vendor-neutral open schema standardizing audit and security log formats across platforms.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Security-Compliance-Audit-LOGS&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Security-Compliance-Audit-LOGS&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Compliance-Audit-LOGS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Compliance-Audit-LOGS&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-Security-Compliance-Audit-LOGS**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** & contributing new audit log tools
- 📢 **Sharing** it with your security, compliance, and DevSecOps teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
