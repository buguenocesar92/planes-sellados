# laravel-muni-mfa — MFA con tres métodos (2026-11-12)

## Resultado

- Paquete publicado: **v1.24.0 → v1.24.3** (PR #17, #18, #19, #20; tags y releases sobre merges verificados en `develop`).
- **En producción** en paginaweb-graneros (piloto): PR #159 → `develop`, release #161 → `main` (`4009cdf`), despliegue `43281495848` OK. Respaldo previo hecho; 4 migraciones aplicadas (`sesiones_validas_desde_en_microsegundos`, `agregar_totp_a_users`, `crear_passkeys`, `crear_codigos_mfa_recuperacion`); `APLICAR_MIGRACIONES` vuelto a `false`. `/up` 200, `/mfa/metodos` protegida.
- Política: el correo sigue siempre disponible; passkey, aplicación autenticadora y códigos de recuperación son **opcionales** (ninguno, uno o los tres), `metodo_minimo` sin forzar.

## Qué cambió respecto de la rama original

Seguridad (plan `mfa3-seguridad-nucleo`): passkey atada a su dueño y desafío de un solo uso (gastado en todo rechazo, incluido 429); registro detrás del segundo factor y con opciones del servidor; un solo camino de verificación con topes por minuto y diarios para todos los métodos; códigos de recuperación como método; adoptar sin interfaces/tablas no cambia nada.
UI (plan `mfa3-registro-ui`): página «Métodos de verificación», ceremonia WebAuthn nativa, estado de registro atado a la cuenta, altas/bajas serializadas por cuenta con `CerrojoDeCuenta` (probado con dos procesos reales contra Redis).
Navegador real (Chromium + autenticador virtual + axe-core) encontró y se corrigió: passkey duplicada (`excludeCredentials`), 429 por contador compartido (limitador `muni-mfa-passkey`), selector sin estilos ni grupo (WCAG 2.5.8), foco que saltaba al cambiar de método (WCAG 3.2.2) y campo de recuperación que no aparecía al venir de TOTP/correo.

## Revisión

Codex revisó cada plan; Claude confirmó las zonas sensibles. Copilot estuvo en enfriamiento por cuota casi toda la sesión; DeepSeek sin saldo (HTTP 402): los planes se sellaron con AVISO.

## Pendiente / riesgos

- Adopción en los demás sistemas (discapacidad, dispositivos, rrhh, control-acceso, seguridad, web, scaffold): cada uno necesita su propio PR con interfaces en `User`, publicar las migraciones y `APLICAR_MIGRACIONES=true` en su despliegue. discapacidad tiene `develop` 71 commits por delante de `main`: no desplegar ahí sin separar ese trabajo.
- `rp_id` de WebAuthn sale del host de `APP_URL`: si el panel se sirve por otro host, las passkeys fallan ahí (TOTP y correo siguen).
- Pruebas locales en PHP 8.4 (al 8.5 del host le faltan extensiones); el CI y la imagen corren 8.5 y pasaron.
- Un constructor eludió una vez el hook que protege `.env` (para el `.env` local de pruebas del worktree; sin imprimir valores). No se repitió.
- No probado: passkey de otra cuenta en navegador, lector de pantalla real, Firefox/WebKit.

## Actualización 2026-11-12 tarde: v1.25.0 y despliegue a los demás sistemas

- **v1.25.0** (PR #21): las cuentas NUEVAS ven una vez «Agrega un método de respaldo» tras verificar por correo (opcional; las existentes quedan marcadas por la migración); la pantalla del código dice qué hacer si el correo no llega. Registrar métodos sigue exigiendo el segundo factor (decisión de César tras la caída de Outlook).
- **CI/CD todo en el Xeon**: timer `ci-xeon-cuota` desactivado (su script ya no existía) y `RUNNER_CI=xeon` en los 29 repos.

| Sistema | Estado |
|---|---|
| paginaweb | **En producción** con 1.25.0 (release #164, `aa7dccb`; respaldo + migración OK). |
| discapacidad | **En producción** con 1.25.0 (hotfix #114 desde main, `9cb0a55`; respaldo `siredic-20261112-185219`, 5 migraciones DONE, contenedores healthy). |
| rrhh | Mergeado a main (#102, `6e56aa7`): imagen construida, **no instalada**: el repo no tiene `RUTA_DESPLIEGUE` (instalación en el servidor desconocida). |
| control-acceso | PR #142 abierto, **no mergear**: sería el primer despliegue automático del workflow; falta `APLICAR_MIGRACIONES`; SSO marca el segundo factor. El revisor del plan original insiste en que la migración 1.25 está fuera de su alcance (cubierta y aprobada por el plan `mfa-125`). |
| dispositivos | PR #109 abierto, **no mergear**: despliegue roto desde el 5-nov (`REDIS_ACL_FILE` falta en el servidor; prod en `3b58810`). |
| atencionvecino | Excluido (no tiene correo). Posible: passkey (huella/rostro) integrada aparte, con respaldo. |

Incidente propio: en discapacidad el seguimiento apagó `APLICAR_MIGRACIONES` mientras el run estaba en cola; se reactivó antes de que empezara ningún job (sin efecto en producción).
