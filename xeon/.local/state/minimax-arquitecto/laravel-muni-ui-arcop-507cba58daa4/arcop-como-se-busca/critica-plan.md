<!-- crítica: codex, 2026-11-29T19:31:59-03:00 -->
1. **La verificación de shared es insuficiente y puede falsear la versión.** El plan solo comprueba que exista el archivo y fuerza `1.27.0` mediante `options.versions`, sin verificar que la interfaz declare realmente `comoSeBusca(): string`. Actualmente Composer instala shared `v1.26.0` ([composer.lock:8531-8536](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/composer.lock:8531)), cuyo contrato solo declara `buscar()` y `encontrar()` ([vendor/.../BuscaTitulares.php:30-47](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/BuscaTitulares.php:30)).  
   **Corrección:** antes de commitear Tarea 1, verificar namespace, método, retorno y referencia Git real de shared 1.27; no aceptar únicamente un archivo existente ni una versión local simulada.

2. **`method_exists()` puede seguir provocando un 500.** El plan llama al método si existe, pero `method_exists()` también devuelve `true` para métodos protegidos; invocarlo desde `SolicitudResource` falla. El buscador es una instancia suministrada por el adoptante ([PanelArcopPlugin.php:103-105](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/src/Filament/Privacidad/PanelArcopPlugin.php:103)), y el uso ocurre durante el montaje del formulario ([SolicitudResource.php:186-195](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/src/Filament/Privacidad/SolicitudResource.php:186)).  
   **Corrección:** usar `is_callable([$buscador, 'comoSeBusca'])` o comprobar reflexión pública; agregar un fixture con `comoSeBusca()` protegido y exigir que aparezca el texto por defecto.

3. **El caso de cadena vacía o espacios no está definido ni probado.** El plan solo prueba `null`; `is_string('')` pasa, pero Filament descarta el contenido vacío mediante `blank()` ([HasHelperText.php:15-22](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/vendor/filament/forms/src/Components/Concerns/HasHelperText.php:15)). El formulario quedaría sin ayuda, contradiciendo el fallback anunciado.  
   **Corrección:** tratar como inválido cualquier texto vacío o compuesto solo por espacios (`is_string($texto) && filled(trim($texto))`) y añadir ambos casos al rojo/verde.

4. **Los tests propuestos no verifican que el texto sea el helper del selector de titulares.** `assertSee()` busca texto en todo el HTML; podría pasar si la cadena aparece en otra parte o en contenido oculto. El comportamiento objetivo está específicamente ligado a `Select::make('titular_id')` ([SolicitudResource.php:186-195](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/src/Filament/Privacidad/SolicitudResource.php:186)).  
   **Corrección:** comprobar el HTML del campo `titular_id`, su `aria-describedby` y el nodo helper asociado; repetirlo para texto propio y fallback.

5. **La compatibilidad declarada con shared anterior no se prueba.** El plan afirma que `instanceof DescribeComoSeBusca` será seguro cuando la interfaz no exista, pero todas las verificaciones se ejecutan después de instalar localmente shared 1.27. La compatibilidad real con el shared actual v1.26.0 no queda cubierta.  
   **Corrección:** añadir una matriz o prueba aislada con shared 1.26 y otra con 1.27; verificar explícitamente que el primer caso muestra el texto por defecto y no produce error.

6. **`^1.27` está en `require-dev`, por lo que no obliga a los adoptantes.** Composer declara shared solo como dependencia de desarrollo ([composer.json:11-18](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/composer.json:11)). El changelog afirma que requiere shared 1.27, pero una instalación real del paquete no recibe esa restricción.  
   **Corrección:** decidir explícitamente: mover shared a `require` si es requisito de runtime, o mantener `require-dev` y cambiar la documentación para decir que 1.27 es opcional y solo habilita la interfaz descriptiva.

7. **El Plan B de Pint puede modificar cambios ajenos.** `vendor/bin/pint --dirty` formatea todos los archivos modificados del worktree, aunque el propio repositorio advierte que el índice es compartido ([CLAUDE.md:13-21](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/CLAUDE.md:13)).  
   **Corrección:** ejecutar Pint únicamente con la lista explícita de archivos de la tarea y verificar que el diff no incluya rutas ajenas.

8. **Falta una regresión explícita contra XSS en el texto aportado por el adoptante.** No veo un XSS directo en la implementación actual: Filament escapa el contenido textual en `Text` ([Text.php:213-237](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/vendor/filament/schemas/src/Components/Text.php:213)). Sin embargo, el plan no fija ese comportamiento como aceptación.  
   **Corrección:** añadir un fixture cuyo texto contenga HTML y afirmar que el marcado no se renderiza como HTML.

CRITICA: OBJECIONES
1. **La verificación de shared es insuficiente y puede falsear la versión.** El plan solo comprueba que exista el archivo y fuerza `1.27.0` mediante `options.versions`, sin verificar que la interfaz declare realmente `comoSeBusca(): string`. Actualmente Composer instala shared `v1.26.0` ([composer.lock:8531-8536](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/composer.lock:8531)), cuyo contrato solo declara `buscar()` y `encontrar()` ([vendor/.../BuscaTitulares.php:30-47](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/BuscaTitulares.php:30)).  
   **Corrección:** antes de commitear Tarea 1, verificar namespace, método, retorno y referencia Git real de shared 1.27; no aceptar únicamente un archivo existente ni una versión local simulada.

2. **`method_exists()` puede seguir provocando un 500.** El plan llama al método si existe, pero `method_exists()` también devuelve `true` para métodos protegidos; invocarlo desde `SolicitudResource` falla. El buscador es una instancia suministrada por el adoptante ([PanelArcopPlugin.php:103-105](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/src/Filament/Privacidad/PanelArcopPlugin.php:103)), y el uso ocurre durante el montaje del formulario ([SolicitudResource.php:186-195](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/src/Filament/Privacidad/SolicitudResource.php:186)).  
   **Corrección:** usar `is_callable([$buscador, 'comoSeBusca'])` o comprobar reflexión pública; agregar un fixture con `comoSeBusca()` protegido y exigir que aparezca el texto por defecto.

3. **El caso de cadena vacía o espacios no está definido ni probado.** El plan solo prueba `null`; `is_string('')` pasa, pero Filament descarta el contenido vacío mediante `blank()` ([HasHelperText.php:15-22](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/vendor/filament/forms/src/Components/Concerns/HasHelperText.php:15)). El formulario quedaría sin ayuda, contradiciendo el fallback anunciado.  
   **Corrección:** tratar como inválido cualquier texto vacío o compuesto solo por espacios (`is_string($texto) && filled(trim($texto))`) y añadir ambos casos al rojo/verde.

4. **Los tests propuestos no verifican que el texto sea el helper del selector de titulares.** `assertSee()` busca texto en todo el HTML; podría pasar si la cadena aparece en otra parte o en contenido oculto. El comportamiento objetivo está específicamente ligado a `Select::make('titular_id')` ([SolicitudResource.php:186-195](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/src/Filament/Privacidad/SolicitudResource.php:186)).  
   **Corrección:** comprobar el HTML del campo `titular_id`, su `aria-describedby` y el nodo helper asociado; repetirlo para texto propio y fallback.

5. **La compatibilidad declarada con shared anterior no se prueba.** El plan afirma que `instanceof DescribeComoSeBusca` será seguro cuando la interfaz no exista, pero todas las verificaciones se ejecutan después de instalar localmente shared 1.27. La compatibilidad real con el shared actual v1.26.0 no queda cubierta.  
   **Corrección:** añadir una matriz o prueba aislada con shared 1.26 y otra con 1.27; verificar explícitamente que el primer caso muestra el texto por defecto y no produce error.

6. **`^1.27` está en `require-dev`, por lo que no obliga a los adoptantes.** Composer declara shared solo como dependencia de desarrollo ([composer.json:11-18](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/composer.json:11)). El changelog afirma que requiere shared 1.27, pero una instalación real del paquete no recibe esa restricción.  
   **Corrección:** decidir explícitamente: mover shared a `require` si es requisito de runtime, o mantener `require-dev` y cambiar la documentación para decir que 1.27 es opcional y solo habilita la interfaz descriptiva.

7. **El Plan B de Pint puede modificar cambios ajenos.** `vendor/bin/pint --dirty` formatea todos los archivos modificados del worktree, aunque el propio repositorio advierte que el índice es compartido ([CLAUDE.md:13-21](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/CLAUDE.md:13)).  
   **Corrección:** ejecutar Pint únicamente con la lista explícita de archivos de la tarea y verificar que el diff no incluya rutas ajenas.

8. **Falta una regresión explícita contra XSS en el texto aportado por el adoptante.** No veo un XSS directo en la implementación actual: Filament escapa el contenido textual en `Text` ([Text.php:213-237](/home/cesar/ai-worktrees/laravel-muni-ui-arcop/vendor/filament/schemas/src/Components/Text.php:213)). Sin embargo, el plan no fija ese comportamiento como aceptación.  
   **Corrección:** añadir un fixture cuyo texto contenga HTML y afirmar que el marcado no se renderiza como HTML.

CRITICA: OBJECIONES
