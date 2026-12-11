# Crítica Codex (codex exec -s read-only), 4-dic — veredicto literal

1. **La mutación de la tarea 1 está rota.** En `plan.md:77`, `awk` usa `/LC_ALL: C\$/`; en awk `\$` busca un dólar literal, no el fin de línea. No eliminará la línea real `.github/workflows/ci.yml:50`, por lo que el `diff` no dará una sola línea eliminada y la verificación fallará.  
   Corrección: usar un ancla awk correctamente citada, por ejemplo `substr($0,length($0),1)=="C"` junto con `index($0,"LC_ALL: C")`.

2. **El rojo acepta fallos de infraestructura como prueba válida.** `plan.md:70` solo exige código distinto de cero mediante `--rojo`; no exige `not ok` ni código 1 de bats. Un `bats` ausente, un helper no cargado o un error de Python producirían un falso rojo.  
   Corrección: capturar salida y exigir exactamente un `not ok` con el nombre esperado y `r = 1`.

3. **El verde acepta un test omitido.** `plan.md:71` cuenta líneas `ok`, pero no rechaza `# skip`; bats retorna éxito para un test omitido.  
   Corrección: exigir `! grep -qE '^not ok|# skip'`.

4. **La aceptación no verifica la semántica prometida de `primera`.** El test real solo contiene un comentario de shellcheck antes de `bats` (`.github/workflows/ci.yml:51-53`). Una implementación incorrecta como `lambda r: "bats " in r` pasaría igual, aunque reconocería comandos dentro de comentarios o líneas posteriores.  
   Corrección: añadir casos sintéticos que comprueben comentario inicial, líneas vacías, comentario que contiene `bats` y un primer comando distinto de `bats`.

5. **La comprobación de alcance permite cambios arbitrarios dentro del test.** `plan.md:78` verifica solo nombre de archivo y `7/1` líneas; no comprueba que el parche sea exactamente la función y el predicado descritos en `plan.md:56-67`.  
   Corrección: comparar el diff esperado (`git diff -U0`) o verificar explícitamente la presencia de `def primera`, su cuerpo y el predicado exacto.

6. **La base está mal rotulada.** `plan.md:5` llama a `d5e5ced` `origin/develop`, pero la referencia real `origin/develop` es `060a4dd`. La comprobación remota de `plan.md:100` compensa parcialmente esto, pero la documentación y las verificaciones locales quedan ambiguas.  
   Corrección: declarar `d5e5ced` como base histórica de sellado y `060a4dd` como `origin/develop`; usar nombres separados en todas las compuertas.

7. **La seguridad del workflow remoto queda sin evidencia.** `plan.md:16-18,94-95,107-108` excluye ejecutar `fixture-registro.yml`; la final 9 solo ejecuta localmente `fixture_registro.sh`, y la final 10 verifica nombres de ramas y del secreto. El workflow real usa el environment y el secreto en `.github/workflows/fixture-registro.yml:17-38`, pero no se demuestra que una ejecución posterior al merge haya sido exitosa.  
   Corrección: hacer la ejecución exitosa en `develop` una condición de cierre, consultando `gh run view --exit-status` sin imprimir secretos.

8. **No se verifica el alcance real de `REGISTRO_READ_TOKEN`.** `plan.md:95` solo comprueba que exista el nombre `REGISTRO_READ_TOKEN`; no prueba `Contents: read`, repositorio permitido, expiración ni ausencia de permisos de escritura.  
   Corrección: convertir esa evidencia administrativa, sin revelar el valor, en prerrequisito bloqueante antes del merge.

CRITICA: OBJECIONES
