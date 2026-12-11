# Crítica de otra casa — notebook-todas-las-islas (ronda 4)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 07:06 -0300
- Plan criticado: sha256 b2bba2aafefe5231

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T07:03:10-03:00 contexto: git archive HEAD bd5f2b1 + .superpowers/minimax/notebook-todas-las-islas/plan.md
---
1. **[FONDO] Nombres de archivo de respaldo erróneos en la tabla de [docs/RESPALDOS.md](file:///home/cesar/.cache/agy1.H365YG/docs/RESPALDOS.md#L12-L21) para `app-accesos` y `app-dispositivos` (Plan, Tarea 4 punto 1, l. 500-501).**
   - En [deploy/respaldos/islas.conf](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/islas.conf#L14-L15), la columna 3 (`nombre del respaldo`) es `registro-accesos` y `dispositivos`, no `registro-accesos-graneros` ni `dispositivos-graneros`.
   - [deploy/respaldos/respaldo-graneros.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/respaldo-graneros.sh#L53) y [L77](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/respaldo-graneros.sh#L77) generan `${nombre}-${FECHA}.sql.gz.age`, por lo que los volcados reales son `registro-accesos-<fecha>.sql.gz.age` y `dispositivos-<fecha>.sql.gz.age`.
   - El test guardián de la Tarea 4 (`grep -c "^| \`$i\`"`) solo comprueba la primera columna y pasaría en verde con los nombres equivocados.
   - **Corrección exacta:** en la Tarea 4 punto 1 (l. 500-501 del plan), reemplazar `registro-accesos-graneros-<fecha>.sql.gz.age` por `registro-accesos-<fecha>.sql.gz.age` y `dispositivos-graneros-<fecha>.sql.gz.age` por `dispositivos-<fecha>.sql.gz.age`; en el test `"las tablas de RESPALDOS.md traen las islas nuevas y R2 figura como descartado"`, comprobar también la presencia de `` `registro-accesos-<fecha>.sql.gz.age` `` y `` `dispositivos-<fecha>.sql.gz.age` `` (o contrastar el nombre del respaldo de cada fila contra la columna 3 de `islas.conf`).

2. **[FONDO] [docs/RESPALDOS.md](file:///home/cesar/.cache/agy1.H365YG/docs/RESPALDOS.md#L37) queda desactualizado respecto al cambio de dueño de `respaldos/` de la Tarea 3b.**
   - La Tarea 3b punto 0 cambia [deploy/respaldos/respaldo-graneros.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/respaldo-graneros.sh#L61) de `chown "$isla:$isla" "$dir"` a `chown "root:$isla" "$dir"` (modo 750) para mitigar el TOCTOU de enlaces simbólicos.
   - Sin embargo, [docs/RESPALDOS.md](file:///home/cesar/.cache/agy1.H365YG/docs/RESPALDOS.md#L37) afirma `Propietario el usuario de la isla, directorio 750, archivos 640.` y la Tarea 4 no lo corrige.
   - **Corrección exacta:** añadir en la Tarea 4 punto 1 la actualización de [docs/RESPALDOS.md](file:///home/cesar/.cache/agy1.H365YG/docs/RESPALDOS.md#L37) a: `Directorio 750 (`root:<isla>`, para que la isla lea sin poder renombrar ni sustituir archivos por enlaces), archivos 640 (`<isla>:<isla>`), con ACL de usuario de solo lectura para `respaldo-notebook`.`

3. **[FORMA] La comprobación final de [deploy/respaldos/notebook/preparar-origen-en-vps.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/notebook/preparar-origen-en-vps.sh#L222) consulta `/home/*/respaldos/*.age`, inaccesible con `sin-padre`.**
   - Al aplicar `dar_lectura_respaldos "$dir" sin-padre` a `/home/*/respaldos`, `respaldo-notebook` no recibe `r-x` sobre `/home/app-analitica` (lee los volcados por el bind mount `/srv/respaldos-externos/app-analitica`), por lo que el `ls` de la l. 222 omite esas copias en `n_bd`.
   - **Corrección exacta:** en la Tarea 3a, cambiar en [deploy/respaldos/notebook/preparar-origen-en-vps.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/notebook/preparar-origen-en-vps.sh#L222) `/home/*/respaldos/*.age` por `/srv/respaldos-externos/*/*.age`.

4. **[FORMA] Número de línea impreciso en la Tarea 3b punto 0 (l. 318 del plan).**
   - El plan cita «El `chmod 750` de la l. 62 no cambia», pero en [deploy/respaldos/respaldo-graneros.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/respaldo-graneros.sh#L62-L63) la l. 62 es `fi` y `chmod 750 "$dir"` está en la l. 63.
   - **Corrección exacta:** sustituir «l. 62» por «l. 63».

5. **[FORMA] [deploy/respaldos/notebook/instalar-notebook.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/notebook/instalar-notebook.sh#L226-L229) no indica ejecutar `instalar.sh` antes de `preparar-origen-en-vps.sh`.**
   - La Tarea 4 punto 2 agrega `bash deploy/respaldos/instalar.sh` antes de los `scp` en [deploy/respaldos/notebook/README.md](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/notebook/README.md#L168-L171), pero el bloque de instrucciones equivalentes que imprime `instalar-notebook.sh:226-229` queda sin ese paso previo.
   - **Corrección exacta:** en la Tarea 4 punto 5, añadir la línea `bash deploy/respaldos/instalar.sh` antes de la línea 226 de [deploy/respaldos/notebook/instalar-notebook.sh](file:///home/cesar/.cache/agy1.H365YG/deploy/respaldos/notebook/instalar-notebook.sh#L226).

CRITICA: OBJECIONES
--- rc=0
