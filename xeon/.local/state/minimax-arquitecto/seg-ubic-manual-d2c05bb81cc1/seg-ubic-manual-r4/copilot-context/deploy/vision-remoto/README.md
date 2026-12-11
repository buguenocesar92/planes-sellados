# Modalidad remota: Vision en VPS dedicado

Este compose levanta `vision` en un VPS dedicado a microservicios, con Caddy
publicando 443 SOLO a la IP del VPS municipal.

## Publicar la imagen

```bash
docker build -t ghcr.io/muni-graneros/seguridad-graneros-vision:vMAYOR.MENOR.PARCHE vision/
docker push ghcr.io/muni-graneros/seguridad-graneros-vision:vMAYOR.MENOR.PARCHE
```

## Variables de entorno (en el .env del VPS remoto)

- `VISION_VERSION`: versión de la imagen (ej: `v1.0.0`)
- `VISION_TOKEN`: token Bearer que el sistema municipal usa para hablarle
- `VISION_DOMINIO`: dominio público del servicio (ej: `vision.muni-graneros.cl`)
- `IP_VPS_MUNICIPAL`: IP del VPS municipal (Caddy acepta peticiones SOLO desde ahí)

## Firewall del VPS remoto

```bash
firewalld:
  - Puerto 443 SOLO desde `$IP_VPS_MUNICIPAL`
  - Resto de puertos bloqueados
```

## En el VPS municipal (seguridad-nivelar)

Con la modalidad remota:

1. En el `.env`: cambiar
   ```
   VISION_URL=https://<dominio>
   VISION_TOKEN=<mismo-token>
   ```

2. Parar el servicio `vision` local (no borrarlo):
   ```bash
   docker compose stop vision
   ```

3. Volver atrás: cambiar las dos variables en el `.env` y `docker compose start vision`

**Con la modalidad remota, el servicio `vision` del compose municipal se para
(`docker compose stop vision`) y no se borra: volver atrás es cambiar dos
variables.**
