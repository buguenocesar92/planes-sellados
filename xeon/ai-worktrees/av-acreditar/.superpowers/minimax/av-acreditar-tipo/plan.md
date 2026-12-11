# Plan: atencionvecino: la acreditación de edad no guarda el número de documento

## Datos de cliente: no

## Objetivo
Arreglar el mismo defecto que el #396 encontró en seguridad-graneros. La acreditación de la fecha de nacimiento pide en texto libre «Documento con el que se acreditó» y lo guarda entero en `privacidad_bitacora`, que es append-only, se conserva por años y no se puede corregir. Ese texto libre deja entrar un número de cédula. César decidió (4-dic) registrar solo el TIPO de documento. Las entradas históricas las repara un comando del paquete compartido (1.27.3), que queda fuera de este plan. Es zona sensible (privacidad, Ley 21.719): construye Codex y revisa Opus.

## Diagnóstico (archivo:línea, en 96d0817)
1. `app/Http/Controllers/Privacidad/AcreditarEdadController.php:48` valida `documento` como `string` de 4 a 255 caracteres, y `:63-65` lo registra tal cual con `$evidencia->registrar('vecino.edad_acreditada', ['documento' => …])`.
2. `resources/views/privacidad/acreditar-edad.blade.php:59-67` es un `<input type="text">` libre.
3. `tests/Feature/AcreditarEdadTest.php:80-96` comprueba que el texto libre llega entero a la bitácora, es decir, fija el defecto. `:165-173` exige el campo `documento`.

## Patrones de diseño (Refactoring Guru)
No amerita un patrón GoF. La lista cerrada de tipos de documento es un enum de PHP respaldado por string, `App\Privacidad\TipoDeDocumentoDeAcreditacion`, igual que en seguridad-graneros. Es un tipo, no un patrón.

## Tarea 1 — Registrar el tipo de documento, nunca el texto
1. Crear el enum `App\Privacidad\TipoDeDocumentoDeAcreditacion: string` con estos casos:
   - `CedulaIdentidad = 'cedula_identidad'`
   - `Pasaporte = 'pasaporte'`
   - `CertificadoNacimiento = 'certificado_nacimiento'`
   - `Otro = 'otro'`
   y un método `etiqueta(): string` que devuelve «Cédula de identidad», «Pasaporte», «Certificado de nacimiento» y «Otro documento oficial».
2. En el controlador:
   - el campo pasa a llamarse `tipo_documento`, con las reglas `['required', Rule::enum(TipoDeDocumentoDeAcreditacion::class)]`;
   - el mensaje de `required` es «Indicá qué tipo de documento se tuvo a la vista.»;
   - el atributo es «tipo de documento»;
   - la bitácora registra `['tipo_documento' => $tipo->value]`, sin ninguna otra clave nueva;
   - un comentario explica el porqué: la bitácora no se puede corregir y un número de documento ahí sería un dato personal imborrable.
3. En la vista:
   - el `<input type="text">` pasa a ser un `<select id="tipo_documento" name="tipo_documento" required>` nativo;
   - la primera opción es vacía y deshabilitada: «Elegí uno…»;
   - hay una opción por caso del enum, con su `etiqueta()`, y respeta `old('tipo_documento')`;
   - conserva `class="w-full border rounded-sm p-2 min-h-11"` y el `aria-describedby`;
   - la ayuda dice: «Se registra qué tipo de documento se tuvo a la vista, nunca su número.».
   - Si hay un error, se muestra en texto bajo el campo y queda asociado por `aria-describedby`, siguiendo el patrón que ya use la vista para `fecha_nacimiento`. Si la vista no muestra errores por campo, no inventar uno nuevo.
4. Tests en `tests/Feature/AcreditarEdadTest.php`:
   - Cambiar a `'tipo_documento' => 'cedula_identidad'` SOLO los payloads que hoy mandan `documento` (`:66`, `:86`, `:106`, `:158`).
   - `test_queda_registrado_quien_la_acredito_y_con_que_documento` comprueba que `$entrada->datos === ['tipo_documento' => 'cedula_identidad']`.
   - Test nuevo `test_la_bitacora_no_guarda_un_numero_de_documento_aunque_lo_manden`:
     - hace un PATCH con `tipo_documento = 'cedula_identidad'` y además `documento = '12.345.678-5'`;
     - comprueba que el JSON de `$entrada->datos` no contiene `12.345.678-5` ni `12345678`.
   - Test nuevo `test_rechaza_un_tipo_de_documento_que_no_existe`:
     - un `tipo_documento = 'Cédula N.º 12.345.678-5'` da `assertSessionHasErrors('tipo_documento')`;
     - la fecha queda `null` y no se crea ninguna entrada `vecino.edad_acreditada`.
   - `test_exige_decir_con_que_documento_se_acredito` pasa a afirmar `assertSessionHasErrors('tipo_documento')`.
   - Test de la vista: el GET del formulario `assertSee('name="tipo_documento"', false)` y `assertDontSee('name="documento"', false)`.
   - No relajar ninguna otra aserción.

Verificación local (literal): `bash -c 'for f in $(git diff --name-only origin/develop -- app tests resources | grep "\.php$"); do php -l "$f" || exit 1; done'`

## Cómo verificar
El worktree no tiene `vendor/` y el constructor no tiene red ni Docker. En local se corre `php -l` sobre los archivos tocados. Pest corre en GitHub, en el CI del PR, cuando el arquitecto publique la rama. El constructor hace dos commits: primero solo los tests y después la implementación.

## Fuera de alcance
- Reparar las entradas históricas `vecino.edad_acreditada`: lo hace el comando de laravel-muni-shared 1.27.3, que cada isla correrá tras desplegar.
- Las URLs de los repositorios de composer (`muni-graneros` → `Graneros-Municipalidad`), que van en la ola aparte.
- Cualquier otro formulario.

## Reglas para el constructor
- Sin Docker, sin red, sin `CARGA_MAX_TRABAJOS`. No editar `verificacion.txt` a mano, ni el plan, ni la skill. No leer `.env`.
- Commits con `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`, en español, con el porqué y sin atribución a IA. Sin push.

## Sellado sin nueva crítica
Es la réplica, en otra isla, de la Tarea 3 del plan `seg-396-cedula-r2`, que ya pasó una revisión adversarial (Codex, 4 hallazgos). Se sella con `ARQ_CRITICA_PLAN=0` para ahorrar Opus (César, 4-dic). La revisión de la construcción la hace Opus.

PLAN_LISTO
