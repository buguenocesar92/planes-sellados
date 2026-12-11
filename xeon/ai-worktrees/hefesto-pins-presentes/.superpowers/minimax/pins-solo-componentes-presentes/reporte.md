# Reporte

## Archivos tocados

- `tools/security/check-toolchain-pins.sh`
- `tools/security/check-toolchain-pins.test.sh`
- `tests/Generador/CheckToolchainPinsTest.php`
- Evidencia obligatoria: `bloqueo.md`, este `reporte.md` y `verificacion.txt` (solo anexado por `verificar.sh`).

Commit único: `795572af856cf1ddd9b6cc41df0172589b4c7c8a` — `fix(ci): el check de versiones fijadas mira solo los componentes presentes`.

## Verificaciones

- Rojo inicial prescrito: la batería antigua terminó exit 0; `verificar.sh --rojo` terminó exit 1 porque aún no había una prueba nueva roja.
- Rojo TDD después de añadir tests: comando exit 1; `verificar.sh --rojo` exit 0.
- Batería shell: exit 0.
- Pest específico: exit 0; 3 tests y 8 aserciones. Pest mostró warnings preexistentes por `.env` ausente.
- Scaffold explícito: exit 0.
- ShellCheck: exit 0.
- Pint dirty: exit 0.
- Pint global: exit 0.
- Invocación productiva sin argumentos: exit 0.
- `red-team-fuzzer --base f3d90398 .`: exit 0, sin hallazgos.
- `universal-pattern-detector --with-semgrep --base f3d90398 .`: exit 0, sin hallazgos; reportó 0 archivos analizados.
- Verificación final `actionlint && bash tools/security/check-workflow-policy.sh`: exit 1.
- Verificación final de árbol limpio: no ejecutada por el bloqueo.

## Desviaciones

La verificación final falló por `SC2016` en `.github/workflows/ci.yml:168`, un workflow fuera de alcance. No se modificó ningún workflow ni se alteraron las expectativas. El trabajo queda detenido conforme al plan: PARA.
