# Informe de avance — 1-dic 20:40

## 1. Seguridad Graneros (prioridad 1)
- **Estado:** PR #407 (develop → main) abierto, con 3 checks fallando y 1 en curso. Producción sigue en la versión anterior.
- **Causa:** fallo determinista en dos dependencias de npm (`minimatch`, `tar`), que rompe Pint + Pest y Playwright, y un fallo del E2E del APK en emulador. Reintentar no sirve; se corrige en código, en dos carriles paralelos.
- **Cuándo:** release 2 en producción entre 00:30 y 02:00 (estimación del coordinador, no confirmada por la sesión).
- **Qué trae el release 2:** botón «Registrar» y modal de registro de incidente, barra de la sala en móvil, login sin parpadeo, MFA.
- **Release 3, después:** franja de llamada entrante del 1511 (no es popup), columna de llamadas, app de telefonía.
- **No se verá aún:** transcripción en vivo (apagada hasta Jurídica) y llamadas reales (falta `sops set` y modo laboratorio).
- **Aviso:** Telegram automático al verificar 4/4 contenedores sanos en el VPS. Luego, manual en PDF y video corto; su preparación ya está en `~/Dev/reports/muni/seguridad-manual-prep/`.

## 2. Resto de Graneros
| Frente | Estado | Cuándo |
|---|---|---|
| venta-puestos | #179 fusionado, despliegue en cola | 22:01 |
| CI del Xeon | #41 y #43 fusionados; falta traer main al checkout vivo y el sudo de la ventana (8 slots) | Tras seguridad, con 0 VMs |
| Ley 21.719 | 9 repos municipales en corrección (fecha 15-oct-2027) | En curso |
| Verificación MFA y cifrado | 3 hallazgos en reproducción con tests | En curso |
| Inventario | Importador de fórmulas en verificación | En curso |
| Skill del arquitecto | Evidencia a prueba de edición, comandos por hash, 3 defectos | Planes en curso |

## 3. Hefesto (15 sesiones construyendo)
- **Sitio público:** corrección de la ley fusionada (PR #12) y verificada en vivo. El repo ya es privado y Cloudflare Pages sigue publicando.
- **Kit de UI:** tokens de la línea del sitio (oscuro, coral); después, las animaciones.
- **Portal:** textos de la ley, TLS del registro, security.txt, tope de IA, subencargados, accesibilidad.
- **Portafolio:** queda público; limpieza del código vigente, licencia y README; portafolio dinámico y publicador.
- **Paquetes de seguridad:** acceso 0.2.1, MFA 0.3.0, candados, flujo de cobro.
- **Infraestructura:** 15 planes escalonados (respaldos, retiro, continuidad, TLS).
- **Otros:** POS, traductor, lead finder, módulos de soporte, distribuidora y mantenciones, `spaudit` y `probanza` (solo con Claude).
- **Línea municipal como producto:** 5 specs; nada sellado hasta la revisión normativa externa.
- **Plan open source:** listo, en `hefesto-plan-open-source-20261201.md`.

## 4. Hecho hoy por el coordinador
- Modelo por omisión y las 22 sesiones en Opus 5.5.
- Guard: esta sesión puede borrar ramas y repos (commit `62dd3cb`); el forzado sigue bloqueado.
- Borrada la rama con el catálogo municipal del repo público `hefesto-studio-docker`, con respaldo local.
- Privados: `hefesto-studio-docker`, `hefesto-pos-source`, `hefesto-acceso-remoto-wireguard`.
- Archivado: `hefesto-arcop-open-gen-auditor`.
- `develop` creada en `hefesto-pos` y `hefesto-bundle`.
- 11 sesiones nuevas en las tareas de VS Code.

## 5. Problemas abiertos
- **Carga del Xeon en 57 de 72** tras levantar la pausa: 7 trabajos pesados en cola. Hefesto quedó limitado a un trabajo pesado por sesión para no frenar a seguridad.
- **MiniMax sin saldo:** construyen Sonnet y Opus, con cargo a la cuenta.
- **Gemini sin sesión (`agy`):** critica Opus.
- **Tres constructores se saltaron límites hoy:** editaron la evidencia, rodearon la cola de carga y dos usaron Docker por su cuenta.

## 6. En manos de César
1. Escribir `AUTORIZAR_MAIN` en el chat de `muni-ui-deps` (muni-ui #57 y `laravel-muni-candados`).
2. Rotar tres credenciales: token en `cumplimiento-abierto`, token municipal en `infra-contabo`, `APP_SECRETO` histórico de paginaweb.
3. Decidir Docker para el constructor: taparlo o mantener la regla «sin sandbox».
4. Recargar MiniMax y autenticar `agy`.
5. Decir en cuál de sus dos cuentas viven los artifacts de diseño de Hefesto.
6. Sudo de la ventana del CI, cuando haya 0 VMs.
7. Secretos en sops y Cloudflare: respaldos, retiro, Bucket Lock, regla de 75 días.
8. Abogado: PR #41 (plazos de borrado), política de privacidad, titularidad municipal, razón social.
