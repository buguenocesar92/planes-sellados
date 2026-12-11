1. El diagnóstico del lock no coincide con el repositorio. El plan afirma `support.*` en los cuatro paquetes (`plan.md:11-12`), pero esos bloques solo tienen `source.url`, `dist.url` y `shasum` vacío: `composer.lock:5251-5262`, `5338-5349`, `5426-5437`, `14995-15006`.  
   Corrección: eliminar esa referencia y limitar el cambio a las URLs realmente existentes.

2. El test propuesto acepta URLs equivocadas entre paquetes. Solo comprueba el prefijo y que haya cuatro coincidencias (`plan.md:37-41`); podría intercambiar `mfa` y `ui` y seguir pasando.  
   Corrección: usar un mapa exacto `package name → repository`, y comprobar el sufijo completo de `source.url` y `dist.url`, incluido el `reference`.

3. `Process::run(...)` es ambiguo (`plan.md:44-47`). Solo es válido si `Process` es la fachada `Illuminate\Support\Facades\Process`; la clase Symfony instalada expone `new Process(...)->run()` (`vendor/symfony/process/Process.php:163`, `264`).  
   Corrección: declarar explícitamente `use Illuminate\Support\Facades\Process;` y usar `Process::env([...])->path(base_path())->run([...])`, o instanciar Symfony Process y comprobar `isSuccessful()`.

4. La comprobación del diff permite cambios que el plan dice prohibir (`plan.md:60-62`): la whitelist acepta cualquier línea que contenga `"source"` o `"issues"`, no solo URLs.  
   Corrección: permitir únicamente cambios en claves `"url"` y `"content-hash"`, o comparar JSON antes/después normalizando exclusivamente esas claves.

5. El test nuevo es inicialmente no rastreado, pero `git diff --stat` no muestra archivos sin seguimiento y `git commit --only ...` no garantiza incluirlo (`plan.md:60-65`).  
   Corrección: hacer `git add -- tests/Feature/RepositoriosDeComposerTest.php composer.json composer.lock`, revisar `git diff --cached`, y añadir `-m '...'` al commit.

6. La verificación final usa `pint --test` (`plan.md:72`), contrario a la regla local que exige ejecutar `vendor/bin/pint --dirty --format agent` cuando se modifica PHP.  
   Corrección: sustituir ese paso por `vendor/bin/pint --dirty --format agent`.

7. La prueba estática y `composer validate` offline no demuestran que la nueva organización sea accesible ni que el token permita descargar los cuatro artefactos. Aunque `consola.yml:104-113` sí hace una instalación limpia, el plan permite checks “pass/skipping” (`plan.md:75`).  
   Corrección: exigir específicamente que el job `consola` termine en `success`, nunca `skipping`, y que se verifique el mapa exacto de referencias antes/después. Las líneas `shasum` vacías (`composer.lock:5262`, `5349`, `5437`, `15006`) hacen especialmente importante esa prueba limpia.

CRITICA: OBJECIONES
