# ley-19628 — laravel-arcop-panel: la Ley 21.719 entra en vigencia el 15 de octubre de 2027

Base: `origin/develop` = `63d0015`. Rama `docs/claude-ley-19628-vigencia-20261201`.

## Diagnóstico

La Ley 21.855 (Diario Oficial del 23-nov-2026, BCN idNorma 1230520) sustituyó la fecha del
artículo primero transitorio de la Ley 21.719: entra en vigencia el **15 de octubre de 2027**.
Hasta esa fecha rige la **Ley 19.628**. Orden de César (1-dic): «no sacarlo, sino que ya estamos
preparados para eso, y solo cambiar a la nueva fecha».

Redacción obligatoria: «estamos preparados para la Ley 21.719, que entra en vigencia el 15 de
octubre de 2027». Nunca «ya cumplimos», «cumple con la Ley 21.719» ni decir que la 21.719 rige
hoy.

Afirmaciones de la fecha vieja (barrido `git grep` sobre `origin/develop`):

- `apps/gen-auditor/web/main.jsx:159` (texto visible en pantalla, vista `privacy`):
  `Transición normativa: Ley 21.719 desde el 01-12-2026. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.`
- `apps/gen-auditor/docs/SEGURIDAD.md:8`:
  `- La Ley 21.719 entra en vigor el 01-12-2026. Versionar reglas y revisar régimen aplicable. No calcular derechos/plazos nuevos como si estuvieran vigentes antes de esa fecha.`
- `ESTADO-Y-PENDIENTES.md:83`: `… transición Ley 21.719 (vigente desde 01-12-2026), plazos y conservación. …`

Neutros, no cambian: `README.md:8`, `composer.json:3`, `CLAUDE.md:3`, `.github/workflows/ci.yml:27`,
`src/Http/Controllers/RecepcionController.php:84`, `apps/gen-auditor/sql/004_assets_remediation.sql`,
`apps/gen-auditor/server/app.js:249` y `openapi.json` (identificador `CL-21719`, no es texto de vigencia).
Ningún test asserta estos textos (`grep` en `apps/gen-auditor/tests` y `tests/` sin coincidencias).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de texto literal en una vista y dos documentos, sin lógica.

## Tarea 1 — Texto de pantalla (gen-auditor)

`apps/gen-auditor/web/main.jsx:159`: dentro de `<p className="footnote">…</p>`, reemplazar
exactamente

`Transición normativa: Ley 21.719 desde el 01-12-2026. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.`

por

`Transición normativa: hoy rige la Ley 19.628. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.`

Nada más de la línea 159 cambia (es una línea JSX larga: editar solo esa subcadena).

Rojo antes de editar / verde después:

```
bash $S/verificar.sh ley-19628 1 --rojo '! grep -nE "01-12-2026|ya cumplimos|cumple con la Ley 21\.719" apps/gen-auditor/web/main.jsx && grep -q "Transición normativa: hoy rige la Ley 19.628. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027." apps/gen-auditor/web/main.jsx'
bash $S/verificar.sh ley-19628 1 '! grep -nE "01-12-2026|ya cumplimos|cumple con la Ley 21\.719" apps/gen-auditor/web/main.jsx && grep -q "Transición normativa: hoy rige la Ley 19.628. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027." apps/gen-auditor/web/main.jsx'
```

Criterio: `git diff --word-diff` de `main.jsx` muestra solo esa subcadena cambiada.
Commit: `git commit --only -- apps/gen-auditor/web/main.jsx`.

## Tarea 2 — Documentos

1. `apps/gen-auditor/docs/SEGURIDAD.md:8` pasa a ser exactamente:
   `- Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027 (fecha fijada por la Ley 21.855) y estamos preparados para ella. Versionar reglas y revisar régimen aplicable. No calcular derechos/plazos nuevos como si estuvieran vigentes antes de esa fecha.`
2. `ESTADO-Y-PENDIENTES.md:83`: reemplazar `(vigente desde 01-12-2026)` por
   `(entra en vigencia el 15 de octubre de 2027, según la Ley 21.855; hasta entonces rige la Ley 19.628)`.
   El resto de la línea queda igual.

Rojo / verde:

```
bash $S/verificar.sh ley-19628 2 --rojo '! grep -nE "01-12-2026|ya cumplimos|cumple con la Ley 21\.719" apps/gen-auditor/docs/SEGURIDAD.md ESTADO-Y-PENDIENTES.md && grep -q "La Ley 21.719 entra en vigencia el 15 de octubre de 2027" apps/gen-auditor/docs/SEGURIDAD.md && grep -q "entra en vigencia el 15 de octubre de 2027, según la Ley 21.855; hasta entonces rige la Ley 19.628" ESTADO-Y-PENDIENTES.md'
bash $S/verificar.sh ley-19628 2 '! grep -nE "01-12-2026|ya cumplimos|cumple con la Ley 21\.719" apps/gen-auditor/docs/SEGURIDAD.md ESTADO-Y-PENDIENTES.md && grep -q "La Ley 21.719 entra en vigencia el 15 de octubre de 2027" apps/gen-auditor/docs/SEGURIDAD.md && grep -q "entra en vigencia el 15 de octubre de 2027, según la Ley 21.855; hasta entonces rige la Ley 19.628" ESTADO-Y-PENDIENTES.md'
```

Commit: `git commit --only -- apps/gen-auditor/docs/SEGURIDAD.md ESTADO-Y-PENDIENTES.md`.

## Tarea 3 — CHANGELOG

En `CHANGELOG.md`, bajo `## Sin publicar` (línea 8), agregar:

```
### Cambiado

- **Fecha nueva de la Ley 21.719.** La Ley 21.855 la hizo entrar en vigencia el 15 de octubre
  de 2027; hasta entonces rige la Ley 19.628. La nota de transición normativa de gen-auditor y
  sus documentos ya no dan la fecha anterior: dicen que estamos preparados para la
  Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Solo texto: el panel ARCOP no cambia.
```

Verificación:

```
bash $S/verificar.sh ley-19628 3 'sed -n "/^## Sin publicar/,/^## \[v/p" CHANGELOG.md | grep -q "15 de octubre"'
```

Commit: `git commit --only -- CHANGELOG.md`.

## Final

No cambia PHP ni Blade: no corre la suite PHP ni PHPStan. Cambió un `.jsx`, así que corren los
escáneres:

```
bash $S/verificar.sh ley-19628 final '! git grep -nE "01-12-2026|1 de diciembre de 2026" -- . ":!docs/superpowers"'
bash $S/verificar.sh ley-19628 final 'red-team-fuzzer --base 63d0015 .'
bash $S/verificar.sh ley-19628 final 'universal-pattern-detector --with-semgrep --base 63d0015 .'
```

## Fuera de alcance

- No tocar `~/.claude`, el arnés, `verificar.sh`, `CARGA_MAX_*` ni ningún `.env` (no leerlo).
- Sin push, PR ni merge.
- No cambiar lógica, controles ni diseño; no tocar `sql/`, `server/`, `openapi.json` ni el panel PHP.
- No editar `docs/superpowers/`.

PLAN_LISTO
