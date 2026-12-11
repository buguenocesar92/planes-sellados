# Reporte: isla-ghcr-sin-runner

**Estado: BLOQUEADO, sin construir.** No hay commit ni cambios en el árbol, y `verificacion.txt` no existe. El detalle está en `bloqueo.md`.

## Motivo

La Decisión 5 borra `desplegar.yml` y `migrar.yml`, pero `tests/Feature/CiSinXeonTest.php` (fuera de las rutas permitidas) los exige byte a byte: tres casos fallarían. Hace falta que el arquitecto decida cómo tratar ese test, o amplíe las rutas permitidas, antes de seguir.

## Nota del gateway (fuera de alcance)

Este carril no adopta el gateway del scaffold (`hefesto-gw` fijado por digest, con su contrato de firma del lado de la app). El túnel `cloudflared` reenviaría directo a `api:8000`, y se borrarían el servicio `gateway` y su secreto `gateway_hmac_secret`. Adoptar el gateway queda para un carril aparte.

## Pendiente

Todo el plan: las Tareas 1 y 7, los workflows, el compose, el README y las verificaciones finales.
