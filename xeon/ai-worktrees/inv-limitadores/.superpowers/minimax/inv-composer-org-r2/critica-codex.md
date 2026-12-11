1. **`no-api` no prueba que la instalación real evite GitHub API.**  
   `composer.lock:5258-5261`, `5338-5347` y los paquetes equivalentes contienen `dist.url` en `api.github.com`; además CI ejecuta `composer install --prefer-dist` en `.github/workflows/consola.yml:104-113`. `no-api` afecta la resolución VCS, no necesariamente la descarga `dist`.  
   **Corrección:** añadir una verificación de instalación efectiva o declarar explícitamente que `no-api` solo protege la resolución; no presentarlo como prueba de que CI no usará API.

2. **La cobertura negativa propuesta no demuestra todas las nuevas aserciones.**  
   Solo se muta `no-api`; quedan sin probar `type`, la cantidad exacta, los nombres de `require`, las variantes escapada/SSH del dueño viejo y el conteo del lock.  
   **Corrección:** ejecutar mutaciones aisladas para cada grupo de reglas, o reducir la afirmación a “se verificó la aserción de `no-api`”.

3. **El conteo nuevo del lock cambia el contrato a “exactamente cuatro paquetes de toda la organización”.**  
   `composer.lock` actualmente tiene cuatro (`composer.lock:5251`, `5338`, `5426`, `14995`), pero una futura dependencia legítima `muni-graneros/otro-paquete` haría fallar el test aunque los cuatro paquetes esperados sigan correctos.  
   **Corrección:** contar únicamente los nombres de `$esperados`; exigir ausencia de extras solo si “la organización debe tener exactamente cuatro paquetes” es un requisito real.

4. **El plan deja una ruta funcional antigua fuera del alcance y la suite no la detecta.**  
   `tools/usar-paquete-compartido.php:201` todavía usa `https://github.com/muni-graneros/laravel-muni-shared.git`; `VersionDelPaqueteCompartidoTest.php:13-23` solo comprueba la versión, no la URL. Un proyecto generado puede seguir fallando con 404 aunque todos los tests indicados pasen.  
   **Corrección:** actualizar y probar esa ruta en este plan, o convertirla en una condición explícita del seguimiento y no afirmar que la evidencia de la migración quedó cerrada.

5. **La verificación del PR no comprueba realmente `headRefOid = HEAD`.**  
   `gh pr checks ...` en `.superpowers/minimax/inv-composer-org-r2/plan.md:82-84` espera estados, pero el comando no compara el SHA evaluado con `git rev-parse HEAD`.  
   **Corrección:** añadir `gh pr view <N> --json headRefOid` y comparar su valor con `git rev-parse HEAD` antes de aceptar los checks.

6. **El procedimiento contradice sus propias restricciones y tiene una restauración destructiva.**  
   El plan dice “No hay `--rojo`” en `plan.md:50`, pero exige `--rojo` en `:53` y `:77`; también dice “solo toca un test” y “no toques ningún archivo fuera del test” (`:42`, `:93-94`), pero modifica `composer.json` y pide escribir `reporte.md`. `git checkout -- composer.json` puede borrar cambios preexistentes.  
   **Corrección:** definir una copia temporal real para la mutación, usar restauración con copia/trap, y aclarar qué archivos de evidencia puede modificar el harness.

7. **Los comandos de verificación no son reproducibles tal como están escritos.**  
   Usan `$S/verificar.sh` (`plan.md:77-79`) sin definir `$S`, y dependen de `/home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh`, que no pertenece al repo.  
   **Corrección:** usar una ruta absoluta documentada o definir `$S`, y añadir un preflight que compruebe que ambos ejecutables existen y son ejecutables.

8. **El diagnóstico de un 404 de Composer es demasiado concluyente.**  
   `consola.yml:104-113` usa `COMPOSER_GH_TOKEN`, pero un 404 también puede venir de URL incorrecta, repositorio inexistente o permisos insuficientes; no se puede atribuir automáticamente al token.  
   **Corrección:** indicar “revisar token, URL y permisos” y exigir que el log de Composer identifique cuál de ellos falla.

No he editado nada.

CRITICA: OBJECIONES
