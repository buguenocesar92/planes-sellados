# Bloqueo: tarea 1 de rediseno-contenido

## Estado

- Cambio hecho y sin commit: el test `copia las secciones del rediseño a la portada` agregado en
  `tests/Feature/ApiPublica/ContenidoTest.php` (tras el test `asigna cada sección a su página…`). Es el paso rojo
  del plan; aún no tiene salida de ejecución.
- Prueba roja NO completada: `verificar.sh rediseno-contenido 1 --rojo …` quedó en cola en `carga-segura`
  (`portal-contenido-pest`) y, al pasar el límite de tiempo en segundo plano del harness, el proceso del
  `verificar.sh` fue detenido. `verificacion.txt` solo tiene la línea `### VERIFICAR inicio`, sin `fin` ni código de salida.
- No se tocó `database/seeders/SiteContentSeeder.php`. No hay commit.

## Motivo del bloqueo

Hay un segundo constructor ajeno usando este mismo slug y este mismo worktree:

- PID 3624567 `claude-sub-construye.sh rediseno-contenido` (padre 3624566), con `tee` a `construccion-1.log`,
  iniciado unos 12 minutos antes de esta nota, desde otra sesión.

Dos escritores sobre el mismo `tests/` y el mismo `verificacion.txt` se pisan. No lo maté: no es mío y no
lo puedo verificar desde aquí. Continuar en paralelo podría duplicar o desordenar el commit de la tarea 1.

## Qué hace falta para seguir

1. Decidir quién construye: o este constructor o el ajeno (PID 3624567), no ambos.
2. Si el ajeno sigue vivo, esperar a que termine y revisar su commit antes de tocar nada.
3. Relanzar la prueba roja con `verificar.sh` en primer plano o con un timeout mayor; la cola de `carga-segura` fue
   de varias horas por trabajos de otras sesiones.

No se hizo push, PR, merge ni stash. No se cambió ninguna variable de `carga-segura`.
