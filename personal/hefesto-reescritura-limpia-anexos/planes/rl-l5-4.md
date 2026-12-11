# Plan rl-l5-4: freno también al registrar una solicitud

## Diagnóstico

- `routes/arcop.php:22`: `POST solicitudes` (registro de la solicitud, donde se envía la credencial que verifica la
  identidad del titular) solo lleva `can:arcop.recibir`. La búsqueda (`:18`) y el paso 2 (`:21`) sí llevan
  `throttle:arcop-buscador` y `throttle:arcop-titular`. Sin freno, un funcionario con `arcop.recibir` puede probar
  credenciales contra un titular sin límite (lo marcó el hook de seguridad al construir rl-l5-2).
- `src/ArcopPanelServiceProvider.php:95-105` (`declararLimitadores`) declara las dos cubetas con el tope de
  `arcop-panel.buscador.throttle`, por usuario autenticado o IP.

## Patrones de diseño (Refactoring Guru)

**No.** Se agrega una cubeta más al mecanismo que ya existe.

## Tarea 1: Cubeta `arcop-registro` en el POST de registro

Archivos: `routes/arcop.php`, `src/ArcopPanelServiceProvider.php`, `config/arcop-panel.php` (solo el comentario),
`tests/Feature/RegistroTest.php` (agregar un test al final), y si el README describe los frenos, `README.md` (una línea).

1. En `declararLimitadores()`, la lista pasa a `['arcop-buscador', 'arcop-titular', 'arcop-registro']`: tercera cubeta,
   mismo tope, clave propia (el `by()` ya antepone `$nombre`).
2. En `routes/arcop.php:22` el middleware pasa a `['can:'.Permisos::RECIBIR, 'throttle:arcop-registro']`.
3. En `config/arcop-panel.php`, el comentario de `throttle` dice que la búsqueda, el paso 2 y el registro usan cubetas
   separadas con el mismo tope.
4. Test nuevo al final de `tests/Feature/RegistroTest.php` (usa los ayudantes que ya usa ese archivo):

```php
it('frena el registro repetido para que no se puedan probar credenciales sin límite', function () {
    config(['arcop-panel.buscador.throttle' => '2,1']);
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido($ref, ['credencial' => 'x']));
    $this->post('/privacidad/solicitudes', formularioValido($ref, ['credencial' => 'y']));

    $this->post('/privacidad/solicitudes', formularioValido($ref, ['credencial' => 'z']))->assertStatus(429);
});

it('lleva la cubeta del registro aparte de la búsqueda', function () {
    config(['arcop-panel.buscador.throttle' => '2,1']);
    persona();
    $this->actingAs(funcionario());

    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío']);
    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío']);
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido($ref))->assertStatus(302);
});
```

Si `referenciaDe()` hace ella misma un POST a la búsqueda (y por eso el segundo test llega al tope de la búsqueda antes
de obtener la referencia), ajusta SOLO el segundo test: obtén la referencia primero y luego agota la cubeta de búsqueda
con dos POST, y deja la aserción final igual. Explícalo en el commit.

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-4 1 --rojo "vendor/bin/pest tests/Feature/RegistroTest.php --filter='frena el registro'"`
Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-4 1 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'`

Criterios: el tercer registro en un minuto con tope 2 responde 429; la cubeta del registro no se comparte con la de
búsqueda; toda la suite en verde.

Commit: `git commit --only -- routes/arcop.php src/ArcopPanelServiceProvider.php config/arcop-panel.php tests/Feature/RegistroTest.php`
(+ `README.md` si lo tocaste), en español, sin atribución a IA.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-4 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

Todo lo demás (otras rutas, otros topes, vistas).

PLAN_LISTO
