# Auditoría: formulario de inscripción sin feria (`8c89dad..HEAD`)

**Alcance.** El diff `8c89dad..HEAD` del worktree `/home/cesar/Dev/muni/.worktrees/api-sinferia-20261106`: seis commits del tema más el merge de forasteros (b73ecd8), que solo revisé donde la inscripción lo toca. También leí las reglas de Firestore del front (`/home/cesar/Dev/muni/venta-puestos/app/firestore.rules`) para saber quién puede escribir el contador y el espejo.

**Cómo lo verifiqué.** Solo leyendo el código. No corrí la suite: según lo que tengo anotado, solo arranca dentro del contenedor PHP 8.5. Ningún hallazgo está confirmado ejecutando: los tests de abajo son los que lo demostrarían. Los nombres de helpers vienen de `CupoInscripcionesApiTest.php`.

| ID | Hallazgo | Severidad | Se ve en | Contagio |
|---|---|---|---|---|
| A-1 | Cupo agotable con altas sin confirmar | Alta | `InscripcionController.php:304-321`, `FirestoreRest.php:1607` | solo aquí |
| M-1 | Cupo añadido con inscritos previos no se cumple | Media | `FormularioConfigurar.php` (no siembra el contador) | solo aquí |
| M-2 | La lista negra no cubre los datos sensibles de la Ley 21.719 | Media | `ConfiguracionFormulario.php:40, 383, 394` | solo aquí |
| M-3 | Datos personales duplicados sin plazo tras vincular | Media | `FormularioVincular.php:82-94`, doc §7 | solo aquí |
| B-1 | Carrera entre confirmar y vincular: confirmación perdida o falso «Conflicto» | Baja | `ConfirmacionController.php:114`, `FirestoreRest.php:1536` | solo aquí |
| B-2 | La inscripción en ferias normales no comprueba el tenant (ya existía antes del diff) | Baja / no verificado | `InscripcionController.php:233` | worktrees del mismo repo |
| B-3 | `comunasExcluidas: []` acepta a Graneros y lo cobra como forastero | Baja | `ConfiguracionFormulario.php:93`, `NormalizadorInscripcion` (procedencia fija) | solo aquí |
| B-4 | El espejo es de lectura pública: expone `maxInscripciones` y `vinculadoA` | Baja | `firestore.rules:596` (`get: if true`) | solo aquí |
| B-5 | Fechas imposibles (31-feb) se aceptan y se corren en silencio | Baja | `ConfiguracionFormulario.php:517-538` | solo aquí |
| B-6 | `edad` y `genero` vienen activados si la configuración no dice nada | Baja | `ConfiguracionFormulario.php:322` | solo aquí |

## A-1. Cualquiera puede agotar el cupo con altas falsas (Alta)

- **Vector.** El atacante consigue tokens de App Check (reCAPTCHA en el navegador o con un navegador automatizado). Desde 5 IPs distintas (en IPv6, 5 prefijos /64) manda 20 inscripciones por IP al día. Usa datos inventados y correos desechables, y nunca confirma. Cada alta suma 1 al contador `ferias/{id}/contadores/inscripciones` en el mismo commit. La purga borra esas inscripciones, pero el contador no baja (el doc §7 lo reconoce). Con `maxInscripciones` de 100, el formulario queda en 409 `cupo_inscripciones_agotado` para todos los vecinos.
- **Dónde.** `app/Http/Controllers/Ferias/InscripcionController.php:304-321` (el cupo se cobra al crear, no al confirmar) y `app/Ferias/Firebase/FirestoreRest.php:1607`.
- **Por qué Alta.** No hace falta autenticarse y cuesta muy poco. El cupo es justamente el recurso escaso y se reparte por orden de llegada. Además el daño no se ve: el 409 parece legítimo y la única forma de recuperarse es subir el máximo a mano. No la pongo como Crítica porque no expone datos y App Check frena a los bots más simples.
- **Test:**
```php
it('altas sin confirmar no agotan el cupo tras la purga', function () {
    // FORM_CUPO con maxInscripciones 2 (beforeEach de CupoInscripcionesApiTest)
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();
    // ninguna se confirma; la purga las borra
    $this->travel(PlazoDeConfirmacion::HORAS + 1)->hours();
    $this->artisan('ferias:purgar-sin-confirmar')->assertSuccessful();
    expect(PruebaDeFerias::repo()->inscripciones[FORM_CUPO] ?? [])->toBe([]);
    // hoy: 409 porque el contador sigue en 2
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();
});
```
- **Corrección propuesta.** Dos opciones:
  - Cobrar el cupo al **confirmar**: mover el compare-and-set a `confirmarInscripcion` y responder «cupo agotado» en la página de confirmación.
  - Si se mantiene al crear: que la purga reste en un commit condicionado igual que el alta, y añadir un comando `ferias:formulario-recontar` que recalcule el contador a partir de `estadosDeInscripciones`. En los dos casos conviene un umbral de alerta cuando la proporción entre altas y confirmaciones se dispare.

## M-1. Un cupo añadido con inscritos previos no se cumple (Media)

- **Vector.** Este no lo hace un atacante, es un error del operador. El formulario se crea sin cupo y junta 80 inscritos. Luego se ejecuta `formulario-configurar` con `maxInscripciones: 100`. El contador no existe, `crearInscripcionConCupo` lo lee como 0 y deja entrar 100 más: 180 en total. `formulario-inscritos` muestra «Cupo: 100/100», así que el operador cree que se respetó.
- **Dónde.** `app/Console/Commands/FormularioConfigurar.php` (actualiza el espejo y no toca el contador) y `FirestoreRest.php:1607` (lo que falta se lee como 0).
- **Por qué Media.** Rompe la promesa del cupo y el reparto justo, pero no expone datos.
- **Test:**
```php
it('poner cupo con inscritos previos cuenta a los previos', function () {
    unset(PruebaDeFerias::repo()->espejos[FORM_CUPO]['maxInscripciones']);
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();
    PruebaDeFerias::repo()->espejos[FORM_CUPO]['maxInscripciones'] = 2; // lo que escribe formulario-configurar
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertStatus(409); // hoy: 201
});
```
- **Corrección propuesta.** Al agregar o cambiar `maxInscripciones`, `formulario-configurar` debería crear el contador con `count(estadosDeInscripciones)` (con `exists:false` o la precondición de `updateTime`). Otra opción es rechazar el cupo si ya hay inscritos y el contador no existe.

## M-2. La lista negra no cubre los datos sensibles de la Ley 21.719 (Media)

- **Vector.** El operador pide en una pregunta un dato sensible y la validación lo acepta, aunque el sistema promete minimización. Algunas etiquetas que pasan hoy:
  - «¿Tramo del Registro Social de Hogares?» (situación socioeconómica, sensible según el art. 2 de la ley)
  - «¿Pertenece a algún pueblo originario?»
  - «Partido político»
  - «Sindicato»
  - «Orientación»
  - «Previsión: Fonasa/Isapre»
  - «N° de R.U.T.»: la etiqueta se parte en `r`, `u`, `t` y ninguna parte coincide con `rut`.

  También hay falsos positivos: «ruta» se rechaza por el prefijo `rut`.
- **Dónde.** `app/Ferias/ConfiguracionFormulario.php:40` (la lista), `:383` y `:394` (cómo se separan las palabras). Además, las preguntas de tipo `texto` dejan al vecino escribir cualquier cosa.
- **Por qué Media.** Solo el operador puede escribir la configuración, así que no es explotable desde fuera. Pero esta lista es el único control de minimización y hoy no cubre las categorías que la ley define como sensibles.
- **Test:**
```php
it('rechaza preguntas por datos sensibles de la Ley 21.719', function (string $etiqueta) {
    [$config, $errores] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [
        ['id' => 'p_uno', 'etiqueta' => $etiqueta, 'tipo' => 'texto'],
    ]], estricto: true);
    expect($config)->toBeNull()->and($errores)->toHaveKey('preguntas.0.etiqueta');
})->with(['¿Tramo del Registro Social de Hogares?', 'Pueblo originario', 'Partido político',
          'Sindicato', 'Orientación', 'Previsión Fonasa o Isapre', 'N° de R.U.T.', 'Teléfono']);
```
- **Corrección propuesta.**
  1. Ampliar la lista: `rsh`, `registro social`, `socioeconom`, `ingreso`, `pueblo`, `originari`, `indigena`, `politic`, `partido`, `sindic`, `gremi`, `orientacion`, `identidad de genero`, `biometr`, `huella`, `prevision`, `fonasa`, `isapre`, `embaraz`, `medicament`, `diagnost`, `penal`, `migrat`, y también los identificadores `cedula`, `carnet`, `pasaporte`, `telefono`, `celular`, `correo`.
  2. Antes de comparar, quitar la puntuación interna para que `r.u.t` quede como `rut`.
  3. Comparar por frases además de palabras sueltas.
  4. Como no hay lista negra completa, añadir que toda pregunta nueva lleve la base de licitud y la aprobación de quien corresponda, registradas en el log del comando.

## M-3. Datos personales duplicados sin plazo tras vincular (Media)

- **Vector.** Este no tiene atacante: es un incumplimiento de la Ley 21.719. `formulario-vincular` copia cada inscripción y su `privado/contacto` a la feria destino y deja los originales. La purga solo borra las que siguen sin confirmar, así que las confirmadas del origen se quedan para siempre: RUT, correo, teléfono y respuestas, legibles para los roles `devs/admin/alcalde`. Ningún panel muestra esa colección, y la limpieza depende de un paso manual (doc §7).
- **Dónde.** `app/Console/Commands/FormularioVincular.php:82-94`.
- **Por qué Media.** Va contra los principios de limitación del plazo y de minimización. Los datos no quedan expuestos hacia afuera, pero son copias olvidadas de datos personales.
- **Test:**
```php
it('vincular deja programada la limpieza del origen', function () {
    // formulario sin feria con 1 inscripción confirmada + feria destino del tenant
    $this->artisan('ferias:formulario-vincular', ['formId' => FORM, 'feriaId' => FERIA])->assertSuccessful();
    // tras el plazo de gracia, el origen ya no tiene la inscripción ni su contacto
    $this->travel(31)->days();
    $this->artisan('ferias:purgar-sin-confirmar')->assertSuccessful();
    expect(PruebaDeFerias::repo()->inscripciones[FORM] ?? [])->toBe([]); // hoy: sigue ahí
});
```
- **Corrección propuesta.** Un comando `ferias:formulario-limpiar-vinculado` que borre el origen solo si cada ID está `YaCopiada` en el destino y ya pasó `confirmarAntesDe`. La alternativa es que la purga reconozca los espejos con `vinculadoA` y borre lo ya copiado.

## Bajos

- **B-1. Carrera entre confirmar y vincular.** Si una confirmación lee el espejo antes del congelamiento y escribe en el origen después de la copia, el origen queda confirmado y el destino `por_confirmar`. Al relanzar `vincular` sale «Conflicto» y la copia del destino termina purgada: el vecino pierde su confirmación. Lo mismo pasa con una copia que se confirma en el destino: un relanzamiento posterior da un falso «Conflicto» con salida 1. Corrección: en el conflicto, comparar el `tokenHash` y aceptar las diferencias en `estado` y `numero` como «ya copiada, avanzó». Test: confirmar en el origen después de la copia y relanzar `vincular`; debería dar `ya_copiada` o propagar el estado. Hoy da `conflicto`.
- **B-2. La inscripción en ferias normales no comprueba el tenant.** Viene de antes del diff. El catálogo filtra por tenant, pero `inscribir` acepta cualquier feria `activa` con su espejo abierto. Si el proyecto de Firestore tiene ferias de otros municipios (las reglas tienen `municipioFeriaPermitido`), esta API las inscribiría. No lo verifiqué: no sé si hay otros municipios en ese proyecto. Corrección: aplicar `FormularioSinFeria::delTenant(array_merge($espejo, $feria))` también en la rama normal. Test: feria activa con `tenantId: 'otro'` → 403.
- **B-3. Graneros cobrado como forastero.** La validación acepta `comunasExcluidas: []`, que deja inscribirse a Graneros mientras la procedencia queda fija en «Otra Comuna», y con ella la tarifa equivocada. Corrección: obligar a que `06106` (Graneros) esté siempre en `comunasExcluidas`.
- **B-4. El espejo se lee completo sin autenticación.** La regla `inscripciones_publicas` tiene `get: if true`, así que `maxInscripciones` y `vinculadoA` se leen directo desde el SDK de Firestore, aunque el catálogo los oculte. El doc §6 promete que «no se exponen». Corrección: mover esos dos campos a un documento que no sea público, o corregir el doc.
- **B-5. Fechas imposibles.** `2026-02-31T10:00-03:00` pasa la expresión regular y `CarbonImmutable::parse` la corre al 3 de marzo sin avisar. Corrección: usar `createFromFormat` y comprobar `getLastErrors()`, o comparar el valor ida y vuelta.
- **B-6. Campos opcionales activados por defecto.** Si la configuración no dice nada, `edad` y `genero` se piden y se guardan. Por minimización deberían venir desactivados.

## Revisado y sin hallazgos

- **Carrera del cupo:** el compare-and-set con `updateTime`, más `exists:false` cuando el contador no existe, en un solo commit con la inscripción, no se puede superar. El contador no tiene regla en `firestore.rules`, así que cae en la denegación por defecto (`:702`).
- **Tenant y desactivación:** un formulario sin feria exige su tenant y falla cerrado si no hay ninguno configurado. Si hay documento de feria (aunque esté inactivo), se va por la rama normal y se rechaza. Si el espejo no es sin feria y no hay feria, también se rechaza. `sinFeria` solo cuenta como booleano `true`.
- **IDs y path traversal:** los IDs pasan por `PATRON_ID` y `segmento()`; vincular rechaza `formId == feriaId`.
- **Salidas y logs:** solo IDs al azar, conteos y estados. `estadosDeInscripciones` pide a Firestore solo el campo `estado`.
- **Configuración leída del espejo:** las claves desconocidas se ignoran, y una configuración corrupta deja el formulario cerrado tanto en la inscripción como en el catálogo.
- **Respuestas:** las claves que no son preguntas se descartan, y hay límites de largo y de rango.
- **Ventana:** se calcula con `now()` del servidor y compara instantes absolutos, sin problemas de zona horaria.
- **Confirmación tras vincular:** la redirección exige que el espejo sea sin feria y que `vinculadoA` sea válido. El token se sigue comprobando contra la copia del destino, así que no hay IDOR. El correo con PDF sale con los datos de la feria destino.

## Fuera de alcance o no cubierto

- No ejecuté la suite ni ningún test.
- No revisé `espejoPublicoBienFormado` del front, ni si el panel puede escribir `sinFeria` o `vinculadoA` en el espejo.
- No revisé cómo el panel muestra el texto libre de las respuestas (XSS en el front).
- La validez de App Check en producción.
- `ComunasChile` y su JSON (contrato con el front).
- El correo que el doc promete con la fecha y el lugar cuando se confirma antes de vincular: no existe ningún mecanismo que lo envíe y el diff no lo implementa, así que es una promesa de transparencia sin respaldo.