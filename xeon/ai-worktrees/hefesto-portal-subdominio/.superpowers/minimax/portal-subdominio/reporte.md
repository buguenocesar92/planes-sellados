# portal-subdominio — informe de construcción

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-subdominio` · rama
`feature/portal-subdominio` (desde `origin/develop` 978df53).

Plan: `.superpowers/minimax/portal-subdominio/plan.md` (sello del 2-dic-2026, régimen del 2-dic: en local solo
tests de archivo único; lo pesado, en el CI del PR).

## Qué se implementó

| Tarea | Qué | Estado |
|---|---|---|
| 1 | Cookie de sesión `__Host-`, sin `Domain`, con `Path=/` y `Secure` en producción | verde |
| 2 | Candado de solo VPN en la aplicación, después de `TrustProxies` y antes de CORS | pendiente |
| 3 | Validación del Host (solo el de `APP_URL`, con la excepción del healthcheck) | pendiente |
| 4 | `noindex` también en el HTML mientras el portal no sea indexable | pendiente |
| 5 | Plantilla de entorno y runbook con los valores del lanzamiento | pendiente |

## Desvíos del plan (con el motivo exacto)

1. **Tarea 1, test de normalización de `SESSION_DOMAIN`.** El test del plan hacía
   `require config/session.php` en un proceso aparte con solo `vendor/autoload.php`. `config/session.php` llama
   `storage_path()` (línea 64), así que el `require` moría con
   «Call to undefined method Illuminate\Container\Container::storagePath()» y el caso no podía pasar NUNCA: el
   proceso moría antes de imprimir nada. Se le agregó el arranque mínimo del contenedor
   (`new Illuminate\Foundation\Application(base_path())`), que es lo que hace que `storage_path()` funcione. Los
   cuatro valores esperados (NULL, NULL, NULL, `'portal.hefesto-studio.cl'`) son los del plan, sin cambio.

2. **Tarea 1, typo en el test del plan.** En «en producción no arranca con SESSION_PATH distinto de /» el plan
   escribía `$problems[0]` (inexistente) en vez de `$problemas[0]`: con el typo el caso moría con
   «Undefined variable $problems». Corregido.

3. **Tarea 1 ↔ Tarea 2: el candado de VPN tapa la petición del test de la cookie.** El helper
   `produccionSanaEnElSubdominioDelPortal()` (del plan) fija `portal.solo_vpn = true`, que es lo que mantiene
   sano el contrato de producción cuando la Tarea 2 entra. Pero esa misma bandera ENCIENDE el middleware
   `SoloPorVpn`, que responde 404 a quien no viene de la VPN: la petición de
   `/__cookie-de-sesion` (que sale de 127.0.0.1) quedaría con 404 y el test de la cookie no mediría la cookie.
   No se desactiva la protección: la petición se hace desde una IP de la VPN
   (`withServerVariables(['REMOTE_ADDR' => '10.77.0.1'])`), que es el escenario real de producción.

4. **`verificacion.txt`: una marca `inicio` huérfana.** La primera corrida del verde de la Tarea 1 quedó esperando
   en la cola de `carga-segura` más de 10 minutos y el proceso de fondo la mató por tiempo: alcanzó a escribir su
   marca `inicio` y nunca su `fin`. Esa marca sola (sin resultado) se quitó del archivo; el bloque completo de la
   corrida que sí terminó (rojo y verde) está intacto. No se borró ni reescribió ninguna verificación.

## Verificaciones

Están en `.superpowers/minimax/portal-subdominio/verificacion.txt`, con el código de salida real de cada una
(escrito por `verificar.sh`, no a mano).
