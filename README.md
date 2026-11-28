# ts-grm Codex skill

This repository packages the reusable core of the [ts-grm documentation sandbox](https://ts-grmd.guico.top/docs/about/sandbox) as a Codex skill.

The skill guides model declarations, DTO views, typed query DSL, SQL client wiring, schema DDL, transactions, filters, and the optional `ts-grm-patches` integration. It also explains how to move a browser PGlite example into a local PostgreSQL project.

Install it with the Codex skill installer:

```bash
python3 /root/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo zjarlin/ts-grm-skill \
  --path ts-grm
```

The skill targets the `@ts-grm/core` / `@ts-grm/sql` 0.0.14 API described by the source documentation. Check the upstream docs for newer releases and APIs.
