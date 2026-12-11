# Bloqueo: tenant-volcado-prueba (Tarea 1 y Tarea 2), 2-dic

No escribí código, tests ni commits de código. El `plan.md` y el `anexo-coordinador.md` se contradicen, y el anexo
no trae los tests reescritos que lo reemplacen. Elegir una de las dos lecturas sería diseñar yo.

## Qué dice cada uno

`plan.md` (sin cambios de diseño; solo se tocaron las líneas de verificación) pide:
- Tarea 1: script en el Xeon como `cesar`. Descarga, **descifra y extrae el volcado a disco**
  (`RETIRO_PRUEBA_TRABAJO`) y compara. Usa la identidad del Xeon (`xeon.key`), cuya pública el `setup()` del test
  mete en `llavero.destinatarios`. No tiene compuerta de host.
- Tarea 2: `scripts/systemd/retiro-prueba.service` y `.timer` (`systemd --user`, `ExecStart=%h/bin/carga-segura …`)
  y un README que habla de `~/.config/hefesto/retiro-llavero.key`.

`anexo-coordinador.md` (obligatorio, «cambia el diseño», secciones sucesivas que se reemplazan) exige:
1. H1: verificar en streaming y no extraer nunca a disco (`age -d | zstd -d | tar -tv`, `tar -xO | head -c 32`).
   El directorio de trabajo solo puede contener `*.age` y `manifiesto.json`.
2. Decisión 2 de César, vigente: **eliminar la unidad, el timer y todo rol o tarea en Contabo**. Nada de
   `systemd --user`, `%h/`, `/home/cesar`, `~/.config/hefesto` ni `carga-segura` en ningún archivo del carril.
3. El script sale 3 `host_no_permitido` salvo que exista `/etc/hefesto/restauracion-desechable` con
   `entidad=hefesto` y `desechable=1`.
4. La identidad es la de `prueba-retiro`, por stdin a `/run/retiro-prueba`. El script rechaza una identidad cuya
   pública esté en `llavero.destinatarios` (sale 3 `identidad_maestra_no_permitida`).
5. El script no escribe fuera de `/run/retiro-prueba` y nunca recibe la llave por argv.
6. Telegram solo con `retiro-prueba: ok N/N` o `retiro-prueba: falla <motivo>`, sin ids ni ubicaciones. El plan
   avisa `infra-contabo: prueba de retiro <id> falló (<motivo>)`, con id.
7. Un test que prohíbe que cualquier unidad systemd del repo referencie `retiro-prueba`.

## Contradicciones concretas (no se pueden cumplir a la vez)

| Plan | Anexo | Efecto |
|---|---|---|
| Tarea 2 crea `retiro-prueba.service/.timer` y su test los exige | Elimina unidad y timer; test nuevo prohíbe que cualquier unidad referencie `retiro-prueba` | Tarea 2 entera es imposible. Su test de unidades fallaría el test del anexo. |
| Tarea 1 `setup()` mete la pública de `xeon.key` en `llavero.destinatarios` y la usa como identidad | Una identidad cuya pública esté en `llavero.destinatarios` se rechaza con exit 3 | El test «ok» del plan sale 3, no 0. |
| El test «ok» comprueba que `RETIRO_PRUEBA_TRABAJO` queda vacío tras extraer | H1: no extraer nunca; el directorio solo tiene `*.age` y `manifiesto.json` | Cambia la mecánica de `listado_distinto`, `entradas_distintas`, `base_ilegible` y `volumen_distinto`. |
| El test exige `grep -v /tmp` y `TMPDIR` vacío, y trabaja en `RETIRO_PRUEBA_TRABAJO` | Todo debe vivir en `/run/retiro-prueba` | La variable y los defaults cambian. |
| Aviso con id (`prueba de retiro acme falló (huella_distinta)`) | Aviso sin id | El test de aviso del plan contradice el anexo. |
| Ninguna compuerta de host | `host_no_permitido` con `/etc/hefesto/restauracion-desechable` | Todos los tests del plan fallan en el gate si no se inyecta una ruta de prueba. El anexo no dice la variable. |

## Qué falta para poder construir

Un `plan.md` reescrito por el arquitecto (o tests completos en el anexo) con:
- el script de streaming y su ruta de trabajo, y la variable de entorno para sustituir `/etc/hefesto/restauracion-desechable` y `/run/retiro-prueba` en los tests;
- el `setup()` con una identidad `prueba-retiro` distinta de la maestra y de `llavero.destinatarios` (el llavero ya soporta `retiro.destinatarios-prueba` vía `RETIRO_DESTINATARIOS_PRUEBA`);
- qué pasa con la Tarea 2 (README sí, unidades no) y el test `retiro-prueba-no-xeon`;
- el formato del aviso y de la constancia.

No hay bloque VERIFICAR abierto: `verificacion.txt` no existe. Dependencias verificadas: `scripts/retiro-llavero.sh`,
`tests/retiro-ayudante.bash` y los stubs `retiro-*` existen.
