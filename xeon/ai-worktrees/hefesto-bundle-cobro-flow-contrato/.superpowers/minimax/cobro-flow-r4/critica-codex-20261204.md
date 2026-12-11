# Crítica Codex (codex exec -s read-only), 4-dic — veredicto literal

1. **La verificación roja no prueba “exactamente esos dos tests”.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:66-68`, `verificar.sh:13,181-184`, `tests/estaticos/ci-n8n.bats:30-56`.  
   `--rojo` sólo exige código distinto de cero; podrían fallar los ocho tests y pasar la verificación.  
   Corrección: capturar la salida TAP y exigir código no cero, exactamente `2` líneas `not ok`, los dos nombres esperados y seis `ok`.

2. **No se verifica el alcance exacto de la Tarea 1.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:47-64,70-72`.  
   “Cambios exactos” y “ningún otro test” quedan como instrucción, no como comprobación. El constructor podría modificar o debilitar otros tests de `ci-n8n.bats` y luego hacerlos pasar.  
   Corrección: comparar el diff de la Tarea 1 contra un parche esperado, o añadir una verificación que compruebe rutas, hunks y aserciones concretas.

3. **Hay comandos no autosuficientes y una verificación final incompatible con el entorno declarado.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:34,43,67,88,98-100`; `.superpowers/minimax/cobro-flow-r3/plan.md:640-642`.  
   Los comandos usan `$S` sin exportarlo en la propia línea. Además, r3 documenta que `~/bin/carga-segura` no funciona dentro del sandbox de Codex, pero r4 no reasigna esa verificación.  
   Corrección: usar la ruta absoluta de `verificar.sh` y declarar que la suite con `carga-segura` la ejecuta el arquitecto fuera del sandbox, con evidencia esperada.

4. **El PAT queda expuesto a un workflow controlable por el PR.**  
   Referencias: `.github/workflows/ci.yml:3-7,64-88`; `tests/estaticos/ci-n8n.bats:30-56`.  
   El evento es `pull_request` y el job entrega un secreto a `actions/checkout`; una modificación del workflow en un PR interno podría intentar exfiltrarlo. Los tests estáticos no protegen contra eso porque también forman parte del checkout del PR.  
   Corrección: mover la comparación a un workflow confiable/protegido (`workflow_run` o workflow reutilizable desde una rama protegida), o usar un token corto de GitHub App y no ejecutar código controlado por el PR con ese secreto.

5. **“HEFESTO_READ_TOKEN” no demuestra que el secreto tenga sólo el alcance declarado.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:17-26,103-113`; `.github/workflows/ci.yml:68-83`; `tests/estaticos/ci-n8n.bats:30-60`.  
   Las pruebas sólo validan el nombre y el campo YAML; no verifican que sea un secreto de organización, que el token tenga `Contents: read`, que sólo acceda a `hefesto-registro` ni su expiración.  
   Corrección: convertir esa configuración administrativa en prerrequisito bloqueante con evidencia de permisos, repositorio permitido, propietario y rotación, sin revelar el valor del token.

6. **La dependencia de Dependabot y forks queda deliberadamente rota.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:103-114`; `.github/workflows/ci.yml:3-7,64-69`.  
   El job es obligatorio, pero secretos de organización no están disponibles para forks y el propio plan admite que Dependabot puede no recibirlo. Esos PR fallarán aunque el código sea correcto.  
   Corrección: decidir explícitamente entre un flujo confiable separado, una condición que omita el job para orígenes sin secreto, o una configuración segura específica de Dependabot; documentar el efecto sobre las reglas de merge.

7. **Falta una validación de semántica real del workflow.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:87-91`; `.github/workflows/ci.yml:76-88`; `tests/estaticos/ci-n8n.bats:40-55`.  
   PyYAML y `jq` pueden aceptar la estructura aunque GitHub Actions rechace la expresión o el workflow.  
   Corrección: añadir `actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml` y `yamllint`, ambos con salida esperada código 0.

8. **La dependencia “r4 inmediatamente después de r3” no está comprobada.**  
   Referencias: `.superpowers/minimax/cobro-flow-r4/plan.md:5-6,90,98-101`.  
   `HEAD~1`, `HEAD~2` y el diff de 3/3 líneas suponen exactamente dos commits consecutivos y la base correcta, pero no hay una guarda que lo confirme.  
   Corrección: registrar el commit base de r3 y verificarlo antes de construir; al final comprobar que los dos commits de r4 contienen únicamente las dos rutas previstas.

CRITICA: OBJECIONES
