# Propuesta (NO aplicada): silenciar los 8 falsos positivos SECRETO_AWS_KEY

Repo: /home/cesar/Dev/worktrees/scripts-refactoring-guru
Fuzzer: /usr/local/bin/red-team-fuzzer (regla SECRETO_AWS_KEY, regex en línea 152, `aplica=cualquiera`, línea 361)

## Diagnóstico

- Los 8 literales son `AKIAIOSFODNN7EXAMPLE` (clave de ejemplo pública de AWS). Ninguno es un secreto real.
- El fuzzer no tiene allowlist, `.red-team-ignore` ni comentario de supresión inline. Su única exclusión por ruta es
  `EXCLUIR_RUTAS` (línea 45), que cubre `tests/fixtures/` y no `strix-guard/tests/`.
- Por eso no se puede silenciar por archivo sin tocar el escáner, y tocar el escáner para excluir `tests/` debilitaría
  la detección de secretos reales en tests.

## Propuesta mínima: partir el literal en el propio .bats

Precedente en el mismo archivo: `gate-regression.bats:667` ya hace `printf 'AKIA%s' 'IOSFODNN7EXAMPLE'`.
El valor en runtime es idéntico, así que el test sigue ejercitando el guard igual; el escáner ya no ve la cadena
completa en el fuente.

Cambios sugeridos (8 líneas, mismo contenido en runtime):

| Archivo:línea | Literal actual | Forma propuesta |
|---|---|---|
| gate-regression.bats:689 | `grep -q 'AKIAIOSFODNN7EXAMPLE'` | `grep -q 'AKIA'"IOSFODNN7EXAMPLE"` |
| gate-regression.bats:708 | `printf "regexes = ['^AKIAIOSFODNN7EXAMPLE$']\n"` | `printf "regexes = ['^AKIA""IOSFODNN7EXAMPLE\$']\n"` |
| gate-regression.bats:759 | igual que 708 | igual que 708 |
| gate-regression.bats:776 | `printf 'AWSKEY = "AKIAIOSFODNN7EXAMPLE"\n'` | `printf 'AWSKEY = "AKIA%s"\n' 'IOSFODNN7EXAMPLE'` |
| gate-regression.bats:777 | igual que 776 | igual que 776 |
| gate-regression.bats:916 | igual que 708 | igual que 708 |
| pre-push-wrapseguro.bats:28 | `printf 'const k = "AKIAIOSFODNN7EXAMPLE";\n'` | `printf 'const k = "AKIA%s";\n' 'IOSFODNN7EXAMPLE'` |
| pendiente-cierre-7956/pre-push-wrapseguro.bats:28 | igual que el anterior | igual que el anterior |

Nota: en el caso de 708/759/916 (dentro de comillas dobles) `$` debe escaparse como `\$` tal como ya aparece en el
original; verificar con `bats` tras el cambio. Para 689 la forma `'AKIA'"IOSFODNN7EXAMPLE"` es concatenación de bash
y produce el mismo argumento.

## Verificación que habría que correr al aplicar (no hecha aquí)

1. `red-team-fuzzer .` debe salir 0 (o quedar sin hallazgos SECRETO_AWS_KEY).
2. Los bats de `strix-guard/tests/` deben seguir en verde (mismo valor en runtime).
3. Prueba de que la detección sigue viva: revertir un solo cambio y confirmar que el test de ese caso falla, o que
   `red-team-fuzzer` vuelve a reportar un `AKIA` literal plantado en un archivo temporal fuera de `tests/`.

## Alternativas descartadas

- Excluir `strix-guard/tests/` o `tests/` en `EXCLUIR_RUTAS`: oculta también secretos reales colados en tests. Descartada.
- Añadir allowlist al escáner: cambio de herramienta compartida (usada por CLAUDE.md y otros repos), más superficie
  que la solución mínima. Solo si se decide cubrir más casos de ejemplo a futuro.

## Sobre pendiente-cierre-7956/

No es duplicado exacto: el `diff` muestra que difiere en las líneas 56-58 (la copia de `tests/` valida
`STRIX_GUARD_MOTIVO`, `strix-guard.sha256` y el `read` del hook; la de `pendiente-cierre-7956/` valida
`STRIX_GUARD_HOOK_V2`). Según su `LEEME.md`, está apartada a propósito hasta completar la migración V2. Si se mantiene
apartada, el mismo cambio de literal debe aplicarse en ambas copias o el fuzzer seguirá reportando la de `pendiente-cierre-7956/`
(el escáner recorre todo `strix-guard/tests/`).
