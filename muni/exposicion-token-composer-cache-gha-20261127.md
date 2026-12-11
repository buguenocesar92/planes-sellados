# Exposición de `COMPOSER_GH_TOKEN` en la caché de GitHub Actions (27-nov)

Para que César decida si rota el token y purga las cachés. Nadie lo rotó, nada se purgó y nunca leí ni copié el valor
del token: todo sale de git, de `gh cache list` y de `gh secret list` (que solo muestra nombre y fecha).

## Qué pasó

La etapa `vendor` del `Dockerfile` copiaba el secreto de build `composer_auth` a `$COMPOSER_HOME/auth.json`, o lo
guardaba con `composer config --global github-oauth.github.com`, y nunca lo borraba. El token quedaba escrito en una
capa intermedia. `desplegar.yml` construye con `cache-to: type=gha,mode=max`, que sube esas capas intermedias a la
caché de Actions del repo.

- La imagen final que va al registro y a producción **no** lleva el token: solo copia `vendor/`.
- La caché de Actions **sí** lo lleva. Cualquier workflow del repo puede restaurarla y leerla, incluidas las acciones
  de terceros que corren en sus jobs. Fuera de GitHub no es pública.

Considerarlo **expuesto**.

## Repos afectados

| Repo | Desde | Despliegues con el patrón | Cachés GHA vigentes (rango) | `COMPOSER_GH_TOKEN` actualizado | Estado del código |
|---|---|---|---|---|---|
| dispositivos-graneros | 2026-10-01 (`8778ef2`, generado desde el scaffold) | 37 | 167 (14-nov → 27-nov) | 2026-10-20 | main y develop con la fuga; arreglo aprobado en local, sin push |
| ferias-api-graneros | 2026-10-23 (`ea4e7a7`, generado desde el scaffold) | 78 | 178 (26-oct → 23-nov) | 2026-10-25 | main y develop con la fuga; arreglo aprobado en local, sin push |
| scaffold-laravel-filament-pwa | 2026-08-31 (`5827c88`, `2d70a91`) | 39 | 118 (11-nov → 27-nov) | 2026-10-20 | develop corregido por #183 (27-nov); **main todavía con la fuga** |

- Los despliegues se cuentan con `gh run list --workflow desplegar.yml -L 300`, que solo muestra las corridas que
  GitHub conserva.
- Las cachés vigentes son casi todas `buildkit-blob-*`. Como cada secreto se actualizó **antes** de la caché más vieja
  que sigue vigente, el valor **actual** del token está, con alta probabilidad, en esas cachés.

No afectados:
- atencionvecino y las 5 imágenes de plataforma-graneros: escriben el token y lo borran (`--unset`) en la misma RUN,
  así que la capa no lo conserva.
- seguridad-graneros, según dev-49.
- El resto de los repos municipales no tiene el patrón.

## Alcance del token

No lo puedo verificar sin leer el valor, y no lo leí. Lo que sé:
- Los comentarios de los repos (`HigieneDeDespliegueTest`) lo describen como «token fine-grained de los repositorios
  privados» de `muni-graneros`. Se usa para que Composer baje los paquetes privados: laravel-muni-shared, -ui, -mfa,
  -acceso, etc.
- Si tiene permiso de **escritura** (contents: write) sobre esos paquetes, el riesgo es de **cadena de suministro**:
  quien lo tenga podría publicar código en los paquetes que instalan todos los sistemas municipales.

César puede confirmarlo en GitHub → Settings → Developer settings → Fine-grained tokens, mirando los repos y permisos del
token que se usa como `COMPOSER_GH_TOKEN`.

## Para decidir (César)

1. **Rotar** `COMPOSER_GH_TOKEN`: un token nuevo, de solo lectura (contents: read) y limitado a los paquetes privados.
   Luego, actualizar el secreto en todos los repos que lo usan y revocar el viejo.
2. **Purgar las cachés** de los 3 repos, después de rotar y de que el arreglo esté en main (si se purga antes, el
   próximo despliegue la vuelve a llenar con la capa vieja):
   `GH_TOKEN="$(gh auth token --user muni-graneros)" gh cache delete --all -R muni-graneros/<repo>`
   (borra también la caché de Composer y npm; el siguiente build tarda más).
3. **Orden sugerido:**
   1. Integrar los arreglos: PR de dispositivos y ferias-api a develop y luego release a main; release del scaffold a main.
   2. Rotar el token.
   3. Purgar las cachés.
   4. Volver a desplegar.
4. Revisar en el registro de auditoría de GitHub si hubo uso del token desde fuera de los runners del Xeon.

Informe del arreglo: `~/Dev/reports/muni/token-composer-sin-disco-20261127.md`.
