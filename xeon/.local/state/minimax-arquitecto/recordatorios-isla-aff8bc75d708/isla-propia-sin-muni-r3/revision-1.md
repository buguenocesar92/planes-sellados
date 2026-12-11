cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T15:52:44-03:00 contexto: git archive HEAD 8a94c75 + .superpowers/minimax/isla-propia-sin-muni-r3/pr.diff .superpowers/minimax/isla-propia-sin-muni-r3/plan.md .superpowers/minimax/isla-propia-sin-muni-r3/verificacion.txt .superpowers/minimax/isla-propia-sin-muni-r2/verificacion.txt
---
## Hallazgos

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟡 MEDIUM | `docker-compose.prod.yml` | 38, 86; `README-despliegue.md:66` | `app` y `worker` reciben todo `ISLA_ENV_FILE`, incluido `DB_ROOT_PASSWORD`. El informe posterior confundió este hallazgo con `GH_PAT_MUNI`; eliminar ese PAT no corrige la exposición de la contraseña raíz de MariaDB. | 9/10 |
| 2 | ⚪ LOW | `tests/Guardrails/SinInfraestructuraMunicipalTest.php` | 42-46 | El candado excluye rutas adicionales a las autorizadas por el plan, incluida `public/vendor` y `package-lock.json`; podrían pasar referencias de infraestructura municipal clase I. | 8/10 |
| 3 | ⚪ LOW | `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php` | 98-103 | La conversión a Symfony Process todavía ejecuta `sh -c`; no cumple “sin shell exterior”. | 9/10 |
| 4 | ⚪ LOW | `.github/workflows/imagen.yml` | 27, 34, 65, 79, 93 | `actions/checkout@v4` y `ubuntu-latest` son referencias mutables. La etiqueta de imagen basada en SHA puede volver a publicarse; el workflow no impone inmutabilidad en el registro. | 8/10 |
| 5 | ⚪ LOW | `.superpowers/minimax/isla-propia-sin-muni-r3/verificacion.txt` | 84-87 | Falta evidencia del CI remoto en verde vinculada al `headRefOid` de `HEAD`, requerida por el plan sellado. | 8/10 |

## Revisión archivo por archivo

**Reglas, configuración e identidad**

| Archivo | Cambio y cumplimiento del plan |
|---|---|
| `.ai/rules/composer.md` | Limpia referencias municipales históricas; cumple. |
| `.ai/rules/configuracion.md` | Neutraliza referencias históricas; cumple. |
| `.ai/rules/middleware-del-panel.md` | Neutraliza comentarios de origen; cumple. |
| `.ai/rules/octane.md` | Sustituye una referencia de incidente municipal por descripción neutral; cumple. |
| `.ai/rules/policies.md` | Elimina referencias institucionales específicas; cumple. |
| `.ai/rules/proxies-y-limites-por-ip.md` | Limpia nombres de sistemas; cumple. |
| `.ai/rules/widgets-del-panel.md` | Limpia referencias municipales; cumple. |
| `.claude/skills/blade-livewire-design/SKILL.md.bak-20260817-203341` | Elimina respaldo con referencias municipales clase I; cumple. |
| `.claude/skills/blade-livewire-design/SKILL.md.bak-20260817-204947` | Elimina respaldo con referencias municipales clase I; cumple. |
| `.claude/skills/blade-livewire-design/references/arquitectura-spa.md.bak-20260817-203532` | Elimina respaldo con referencias municipales; cumple. |
| `.claude/skills/inertia-react-design/SKILL.md` | Limpia menciones y referencias; cumple. |
| `.env.example` | Retira ejemplos sensibles y ajusta variables de producción; cumple según el plan. |
| `scaffold.json` | Cambia la entidad a `hefesto`; cumple. |
| `.mcp.json` | Elimina el MCP GitHub y la referencia a `GH_PAT_MUNI`; cumple. Esto **no** elimina la exposición distinta de `DB_ROOT_PASSWORD` en Compose. |

**Despliegue y aplicación**

| Archivo | Cambio y cumplimiento del plan |
|---|---|
| `.github/workflows/ci.yml` | Neutraliza una referencia histórica; cumple. |
| `.github/workflows/desplegar.yml` | Elimina el flujo de runner y despliegue municipal; cumple. |
| `.github/workflows/imagen.yml` | Reemplaza el despliegue por build, comprobación y publicación de imagen por SHA; sin `self-hosted` ni `:latest`, permisos y secreto de build acotados según la revisión. Parcial: refs/etiquetas mutables indicadas arriba. |
| `Dockerfile` | Actualiza referencias al workflow y neutraliza una referencia histórica; cumple. |
| `Makefile` | Elimina el target compartido `new shared=muni` y referencias de infraestructura; cumple. |
| `README-despliegue.md` | Documenta el flujo manual para isla Contabo e incluye `DB_ROOT_PASSWORD` en el entorno común; parcial por el hallazgo 1. |
| `app/Console/Commands/CodigoDeRescate.php` | Sustituye el correo municipal por uno neutro; cumple. |
| `app/Http/Controllers/ReadyzController.php` | Añade `/readyz` con respuesta 200/503 sin detalles sensibles; cumple. |
| `app/Http/Middleware/NoncePorPeticion.php` | Neutraliza el origen histórico municipal; cumple. |
| `bootstrap/app.php` | Registra `/readyz`; cumple. |
| `config/sitio.php` | Neutraliza dominios y comentarios de origen; cumple. |
| `docker-compose.prod.yml` | Implementa `ISLA_*`, bind de puerto, datos en `ISLA_DATOS`, MariaDB/Redis protegidos y healthcheck; no hay migración automática del worker. Parcial por entrega de `DB_ROOT_PASSWORD` a `app` y `worker`. |
| `docker-compose.yml` | Ajusta el Compose de desarrollo; cumple según el cambio descrito. |

**Documentación y activos**

| Archivo | Cambio y cumplimiento del plan |
|---|---|
| `docs/FRONTEND-INERTIA-REACT.md` | Neutraliza referencias históricas; cumple. |
| `docs/PAQUETE-COMPARTIDO.md` | Elimina documentación de integración municipal clase I; cumple. |
| `docs/PENDIENTES-PARA-CESAR.md` | Elimina el pendiente de paquete municipal; cumple. |
| `docs/superpowers/plans/2026-10-01-recordatorios.md` | Cambia referencias por lenguaje neutral; cumple. |
| `public/css/panel.css` | Reemplaza referencias al tema municipal por descripción neutral; cumple. |
| `public/vendor/muni-ui/filament.css` | Elimina activo municipal clase I; cumple. |
| `public/vendor/muni-ui/filepond-video.js` | Elimina activo municipal; cumple. |
| `public/vendor/muni-ui/nombre-accesible-select.js` | Elimina activo municipal; cumple. |
| `routes/web.php` | Limpia comentarios y referencias de origen; cumple. |
| `tools/usar-paquete-compartido.php` | Elimina herramienta de integración municipal; cumple. |

**Pruebas y guardrails**

| Archivo | Cambio y cumplimiento del plan |
|---|---|
| `tests/Feature/Arranque/RedDeSeguridadTest.php` | Neutraliza referencia de origen; cumple. |
| `tests/Feature/BootstrapCacheNoVersionadoTest.php` | Neutraliza nombre de sistema hermano; cumple. |
| `tests/Feature/CarpetasDeCacheEnElBuildTest.php` | Neutraliza referencia de incidente; cumple. |
| `tests/Feature/ComposeDeIslaTest.php` | Añade comprobaciones del contrato de Compose —imagen, puerto, `env_file`, mounts, healthcheck, MariaDB y Redis—; cumple, aunque no detecta que el secreto raíz se entrega también a la app. |
| `tests/Feature/ComposerEnElBuildTest.php` | Apunta la prueba del secreto al nuevo workflow; cumple. |
| `tests/Feature/CorreoRestablecerContrasenaTest.php` | Sustituye datos municipales por neutros; cumple. |
| `tests/Feature/EspacioDeNombresDockerTest.php` | Ajusta almacenamiento a `ISLA_DATOS`; cumple. |
| `tests/Feature/GeneradorRenombraIdentidadDockerTest.php` | Excluye nombres interpolados de isla; cumple. |
| `tests/Feature/HigieneDeDespliegueTest.php` | Cambia `APP_IMAGE` por `APP_REVISION` y comprueba el workflow nuevo; cumple. |
| `tests/Feature/MfaReenvioDeCodigoTest.php` | Sustituye correos municipales por neutros; cumple. |
| `tests/Feature/NingunPermisoHuerfanoTest.php` | Neutraliza referencia al paquete municipal; cumple. |
| `tests/Feature/NoncePorPeticionTest.php` | Neutraliza origen histórico; cumple. |
| `tests/Feature/PoliticaDeSpatieTest.php` | Neutraliza nombre de sistema hermano; cumple. |
| `tests/Feature/PuertosDeProduccionTest.php` | Ajusta bindings al contrato de isla; cumple. |
| `tests/Feature/ReadyzTest.php` | Comprueba 200/503, ausencia de detalles y cookies; cumple. |
| `tests/Feature/RecordarElCorreoNoLaSesionTest.php` | Ajusta referencias; cumple. |
| `tests/Feature/RedisDeProduccionTest.php` | Comprueba Redis protegido por contraseña; cumple. |
| `tests/Feature/SeederSinCuentasDemoTest.php` | Limpia fixtures y referencias; cumple. |
| `tests/Feature/Sitio/DireccionCanonicaTest.php` | Limpia dominios municipales; cumple. |
| `tests/Feature/UnaSolaPuertaDeAccesoTest.php` | Neutraliza comentarios y orígenes; cumple. |
| `tests/Feature/WorkflowDeDespliegueTest.php` | Comprueba el workflow de imagen, ausencia de `self-hosted`/`latest` y autenticación GHCR; cumple en lo cubierto. No demuestra inmutabilidad del tag del registro ni del checkout. |
| `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php` | Reemplaza ejecución previa por Symfony Process; parcial: aún ejecuta `sh -c` en 98-103. |
| `tests/Guardrails/SinInfraestructuraMunicipalTest.php` | Añade candado de referencias clase I y entidad Hefesto; parcial por las exclusiones adicionales en 42-46. |
| `tests/Guardrails/SinRestosDelGeneradorTest.php` | Comprueba que se eliminó el aplicador de integración; cumple. |
| `tests/Unit/DockerComposeDesarrolloTest.php` | Usa Symfony Process con argumentos separados; conserva el comportamiento y no invoca shell; cumple. |

**Referencias de entidad:** se eliminan referencias clase I de runner, cuentas, paquetes y activos municipales; permanecen referencias de dominio clase D (por ejemplo, “patente municipal”, “comuna”) y de probidad clase P. No se señalan defectos adicionales en esas referencias.

**Verificación:** la evidencia de r3 cubre los dos archivos de la conversión a Process; la evidencia r2 registra verificaciones más amplias, pero falta la confirmación remota final asociada al HEAD.

**Correcciones necesarias, por prioridad:**
1. Evitar que `DB_ROOT_PASSWORD` llegue a `app` y `worker` — usar variables explícitas o archivos de entorno filtrados.
2. Quitar `sh -c` del test de migraciones manteniendo su semántica.
3. Restringir las exclusiones del guardrail a las autorizadas por el plan o documentar/aprobar las adicionales.
4. Fijar `actions/checkout` y el runner, y garantizar que el tag de imagen SHA no pueda sobrescribirse.
5. Adjuntar evidencia de CI remoto en verde con `headRefOid` coincidente con `HEAD`.

Opciones de seguimiento: **1.** Corregir primero el hallazgo de mayor severidad. **2.** Corregir todos los hallazgos. **3.** Preparar un resumen de seguridad para revisión/commit. Responde con la opción deseada.

REVISION: CAMBIOS
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.QnkN7a" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
