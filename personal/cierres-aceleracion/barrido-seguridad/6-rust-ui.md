# Barrido 6 — Rust/Wasm, esquemas, astro-ui, mobile-ui
Sin críticos/altos/medios. Sin unsafe/unwrap/índices panicables, sin XSS, sin redirecciones ni host del cliente.
- B-1: `core-rs/crates/hefesto-statemachine/src/lib.rs:44-53` (y `hefesto-validator/src/lib.rs:101`) — serde_json corta
  en 127 niveles; JS (`machine.js:16-25`) y PHP (`Machine.php:60`) aceptan 128. Alinear y añadir fixtures 127/128/129.
- B-2: `packages/hefesto-astro-ui/src/HefestoDetail.tsx:17`, `README.md:73` — «Dato protegido» solo visual; con
  `client:*` el campo encrypt viaja en las props de la isla. Documentar/filtrar.
- Notas: Wasm decide con roles/mfa del cliente (solo UX; decirlo en el README); validate_json sin tope de tamaño;
  CSRF de HefestoForm/outbox sin revisar en backend.
