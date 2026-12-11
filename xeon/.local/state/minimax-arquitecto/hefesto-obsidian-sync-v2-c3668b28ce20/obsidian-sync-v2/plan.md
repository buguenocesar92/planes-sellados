# Plan: republicar obsidian:sync con historia limpia (valores de prueba armados en ejecución)

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync-v2`, rama `feature/obsidian-sync-v2` (desde `origin/develop`).
Las 3 primeras piezas (código `generador/`, tests salvo uno, plan vigente) ya están commiteadas y limpias. Falta una sola cosa.

## Diagnóstico

- `tests/Generador/ObsidianSyncTest.php` (sin commitear, copiado de `feature/obsidian-sync`) tiene fixtures con forma de clave que
  gitleaks y strix-guard detectan: en el test `Sanitizador redacta por tipo, es idempotente…` (líneas 287-296), la línea 289 trae una
  asignación `API_KEY=` con un valor literal de 16 caracteres y un token `sk-` con 24 caracteres literales; la línea 294 repite esos
  dos valores en la lista de `not->toContain`. No son secretos reales. Decisión: armarlos en tiempo de ejecución, de modo que ningún
  literal con forma de clave aparezca en el repo ni en la historia.
- `generador/Obsidian/Sanitizador.php:21` (token `sk-[A-Za-z0-9_-]{20,}`) y `:23` (credencial: nombre con `api_key` + `=` + 8 o más
  caracteres) deben seguir redactando los valores nuevos: no se toca el Sanitizador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es reemplazar literales por dos funciones auxiliares del test.

## Tarea 1 — Fixtures armados en ejecución en ObsidianSyncTest

Archivo único: `tests/Generador/ObsidianSyncTest.php`. No tocar nada más (ni `generador/`, ni otros tests, ni `.superpowers`).

1. Junto a `obsTokenFalso()` (línea ~34) agregar:

```php
/** Asignación con forma de credencial armada por partes: falsa, y ningún escáner la toma por clave. */
function obsClaveFalsa(): string
{
    return 'API_'.'KEY='.str_repeat('x', 16);
}

/** Token con forma de clave de API armado por partes. */
function obsSkFalso(): string
{
    return 'sk'.'-'.str_repeat('y', 24);
}
```

2. En el test del Sanitizador, la línea que hoy contiene el literal `API_KEY=…` y el `'sk'."-…"` pasa a usar `obsClaveFalsa()` y
   `obsSkFalso()` concatenadas (`.obsClaveFalsa()."\n…".obsSkFalso()."\n"`), conservando el resto del texto sucio idéntico.
3. En la lista de `foreach` de la línea 294, reemplazar el literal de 16 caracteres con forma de valor de API key por
   `str_repeat('x', 16)`, y el literal que empieza en `sk-abcdef` por `obsSkFalso()`. Mantener el resto de la lista.
4. Tras el cambio, el archivo no debe contener ninguna de las dos cadenas originales. Comprobar con
   `gitleaks detect --no-git --source tests/Generador --no-banner` (debe decir `no leaks found`).
5. Aceptación: el test sigue verde y sigue afirmando que `[REDACTADO:credencial]` y `[REDACTADO:token]` aparecen y que los valores
   no sobreviven.

Verificación:
`bash $S/verificar.sh obsidian-sync-v2 1 'carga-segura php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php'` → 0.

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-sync-v2 final 'gitleaks detect --no-git --source tests/Generador --no-banner'
bash $S/verificar.sh obsidian-sync-v2 final 'carga-segura php -d memory_limit=1G vendor/bin/pest tests/Generador'
bash $S/verificar.sh obsidian-sync-v2 final './vendor/bin/phpstan analyse --memory-limit=2G'
```

Commit local: `git -c core.fsmonitor=false commit --only -- tests/Generador/ObsidianSyncTest.php`, mensaje en español
(`test(obsidian): prueba del sanitizador con valores armados en ejecución`), sin `Co-Authored-By` ni atribución a IA. Sin `git stash`.
No subir `CARGA_MAX_*`. No push.

## Fuera de alcance

- Cualquier cambio en `generador/`, en otros tests, en `.superpowers/` o en la configuración de gitleaks/strix-guard. Push, PR, merge, CI.

PLAN_LISTO
