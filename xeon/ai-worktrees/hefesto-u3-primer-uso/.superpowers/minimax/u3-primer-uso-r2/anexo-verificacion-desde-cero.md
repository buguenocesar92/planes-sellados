# Anexo: verificación repetida desde cero (11-dic-2026)

## Qué es este carril

`u3-primer-uso-r2` repite el plan de `u3-primer-uso` **sin cambiar el diseño ni el código**: el
trabajo ya estaba hecho y aprobado (revisiones 4 y 5 del carril original, APROBADO; la 6 solo pidió
repetir la verificación final, porque la evidencia era del 30-nov, anterior a `3b374dd4`,
`eac1716d`, `7c1ed8e0` y `51e929bb`).

Lo que obliga a rehacerlo es la compuerta de entrega: rechazó la entrega del carril original por una
marca escrita a mano el 30-nov (`### VERIFICAR-RETIRADO`, línea 9393 de su `verificacion.txt`), que
`verificar.sh` no emite. Esa marca no cambia el veredicto de la compuerta (el bloque retirado no
cuenta para ningún par), pero la regla es explícita: `verificacion.txt` no se edita ni se archiva;
ante evidencia que no cumple el protocolo se rehace con un slug nuevo y evidencia desde cero.

## Qué se hizo

- Plan: el mismo del carril `u3-primer-uso`, con el slug cambiado y dos notas al inicio (por qué se
  repite el carril, y por qué se sella con `ARQ_CRITICA_PLAN=0`: la cadena de críticos no tenía a
  nadie disponible —Copilot sin créditos, DeepSeek sin saldo, Opus no se llama desde una sesión
  MiniMax, y las dos cuentas de Antigravity devolvieron 429 «Individual quota reached»— y César
  autorizó esa salida para esta tarea).
- Base: `a62d497`, la misma del carril original. Para que el sello la conservara, el carril se selló
  con el worktreedetachado en esa base y después volvió a la rama `feature/u3-primer-uso`.
- Evidencia: `verificacion.txt` nuevo, escrito solo por `verificar.sh`, con las cuatro tareas y las
  seis verificaciones finales repetidas sobre el árbol actual.

## Resultado (todo sobre el árbol actual)

| Verificación | Resultado |
|---|---|
| Tarea 1 (dominio de datos + página delgada) | 38 y 39 pasan |
| Tarea 2 (portada, JSON-LD, correos) | 58 pasan |
| Tarea 3 («Configura tu sistema») | 51 pasan |
| Tarea 4 (tours por rol) | 40 pasan |
| `diff -r aceptacion tests/Feature/Negocio` | sin salida, exit 0 |
| Suite completa en MariaDB | 1537 pasan, 2 riesgosos, 45 omitidos, 0 fallan |
| `tests/Feature/Negocio` en Postgres | 78 pasan |
| `tests/Feature/GuardarDatosDelNegocioRevisionTest.php` en Postgres | 11 pasan |
| PHPStan nivel 8 (sin baseline) | `[OK] No errors` |
| Pint (`app database resources tests/Feature/Negocio`) | `passed` |
| Pint (archivo movido + `tests/Feature/PrimerUso`) | `passed` |
| red-team-fuzzer | exit 0, 0 ALTO, 1 MEDIO (JSON-LD preexistente) |
| universal-pattern-detector con semgrep | exit 0, 0 ALTO, 0 MEDIO, 8 BAJO |
| build de la imagen de pruebas | exit 0 |

## La imagen de pruebas

La imagen `hefesto-scaffold-app:release-20261122` ya no estaba en el daemon y no se puede reconstruir
tal cual (su etapa `vendor` instala los paquetes privados `hefesto/*` con un token que este carril no
puede usar). Se reconstruyó **solo el runtime**: la misma base y los mismos paquetes que la etapa de
runtime del `Dockerfile` del repo, más `python3` (el harness Python del repo lo prueba
`Generador\Nucleo\ArquitectoTest`). Contexto de build en
`.superpowers/minimax/u3-primer-uso-r2/runtime/Dockerfile`; el porqué, en
`.superpowers/minimax/u3-primer-uso/anexo-runtime-imagen-20261211.md`.

## Sigue sin probar

Nada en navegador (capturas claro/oscuro, escritorio/móvil, teclado, recorrido real de los tours) ni la
subida real del logo por la UI de Filament. La parada de diseño con César sigue pendiente.
