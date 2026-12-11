# hefesto-scaffold · core-rs-serde-json-audit (10-dic-2026)

- Problema: `cargo audit` rojo en develop (y en PR que tocan `core-rs/`) por RUSTSEC-2026-0650/0649/0659 contra `serde_json 1.0.154`.
- Corrección: `cargo update -p serde_json --precise 1.0.157` (versión corregida según el propio aviso: >=1.0.157). Solo cambian versión y checksum en `core-rs/Cargo.lock`, más entrada en `CHANGELOG.md`.
- Plan sellado tras 5 rondas de crítica Opus; constructor Sonnet; revisión Opus: APROBADO (revision-1).
- PR #274 a develop. Fuera de alcance: avisos *yanked* de serde/serde_core/serde_derive 1.0.229 (no fallan el audit).
- Fusionada: #274 merge 7abafb54, CI verde, behind_by 0.
