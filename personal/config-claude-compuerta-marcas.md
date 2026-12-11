# config-claude: compuerta de marcas y espejo de la evidencia

Fecha: 2026-12-02. Estado: aprobado (Codex, ronda 2, salida 0). Rama `feature/compuerta-marcas`, base
`923152d` (encima de `feature/compuerta-interrumpidos`; se integra después de ella).

## Cambios
- `verificar.sh`: anexa cada verificación a `verificacion.txt` y, con los mismos bytes y en el mismo orden, a
  `verificacion.espejo` en el estado del slug (`<estado>/minimax-arquitecto/<id>/<slug>/`), fuera del repo.
  Si el espejo no se puede escribir, avisa a stderr y conserva el código de salida: nunca cambia el resultado.
- `comprobar-entrega.sh`: tres reglas nuevas, que se suman a las seis sin tocarlas.
  7) toda línea que parece una marca (`#+ VERIFICAR`, sin distinguir mayúsculas) tiene que ser exactamente una
  de las dos que emite `verificar.sh`;
  8) no puede quedar otro archivo `verificacion*` al lado del que se revisa;
  9) si hay espejo, `verificacion.txt` tiene que ser idéntico byte a byte.
- `claude-arquitecto.sh`: `revisar` le pasa `$STATE/verificacion.espejo` a la compuerta.
- `SKILL.md`: el párrafo del contrato de la evidencia (solo anexar, espejo, límites).

## Casos que cerraba
- (a) Una sesión retiraba un bloque interrumpido cambiando su marca a `### VERIFICAR-RETIRADO …`: la compuerta
  la ignoraba y pasaba. Ahora es motivo (regla 7).
- (b) Una sesión renombraba `verificacion.txt` a `verificacion-ronda1.txt` y abría uno nuevo: nada lo registraba.
  Ahora el hermano es motivo (regla 8) y el archivo nuevo no coincide con el espejo (regla 9).

## Verificación
363 tests bats en verde (rojo primero en cada tarea: 3, 2 y 4 tests nuevos fallando antes del código) más
shellcheck sin avisos; `red-team-fuzzer` 0 ALTO/0 MEDIO sobre los 6 archivos del diff y
`universal-pattern-detector --with-semgrep` 0 ALTO/0 MEDIO. Prueba de integración con los scripts reales: evidencia
idéntica al espejo → compuerta 0; bloque retirado a mano → 1; evidencia renombrada con copia al lado → 1; espejo
ausente → 0 con aviso, y 1 con `ARQ_ESPEJO_OBLIGATORIO=1`.

## Límites
- El espejo no autentica: el constructor corre con el mismo usuario y puede escribirlo. Sube el costo de falsificar
  (dos archivos, uno fuera del repo), no lo elimina. Cerrarlo de verdad requiere otro proceso o usuario.
- Sin espejo, la compuerta avisa pero no rechaza (carriles que empezaron antes del espejo). `ARQ_ESPEJO_OBLIGATORIO=1`
  lo vuelve motivo; será el valor por omisión cuando no queden carriles anteriores.
- Una línea de salida de un comando que empiece por `##` + `VERIFICAR` se confunde con una marca: el prefijo `| `
  solo cubre `### VERIFICAR`. Falla cerrado, con motivo legible.

## Estado
Rama local, sin push ni merge (el plan los prohíbe). La instalación viva (`~/.config-claude`) no se tocó: el espejo
solo existe en los carriles que se registren con el `verificar.sh` ya instalado.
