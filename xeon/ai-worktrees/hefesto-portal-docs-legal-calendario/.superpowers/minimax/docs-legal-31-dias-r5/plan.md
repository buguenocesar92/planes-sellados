# Plan: borradores legales a 31 días y aprobación del responsable (docs-legal-31-dias-r5)

## Ronda r5 (pausa 6-dic: plan para la sesión `claude-switch minimax`)

r2, r3 y r4 se cortaron (hook de arquitecto y cola). Esta ronda la ejecuta otra sesión desde cero. **Regla de las rondas anteriores:** nunca envolver `verificar.sh`
en `timeout` ni mandarlo a segundo plano. Cada llamada usa el tiempo máximo de la herramienta (3600000 ms) y se
espera a que termine, aunque `carga-segura` tarde en dar cupo. En el lanzador headless, exportar
`BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000`. Zona sensible: **no (textos legales; los construye MiniMax)**.
`tests/Feature/Legal/BorradoresLegalesPlazosTest.php` puede existir sin versionar con el literal del plan: se conserva. El constructor corre él mismo `verificar.sh` (ya no hay reparto A/B).

## Ronda r4 (reparto A/B, ya no aplica en r5)

r2 y r3 quedaron con un `VERIFICAR inicio` sin `fin`: el rojo esperaba cupo en `carga-segura` y el Bash del
constructor lo cortó. En r4 el constructor NO corre `verificar.sh`: el paso A solo crea el test, el arquitecto corre el
rojo, el paso B solo hace los reemplazos, el arquitecto corre verdes, chk.sh, escáneres y el commit.

## Ronda r3

El r2 no llegó a construirse: el constructor (subagente en sesión arquitecto) fue bloqueado por el hook
arquitecto-estricto y dejó un rojo lanzado antes de crear el test. Esa evidencia no vale; el r3 empieza limpio con un
constructor headless.

## Ronda r2 (por qué existe)

#41 se fusionó (4ff24a7) sin este cambio. En la ronda 1 (slug `docs-legal-31-dias`, commit 833aebe) el constructor
borró con `rm` `verificacion.txt` y su espejo y los regeneró: Brain invalidó esa evidencia. Esta ronda rehace todo
**desde cero** sobre `origin/develop` en la rama `feature/borradores-31-dias-responsable`, con evidencia nueva. Nada de
la ronda 1 se reutiliza ni se copia (ni el commit 833aebe ni su verificacion.txt). Los números de línea del plan
siguen valiendo hasta la línea 37; en develop la política ganó en §3 una mención al abogado (`:40`, la lista de
subencargados), así que sus menciones que quedan son `:40,52,65` y su cuenta de «abogad» es 3.

## Datos de cliente: no

Sin datos de clientes ni de personas.

Repo `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-docs-legal-calendario` · rama `feature/docs-legal-calendario-120-y-ley`
(PR #41). Integración: segunda integración del 4-dic a `develop`. Este `plan.md` no se versiona.

Decisión de César (4-dic, vía Brain y dev-8e): los borradores dicen **31 días**, que es lo que el sistema hace hoy
(n8n `d-cancelacion`), y él los aprueba como **responsable**, no como abogado. El calendario 30/60/120 queda como
nota para un carril futuro, **fuera de este PR**. La corrección de vigencia de la Ley 21.719 que ya trae el PR
(`politica-privacidad.md:12`: «entra en vigencia el 15 de octubre de 2027») **se conserva tal cual**.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Comando de comprobación del texto (literal; se
le llama `<CHK>`):

```
bash .superpowers/minimax/docs-legal-31-dias-r5/chk.sh
```

(`chk.sh` lo escribió el arquitecto junto a este plan; no se modifica.)

Comando de test por archivo (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>`):
`~/bin/carga-segura portal-docs-legal-31-dias-r5-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-docs-legal-calendario sistema_def_docs31_test <ARCHIVO>`

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**, con
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS`, `SKIP=` ni variables `*_OMITIR`.
- No leer `.env`. No tocar nada fuera de este worktree. No cambiar dependencias. No cambiar `CARGA_MAX_*`.
- No cambiar tests existentes ni debilitarlos: el test que hoy falla es el de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, o algo del plan es imposible, escribe
  `bloqueo.md` en la carpeta del plan con el motivo y el error literal, y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más; nunca `docker` invocado directamente. La credencial nunca se imprime.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, mirar procesos ajenos, archivos de `~/.config`, claves de sops y variables
  `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`. Prohibido editar a mano `verificacion.txt`.

## Régimen del 2-dic

En local solo tests de un archivo por `carga-segura` y Pint correctivo sobre lo tocado. Suite completa, PHPStan del
proyecto, Playwright y E2E: los cubre el CI del PR, que registra el arquitecto.

## Diagnóstico

(rama del PR #41, con develop ya integrado)
- `resources/legal/borradores/terminos-servicio.md:30-33`: 4.3 y su nota describen el calendario 30/60/120; 4.4 habla
  de «después del día 60 … del día 120». En develop (`git show origin/develop:resources/legal/borradores/terminos-servicio.md`)
  4.3 dice «el **día 31** contado desde la cancelación (los primeros 30 días son de suspensión)» y 4.4 «no quedan
  copias después del día 31».
- `resources/legal/borradores/politica-privacidad.md:32` (fila «Cuenta y datos de uso») y `:37` (nota): 30/60/120.
- Ambos archivos: la línea 1 dice «**Borrador — no usar sin revisión de abogado.**» y las notas de `:32`/`:37`
  terminan en «no se publica sin el visto bueno de César y la revisión del abogado».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de texto en dos borradores Markdown.

## Tarea 1: 31 días y aprobación del responsable

Archivos: `resources/legal/borradores/terminos-servicio.md`, `resources/legal/borradores/politica-privacidad.md` y
`tests/Feature/Legal/BorradoresLegalesPlazosTest.php` (nuevo). Nada más.

Cada línea indicada se **reemplaza entera** por exactamente este texto (sin otras líneas nuevas ni borradas, así los
números de línea se conservan):

- `terminos-servicio.md:1` y `politica-privacidad.md:1`:
  `> **Borrador — no usar sin la aprobación del responsable.**`
- `terminos-servicio.md:31` (4.3; la reactivación dentro de los 30 días queda en «Si no hay reactivación»; la frase de
  «vuelve entre el día 30 y el 60» desaparece):
  `4.3 **Borrado permanente.** Si no hay reactivación, los datos se eliminan de forma definitiva el **día 31** contado desde la cancelación (los primeros 30 días son de suspensión).`
- `terminos-servicio.md:32` y `politica-privacidad.md:37` (la nota; el régimen de mora sale de este PR y va al carril
  futuro del calendario):
  `> ⚠ Nota interna: día 31, lo que hace hoy el workflow d de n8n; aprobado por César como responsable el 4-dic-2026. Si cambia, cambiarlo también en la política de privacidad, los términos, el contrato de encargo §10 y el RAT §5.`
- `terminos-servicio.md:33` (4.4):
  `4.4 **Respaldos.** Al ejecutar el borrado se **eliminan también los respaldos** del Cliente (incluidos los de Cloudflare R2), de modo que no quedan copias después del día 31. ` seguido, sin cambios, de la nota entre corchetes que ya trae la línea (`[Nota interna: el diseño ya incluye la purga …]`).
- `politica-privacidad.md:32`:
  `| Cuenta y datos de uso | Mientras dure el servicio; luego, hasta el **día 31** desde la cancelación (ver Términos, donde también se purgan los respaldos) |`

No cambian: `terminos-servicio.md:35` (4.6, pruebas al día 31 con aviso previo), `politica-privacidad.md:12`
(vigencia de la 21.719) ni las demás menciones al abogado (puntos abiertos: `terminos-servicio.md:57,68,76` y
`politica-privacidad.md:40,52,65`).

Test de aceptación: crear `tests/Feature/Legal/BorradoresLegalesPlazosTest.php` **tal cual**:

```php
<?php

/**
 * Borradores legales a 31 días y con la aprobación del responsable (decisión de César, 4-dic-2026): es lo que hace
 * hoy el workflow d de n8n. El calendario 30/60/120 es un carril futuro y no puede volver por la espalda.
 */
function lineasDelBorrador(string $archivo): array
{
    return explode("\n", (string) file_get_contents(base_path("resources/legal/borradores/{$archivo}")));
}

it('los términos dicen 31 días, sin 60 ni 120, y los aprueba el responsable', function () {
    $lineas = lineasDelBorrador('terminos-servicio.md');
    $texto = implode("\n", $lineas);

    expect($lineas[0])->toBe('> **Borrador — no usar sin la aprobación del responsable.**')
        ->and($lineas[30])->toBe('4.3 **Borrado permanente.** Si no hay reactivación, los datos se eliminan de forma definitiva el **día 31** contado desde la cancelación (los primeros 30 días son de suspensión).')
        ->and($lineas[31])->toBe('> ⚠ Nota interna: día 31, lo que hace hoy el workflow d de n8n; aprobado por César como responsable el 4-dic-2026. Si cambia, cambiarlo también en la política de privacidad, los términos, el contrato de encargo §10 y el RAT §5.')
        ->and($lineas[32])->toStartWith('4.4 **Respaldos.** Al ejecutar el borrado se **eliminan también los respaldos** del Cliente (incluidos los de Cloudflare R2), de modo que no quedan copias después del día 31. `[Nota interna:')
        ->and($lineas[34])->toBe('4.6 Hibernación de pruebas sin uso: si en el mes de prueba no hay ingreso ni conversión, hibernamos el sistema; los datos se borran el **día 31** contado desde el fin de la prueba, con aviso previo al correo de la cuenta `[decisión de César del 1-dic-2026: las pruebas mantienen el plazo corto, con aviso]`.')
        ->and($texto)->not->toMatch('/30\/60\/120|\b(60|120)\b/u')
        ->and($texto)->not->toMatch('/revisi[oó]n (de|del) abogad/iu')
        ->and(preg_match_all('/abogad/iu', $texto))->toBe(3);
});

it('la política dice 31 días, conserva la vigencia de la 21.719 y la aprueba el responsable', function () {
    $lineas = lineasDelBorrador('politica-privacidad.md');
    $texto = implode("\n", $lineas);

    expect($lineas[0])->toBe('> **Borrador — no usar sin la aprobación del responsable.**')
        ->and($lineas[11])->toContain('entra en vigencia el **15 de octubre de 2027**')
        ->and($lineas[31])->toBe('| Cuenta y datos de uso | Mientras dure el servicio; luego, hasta el **día 31** desde la cancelación (ver Términos, donde también se purgan los respaldos) |')
        ->and($lineas[36])->toBe('> ⚠ Nota interna: día 31, lo que hace hoy el workflow d de n8n; aprobado por César como responsable el 4-dic-2026. Si cambia, cambiarlo también en la política de privacidad, los términos, el contrato de encargo §10 y el RAT §5.')
        ->and($texto)->not->toMatch('/30\/60\/120|\b(60|120)\b/u')
        ->and($texto)->not->toMatch('/revisi[oó]n (de|del) abogad/iu')
        ->and(preg_match_all('/abogad/iu', $texto))->toBe(3);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh docs-legal-31-dias-r5 1 --rojo '<PEST tests/Feature/Legal/BorradoresLegalesPlazosTest.php>'`.
- Verde: `bash $S/verificar.sh docs-legal-31-dias-r5 1 '<PEST tests/Feature/Legal/BorradoresLegalesPlazosTest.php>'` → 0,
  `bash $S/verificar.sh docs-legal-31-dias-r5 1 '<PEST tests/Feature/Legal/TextosLegalesTest.php>'` → 0 y
  `bash $S/verificar.sh docs-legal-31-dias-r5 1 '<PEST tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php>'` → 0
  (este último recorre los borradores: no puede volver «Agencia», «rige» ni una fecha vieja junto a la 21.719).
- `bash $S/verificar.sh docs-legal-31-dias-r5 1 'bash .superpowers/minimax/docs-legal-31-dias-r5/chk.sh'` → 0.
- Commit con `--only --` los tres archivos (el test nuevo con `git add` previo solo de ese archivo).

## Verificación final

- `bash $S/verificar.sh docs-legal-31-dias-r5 final './vendor/bin/pint --format agent tests/Feature/Legal/BorradoresLegalesPlazosTest.php'` → 0, y `git status --porcelain` sin cambios versionados (`.env`, que crea `pest.sh`, está en `.gitignore`). El arquitecto registra el CI del PR con `ci-github.sh`.

## Fuera de alcance

- El calendario 30/60/120: queda como nota para un carril futuro (`~/Dev/reports/personal/hefesto-portal-pendiente-calendario-120.md`), no en este PR.
- El candado de datos (`approved_by_lawyer_at`, la pantalla 503 «revisión legal») no cambia: aprobar en el panel lo hace
  el PR #56 con el tipo de aprobador. Publicar sin abogado deja abiertos los puntos que el borrador marca para él
  (Ley 19.496 en `terminos-servicio.md:76-77`, la cláusula de limitación `:68`, el mecanismo de transferencias
  `politica-privacidad.md:52`); se le avisa a César por dev-8e.
- `aviso-logo.md`, `aviso-maqueta.md` y cualquier otro borrador; el contrato de encargo y el RAT; textos en la base de datos.

## Crítica del plan (4-dic)

Codex sin cuota hasta las 15:49, Copilot con 402 y Gemini fuera por regla de Brain: crítica de Opus como último
recurso (`critica-plan.md`, veredicto literal «CRITICA: OBJECIONES», 8 objeciones). Incorporadas: 1 y 2 (texto literal
de cada línea, nota y mora fuera), 3 y 4 (test Pest versionado con líneas exactas y cuentas de «abogad»; `chk.sh`
queda como apoyo), 5 (`SinVigenciaDeLaLey21719Test.php` en la verificación), 6 (`\b(60|120)\b` en el test), 7 (fuera
de alcance y aviso a César) y 8 (`.env` está en `.gitignore:12`). Se re-sella con `ARQ_CRITICA_PLAN=0`.

## Crítica r2

El texto y los tests no cambian respecto de la ronda 1 (crítica de Opus, 8 objeciones incorporadas); se sella con
`ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
