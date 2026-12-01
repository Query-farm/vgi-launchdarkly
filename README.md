<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query LaunchDarkly Flags, Targeting, Segments and the Audit Log in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-launchdarkly/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-launchdarkly/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-launchdarkly/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-launchdarkly?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/launchdarkly/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-launchdarkly</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

LaunchDarkly feature management as SQL, read-only, through the
[LaunchDarkly REST API v2](https://launchdarkly.com/docs/api): which flags are on where
and how they target, which are stale, what is waiting for approval or scheduled, who has
access, and — the one you reach for during an incident — what changed, and who changed it.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/launchdarkly/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'launchdarkly' AS launchdarkly (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-launchdarkly'
);

-- The flags() result columns (binds only; create a launchdarkly secret and
-- drop LIMIT 0 for rows)
SELECT project_key, environment_key, key, targeting_on, rule_count
FROM launchdarkly.main.flags()
LIMIT 0;

-- The audit_log() result columns (binds only; create a launchdarkly secret
-- and drop LIMIT 0 for rows)
SELECT date, actor, resource_kind, title
FROM launchdarkly.main.audit_log()
LIMIT 0;

-- Every environment and its change controls
SELECT project_key, key, critical, approvals_required
FROM launchdarkly.main.environments()
ORDER BY project_key, key;
```

## Documentation

- **[Orchard: Query LaunchDarkly Flags, Targeting, Segments and the Audit Log](https://query.farm/products/orchard/connectors/launchdarkly/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/launchdarkly/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (filter/spec translation, paging, backoff)
make test-sql                  # test/sql/launchdarkly.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
