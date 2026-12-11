# Plan

Cerrar los hallazgos de la auditoría de la integración R7 (despliegue con menos corte, `release/claude-integracion-7-20261119`) antes del primer despliegue real.

## Diagnóstico

Auditoría del 19-nov sobre `f9ff646a..HEAD`. Sin hallazgos altos; nada perdido de `develop`. Confirma rutas y líneas leyendo el código antes de tocar.

1. **M-1 (media).** `.github/workflows/imagen.yml`: el worker anterior se pausa con `horizon:pause` (~957) ANTES de levantar la app, y la espera `esperar_sano "$CONTENEDOR_APP"` (~982) puede durar hasta `TECHO_ARRANQUE=300`. Si el despliegue falla, `volver_atras` (~646-723) reconstruye transcriptor y visión antes de recrear el worker y nunca llama a `horizon:continue`: más de 5 minutos sin que nadie tome la cola `avisos` (pánico, denuncia nueva). En un despliegue sano, la pausa dura al menos un `interval` del healthcheck de la app (30 s, `docker-compose.yml:39-42`, sin `start_interval`) más el arranque.
2. **B-2 (baja).** `retirar_worker_lento_huerfano` (~529-551) se llama al final de `volver_atras` (~716): el retiro (hasta 330 s de gracia) corre en serie después de recrear app y worker; mientras, el worker viejo y el `worker-lento` huérfano consumen `transcripcion` a la vez. El presupuesto de `tests/.../DrenadoDelWorkerAlDesplegarTest.php` (~115) cuenta `max(rapido, lento)` pero aquí son secuenciales; el margen sobre `timeout-minutes: 80` queda en ~40 s.
3. **B-3 (baja).** `docker-compose.prod.yml`: 640 MB para `worker-lento` alcanza en el caso medio (~420-560 MB estimados) pero no en el peor caso teórico (~664 MB: tres workers en su tope de Horizon de 128 MB más cuatro procesos de ~70 MB).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son el orden de pasos de un guion, una opción del healthcheck y un límite de memoria.

## Tarea 1

M-1: la pausa de avisos es la mínima posible y la vuelta atrás la levanta primero.

- La primera acción de `volver_atras`, antes de `git reset` y de cualquier build, es reanudar el worker pausado si esta corrida lo pausó (variable que marca la pausa, por ejemplo `PAUSA_DESDE`): `$COMPOSE exec -T --user www-data worker php artisan horizon:continue || true`.
- El healthcheck de la app en `docker-compose.yml` agrega `start_interval` (2 s) y `start_period` adecuado, para que «healthy» llegue apenas `/up` responde. Comprueba en la documentación de Docker Compose instalada (o con `docker compose version`) que la opción existe en la versión del VPS; si no puedes comprobarlo, déjalo dicho en `reporte.md` y en `docs/DESPLIEGUE.md` como requisito.
- `docs/DESPLIEGUE.md`: actualiza la sección de la pausa de Horizon con lo que pasa ahora en un despliegue fallido.

Tests de aceptación (Pest, en el archivo de tests del despliegue que ya lee el guion, por ejemplo `DrenadoDelWorkerAlDesplegarTest.php` o `DespliegueVuelveAtrasTest.php`, con sus helpers como `guionDelDespliegue()`):

```php
it('la vuelta atrás reanuda el Horizon pausado antes de reconstruir nada', function (): void {
    $guion = guionDelDespliegue();
    preg_match('/volver_atras\(\) \{(.*?)\n          \}\n          trap volver_atras EXIT/s', $guion, $m);
    $cuerpo = $m[1] ?? '';
    $continuar = strpos($cuerpo, 'horizon:continue');
    expect($continuar)->not->toBeFalse('la vuelta atrás no reanuda el worker pausado')
        ->and($continuar)->toBeLessThan(strpos($cuerpo, 'build transcriptor vision'));
});

it('la app declara start_interval: la pausa de avisos no espera un interval completo', function (): void {
    $base = Yaml::parseFile(base_path('docker-compose.yml'), Yaml::PARSE_CUSTOM_TAGS);
    expect($base['services']['app']['healthcheck'])->toHaveKey('start_interval');
});
```

Ajusta la expresión regular al formato real de la función en el guion si la indentación difiere (sin aflojar lo que se comprueba). Si existe el helper que simula el despliegue con dobles de Docker (`desplegarConDoblesDeDocker`), agrega además un caso: un despliegue que falla en `esperar_sano app` deja en la bitácora `horizon:continue` antes de cualquier `build`.

Verificación:

```bash
bash "$S/verificar.sh" r7-ajustes-de-auditoria 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="espliegue|renado" tests/Feature tests/Unit'
bash "$S/verificar.sh" r7-ajustes-de-auditoria 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="espliegue|renado|igracionesAditivas|orizon|nfiguracionDeProduccion" tests/Feature tests/Unit'
```

Commit: `fix(despliegue): la vuelta atrás reanuda primero el worker pausado y la app avisa que está sana sin esperar un intervalo`.

## Tarea 2

B-2 y B-3: retiro del huérfano en paralelo, presupuesto exacto y memoria de `worker-lento`.

- En `volver_atras`, el retiro del `worker-lento` huérfano se lanza ANTES del `up --force-recreate` de app, worker y reverb y corre en paralelo (en segundo plano dentro del mismo guion, esperando su fin antes de salir), de modo que no haya dos consumidores de `transcripcion` mientras se recrea el resto.
- El test de presupuesto suma el drenado lento aparte cuando la vuelta atrás retira el huérfano, y `timeout-minutes` del job queda con al menos 5 minutos de margen sobre ese presupuesto.
- `docker-compose.prod.yml`: `worker-lento` pasa a 768 MB, con el cálculo en un comentario. Si eso cambia otro test que fija límites de memoria, ajústalo a la nueva cifra con su porqué.

Tests de aceptación: el test de presupuesto existente actualizado (debe fallar con el orden y el plazo actuales y pasar con los nuevos) y un caso que fije el límite de 768 MB de `worker-lento`.

Verificación:

```bash
bash "$S/verificar.sh" r7-ajustes-de-auditoria 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="espliegue|renado" tests/Feature tests/Unit'
bash "$S/verificar.sh" r7-ajustes-de-auditoria 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="espliegue|renado|emoria" tests/Feature tests/Unit'
bash "$S/verificar.sh" r7-ajustes-de-auditoria 2 'DB_PASSWORD=x DB_ROOT_PASSWORD=x REDIS_PASSWORD=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx VISION_TOKEN=x TRANSCRIPTOR_TOKEN=x APP_IMAGE=x docker compose -f docker-compose.yml -f docker-compose.prod.yml --env-file /dev/null config -q'
```

Si el último comando exige más variables obligatorias, agrégalas con valores de relleno (nunca reales).

Commit: `fix(despliegue): la vuelta atrás retira el worker lento huérfano en paralelo y worker-lento tiene margen de memoria`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" r7-ajustes-de-auditoria final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Pausar el worker recién cuando la app ya responde (alternativa no elegida).
- Cualquier otro cambio del despliegue.

PLAN_LISTO
