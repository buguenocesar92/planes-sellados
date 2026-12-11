# Anexo: crítica del plan por Antigravity directo y respuestas (11-dic-2026)

## Contexto

El plan de este carril (r1) se perdió con la purga del estado. Se re-armó el 11-dic-2026 a partir de
`cms-webhook-firma-inequivoca-r2/plan-r1-referencia.md` (la copia del plan de r1 que el arquitecto había
guardado) y de los artefactos de r1 (`reporte.md`, `revision-1.md`, `revision-2.md`, `construye-sonnet-1.log`).

La cadena de críticos de la skill no pudo responder ese día (Copilot sin cuota: `criticar copilot cuota` en
`consultas.log`; DeepSeek sin saldo; Opus no se llama desde una sesión MiniMax), así que la crítica la dio
**Antigravity directo** (`agy2`, `gemini-4-neon-high`, con el turno `flock ~/.cache/agy1.turno`), que es lo
que el propio encargo autoriza para cualquier repo.

Comando (desde el worktree):

```
flock ~/.cache/agy1.turno agy2 -p "$(cat /home/cesar/Dev/tmp/prompt-critica-plan-cwfi.txt)" \
  --model gemini-4-neon-high --output-format text --mode plan --sandbox
```

## Crítica (5 objeciones, verbatim)

1. **Reutilizar el slug `cms-webhook-firma-inequivoca` rompe de forma garantizada la Regla 9 de
   `comprobar-entrega.sh` (descalce entre `verificacion.txt` y el espejo) y contamina la evidencia con bloques
   de r1.** `verificar.sh` siempre anexa y nunca trunca: el `verificacion.txt` queda con `[r1 + nuevo]` y el
   espejo solo con `[nuevo]`, y la compuerta los compara byte a byte. Corrección: usar un slug nuevo sin
   evidencia ni espejo previos.
2. **El comando `git diff --quiet b198c814 HEAD -- …` de la Tarea final siempre falla (`exit=1`) porque el merge
   con `develop` (`99f46c87`) modificó `.env.example`.** Corrección: quitar `.env.example` del comando y
   agregar una verificación específica de que `.env.example` conserva las líneas del carril.
3. **Tarea 2 incluye un criterio de aceptación que ningún comando local verifica
   (`HEFESTO_CMS_WEBHOOK_SIGN_VERSION`) y otro redactado de forma inexacta respecto al código real**
   («avisa una sola vez»: en realidad `Log::warning` se emite en cada petición v1 con HMAC válido, nunca en v2
   ni en firmas inválidas). Corrección: reescribir el criterio y agregar la comprobación del parseo sin base de
   datos, aclarando que la fase del emisor la cubre la prueba `Feature` de la CI.
4. **En la Tarea final, `red-team-fuzzer` omite `core-rs/vectores/v1/generar.py` y no comprueba que analizado al
   menos 1 archivo.** Corrección: el bucle escanea los cuatro archivos y exige la línea de alcance con N ≥ 1.
5. **Los comandos de rojo dependen de scripts no versionados alojados en la carpeta de otro slug
   (`cms-webhook-firma-inequivoca-r2`).** Corrección: copiarlos al directorio del slug propio y actualizar las
   rutas.

Veredicto de la crítica: `CRITICA: OBJECIONES`.

## Respuesta: las cinco aplicadas

| # | Objeción | Qué se hizo |
|---|----------|-------------|
| 1 | Slug con evidencia heredada | El carril ejecutable pasó a `cms-webhook-firma-inequivoca-r4`: plan, scripts y evidencia propios, espejo recién creado y **idéntico byte a byte** al `verificacion.txt` (`cmp` → 0). El slug de r1 conserva el plan recuperado como documento y apunta a r4. |
| 2 | `.env.example` en la comparación | SeSacaron `.env.example` y `CHANGELOG.md` (los amplió `develop` después del merge) de la comparación entera: los 15 archivos que develop no tocó se comparan enteros, y los dos ampliados se comprueban por lo que el carril puso en ellos (las cuatro claves del webhook y la entrada del changelog). El primer intento falló con `exit=1` y quedó en la evidencia; la corrección quedó registrada y en verde. |
| 3 | Criterio mal redactado y variable sin comprobar | Se reescribió el criterio de aceptación de la ventana mal configurada y se agregó `verificar-sign-version.sh`, que comprueba el parseo de `HEFESTO_CMS_WEBHOOK_SIGN_VERSION` sobre `config/headless.php` (ausente → `v2`, `v1` → `v1`, `v2` → `v2`, `invalido` → `v2`), un proceso php por caso porque el repositorio de `env()` de Laravel es inmutable y cachea la primera lectura. |
| 4 | Escáner sin cobertura ni validación de alcance | El bucle de `red-team-fuzzer` ahora cubre los cuatro archivos del carril (incluido `generar.py`) y exige «Alcance: archivo · N archivos analizados» con N ≥ 1. |
| 5 | Scripts de otro slug | `mutar-vector.sh` y `mutar-regex-go.sh` se copiaron al directorio de r4 (y `verificar-sign-version.sh` es nuevo, del mismo patrón), y las rutas del plan apuntan ahí. |

## Segunda casa sobre el cambio ya fusionado

Como la firma del webhook es **zona sensible** y el cambio ya estaba fusionado y aprobado por Opus (r2 y r3), la
segunda casa se le pidió directamente a Antigravity (`agy2`, `gemini-4-neon-high`), nunca a Codex (comparte
proveedor con Copilot). Su veredicto está en
`../cms-webhook-firma-inequivoca-r4/anexo-revision-segunda-casa-20261211.md` (`VEREDICTO: APROBADO`, y declara
que su aprobación es la definitiva de esta revisión).
