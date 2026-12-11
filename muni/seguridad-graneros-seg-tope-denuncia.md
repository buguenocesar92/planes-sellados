# seguridad-graneros — seg-tope-denuncia (hallazgo M-2) — 2026-11-27

**Estado:** aprobado por el arquitecto (Claude Opus, ronda 2, salida 0). Sin push: lo publica dev-49.

- Rama `bugfix/claude-seg-tope-denuncia-20261127`, worktree `/home/cesar/ai-worktrees/seg-tope-denuncia`, HEAD `d0cbf2c9` (base `origin/develop` b5fd833b).
- Commits: `8e458c5d` plan y test de aceptación · `5ce200ea` test en rojo · `f6c251ac` arreglo · `d0cbf2c9` candados viejos, manual y CHANGELOG.

## Qué cambió
- El limitador `denuncia-ciudadana` (antes de validar) conserva los topes por IP y su tope corto de 3/min pasa a llave RUT+IP (HMAC; ya no guarda el RUT).
- El cupo global por RUT (3/min y 10/h) vive en `App\Support\Publico\CupoDeDenunciasPorRut` y se cobra solo cuando el aviso se creó; se devuelve si el registro falla.
- Cupo agotado: vuelve al formulario (`/denuncia`, sin JavaScript o PWA) con un texto que indica a qué número llamar.

## Verificación (todas con salida 0)
- Aceptación `tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php`: 11 fallos antes del arreglo, 16/16 después.
- Área (15 archivos, incluye DocumentacionAlDiaTest): 159 tests en verde.
- PHPStan nivel 8 y Pint sobre los archivos tocados; `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`.

## Pendiente / riesgo residual
- Quien complete 10 denuncias VÁLIDAS por hora con el RUT de otro sigue agotándole el cupo (inherente a un cupo por RUT sin verificar identidad).
- Dos personas tras la misma IP (CGNAT) comparten el tope corto de un mismo RUT.
- El tope corto en `POST /vecino/denuncia` y `POST /consultar/dato` sigue respondiendo 429 sin texto; el de `/denuncia` mantiene su aviso sin número de teléfono.
- No se corrió la suite completa ni CI (regla de memoria del carril). DeepSeek no criticó el plan (sin saldo).
