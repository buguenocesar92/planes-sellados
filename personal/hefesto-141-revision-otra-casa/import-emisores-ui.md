# import-emisores-ui — revisión Codex (otra casa), 2026-12-04 10:58

codex
Revisión estática de `HEAD=884a65ec`. No modifiqué archivos ni leí credenciales.

Hallazgos vigentes:

- `generador/Importador/Emisor/FastApiModuleEmitter.php:58` — Solo valida identificadores genéricos; un campo válido del IR llamado `class` genera `class: str`, Python inválido. Escenario: módulo con campo público `from`/`class`; el paquete no compila. **Media.** Añadir validación contra palabras reservadas Python o emitir aliases seguros.

- `generador/Importador/Emisor/Nombres.php:13-17`, `TestModuloEmitter.php:220,239`, `FastApiModuleEmitter.php:48` — Nombres de entidad como `Class`, `Trait` o `Match` pasan el IR y se interpolan como clases PHP/Python, produciendo código inválido. **Media.** Rechazar palabras reservadas por lenguaje antes de emitir.

- `generador/Importador/Emisor/FilamentResourceEmitter.php:41-44` — El callback `step-up-mfa` solo acepta `=== true`; un gate Laravel válido que retorna `Response::allow()` se rechaza siempre. **Media.** Aceptar `bool` y normalizar `Illuminate\Auth\Access\Response` mediante `allowed()` sin pasar por `Gate::before`.

- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:140-145` — La prueba solo verifica que el motivo no sea el de MFA; podría pasar si la transición falla por policy o por la máquina de estados. **Baja.** Afirmar `toBeNull()` y el estado persistido.

- `generador/Importador/Emisor/TestModuloEmitter.php:15,345` — Omite pruebas de cifrado para campos `uuid`, `boolean` y `json`, aunque el IR permite que sean cifrados. **Baja.** Cubrir esos tipos o limitar explícitamente la afirmación a tipos soportados.

El bypass de MFA para `super_admin` introducido inicialmente fue corregido posteriormente por `47ff91f5` y no permanece en `HEAD`.

REVISION: CAMBIOS
