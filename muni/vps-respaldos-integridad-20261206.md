# Integridad de respaldos del VPS municipal (6-dic-2026)

Alcance: verificación de integridad sin restaurar, por decisión de César (6-dic). La restauración no se hace en el VPS. Todo fue de solo lectura: no se descifró nada, porque la clave privada de age no está en el servidor, y eso está bien.

## Lo que se comprobó
Se revisó el último respaldo de cada isla de `islas.conf`, todos del 2026-12-06 03:22:

| Isla | Archivo | Tamaño | Cabecera age | Destinatario X25519 |
|---|---|---|---|---|
| app-web | web-graneros | 1,2 MB | ok | ok |
| app-atencion | atencionvecino | 821 KB | ok | ok |
| app-inclusion | discapacidad | 687 KB | ok | ok |
| app-seguridad | seguridad | 4,4 MB | ok | ok |
| app-ferias | ferias-api-graneros | 999 KB | ok | ok |
| app-secretos | infisical | 218 KB | ok | ok |
| app-analitica | umami | 5,2 MB | ok | ok |
| app-vault | vaultwarden (sqlite) | 309 KB | ok | ok |

Al crear cada respaldo, `respaldo-graneros.sh` ya exige tres cosas: que el volcado termine con la marca de cierre del motor (`-- Dump completed on`), un tamaño mínimo y pipefail en toda la cadena. Además, `verificar-respaldos.timer` (09:00) confirma cada día que existe la copia del día. El job del 6-dic terminó con «0 fallo(s)».

## Hallazgos

1. **Grave. No hay copia fuera del servidor.** El job del 6-dic registró: «R2 sin configurar (/root/.r2-graneros.env no existe): solo copia local». `/srv/respaldos-externos` no es un disco externo: es un bind mount del mismo disco raíz (`/dev/mapper/almalinux-root`). Si se pierde el VPS o su disco, se pierden también todos los respaldos.
2. **Grave. Tres islas en producción no tienen ningún respaldo.** `app-rrhh`, `app-inventario` y `app-accesos` (registro de accesos) tienen un contenedor de base de datos, pero no figuran en `islas.conf` ni tienen archivos de respaldo de las últimas 48 h. `app-dispositivos` tampoco figura en `islas.conf`, aunque sí tiene 2 archivos recientes por otra vía; hay que confirmar cuál. `app-escaneo`, `app-monitoreo` y `app-manuales` no tienen base de datos.
3. **No se puede verificar el contenido descifrado en el VPS**, porque ahí solo está la clave pública. El cifrado mismo está bien hecho. La prueba completa de lectura (descifrar, `gzip -t` y la marca de cierre) necesita la clave privada de César y tiene que correr fuera del VPS municipal, nunca en Contabo.

## Qué se propone (decide César)
- **R2:** que César cargue las credenciales en `/root/.r2-graneros.env` con `read -rsp` y luego `respaldo-graneros.sh --solo <isla>` de prueba. Mientras falte, el servidor no tiene copia externa.
- **Islas faltantes:** agregar app-rrhh, app-inventario y app-accesos (y app-dispositivos si corresponde) a `islas.conf`, en un PR al repo que versiona esos scripts, y comprobar el primer respaldo de cada una.
- **Prueba de lectura completa:** que César la corra en su equipo con su clave sobre una copia del archivo, sin restaurar: `age -d -i <clave> f.age | gunzip | tail -c 200`, buscando la marca de cierre.
