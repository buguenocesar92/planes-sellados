# plataforma-graneros: guardián de islas y monitoreo Uptime Kuma (2026-11-16)

**Fusionados a `develop`, SIN instalar.** No hay release, la imagen propia no está publicada y nada corre en el servidor. Verificado el 17-11-2026.

## Qué se hizo y por qué

Tras los incidentes del 16-nov (Redis en bucle de reinicios, Caddy detenido) se construyeron dos piezas para detectar y reparar caídas sin depender de que alguien mire:

- **PR #117 — guardián** (`ops/guardian/`): `guardian-islas.sh` lanzado por un temporizador systemd cada 5 minutos, con reglas fijas y sin IA: reinicia contenedores `unhealthy` sostenidos o en bucle (si sigue, los recrea con compose y las etiquetas de la propia isla), y levanta Caddy si está caído. Nunca toca bases de datos (solo avisa), ni hace `down`, `pull`, `rm`, volúmenes, despliegues ni migraciones. Trata las etiquetas de los contenedores como dato no confiable (validación de rutas, `realpath` como el usuario de la isla, sin `eval`).
- **PR #116 — monitoreo** (`deploy/monitoreo/`): isla `app-monitoreo` con Uptime Kuma 2.5.11 en imagen propia (`uptime-kuma-graneros`, fijada por digest, porque la oficial no pasa la compuerta de Trivy), 9 dominios revisados cada minuto, y avisos agrupados por correo mediante un receptor interno y un despachador.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| #116 | MERGED a `develop` el 16-11 22:36 UTC, merge `31a4cfc`; CI verde (Trivy, build y prueba de humo, bats, pytest de servicios) |
| #117 | MERGED a `develop` el 16-11 22:36 UTC, merge `cf51f28`; CI verde |
| `main` | ninguno de los dos está en `main` (comparación por API: divergente); no hay releases publicados en el repo |
| Servidor | sin usuario `app-monitoreo`, sin unidades systemd `guardian*` ni `muni-monitoreo*` (consulta de solo lectura) |
| Imagen `uptime-kuma-graneros` | no pude confirmar publicación: el registro responde 403 anónimo a `2.5.11-graneros.1`; el workflow `imagen-monitoreo` solo publica desde `main`, donde el cambio no está |

## Lo que falta para ponerlos en marcha

1. Release `develop`→`main` de plataforma-graneros (hay 48 commits de `develop` sin `main` y 3 de `main` sin `develop`: resolver la divergencia primero).
2. Que el workflow `imagen-monitoreo` publique la imagen propia y anotar su **digest**.
3. Instalar el monitoreo según `deploy/monitoreo/README.md`: `isla-monitoreo.sh` con `MONITOREO_IMAGEN_DIGEST`, comprobar contenedores y puerto solo en loopback (`127.0.0.1:8150`), aprovisionar y guardar la clave.
4. Instalar el guardián según `ops/guardian/README.md` y revisar su journal.
5. El README del monitoreo declara un **congelamiento de producción del 16-11** (venta presencial de ferias): nada se ejecuta en el servidor ni se fusiona a `main` hasta que César lo levante. No tengo confirmación de que se haya levantado.

## Pendientes y riesgos

- El monitoreo vive en el mismo servidor que vigila: si cae el servidor entero o Caddy con la isla, no avisa. La capa externa (Cloudflare) la configura César.
- El guardián corre como root y arma comandos con datos de contenedores; su diseño lo mitiga (documentado en su README) pero deja un riesgo residual TOCTOU declarado. Conviene una prueba en vivo en una isla de poco tráfico antes de generalizarlo.
- Ninguna de las dos piezas se probó en el servidor real.
