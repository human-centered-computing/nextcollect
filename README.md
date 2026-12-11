[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect


## Purpose

NextCollect automatically retrieves data from authorized sources at configured time intervals and records the collected observations with provenance. It supports reliable historical datasets for human-centered analysis and reporting, reducing repetitive manual collection.

**Authorized source → scheduled collection → validation and normalization → idempotent persistence → run record and monitoring.**

## Proposed scope

- Define source, connector, collection schedule (interval or calendar), timezone, allowed fields, destination, responsible owner and retention policy per institution.
- Pull from approved APIs, databases or files through versioned, least-privilege connectors; retain source timestamp, collection timestamp, source identifier, run ID and schema version.
- Validate records; persist successfully validated data without duplicates across retries; retain historical snapshots or incremental records according to policy. Track missed windows, errors and retry outcomes, and support controlled replay/backfill.
- Expose run status, last successful collection and freshness; notify responsible operators on sustained failures. Never embed credentials in code, logs or data exports.

## Module boundaries

NextCollect owns scheduled collection jobs, checkpoints and collection history. NextIntegration owns reusable connectors; NextData owns structured data governance and schemas; NextStorage owns file/object storage. NextForm handles human-submitted forms, not periodic source polling. NextConfig owns institution-specific configuration; NextID/NextRole authorize people and service principals; NextLog/NextMonitor and NextAudit provide monitoring and independent audit evidence.

## Acceptance criteria (proposed)

Use synthetic or explicitly authorized data to demonstrate collection on the configured interval, correct time and provenance metadata, idempotent retries, recovery from source downtime, validation/quarantine of invalid records, tenant isolation, authorized access and retention enforcement. Compare manual effort and data freshness with a predeclared baseline; implementation is not evidence of verified human benefit.

- **Independent product repository:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.md) · [Framework catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md) · [NextRoadmap analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**Status:** Private documentation and planning workspace. No running collector, scheduler, connected source, periodic job, production data collection or deployment is authorized or claimed by repository creation.
