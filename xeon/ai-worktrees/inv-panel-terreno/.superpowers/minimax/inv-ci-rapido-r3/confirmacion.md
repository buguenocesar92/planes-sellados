# Confirmación de otra casa: inv-ci-rapido-r3

- Confirmó CEREBRO (Opus), con revisión manual del diff, el 4-dic. La aprobación de Codex está en `revision-1.md`.
- Revisó:
  - `cambios-por-ruta.sh`: si el diff falla, sale vacío o falta la base, se corre E2E;
  - el fallback de `tests-impactados.sh`: ante un error, el trap escribe «correr todo» y sale con 0;
  - main corre todo siempre.
- VEREDICTO: CONFIRMADO. Se fusiona cuando inventario esté en producción; lo avisa el coordinador.

## Observación sin bloqueo
En un PR, un cambio en `.github/workflows/` que no sea `ci.yml` (por ejemplo `desplegar.yml`) salta E2E. Se acepta
porque el push a develop y a main corre todo.
