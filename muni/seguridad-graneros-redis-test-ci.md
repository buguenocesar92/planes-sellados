# seguridad-graneros: test de protección de Redis y su job de CI (2026-11-16)

Cerrado en `develop`. **No despliega**: no está en producción ni en `main`. Verificado el 17-11-2026.

## Qué se hizo y por qué

Seguridad ya tenía el comando de Redis sin el defecto de `/tmp/redis.conf` que tumbó a otras islas el 16-nov; se agregó el candado para que no reaparezca.

- **PR #261**: test de protección que levanta el Redis de producción y lo reinicia (debe sobrevivir).
- **PR #262**: el CI ejecuta esa prueba en el job «Redis sobrevive al reinicio» y se exige su rojo cuando el arreglo falta.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| PR #261 | MERGED a `develop` el 16-11 10:57 UTC, merge `d36f151`; todos los checks en verde |
| PR #262 | MERGED a `develop` el 16-11 15:43 UTC, merge `4662d46`; checks en verde, incluido «Redis sobrevive al reinicio» |
| Producción | la isla `app-seguridad` corre `seguridad-graneros:a990f7c1…` (anterior a estos PR); su Redis `redis:7-alpine` está healthy |
| `main` | `develop` está 135 commits por delante de `main` y divergente: estos PR no están en `main` |

## Cómo se comprobó

`gh pr view` (estado, merge y checks) y comparación `develop` vs `main` con la API de GitHub; `docker ps` de solo lectura en la isla.

## Pendientes y riesgos

- Llegan a producción solo con un release `develop`→`main` (con las condiciones de despliegue del repo). No lo evalué aquí.
- Es un test, no un cambio de comportamiento: no cambia lo que corre en producción.
