# seguridad-graneros — limitador-nat (30-nov-2026)

PR #401 a develop, rama `bugfix/livewire-limitador-nat`, commits `5e5e9c49` y `5b0aba75`. Zona sensible.

- Problema: el limitador nativo de Livewire cuenta checksums inválidos por IP literal y revisa el cupo antes de validar; diez fallos desde la NAT municipal bloqueaban a toda la IP diez minutos (GHSA-phmw-mmrf-ghfv, id dado por dev-ec).
- Arreglo: `SnapshotDeLivewireBienFormado` compara el checksum antes que Livewire (exterior y diferidos), cobra solo los fallos en el cupo por red ya existente (419, luego 429) y nunca frena una petición válida.
- Constructor: MiniMax escribió las dos tareas y se quedó sin saldo; terminó Claude sonnet headless. Plan v2: una aserción del arquitecto era errónea (diferido correcto responde 419 de Livewire).
- Revisión: crítica del plan por Opus; revisión formal Opus aprobada en ronda 2 (la ronda 1 fue la compuerta mecánica por un comando de MiniMax con otra ruta de candado); segunda pasada independiente Opus aprobada.
- Verificación local: `tests/Feature/Seguridad` y pruebas de Livewire relacionadas en verde, PHPStan, Pint, escáneres sin hallazgos.

Seguimiento (no bloquea): acotar tamaño y conteos antes de decodificar y calcular HMAC (CPU antes de los topes de Livewire); un tercero puede mantener lleno el cupo y las pestañas viejas reciben 429 en vez de 419; al 429 le falta `Retry-After`.

- Constructor: MiniMax (dos tareas, sin saldo antes de commitear) y Claude Sonnet headless (retoma, verificaciones, commits). Revisores: Opus (crítica del plan, revisión formal y segunda pasada), Codex (segunda casa, aprobado), confirmación Opus. Seguimientos: issue #402.
