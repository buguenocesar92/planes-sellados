# Plan: obsidian-sync-v3 (rehace obsidian-sync-v2 con slug nuevo)

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync-v2`, rama `feature/obsidian-sync-v2` (desde `origin/develop`).

## Por qué un slug nuevo y qué base tiene
- `obsidian-sync-v2/verificacion.txt` quedó con un `### VERIFICAR inicio` sin `fin` (el Xeon se reinició a las 00:21 del 2-dic).
  Ese archivo solo se anexa, así que la verificación se rehace aquí.
- La Tarea 1 ya está construida y commiteada en `930cb13e` (test(obsidian): pruebas de integración… con credenciales falsas armadas
  por partes) y su verificación ya está en verde en este slug. Lo único que construye el constructor es la Tarea 2 (pedido de dev-86, 2-dic).
- **Base de sellado: `bb95449c`** (el commit anterior a `930cb13e`). Se selló con `git checkout --detach bb95449c` y se volvió a la
  rama con el árbol limpio, para que la revisión vea el diff de la Tarea 1. El código de `generador/` (`d699be4d`, `290775a2`) es el
  mismo que ya aprobaron `obsidian-sync`, `obsidian-ajustes`, `obsidian-ocultos` y `obsidian-fix-*` en sus worktrees.
- Crítica del plan: `ARQ_CRITICA_PLAN=0`. No es zona sensible: solo cambia literales de un test por funciones auxiliares; no toca
  auth, datos personales, pagos, infra ni el Sanitizador.

## Reglas de carga (2-dic, César)
Nada de carga en el Xeon: ni docker, ni la suite completa, ni PHPStan completo. Solo el test puntual por `~/bin/carga-segura`.
PHPStan, la suite y gitleaks completos los corre el CI del PR en GitHub.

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
`bash $S/verificar.sh obsidian-sync-v3 1 '~/bin/carga-segura obs-v3-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php'` → 0.

## Tarea 2 — La muestra de IP del test del redactor deja de ser una IP real de otra entidad

Pedido de dev-86 (2-dic), por separación de entidades. En el test del Sanitizador, `tests/Generador/ObsidianSyncTest.php`
(líneas ~300 y ~306) usa como muestra de `ip_privada` una IP real de la infraestructura municipal. Ese literal **no se escribe**
en ningún comando, log, commit ni archivo nuevo: está en una sola línea de
`/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/ip.txt`. Un hook rechaza los comandos que lo contienen.

1. Reemplazar cada aparición de esa IP en `tests/Generador/ObsidianSyncTest.php` por `100.64.0.10`. También es CGNAT (100.64/10),
   y `generador/Obsidian/Sanitizador.php:25` la sigue redactando, así que la cobertura no cambia. Hazlo con un script que lea la
   IP desde ese archivo, por ejemplo un `python3` que lea el archivo, quite el salto de línea y haga `str.replace` sobre el test.
   Nunca imprimas las líneas afectadas.
2. No toques nada más. Commit normal, sin reescribir historia:
   `git -c core.fsmonitor=false commit --only -- tests/Generador/ObsidianSyncTest.php`, con el mensaje
   `test(obsidian): la muestra de IP del redactor usa una dirección CGNAT de documentación` y sin atribución a IA.

Verificación (dos comandos, cada uno debe salir con 0):
`bash $S/verificar.sh obsidian-sync-v3 2 '~/bin/carga-segura obs-v3-t2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php'`
`bash $S/verificar.sh obsidian-sync-v3 2 '! git grep -q -F -f /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/ip.txt'`

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-sync-v3 final 'gitleaks detect --no-git --source tests/Generador --no-banner'
bash $S/verificar.sh obsidian-sync-v3 final 'red-team-fuzzer .'
bash $S/verificar.sh obsidian-sync-v3 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh obsidian-sync-v3 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
El último (P = número del PR, con GH_TOKEN de la cuenta buguenocesar92 en línea delante de `bash`) lo corre el arquitecto
tras el push único y el PR a develop: todo pass o skipping y headRefOid = HEAD. El constructor no lo corre.

## Fuera de alcance

- Cualquier cambio en `generador/`, en otros tests, en `.superpowers/` o en la configuración de gitleaks/strix-guard. Push, PR, merge, CI.

PLAN_LISTO
