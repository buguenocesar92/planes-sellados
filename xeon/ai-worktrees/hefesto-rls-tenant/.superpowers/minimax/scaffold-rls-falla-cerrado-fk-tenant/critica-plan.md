Revisé el plan contra el emisor, el test de PostgreSQL, los dorados y `ci.yml`. Tiene 9 objeciones. La 1 y la 4 son las importantes: un test que no prueba nada y SQL que no compila en un caso que el esquema permite.

1. **Hay una aserción que no prueba nada (Tarea 2, test 1, plan:172).** La aserción es `->not->toContain("current_setting('app.tenant_id', true))'")`. El emisor escribe las comillas escapadas dentro de un string PHP de comillas simples: `current_setting(\'app.tenant_id\', true))` (`MigracionPortableEmitter.php:297`, dorado `0002_create_vet_atenciones_table.php:34`). Así que esa cadena tampoco aparece en la salida actual, y la aserción pasa aunque la política vieja siga ahí.
   **Corrección:** cambiarla por `->and($php)->not->toContain("true))');")` o, más directo, por `->and($php)->not->toContain("= current_setting(\\'app.tenant_id\\', true)")`. Además, pedir que en el rojo esa aserción falle sola contra el código actual.

2. **El número de línea del Cambio 1 de la Tarea 1 está mal.** El plan dice «reemplaza la línea `:144`», pero en `tests/Generador/ModulosPortablesTest.php:144` está `DB::purge($conexion);`. El `expect(...)->toBe(0, 'sin set_config…')` está en la línea 146. Un constructor literal puede borrar el `purge` y dejar el `expect`.
   **Corrección:** decir «la línea `:146` (la del `expect(... count())->toBe(0, ...)`), dejando intactas las líneas 144-145». La referencia del diagnóstico también es `:146`, y el rango del test es `:105-162`.

3. **El job de la CI no se llama así.** El diagnóstico y el «Final remoto» dicen que los tests de PostgreSQL corren en el «job `nucleo` de `ci.yml:158-163`». En realidad, `PORTABILIDAD_PGSQL_*` está en el job `tests`, con nombre «Pint + Pest» (`.github/workflows/ci.yml:107-108`, `:158-160`). La sección del rojo remoto sí usa el nombre correcto. Si el arquitecto busca un job `nucleo`, puede validar mal el rojo o el verde.
   **Corrección:** cambiar «`nucleo`» por «`tests` ("Pint + Pest")» en los dos sitios.

4. **El `UNIQUE (clave, primaria)` no compila si la clave de tenant es la primaria.** Nada lo impide. `Esquema::esAislada` solo exige `claveTenant !== null && rlsIsolated` (`Esquema.php:117-120`), y el emisor ya contempla `$clave->primaria` (`MigracionPortableEmitter.php:75`). En ese caso se emitiría `UNIQUE ("tenant_id", "tenant_id")` y PostgreSQL lo rechaza al migrar.
   **Corrección:** cuando `primaria === claveTenant`, no emitir el `UNIQUE` y no emitir FK compuestas hacia esa tabla (la FK simple ya basta). Agregar un test de emisor para ese caso.

5. **No se comprueba que el tipo de la clave de tenant coincida entre hija y padre.** La FK compuesta exige tipos comparables, y el plan no verifica que `tenant_id` tenga el mismo tipo en las dos tablas. Si en una es `uuid` y en otra `string`, el SQL sale bien formado y falla recién en el `migrate` de PostgreSQL.
   **Corrección:** en el emisor, si los tipos difieren, lanzar `ErrorDeEmision("La clave de tenant de {hija} y {padre} tienen tipos distintos.")`, con su test.

6. **El docblock nuevo exagera.** La frase «toda consulta a una tabla del módulo lanza error» no es cierta del todo. Un `SELECT` que recorre secuencialmente una tabla vacía, o que no toca filas, nunca llama a `hefesto_tenant_actual()` y devuelve vacío sin error. El error sí está garantizado en `INSERT`, por el `WITH CHECK`, y en las lecturas o escrituras que tocan filas.
   **Corrección:** usar «toda escritura y toda lectura que toque filas de una tabla del módulo lanza error (falla cerrada)».

7. **No está definido cómo se regeneran los dorados (Tarea 2, paso 4).** El plan pide «un script PHP de un solo uso que llame a `emitir(...)` con `veterinaria.json`», pero no dice cómo se construye el `ModuloIr`. Hay que usar `ModuloIr::desdeArchivo($ruta, ValidadorIr::delScaffold(base_path()))`, y eso necesita la app Laravel arrancada. Además, `module verify` re-emite desde el IR y compara cada byte (`Compilador::diferencias`).
   **Corrección:** dar el comando exacto. La vía soportada es `SCAFFOLD_MODULOS_DIR=<tmp> php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar`, copiar las tres rutas y el `manifest.json` resultantes, y comprobar que `ir_sha256` no cambió. Si se prefiere el script, dar su código completo, incluido el bootstrap.

8. **Se puede romper el emisor al escribir el bloque nuevo.** La función usa `$hefesto$` como delimitador. Si el constructor arma ese bloque en un string PHP de comillas dobles, igual que el `archivo()` actual (`:294-298`), PHP interpola `$hefesto` como variable. El resultado es un aviso o un string vacío, y el error recién aparece al comparar con el dorado.
   **Corrección:** exigir que el emisor escriba ese bloque con un nowdoc o con comillas simples, o escapar `\$hefesto\$`.

9. **«Fuera de alcance» está incompleto.** En MariaDB la FK sigue siendo simple y no hay RLS, así que un módulo portable sobre MariaDB sigue sin aislamiento de tenant en la base. El plan solo lo menciona de pasada.
   **Corrección:** agregar a «Fuera de alcance»: «MariaDB: sin RLS ni FK compuesta; el aislamiento depende solo de Eloquent (carril `i141-fix-emisores-datos`)».

CRITICA: OBJECIONES
