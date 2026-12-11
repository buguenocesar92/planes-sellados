# hefesto-comunidad-discourse — discourse-kit (10-dic)

APROBADO por Opus en revision-5 (compuerta mecánica apagada: estado-coolify.sh sale 3 por diseño, plan.md:235).
- Ensayo de restauración con guardia de producción: aborta si existe `app`, `local_discourse/app` o `/var/discourse`; solo borra lo etiquetado `cl.hefesto.ensayo`.
- Respaldo cifrado con age (`--recipient`/`--identity`), catálogo con `recipe`, `estado-coolify.sh` conserva el código 6.
- 64 tests bats, gitleaks y escáneres en 0.
- Zona sensible (respaldos cifrados, credenciales SMTP): PR a develop sin merge, pendiente confirmación de otra casa.
- Desvío: `docker commit` para etiquetar la imagen del ensayo; residuos del 8-dic borrados (etiqueta sobre postgres:16-alpine y red vacía).
