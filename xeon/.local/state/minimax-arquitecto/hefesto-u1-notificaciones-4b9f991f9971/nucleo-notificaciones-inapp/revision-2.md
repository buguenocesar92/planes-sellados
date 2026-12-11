**Revisión ronda 2: nucleo-notificaciones-inapp**

Hay un solo ítem pendiente: `ExigeAlcance` deja pasar un token que no puede demostrar su alcance.

Los dos ítems de la ronda 1 quedaron corregidos: el PHPStan de la tarea 1 y el Pest de la tarea 4 se repitieron con el mismo comando y salieron en verde (bloques finales de `verificacion.txt`, exit 0, 29 tests pasados).

Lo que contrasté contra el diff y `verificacion.txt`:
- **Verificaciones:** están todas las que pide el plan (rojo y verde de las tareas 1 a 6 y las seis finales), con exit 0 en la última corrida de cada comando.
- **Portabilidad:** `MigracionesPortablesTest` corrió en los dos motores, sin «Sin host para».
- **Suite final:** Feature 963 pasados, Generador 591, PHPStan sin errores, Pint sin cambios, escáneres con 0 ALTO.
- **`CARGA_MAX`:** no aparece.
- **Tests:** coinciden con los del plan. La única desviación es la aserción de «no expone su clase PHP», que el plan traía contradictoria con el título `Nativa de Filament`; el cambio conserva lo que se quería probar.
- **Alcance y commits:** seis commits, uno por tarea, sin atribución a IA y sin archivos fuera de alcance.
- **Riesgos aceptados:** el MEDIO de `{!! $cuerpo !!}` es lo que prescribe el plan y lo cubre `sinMarkdown()` con su test. El test «risky» de `MfaCodeNotificationSeEnviaTest` es anterior al carril.

## Cambios

1. **`app/Http/Middleware/ExigeAlcance.php:27-31`: la autorización falla abierta.**
   - **Qué está mal:** el plan dice que si `currentAccessToken()` devuelve algo no nulo se exige `$token->can($alcance)`, y si no, 403. La condición actual solo responde 403 cuando el token es un objeto con método `can` y este devuelve falso. Un token no nulo sin `can()` pasa todas las rutas, incluidas las de escritura.
   - **Vector:** un sistema generado o U7 que exponga en `currentAccessToken()` un modelo de token propio sin `can()`, por ejemplo uno como `App\Models\HeadlessApiToken`. Ningún test lo cubre.
   - **Corrección exacta:**
     ```php
     $token = method_exists($persona, 'currentAccessToken') ? $persona->currentAccessToken() : null;

     if ($token !== null && (! is_object($token) || ! method_exists($token, 'can') || $token->can($alcance) !== true)) {
         return response()->json(['message' => 'El token no tiene el alcance requerido.'], 403);
     }
     ```
     El token nulo y el modelo sin `currentAccessToken` siguen pasando, como hoy.
   - **Test nuevo** en `tests/Feature/Notificaciones/ApiDeNotificacionesTest.php`, sin tocar `ayudas.php`:
     ```php
     it('un token que no sabe decir sus alcances no pasa: falla cerrado', function () {
         $propia = avisar($this->ana, 'De Ana');
         $persona = (new class extends PersonaConToken
         {
             public function currentAccessToken(): ?object
             {
                 return new stdClass;
             }
         })->newQuery()->findOrFail($this->ana->getKey());
         $sesion = ['auth.two_factor_verified' => true];

         $this->actingAs($persona, 'web')->withSession($sesion)->getJson(API)->assertForbidden();
         $this->actingAs($persona, 'web')->withSession($sesion)->postJson(API.'/'.$propia->getKey().'/leida')->assertForbidden();
         $this->actingAs($persona, 'web')->withSession($sesion)->deleteJson(API.'/'.$propia->getKey())->assertForbidden();
         expect($propia->fresh())->not->toBeNull()->and($propia->fresh()->read_at)->toBeNull();
     });
     ```
   - **Verificación:** en serie y con `verificar.sh`. Primero el rojo de la tarea 4 con el test nuevo y el middleware sin corregir. Después el verde con el comando completo de la tarea 4 del plan. Al final, repetir las seis verificaciones finales con sus mismas cadenas de comando.
   - **Commit:** local, solo con esas dos rutas, mensaje en español con el porqué.

Sigue pendiente la parada con César que exige el plan antes de fusionar: capturas y Playwright de la campana y del perfil en navegador real. No es tarea del constructor.

VEREDICTO: CAMBIOS
