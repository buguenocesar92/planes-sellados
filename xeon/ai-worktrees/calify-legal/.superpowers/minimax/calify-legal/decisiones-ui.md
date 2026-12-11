# Correcciones de interfaz (arquitecto, 6-dic), por la verificación de UI

Informe: ~/Dev/reports/personal/calify-legal-ui/informe.md. Dos hallazgos a corregir, nada más.

## Corrección 1 (serio, WCAG 1.4.3): «BORRADOR — sin aprobar» con contraste 2,4:1

`app/Filament/Resources/LegalDocumentResource.php`, en `infolist()`, la entrada `approved_at` pasa a, literal:

```php
            TextEntry::make('approved_at')->label('Aprobación del responsable')
                ->getStateUsing(fn (LegalDocument $r): string => $r->approved_at?->timezone((string) config('app.timezone'))->format('d-m-Y H:i') ?? 'BORRADOR — sin aprobar')
                ->badge()
                ->color(fn (LegalDocument $r): string => $r->aprobado() ? 'success' : 'warning'),
```

Prueba nueva al final de `tests/Feature/Legal/TextosLegalesPanelTest.php`, literal:

```php
it('el detalle marca el borrador como insignia de advertencia, no como texto tenue', function (): void {
    $this->actingAs(responsableLegal());
    $tos = documentoLegal('tos', aprobado: false);

    livewire(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertSee('BORRADOR — sin aprobar')
        ->tap(function ($c): void {
            $entrada = $c->instance()->getSchema('infolist')->getComponentByStatePath('approved_at');
            expect($entrada)->toBeInstanceOf(\Filament\Infolists\Components\TextEntry::class)
                ->and($entrada->isBadge())->toBeTrue()
                ->and($entrada->getColor($entrada->getState()))->toBe('warning');
        });
});
```

Rojo: registrarlo con `--rojo` antes del cambio.

## Corrección 2 (moderado, axe landmark-unique): todas las tablas con `aria-label="Tabla"`

`app/Support/Legal/MarkdownLegal.php`: el `str_replace` del final pasa a numerar cada tabla, literal:

```php
        // Una tabla ancha se desplaza dentro de su bloque, no la página; el
        // bloque desplazable tiene que alcanzarse con teclado (WCAG 2.1.1) y
        // cada región lleva un nombre propio (axe landmark-unique).
        $n = 0;
        $html = (string) preg_replace_callback('/<table>/', function () use (&$n): string {
            $n++;

            return '<div class="legal-tabla" role="region" aria-label="Tabla '.$n.'" tabindex="0"><table>';
        }, $html);

        return str_replace('</table>', '</table></div>', $html);
```

Prueba nueva en `tests/Feature/Legal/PaginasLegalesTest.php`, literal:

```php
it('cada tabla desplazable tiene un nombre propio', function () {
    documentoLegal('tos', cuerpo: "# T\n\n| a | b |\n|---|---|\n| 1 | 2 |\n\nTexto.\n\n| c | d |\n|---|---|\n| 3 | 4 |\n");

    $html = (string) $this->get(route('sitio.legal.terminos'))->assertOk()->getContent();

    expect($html)->toContain('aria-label="Tabla 1"')
        ->and($html)->toContain('aria-label="Tabla 2"')
        ->and($html)->not->toContain('aria-label="Tabla"');
});
```

Si una prueba existente afirma `aria-label="Tabla"` literal, se cambia a `aria-label="Tabla 1"` (único cambio autorizado en pruebas existentes).

## Verificación y commits

Comandos de la Tarea 4 (`cl-4`, Pint, `cl-4-post`, PHPStan) para la corrección 1 y de la Tarea 2 (`cl-2`, Pint, `cl-2-post`, PHPStan) para la 2, literales del plan, con `verificar.sh` (tarea 4 y 2). Pint con las rutas tocadas.
Commits: `fix(legal): el borrador se marca en el panel con una insignia legible` y `fix(legal): cada tabla del texto legal tiene un nombre propio para lectores de pantalla`.
Fuera de alcance: el `region` de `.hf-sidebar-foot` (plugin HefestoPanel) y el `max-age=300`.
