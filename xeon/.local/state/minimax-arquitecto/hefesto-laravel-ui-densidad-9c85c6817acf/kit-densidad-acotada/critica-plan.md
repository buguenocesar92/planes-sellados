Ya tengo lo que necesitaba. Hay que corregir el plan antes de ejecutarlo o de volver a sellarlo.

Verifiqué esto contra el código y está bien:
- Los ayudantes existen con la forma que el plan usa: `reglasDeHoja()` devuelve `media`, `selector`, `cuerpo` y `orden` (`tests/Helpers/TokensDeTema.php:52`), y `bloquesDeTema()` devuelve `hoja`, `tema`, `selector`, `declaraciones` y `orden` (`:165`).
- `rutaDeHoja('ui'|'filament')` existe (`:21-28`), y también `cssHefestoUi()` y `cssHefestoUiFilament()` (`tests/Pest.php:60-69`).
- Existen los 42 componentes de las dos listas.
- `input.blade.php` acepta `id` y `label` (`:2` y `:29`).
- Las cuentas cuadran: 4 temas × [27 a 1440 + 29 a 390] = 224 mediciones por motor, y 16 capturas.
- El guion `.py` cumple los candados de `BancosDeNavegadorEnCiTest.php:202-241`, y el motivo de `markTestSkipped` cumple `SinSaltasSinMotivoTest.php:45`.
- No veo riesgos de seguridad: el servidor escucha solo en `127.0.0.1` y `exec` usa `escapeshellarg`.

## Objeciones

1. **El plan ya está ejecutado en la rama y no lo dice.** HEAD es `deda85d`, y `1bd908d`, `3aab187` y `deda85d` son exactamente los tres commits de las tareas 1 a 3. `DESIGN.md:114` y `:132` ya tienen «Espaciado» y «Densidad», y `tests/DensidadDeTablaTest.php:18-31` ya tiene el texto nuevo. Si alguien sigue el plan al pie de la letra desde «Base: `42dddbc`», vuelve a insertar los 12 tokens: quedan duplicados y la prueba «se declara de más» cae. Además, ningún paso `--rojo` va a salir en rojo.
   **Corrección:** agregar al principio un `## Estado` que diga «Tareas 1–3 commiteadas en `1bd908d`, `3aab187` y `deda85d`; el constructor no las rehace y solo corre la Verificación final». La otra opción es mover la base a `deda85d` y quitar las tareas ya hechas.

2. **En local no se comprueba que los nombres de funciones y constantes globales sean únicos.** Las pruebas nuevas declaran `reglasConSelector`, `seccionDeDesign`, `listaDeLaPrueba`, `pythonDelEspaciado`, `paginasDelEspaciado` y las constantes `ESCALA_Y_DENSIDAD`, `DENSIDAD_COMPACTA`, `DENSIDAD_PERMITIDA` y `DENSIDAD_VETADA`. Los comandos verdes cargan 3 a 10 archivos, no la suite. Si otro `*Test.php` declara uno de esos nombres, la suite completa revienta con «Cannot redeclare», y eso solo se ve en CI.
   **Corrección:** agregar a cada tarea esta comprobación (debe salir vacía):
   `bash $S/verificar.sh kit-densidad-acotada N '! grep -rhoE "^(function|const) (reglasConSelector|seccionDeDesign|listaDeLaPrueba|pythonDelEspaciado|paginasDelEspaciado|ESCALA_Y_DENSIDAD|DENSIDAD_COMPACTA|DENSIDAD_PERMITIDA|DENSIDAD_VETADA)\b" tests/ | sort | uniq -d | grep .'`

3. **Ninguna prueba hace cumplir «dentro del único `:root{` del panel».** El diagnóstico (`TemaFilamentTest.php:148-149`) lo da por obligatorio. Pero `reglasConSelector($css, ':root')` junta todos los `:root` de la hoja con `+=`. Si el constructor crea un segundo `:root` en `hefesto-ui-filament.css`, la prueba sigue en verde, y `TemaFilamentTest` no lo detecta porque hoy ningún componente lee esos tokens.
   **Corrección:** en «la escala y la densidad son invariantes», agregar
   `if ($hoja === 'filament') { expect(reglasConSelector($css, ':root'))->toHaveCount(1); }`

4. **El banco pasaría aunque el modo compacto no llegara a ningún elemento.** El botón mide igual en cómoda y compacta solo porque nada lee los tokens, así que esa aserción es siempre verde. El nombre de la prueba dice que «el compacto baja solo rellenos», pero no se mide ningún relleno.
   **Corrección:** en el `<style>` propio de la página del banco, agregar `#v-sonda{padding:var(--hf-campo-py) var(--hf-campo-px)}` y un `<div id="v-sonda">` dentro de `<section>`. En el `.py`, medir `getComputedStyle(#v-sonda).paddingTop` y `paddingLeft`: 10/12 px en cómoda y 6/10 px en compacta. Eso prueba que el valor baja de `<html>` a sus descendientes. Agregar `'#v-sonda'` a las piezas del candado estático y subir el umbral a 232 por motor (8 mediciones más: 4 temas × 2 anchos).

5. **Los puntos 3 (piso de 24×24 y 44×44) y 4 (sin altura fija) solo se vigilan en las dos tablas.** La decisión 9 dice que «no se negocian en ningún componente de la lista». Sin embargo, ningún candado obliga a cumplirlos a un componente nuevo que empiece a leer `var(--hf-campo-*|--hf-fila-*)`; solo quedan en la documentación.
   **Corrección:** agregar a `## Fuera de alcance` el texto exacto: «La primera ola que haga leer `--hf-campo-*` o `--hf-fila-*` a un componente extiende a ese componente las pruebas de los puntos 3 y 4 de `DensidadDeTablaTest` (piso de objetivo y sin `height` fija), con su banco. Sin eso no se fusiona.»

6. **«Ningún otro archivo de la lista tiene pruebas con esos nombres» no está verificado en el plan.** Los filtros `--exclude-filter` son subcadenas («Chromium y Firefox», «genera el banco»). Si `TemaFilamentTest`, `TipografiaYMarcaTest` u otro archivo de la lista tiene una prueba con ese texto, se excluye sin aviso y el verde mide menos de lo que dice.
   **Corrección:** junto a cada verde, exigir el conteo exacto en el bloque de `verificacion.txt` (96, 25 y 21 «passed») y que el revisor lo coteje. Otra opción es correr antes
   `vendor/bin/pest <archivos> --list-tests | grep -cE "genera el banco|Chromium y Firefox|reja de accesibilidad"`
   y exigir que dé 3.

CRITICA: OBJECIONES
