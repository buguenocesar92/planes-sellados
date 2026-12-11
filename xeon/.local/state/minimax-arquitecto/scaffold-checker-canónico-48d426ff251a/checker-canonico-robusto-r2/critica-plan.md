## Crítica del plan `checker-canonico-robusto-r2`

No encontré objeciones que bloqueen el plan. Lo contrasté con el código real:

**Referencias citadas en el plan: todas coinciden**
- `check-workflow-policy.test.sh:15` tiene `repo="${2:-$base}"`. La línea `:96` define `esperar`, `:108-109` es el caso que cae con `set -e` y `:686` es la auditoría final de `$repo`.
- En `ci.yml:634-636`, el bucle `for suite …` llama a cada suite con un solo argumento (`candidato`). El diagnóstico de la Tarea 1 es correcto: hoy la suite audita la base.
- `canonico.test.sh` coincide en todo lo citado:
  - `:21-23`: candidato en `$1`, y checker y pin leídos de la base.
  - `:29-42`: los bloques «Antes» de la Tarea 3 son literales y aparecen una sola vez.
  - `:159-208`: casos del agregador.
  - `:171-180`: caso del `if:`.
- `docs/CI-CD-SUPPLY-CHAIN.md:28-30` y `:129-130` coinciden con los «Antes» de la Tarea 3.
- `check-workflow-policy.sh:453-463`: la comparación de ids de job es la que cita el «Fuera de alcance».

**Los mensajes que buscan los tests son los que imprime el checker**
- `usa pull_request_target` sale de `check-workflow-policy.sh:536`. La ruta relativa `.github/workflows/malo.yml` sale de `:166`.
- `sin SHA inmutable: actions/checkout@v7` sale de `:253`.
- `se puede saltar con «if:»` sale de `:447`. La prueba de humo de la Tarea final encuentra `\n  politica:\n` en `ci.yml:597-598`.
- En la Tarea 3, `no coincide con el pin` sigue estando dentro del mensaje nuevo.

**Los tests sí detectan una implementación mal hecha**
- **Caso 7 (Tarea 1):** si alguien vuelve a `${2:-$base}`, la suite anidada audita la base, sale 0 y el caso falla. Además exige que la falla venga de `malo.yml`.
- **Rojo de la Tarea 1:** antes del arreglo, `test.sh "$T"` sale 0. Después, `:686` falla por `malo.yml`, que no está declarado y usa `pull_request_target`.
- **Tarea 3:** el caso (a) es el rojo real. El caso (b) atrapa una implementación que calcule `actual_base` sobre el checker del candidato en vez de `$script`. El caso (c) es de regresión.
- **Marcas de evidencia:** `verificar.sh` corre con `bash -c` en la raíz del repo (`verificar.sh:112,175`). Por eso `$PWD/tools/...`, `[[ ]]` y `time` funcionan, y cada rojo se repite con la misma cadena sin `--rojo`.

**Observaciones que no bloquean**
1. El atajo `SUITE_ANIDADA` se puede activar desde el entorno del job, poniendo la variable y una marca `.suite-anidada` en un directorio del candidato. Eso solo salta los fixtures: la auditoría de `$repo` corre igual. Quien pueda fijar ese entorno ya controla el `run:` del `ci.yml` del candidato, que es el riesgo de fondo ya anotado. El comentario del paso 2 lo dice.
2. No pude comprobar que existan `8b0321ca` y `4112c6ca`, ni que el checker de `8b0321ca` acepte las fixtures B0 y C0, porque solo tengo lectura de archivos y no puedo correr git. El plan cubre los dos casos con una parada y `bloqueo.md` (pasos 1 y 3 de la Tarea 2).
3. `ci-github.sh --repo Hefesto-spa/hefesto-scaffold` no está verificado. Lo corre el arquitecto después del push y no el constructor.

CRITICA: SIN_OBJECIONES
