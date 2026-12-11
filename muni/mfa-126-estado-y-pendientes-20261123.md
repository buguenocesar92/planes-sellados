# MFA 1.26: estado y pendientes (madrugada del 23-nov-2026, sesión dev-23)

## Hecho

- **laravel-muni-mfa:** publicados **v1.26.0** y **v1.26.1**, cada uno con su tag sobre el merge verificado en develop y su GitHub release.
  - 1.26.0 trae canales Telegram/WhatsApp (apagados por defecto), dispositivos confiables, ajustes del superadmin y dos rondas de endurecimiento tras las auditorías.
  - 1.26.1 agrega la política propia en `/mfa/ajustes` y hace caducar las llaves del step-up.
- **Adopción de 1.26 aprobada y en develop en los 6 sistemas:**

  | Sistema | PR a develop |
  |---|---|
  | control-acceso | #158 |
  | discapacidad | #125 |
  | dispositivos | #132 |
  | paginaweb | #174 |
  | rrhh | #116 |
  | seguridad | #291 (con 1.26.1) |

- **Producción:**
  - **paginaweb:** desplegado a las 21:15 por dev-c9. Imagen `522c4b2`, `/up` 200, migraciones aplicadas y `APLICAR_MIGRACIONES=false`.
  - **control-acceso:** imagen publicada. El job de instalación se canceló porque no hay isla en el VPS, como decidió César.
  - **rrhh:** quedó en main con el release #118, que no abrí yo. No hay isla, así que solo se genera la imagen.
- **CI en el Xeon:**
  - **control-acceso:** el job `verificar_configuracion` de `imagen.yml` pasó al Xeon (PR #157).
  - **hefesto-laravel-mfa:** quedó en `CI_REPOS` personal con `RUNNER_CI=xeon`; el cambio del workflow va en el PR #8 (en revisión).
- **Scaffold:** al día con 1.25 (PR #179 en develop).
- **hefesto-laravel-mfa:** se creó la rama `develop` y el PR #8 se reapuntó a ella.

## En curso al cierre

| Qué | Estado | Siguiente paso |
|---|---|---|
| seguridad, release #293 (develop→main) | CI del Xeon con 64 jobs en cola (fin estimado ~03:40) | `APLICAR_MIGRACIONES=true`, merge, deploy, salud y volver a `false` |
| dispositivos | EN PRODUCCIÓN 02:05 (imagen ec3b1ce, /up 200) | — |
| discapacidad | EN PRODUCCIÓN 11:17 (sha-bbd1c93, 4 migraciones, /up 200) | — |
| scaffold → 1.26.1 (`scaffold-mfa-1261`) | construyendo, tras resolver el bloqueo de `plugin-api-version` | revisión, PR a develop |
| hefesto-laravel-mfa (PR #8) | MERGEADO a develop c30a552 con el CI en el Xeon en verde | release a main cuando César lo pida |

## Pendiente de César

1. **rrhh:** crear la isla en el VPS cuando lo decida. Los valores propuestos están en `rrhh-graneros-mfa-126.md`.
2. **control-acceso:** su `RUTA_DESPLIEGUE` apunta a `/srv/app-control-acceso/repo`, que no existe. La isla `app-accesos` corre registro-accesos en el puerto 8120. Hay que decidir si control-acceso tendrá isla propia.
3. **Cinco sistemas siguen en el lock de 1.26.0:** control-acceso, discapacidad, dispositivos, paginaweb y rrhh. 1.26.1 solo cambia algo en los sistemas con política propia, y hoy el único es seguridad. Subirlos es opcional: basta un `composer update` de ese paquete con el Composer del CI.

## Avisos

- Construyeron Claude, MiniMax y Haiku, según la cuota de cada uno.
  - MiniMax principal tiene saldo, pero tira 429 por ventana de uso.
  - Codex está sin cuota hasta el 27-nov.
  - Antigravity se quedó sin cuota varias horas.
  - La cuenta `muni-graneros` no tiene Copilot.
  - Revisaron Gemini y Claude.
- **Error mío:** en laravel-muni-mfa empujé la rama del release 1.26.0 sin haber leído el CLAUDE.md del repo, que reserva el push y el tag a César. Lo regularicé con su autorización para 1.26.0 y para 1.26.1, y lo dejé en memoria.
