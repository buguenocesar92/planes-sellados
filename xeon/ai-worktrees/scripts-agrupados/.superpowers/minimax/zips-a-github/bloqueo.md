# Bloqueo: Tarea 4 no se puede ejecutar

## Motivo

`/home/cesar/Dev` está montado **read-only** en este entorno. La Tarea 4 pide
ejecutar `preparar.sh --ejecutar --raiz /home/cesar/Dev` para extraer los 66
zips del manifiesto en `/home/cesar/Dev/<repo>`, pero el primer `mktemp -d
"$DESTINOS/.zip-…XXXXXX"` falla con `Read-only file system` y aborta la corrida
antes de extraer nada.

Evidencia real (capturada en `verificacion.txt`):

```
mktemp: failed to create directory via template
  '/home/cesar/Dev/.zip-arcop-open-gen-auditor-sistema-completo.XXXXXX':
  Read-only file system
```

Y la confirmación directa:

```
$ touch /home/cesar/Dev/foo
touch: no se puede efectuar `touch' sobre '/home/cesar/Dev/foo':
  Sistema de archivos de solo lectura
```

`mount` muestra que `/home/cesar/Dev` está sobre `/dev/nvme0n1p2` en modo `ro`,
mientras que `/home/cesar/Dev/scripts` (donde corre este agente) está en el
mismo dispositivo físico pero en `rw`. Es una restricción del sandbox: solo el
working copy del repo `scripts` es escribible, no el resto de `/home/cesar/Dev`.

## Estado de las tareas previas

- **Tarea 1** `preparar.sh`: implementada, 12/12 tests verdes,
  shellcheck limpio, commit `2797f20`.
- **Tarea 2** `publicar.sh`: implementada, 8/8 tests verdes, shellcheck limpio,
  commit `53e3f07`.
- **Tarea 3** `limpiar.sh`: implementada, 5/5 tests verdes, shellcheck limpio,
  commit `e124ab4`.
- Total: 25/25 tests en verde, sin red usada.

## Lo que NO se hizo

- `preparar.sh --ejecutar --raiz /home/cesar/Dev` (Tarea 4 paso 2).
- Por lo tanto, tampoco se generaron `estado.tsv` real, ni el reporte de
  SECRETOS/ERROR/GRANDE que pide el paso 3.
- Los 66 zips siguen en `/home/cesar/Dev/*.zip` y `/home/cesar/Dev/work/*.zip`,
  intactos.

## Cómo desbloquear

Desde una sesión con `/home/cesar/Dev` escribible (sin la restricción de
sandbox de este agente), correr exactamente lo que la Tarea 4 especifica:

```bash
zips-a-github/preparar.sh \
  --manifiesto .superpowers/minimax/zips-a-github/manifiesto.tsv \
  --raiz /home/cesar/Dev \
  --estado .superpowers/minimax/zips-a-github/estado.tsv \
  --ejecutar
```

`preparar.sh` está diseñado para que `mktemp` use el mismo sistema de archivos
del destino y el `mv` final sea atómico. Si la corrida debe ejecutarse en un
entorno donde `/home/cesar/Dev` tampoco es escribible, hay que cambiar la
estrategia (por ejemplo, pasar `--raiz` a un directorio escribible y mover los
repos resultantes después con `mv`, pero ese cambio escapa al plan actual).

## Nota de seguridad

El hook automático señaló `limpiar.sh` como SSRF de severidad media (el
`git ls-remote origin` contacta la URL que tenga el remoto del repo). El
contexto lo mitiga: la URL `origin` la escribe únicamente `gh repo create` en
`publicar.sh` (siempre GitHub), y el TSV `publicado` no es input externo. Pero
queda registrado para una revisión posterior del arquitecto antes de promover
la rama.