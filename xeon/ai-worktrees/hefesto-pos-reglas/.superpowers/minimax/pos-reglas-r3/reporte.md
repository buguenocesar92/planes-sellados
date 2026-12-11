# Reporte r3, ronda de corrección 1

Ítem 1 de `revision-1.md`: `Pagos::referencia` usaba `$` y aceptaba un salto de línea final.

## Rojo (antes del cambio, `php /tmp/r3chk/chk.php`, que llama a `Pagos::validar` con la referencia `"AUT123\n"`)

    ACEPTADA (mal)
    ... 'referencia' => 'AUT123
    ',

## Verde (después de cambiar `$` por `\z` en las líneas 161 y 165)

    Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida: Referencia inválida

Los tests del plan son literales y no se tocaron; el rojo se registra aquí, según la revisión.
También: README sin el paréntesis «tareas siguientes de este carril» y CHANGELOG con la línea de las tareas 2 a 6.
