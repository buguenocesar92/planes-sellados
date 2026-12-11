# Plan ley-19628 — plataforma-graneros: la Ley 21.719 no se da por vigente

Orden de César (1-dic-2026): «no sacarlo, sino que ya estamos preparados para eso, y solo cambiar a la
nueva fecha». La Ley 21.855 (Diario Oficial del 23-nov-2026) fija la entrada en vigencia de la Ley 21.719
el 15 de octubre de 2027. Hasta esa fecha rige la Ley 19.628. Solo cambia texto; nada de lógica ni diseño.

## Diagnóstico

Barrido sobre `origin/develop` (`33eb9f8`) con
`git grep -nE '21[.]?719|19[.]?628|1 de diciembre de 2026|1-dic-2026|2026-12-01|diciembre de 2026|vigen|en vigor|ya rige|cumple (con )?(la )?ley'`.
Las ~300 coincidencias citan la Ley 21.719 como fuente de una regla (minimización, trazabilidad, retención)
sin afirmar fecha ni vigencia, o usan «vigente/vigencia» en otro sentido (patentes, jobs de CI, tokens,
MFA). Esas quedan como están. Una sola afirma cumplimiento presente de una ley que aún no rige:

- `docs/manuales/operacion.md:47-48` (manual de operación, lo leen funcionarios):
  `> Los errores y sus datos **se quedan en el municipio** (GlitchTip es on-premise), lo` /
  `> que cumple la Ley 21.719.`

No hay textos de cara al vecino (vistas, correos, avisos) con fecha o vigencia de la 21.719. El repo no
lleva CHANGELOG en la raíz.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de una frase en un manual, sin código.

## Tarea 1 — Manual de operación: preparados para la 21.719, hoy rige la 19.628

Archivo: `docs/manuales/operacion.md`. Reemplazar EXACTAMENTE las líneas 47-48:

```
> Los errores y sus datos **se quedan en el municipio** (GlitchTip es on-premise), lo
> que cumple la Ley 21.719.
```

por estas tres líneas (texto exacto, sin otros cambios en el archivo):

```
> Los errores y sus datos **se quedan en el municipio** (GlitchTip es on-premise). Hoy rige
> la Ley 19.628; con esto estamos preparados para la Ley 21.719, que entra en vigencia el
> 15 de octubre de 2027.
```

Prohibido escribir «cumple», «cumplimos» o «ya rige» referidos a la Ley 21.719.

Test de aceptación (comando; en rojo antes del cambio, en verde después):

```
bash $S/verificar.sh ley-19628 1 --rojo "! git grep -nE 'cumple (con )?la Ley 21[.]719' -- docs/manuales/operacion.md"   # antes del cambio
bash $S/verificar.sh ley-19628 1 "! git grep -nE 'cumple (con )?la Ley 21[.]719|cumplimos|ya rige' -- docs/manuales/operacion.md && git grep -n 'Hoy rige' -- docs/manuales/operacion.md && git grep -n 'la Ley 19.628; con esto estamos preparados para la Ley 21.719, que entra en vigencia el' -- docs/manuales/operacion.md && git grep -n '^> 15 de octubre de 2027.$' -- docs/manuales/operacion.md"
```

Salida esperada del segundo: `exit=0` con las tres líneas encontradas.

Commit: `git commit --only -m "docs: el manual de operación no da la Ley 21.719 por vigente" -- docs/manuales/operacion.md`
(mensaje en español con el porqué: la Ley 21.855 la deja para el 15-oct-2027; sin atribución a IA).

Criterios de aceptación:
- `git diff <base> -- docs/manuales/operacion.md` muestra solo esas líneas.
- Ningún otro archivo cambia.

## Verificación final

```
bash $S/verificar.sh ley-19628 final "git diff --name-only 33eb9f8..HEAD | grep -vxF docs/manuales/operacion.md | wc -l | grep -qx 0 && ! git grep -nE 'cumple (con )?la Ley 21[.]719' -- docs/manuales/operacion.md"
```

Sin PHP, Blade ni código: no corren suite, PHPStan ni escáneres (solo cambia un `.md`).

## Fuera de alcance

- `~/.claude`, el arnés de la skill, `verificar.sh`, `CARGA_MAX_*`, `.env`.
- Las citas neutras de la Ley 21.719 en código, docs y specs (`docs/superpowers/` incluido).
- Sin push, PR ni merge.

PLAN_LISTO
