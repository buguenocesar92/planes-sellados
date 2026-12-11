# hefesto-ia-aplicada-dify — dify-kit-r4

- Fecha: 2026-12-10
- Plan: `dify-kit-r4`, que reemplaza a `dify-kit-r3`, bloqueado porque `bats tests/` corría el ensayo Docker real.
- Revisión: APROBADO por opus (revision-1). La compuerta mecánica se apagó con justificación en `compuerta-apagada-20261210.md`, porque ruff fallaba por reglas de la configuración del host.
- PR: https://github.com/Hefesto-spa/hefesto-ia-aplicada-dify/pull/2, de `feature/integracion-kit-20261209` a `develop`. La CI está en verde.
- Merge: no. Firma de respaldos, zona sensible; queda para César.

## Qué se hizo

- Tarea 0: diagnóstico del ensayo real con Docker y HOME temporal. Dio `ENSAYO_RC=0`, tanto en el árbol de trabajo como en la base.
- Tarea 1: `e9f4ecb`. Tarea 2: merge `186ddf4`.
- En bats, `DOCKER_HOST=unix:///nonexistent/docker.sock`: la suite no puede tocar el Docker real.
- La acción de Trivy quedó fijada por SHA (`ed142fd0673e97e23eac54620cfb913e5ce36c25`).

## Riesgos y pendientes

- **No ejecutado en CI:** el ensayo real se salta en CI. Su única evidencia es la corrida local de la Tarea 0.
- La etiqueta mutable de Trivy quedó cubierta por el SHA. Hay que revisarla en cada actualización.
- `scripts/respaldo_firma.py` arrastra 5 hallazgos de ruff con la configuración del host: EXE001, BLE001 ×2 y PLW1510 ×2. Ya estaban en la base `eb9e1d2`. Con el set por defecto pasa.
- Riesgo abierto: si falla `fchmod`, puede quedar un sobre vacío. Está fuera de alcance.
- Bug abierto en `redes_kernel`, fuera de alcance.
