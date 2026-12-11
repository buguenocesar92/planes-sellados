# Bloqueo — Tarea 1: el rojo de Pest no es el esperado y el helper del test falsea la fecha

Fecha: 2026-12-01. Constructor detenido en la Tarea 1 (sin commits, sin tocar código de la app).

## Qué pasó

`verificar.sh inv-bitacora-consola 1 --rojo "$PEST tests/Feature/Consola/BitacoraLegibleTest.php"` terminó (exit 0 de la
compuerta). Resultado literal: `Tests:    38 failed, 8 passed (43 assertions)`.

El plan (Tarea 1, «Salida esperada») dice que deben **pasar** «deja intactas las descripciones que ya están en español»,
«un evento sin sujeto es del sistema» y **«conserva la fecha ISO»**. Los dos primeros pasan. **«conserva la fecha ISO 8601
para el atributo dateTime y el orden» FALLA**, y no por el diagnóstico (no depende de `fechaLegible`):

```
FAILED  Tests\Feature\Consola\BitacoraLegibleTest > it conserva la fecha ISO 8601 para el atributo dateTime y el orden
Failed asserting that false is true.
at tests/Feature/Consola/BitacoraLegibleTest.php:166
  165▕     expect($evento->fecha)->toMatch('/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}[+-]\d{2}:\d{2}$/')
➜ 166▕         ->and(CarbonImmutable::parse($evento->fecha)->equalTo($cuando))->toBeTrue();
```

## Causa (verificada leyendo el código del framework)

El helper `registroDeBitacora()` (test, líneas 33-46) hace `$registro->created_at = CarbonImmutable::parse('2026-12-01
17:05:09', 'UTC')` sobre un `Activity` en memoria. `Model::setAttribute` con cast de fecha llama a
`fromDateTime()` (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasAttributes.php:1638-1642`), que
guarda el **texto** `2026-12-01 17:05:09` (hora de pared en la zona de la instancia, UTC) y descarta la zona. Al leer
`$evento->created_at`, Eloquent reinterpreta ese texto en la zona de la aplicación (`config('app.timezone')` =
`America/Santiago`, `config/app.php:21`; el test corre con `.env` vacío). El instante resultante es 17:05:09 **Santiago**
(= 20:05:09 UTC), no 17:05:09 UTC: `equalTo($cuando)` da `false`.

## Por qué es imposible de cumplir sin editar el test

- El mismo desplazamiento afecta a `fechaLegible`: el test «entrega la fecha legible en es-CL y en la zona horaria de la
  aplicación» (línea 143-148) espera `'1 dic 2026, 14:05'` a partir de «17:05 UTC». Pero `EventoData::fromActivity()` solo
  recibe el `Activity`, cuyo `created_at` ya es 17:05 Santiago; convertir a `config('app.timezone')` (Santiago→Santiago) da
  `17:05`, no `14:05`. Leer el atributo crudo (`getRawOriginal`/`getAttributes`) devuelve `2026-12-01 17:05:09` sin zona:
  tampoco da 14:05 sin inventar que ese texto está en UTC (contradice la convención de la base y el requisito del plan:
  «`created_at` llevado a `config('app.timezone')`»).
- Los doce casos del dataset de meses usan `CarbonImmutable::create(…, 'America/Santiago')` y esperan la misma hora
  de pared (21:07): esos sí serían coherentes con una implementación que lee `created_at` tal cual y no convierte nada.
  Eso contradice el caso de 14:05. Es decir, **los dos grupos de casos del propio test no pueden cumplirse a la vez** con
  una sola implementación que siga el plan, mientras el helper asigne la fecha por el mutator del modelo.

El plan prohíbe editar los tests de aceptación («Los cuatro tests de aceptación del borrador no se editan») y manda
`bloqueo.md` si alguno parece imposible. No se ha tocado nada más.

## Estado del árbol

- Sin commits nuevos. Sin cambios en `app/`.
- Los cuatro archivos de la Tarea 1 siguen copiados idénticos al borrador (cmp en verde, `verificacion.txt`), sin commitear.
- Pendientes de la Tarea 1 NO ejecutados: Vitest `--rojo`, `npm run build`, `stack.sh up`, Playwright `--rojo`, commit.
  (Xeon con carga ~100: cada comando por `carga-segura` tarda decenas de minutos.)

## Qué decidir (arquitecto)

Opciones, ninguna mía: (a) corregir el helper del borrador para que el instante sobreviva (p. ej. asignar la fecha en
`America/Santiago`, o usar `setRawAttributes(['created_at' => '2026-12-01 14:05:09'])` / `Carbon::setTestNow` y fijar
`config(['app.timezone' => …])` coherente) y ajustar el 14:05 en consecuencia; (b) fijar `APP_TIMEZONE=UTC` solo para la
ronda de `fecha` y convertir a Santiago explícitamente en `fechaLegible` (entonces el plan debe decir a qué zona se
convierte). Una vez corregido el borrador, rehacer el rojo de la Tarea 1.
