# YATF

**Yet Another Tabular Format** is a strongly typed data description language built on YAML. It describes values, the types they belong to, and constraints on collections of records. External tools handle validation, queries, and computation.

## Design draft

- [English — primary draft](docs/draft/en.md)
- [简体中文 — 中文译本](docs/draft/zh-Hans.md)

Start with [the inventory example](docs/draft/en.md#02-from-a-data-instance-to-its-type-library) to see how types, schemas, and data fit together. Sections 02–05 define the current conventions. Sections 06–09 explore possible extensions. Sections 10–11 cover acceptance cases and open questions.

## Keeping translations in sync

Edit the English draft first. If the versions differ, the English text takes precedence. Keep section numbers and YAML examples aligned across languages. When a translation falls behind, note the last English commit it covers at the top of the translation.

### TODO

- [ ] Add a Traditional Chinese translation of the design draft in `docs/draft/zh-Hant.md`.
