# Bloqueo — Tarea 3 (y la suite de `final` 1)

## Motivo exacto

En este carril **ningún test de `tests/Feature` llega a correr**: el worktree no tiene `.env`
(está en `.gitignore`) y, al arrancar la aplicación, `LoadEnvironmentVariables` →
`vlucas/phpdotenv` `Reader.php:73` emite `file_get_contents(/app/.env): Failed to open stream`.
Pest lo registra como *warning* en el `setUp()` (`tests/TestCase.php:34`) y el test termina con
**0 aserciones**:

```
! it procesa jobs en un worker nacido por fork del template, con conexiones propias → file_get_contents(/app/.env): Failed to open stream: No such file or directory
Tests:    1 warning (0 assertions)
```

No es propio de esta tarea: `tests/Feature/ConfiguracionDelSegundoFactorTest.php` (ajeno, sin tocar)
da `4 warnings` por lo mismo. La verificación de la Tarea 3 exige `Tests: N passed`, así que no
puede salir en verde (registrada en `verificacion.txt`, `tarea=3 exit=1`).

Intenté crear un `.env` local vacío (solo un comentario, sin valores: el entorno ya lo pone
`queue-prefork-docker.sh` con `-e`) y **una regla de denegación del harness lo bloqueó**
(«Output redirection to '…/.env' was blocked by a deny rule»). No la esquivé (ni con `.env.testing`,
ni con montajes de Docker que crearían el archivo en el host).

## Qué destraba

Una de dos, decisión del coordinador:

1. Crear en el worktree un `.env` vacío (p. ej. `printf '# vacío: el entorno lo da queue-prefork-docker.sh\n' > .env`).
   No lleva ningún secreto; `.env` está ignorado por git.
2. Que `queue-prefork-docker.sh` monte un `.env` vacío de solo lectura (`-v <archivo-vacío>:/app/.env:ro`).

Con eso hay que volver a correr el comando de verificación de la Tarea 3 tal cual está en el plan.

## Estado de la Tarea 3

Los dos archivos están escritos y **sin commitear** (no hay verde que respalde el commit):

- `tests/Fixtures/QueuePrefork/RegistrarProcesoDelWorker.php`
- `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php`

El rojo esperado del plan («antes de instalar el paquete o con `QUEUE_PREFORK=false`») tampoco se
pudo medir, por el mismo motivo. Sin probar todavía: el arranque de Horizon con `setsid`, la
detección de `hp-template` y el barrido de claves.

La Tarea 4 y PHPStan no dependen de esto y siguieron adelante. `final` 1 (suite completa) queda
bloqueada por lo mismo: todo `tests/Feature` saldría en *warning*.
