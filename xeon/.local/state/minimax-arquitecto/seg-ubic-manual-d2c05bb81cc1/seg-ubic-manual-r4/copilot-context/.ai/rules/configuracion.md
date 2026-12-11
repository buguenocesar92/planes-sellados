---
paths:
  - 'config/**'
  - '.env.example'
  - 'app/Console/Commands/**'
---

# Los defaults que mienten en silencio

## Una variable del `.env` sin su `config/*.php` detrás NO se lee

Desde Laravel 11 el framework usa sus defaults internos y **algunos están escritos a mano,
sin `env()`**. Sin error y sin aviso. Los dos casos que se pagaron acá:

- `config/app.php` ausente → `'timezone' => 'UTC'` literal en el default: `APP_TIMEZONE` se
  ignora. Todo el análisis por franja horaria salía corrido cuatro horas (un incidente de
  las 21:00 contaba como madrugada).
- `config/sanctum.php` ausente → `expiration => null`, que significa **nunca caduca**.

Este repo publica los dos. **No los borres «porque Laravel ya no los trae»**: el archivo del
proyecto se *fusiona* con el del framework, así que no hay nada que perder. Y si publicas un
archivo de config nuevo, fija **todas** sus claves relevantes, no solo la que te interesa.

Verificar de verdad, sin leer el `.env`:

```
php artisan tinker --execute 'echo config("app.timezone"), " ", var_export(config("sanctum.expiration"), true);'
```

## `Carbon::createFromTimestamp()` sin zona devuelve UTC

Aunque `config('app.timezone')` esté bien y `now()` dé la hora correcta. Es el otro camino al
mismo desfase: va siempre `createFromTimestamp($ts, config('app.timezone'))`. Si hay que
reparar un histórico, se recalcula **cada fila desde el epoch**: restar un offset fijo rompe
en cuanto el rango cruza el cambio de horario chileno (UTC-4 / UTC-3).

## HTTPS y cookie segura son UNA sola variable

Eran dos que había que mover juntas, y separadas dejaban la cookie sin `Secure` con el sitio
en HTTPS. Ahora es una, con el valor explícito como escape para no romper el servidor. No la
vuelvas a partir.

## `TrustProxies` va en el provider, nunca con comodín

`TrustProxies::at(config('proxies.confiables'))` en `AppServiceProvider::boot()`. En
`bootstrap/app.php` no puede ir: ahí la configuración todavía no está cargada y `config()`
lanza excepción. Con `at: '*'` los `throttle:` por IP se evaden y el `ip_hash` guarda lo que
diga el atacante. Candado: `CandadosDelEcosistemaTest`.
