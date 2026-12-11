# Bloqueo — Tarea 3 (r3), 6-dic

La verificación en rojo de la Tarea 3 quedó cortada y `verificar.sh` ya no deja anexar nada.

- Causa: lancé el rojo en segundo plano; la cola de `carga-segura` (carga ~18-20) lo mantuvo esperando más de 10 min y el harness lo mató por tiempo. Quedó en `verificacion.txt:86` un `### VERIFICAR inicio tarea=3 rojo=1 ...` sin su `fin`.
- Reintento: `verificar.sh` sale 65 con «bloque abierto en verificacion.txt (línea 86)… No se anexa nada: rehaz con un slug r2 y evidencia desde cero.»
- Arreglarlo exige editar `verificacion.txt` (borrar la línea 86), que el encargo prohíbe. Por eso PARO.

## Estado del árbol
- Solo hay un cambio sin commitear: el test nuevo en `tests/Feature/ComposeDeIslaTest.php` («app y worker no reciben la clave root de MariaDB aunque el env_file la traiga»). No he tocado `docker-compose.prod.yml`, `README-despliegue.md`, `SinInfraestructuraMunicipalTest.php` ni `imagen.yml`.
- Nunca se ejecutó el rojo, así que el test no está probado en rojo todavía.

## Qué hace falta del arquitecto
Elegir uno: (a) borrar la línea 86 de `verificacion.txt` y relanzarme; o (b) abrir un slug `isla-propia-sin-muni-r4` con evidencia nueva. Si hay (a), el rojo debe correr en primer plano o con `run_in_background` y `timeout` largo, porque `carga-segura` encola.
