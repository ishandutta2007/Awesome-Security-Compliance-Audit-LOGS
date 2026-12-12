# Awesome-Security-Compliance-Audit-LOGS

# Top Security & Compliance Audit Logs Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Immutable Audit Logging, Tamper-Evident Log Storage, Linux/Kubernetes & Database Audit Collectors, Log Routing & Redaction Pipelines & Forensic Search*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security & Compliance Audit Logs**. These systems capture, normalize, cryptographically verify, archive, and search high-integrity audit logs across cloud APIs, identity providers, Kubernetes clusters, operating systems, databases, and SaaS apps—satisfying SOC 2, ISO 27001, HIPAA, PCI-DSS, and GDPR audit requirements.

**Examples** include Palantir Audit Logs, Splunk, Datadog, Sumo Logic, Panther, Vanta, Drata, CrowdStrike Falcon LogScale, Okta System Log, and AWS CloudTrail (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for cryptographic immutable log ledgers, OS/Kubernetes/database audit collectors, high-throughput log ingestion & PII-redaction pipelines, scalable open-source log storage engines, and compliance evidence platforms — ideal for security engineers, compliance auditors, SREs, and DevSecOps teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Audit Logs & Data Governance)](https://palantir.com)**  
  Enterprise platform audit logging recording every data access event, Ontology action, permission change, and user session with strict lineage and compliance governance.

- **[Splunk Enterprise & Splunk Cloud](https://splunk.com)**  
  Industry-standard log management and security analytics platform providing WORM-compliant immutable log buckets, cryptographic integrity checks, and forensic SPL search.

- **[Datadog Log Management & Audit Trail](https://datadoghq.com)**  
  Cloud-scale log observability and governance platform featuring Logging Without Limits™, sensitive data scanner redaction, archival to object storage, and organization audit trails.

- **[Sumo Logic](https://sumologic.com)**  
  Cloud-native log analytics and compliance platform delivering PCI-DSS, HIPAA, and SOC 2 audit log reporting, tamper-evident archiving, and anomaly alerting.

- **[Panther](https://panther.com)**  
  Cloud-scale security logging and Detection-as-Code platform ingesting CloudTrail, Okta, and SaaS audit logs into normalized, queryable security data lakes.

- **[Vanta](https://vanta.com)**  
  Automated trust and compliance platform continuously aggregating audit logs, access reviews, and system change records across cloud and identity providers for SOC 2 and ISO 27001.

- **[Drata](https://drata.com)**  
  Continuous security and compliance automation platform collecting immutable audit evidence, infrastructure change logs, and access control records in real time.

- **[CrowdStrike Falcon LogScale](https://crowdstrike.com)**  
  High-speed, index-free log management platform engineered for real-time ingestion and sub-second forensic querying across petabytes of security and audit logs.

- **[Okta System Log](https://okta.com)**  
  Comprehensive identity audit log stream recording every authentication event, MFA challenge, SSO assertion, policy update, and administrative privilege change.

- **[AWS CloudTrail](https://amazon.com)**  
  Foundational AWS governance and auditing service logging every API call and management event across AWS accounts with SHA-256 log file integrity validation.

## Open-Source GitHub Projects

- **[immudb (`codenotary/immudb`)](https://github.com)**  
  Lightweight, high-speed open-source immutable database built with cryptographic Merkle tree verification—purpose-built for tamper-proof compliance audit logs.

- **[Google Trillian (`google/trillian`)](https://github.com)**  
  Open-source transparent, highly scalable, and cryptographically verifiable append-only log backed by Merkle trees (powering Certificate Transparency and Sigstore).

- **[Sigstore Rekor (`sigstore/rekor`)](https://github.com)**  
  Open-source immutable, tamper-resistant transparency log storing cryptographic metadata and attestations for software build, release, and deployment audit trails.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com)**  
  Apache 2.0 open-source search and log analytics suite featuring built-in compliance audit logging, fine-grained RBAC, field masking, and S3 searchable snapshots.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com)**  
  Scalable open-source log management platform supporting structured audit log pipelines, role-based access control, retention policies, and compliance reporting.

- **[Grafana Loki (`grafana/loki`)](https://github.com)**  
  Horizontally scalable, label-indexed open-source log aggregation system ideal for retaining high-volume Kubernetes, application, and cloud audit logs in object storage.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  
  High-performance, Rust-based open-source log and observability platform storing massive audit log volumes cost-effectively on S3-compatible object storage.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Blazing-fast open-source columnar OLAP database widely deployed for sub-second forensic SQL queries across billions of historical CloudTrail, VPC, and audit log events.

- **[Vector (`vectordotdev/vector`)](https://github.com)**  
  Ultra-fast open-source observability pipeline written in Rust for collecting, scrubbing PII, normalizing (OCSF), and routing audit logs to dual archival and SIEM sinks.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  
  CNCF graduated log processor and forwarder collecting Kubernetes API audit logs, systemd journals, and cloud audit streams with minimal memory footprint.

- **[Fluentd (`fluent/fluentd`)](https://github.com)**  
  CNCF graduated unified logging layer offering 500+ plugins for reliable buffering, formatting, and shipping of structured audit logs across heterogeneous infrastructure.

- **[Linux Audit (`linux-audit/audit-userspace`)](https://github.com)**  
  Core open-source Linux kernel auditing subsystem (`auditd` / `ausearch` / `aureport`) recording syscalls, file access, authentication events, and privilege escalations.

- **[Auditbeat (`elastic/beats`)](https://github.com)**  
  Lightweight open-source audit shipper collecting Linux kernel audit framework events, file integrity changes, and user/process execution logs.

- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  
  Unified open-source XDR and SIEM platform featuring File Integrity Monitoring (FIM), auditd log ingestion, and pre-built PCI-DSS, GDPR, HIPAA, and SOC 2 compliance views.

- **[Falco (`falcosecurity/falco`)](https://github.com)**  
  CNCF graduated runtime security and audit engine streaming real-time Kubernetes API Audit Logs and Linux syscall events for compliance and threat detection.

- **[pgAudit (`pgaudit/pgaudit`)](https://github.com)**  
  Official open-source PostgreSQL Audit Extension providing detailed session and object-level audit logging required for financial, healthcare, and government compliance.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com)**  
  Open-source zero-trust infrastructure access platform generating structured JSON audit logs and full session recordings across SSH, Kubernetes, databases, and web apps.

- **[Keycloak (`keycloak/keycloak`) & ZITADEL (`zitadel/zitadel`)](https://github.com)**  
  Enterprise open-source Identity Providers featuring built-in login/admin audit event logs and event-sourced identity histories (Okta System Log equivalents).

- **[MinIO (with Object Lock / WORM)](https://github.com)**  
  High-performance S3-compatible object storage supporting SEC 17a-4(f) compliant immutable WORM retention buckets for tamper-proof long-term audit log archival.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  
  Modern open-source GRC platform (Vanta/Drata alternative) centralizing compliance evidence, audit trails, risk assessments, and control mappings for SOC 2 and ISO 27001.

### Additional Strong Open-Source Options

- **[osquery (`osquery/osquery`)](https://github.com)** for SQL-powered OS instrumentation logging user logins, sudo commands, process executions, and host configuration changes.
- **[Logstash (`elastic/logstash`)](https://github.com)** for server-side log processing with rich Grok/JSON parsing filters and multi-destination audit log routing.
- **[Open Cybersecurity Schema Framework (`ocsf/ocsf-schema`)](https://github.com)** for the vendor-neutral open schema standardizing audit and security log formats across platforms.
- **[Bytebase (`bytebase/bytebase`)](https://github.com)** for maintaining searchable database audit logs of every schema migration, SQL query execution, and data export.
