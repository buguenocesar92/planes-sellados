# Decisión del arquitecto sobre bloqueo.md (Tarea 4), 6-dic

Diagnóstico aceptado: Filament arma la navegación del panel una vez por test y la reutiliza en peticiones siguientes aunque cambie el usuario. El candado del menú se parte en dos `it`, un usuario por test.

En `tests/Feature/Legal/TextosLegalesPanelTest.php`, en «sin permiso no se ve el recurso ni se puede aprobar, y nadie puede borrar», se BORRAN las tres últimas líneas del cuerpo (desde la línea en blanco tras `->assertDontSee('Textos legales');`):

```php
    $this->actingAs(responsableLegal());

    expect(LegalDocumentResource::canAccess())->toBeTrue();
    $this->get(\Filament\Facades\Filament::getPanel('admin')->getUrl())->assertOk()->assertSee('Textos legales');
```

y justo después de ese `it` se agrega, literal:

```php
it('con permiso, el recurso aparece en el menú del panel', function (): void {
    $this->actingAs(responsableLegal());

    expect(LegalDocumentResource::canAccess())->toBeTrue();
    $this->get(\Filament\Facades\Filament::getPanel('admin')->getUrl())->assertOk()->assertSee('Textos legales');
});
```

Ningún otro cambio de aserciones. Se registra de nuevo `cl-4` con `verificar.sh` y el comando literal del plan; luego Pint, PHPStan, commit de la Tarea 4 y la Tarea 5.
No se repiten diagnósticos fuera de los comandos del plan.
