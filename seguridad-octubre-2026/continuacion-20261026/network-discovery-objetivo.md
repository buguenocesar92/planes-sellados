# network_discovery: decisión de continuidad sobre Paramiko

Revisión: 2026-10-26. Alcance: investigación del pendiente CVE-2026-44405 / PYSEC-2026-2858; sin conexiones a equipos ni cambios de dependencias, código, CI o credenciales.

**Decisión: no crear otra construcción MiniMax para repetir la mitigación.** El repositorio ya integra la corrección parcial y documenta el riesgo residual aceptado el 24-oct. El pendiente real es validar compatibilidad de los switches antes de una migración a Paramiko 5. No corresponde declararlo completamente corregido ni volver a aplicar `disabled_algorithms.pubkeys`.

## Evidencia local

Repositorio: `/home/cesar/Dev/muni/network_discovery`; checkout limpio en `develop`, `2a5cc75`. Según las referencias locales, `origin/main` es `fa5e907`, merge del PR #33, y ya contiene `2a5cc75` y la mitigación del PR #32. Esto verifica presencia en las ramas conocidas; no verifica la versión desplegada.

| Evidencia | Hallazgo |
|---|---|
| `40dd449 security(ssh): mitiga PYSEC-2026-2858 en el cliente SSH` | La mitigación ya está implementada. |
| `ssh_seguro.py:31-39,51-73` | Deshabilita `ssh-rsa` para autenticación por clave pública y conserva la restricción aunque el llamador agregue otras opciones. Fuerza comprobación estricta de la clave del host. |
| `app.py:2956-2974,3035` | El cliente de apagado remoto carga las claves conocidas, usa `RejectPolicy` y autentica por contraseña con agente/búsqueda de claves desactivados. |
| `pyproject.toml:11`; `uv.lock:1366-1367` | El rango es `paramiko>=3.4,<5`; el lock fija 4.0.0. |
| `docs/seguridad/paramiko-PYSEC-2026-2858.md`, secciones 4–6 | Reconoce que continúa SHA-1 en la verificación de claves de host de ProCurve antiguos; documenta aceptación, fecha, motivo y condición de cierre. |
| `.github/workflows/ci.yml:56-65` | Existe una excepción individual y justificada para este advisory. |
| `tests/test_dependencias_ssh.py`; `tests/test_paramiko_advisory.py`; `tests/test_ssh_estricto.py` | Conservan la decisión de compatibilidad, la reevaluación del advisory y las restricciones SSH. |

La separación entre `pubkeys` y `keys` es decisiva: quitar `ssh-rsa` de **autenticación** no elimina su uso para verificar la **clave del servidor**. El propio código conserva ese segundo camino para los equipos antiguos. No se debe llamar a esta situación «CVE eliminado» ni confundirla con un falso positivo.

## Comprobación de upstream

Existe una versión publicada que retira el código afectado: Paramiko 5.0.0 eliminó RSA con SHA-1 y varios intercambios de claves basados en SHA-1. El mantenedor advierte que el cambio rompe compatibilidad con sistemas antiguos que solo ofrecen esos algoritmos. La versión publicada más reciente verificada es 5.1.0. [Changelog oficial](https://www.paramiko.org/changelog.html), [publicación en PyPI](https://pypi.org/project/paramiko/).

El [commit upstream a448945](https://github.com/paramiko/paramiko/commit/a4489456b6f65281e172380cc4826cee5e851dbb) retira el soporte SHA-1 de RSA; fijar directamente ese commit tendría la misma incompatibilidad fundamental. No es una alternativa que conserve soporte de los ProCurve antiguos.

El [advisory GHSA-r374-rxx8-8654](https://github.com/advisories/GHSA-r374-rxx8-8654) sigue mostrando versiones afectadas hasta 4.0.0, severidad baja (3.4) y ninguna versión parcheada registrada. Ese campo no basta para afirmar que no existe una release que retire SHA-1: el changelog y las releases lo documentan. No se encontró una release correctiva 4.x en el historial publicado.

Por tanto, debe corregirse la afirmación del plan maestro «sin release corregida (solo el commit a448945)»: hay release desde 5.0.0; el obstáculo es la compatibilidad deliberadamente mantenida por este repo.

## Verificación realizada

Sin instalar dependencias ni abrir conexiones de red municipal:

```console
cd /home/cesar/Dev/muni/network_discovery
PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m pytest -q -p no:cacheprovider tests/test_dependencias_ssh.py tests/test_paramiko_advisory.py tests/test_ssh_estricto.py tests/test_workflows.py
.............................................                            [100%]
```

Salida 0: 45 pruebas existentes pasan. Esta comprobación no acredita compatibilidad con un switch real ni identifica el runtime desplegado.

## Objetivo futuro condicionado, sin nueva cola

Cuando se disponga de una comprobación autorizada contra los modelos/firmware reales, preparar un plan de migración que:

1. Verifique que todos los equipos necesarios negocian firmas `rsa-sha2-256/512` o `ssh-ed25519` e intercambios de claves admitidos por Paramiko 5, sin modificar automáticamente sus claves conocidas.
2. Actualice únicamente Paramiko y las dependencias estrictamente necesarias; al momento de ejecutar el plan, vuelva a verificar la versión estable compatible y sus avisos.
3. Actualice `pyproject.toml`, `uv.lock`, el límite de Dependabot, los tests de compatibilidad y la evaluación del advisory; retire la excepción individual del CI después de validar el cambio.
4. Ejecute la suite, la auditoría de dependencias y pruebas funcionales de descubrimiento y de las operaciones SSH autorizadas; documente resultado y reversión.

Hasta esa evidencia, mantener el estado **mitigación parcial aplicada; riesgo residual documentado y aceptado previamente por compatibilidad; migración pendiente de validación de equipos**. No se crea otra aceptación ni se amplía la excepción existente.
