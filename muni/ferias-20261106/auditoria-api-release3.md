# Auditoría API release 3 (2026-11-07)

**Alcance:** `origin/main..origin/develop` de `ferias-api-graneros` a `10a40f2` (PRs #36 y #37; 43 archivos, +3713/−359). Lo leí todo con `git show`, sin checkout. **No ejecuté la suite** (necesita el contenedor PHP 8.5): todo está verificado leyendo el código.

| # | Hallazgo | Severidad |
|---|---|---|
| H1 | `configurar_ferias` concede formularios y `editar_feria` | Media (decisión) |
| H2 | El estricto no cubre `operaFeria` directo (textos/plantillas y aviso de asignación) | Media (latente) |
| H3 | Con el estricto apagado se vincula por HTTP a una feria sin municipio | Baja |
| H4 | La lista negra de la Ley 21.719 no revisa las `opciones` de las preguntas de selección | Baja |
| H5 | `$` del patrón de id acepta `\n` final y responde 503 en vez de 422 | Informativa |

### H1. `configurar_ferias` concede formularios y `editar_feria`
- **Dónde:** `resources/contratos/permisos-ferias.json:46` (alias `configurar_ferias → gestion_ferias`), `app/Ferias/Permisos/AbilitiesFerias.php:32-33`, `app/Ferias/Formularios/PermisoFormularios.php:36`.
- **Vector:** un admin cuyo perfil solo tiene `permisos:["configurar_ferias"]` (permiso heredado) hace el intercambio y recibe `ferias:formularios` y `ferias:configurar`. Con eso crea formularios, abre o cierra inscripciones y vincula inscripciones con datos de personas a una feria.
- **Por qué media:** hace falta un admin del mismo municipio, y el front aplica la misma equivalencia (`app/src/lib/permisos.js:70` y `app/firestore.rules:100`, en el worktree `vp-e2e-20261107`). No es explotable desde fuera; contradice el requisito que se pidió verificar.
- **Test:**
```php
it('configurar_ferias no habilita formularios ni editar_feria', function () {
    $u = UsuarioOperativo::desdeFirebase('u1', ['uid'=>'u1','rol'=>'admin','activo'=>true,
        'municipioId'=>'graneros','permisos'=>['configurar_ferias']], 'graneros');
    expect(PermisoFormularios::permite($u))->toBeFalse()          // hoy: true
        ->and($u->puedeAccion('editar_feria'))->toBeFalse();      // hoy: true
});
```
- **Contagio:** el front y las reglas de Firestore (mismo contrato).
- **Corrección:** quitar el alias en la fuente del contrato (front), regenerar con `tools/contratos/generar-permisos.mjs` e invertir el test de `b4411cb`. O aceptar el comportamiento y dejar escrita la decisión.

### H2. El estricto no cubre las rutas que usan `operaFeria` directo
- **Dónde:** `app/Ferias/Permisos/PermisosFerias.php:173` (`$mf === ''` vale para cualquier rol), llamado desde `app/Http/Controllers/Ferias/ConfiguracionFeriaController.php:309` y `app/Http/Controllers/Ferias/InscripcionController.php:526`.
- **Vector:** con `FERIAS_TENANT_ESTRICTO=true`, un admin del municipio hace POST a `/api/v1/ferias/{feriaId}/configuracion/textos` (o notifica una asignación) sobre una feria sin `municipioId`/`tenantId`. Pasa, aunque el PR #37 dice rechazar las ferias sin tenant. `TenantEstrictoTest` no prueba estas rutas.
- **Por qué media:** el operador sí se valida por tenant. Solo pesa con el estricto encendido y si el backfill dejó ferias sin municipio.
- **Test:**
```php
it('con estricto, editar_feria rechaza una feria sin tenant', function () {
    config(['ferias.tenant_id'=>'graneros','ferias.tenant_estricto'=>true]);
    $u = UsuarioOperativo::desdeFirebase('u1', ['uid'=>'u1','rol'=>'devs','activo'=>true,
        'municipioId'=>'graneros'], 'graneros', true);
    expect($u->puedeAccion('editar_feria', ['nombre'=>'Antigua'], 'f1'))->toBeFalse(); // hoy: true
});
```
- **Contagio:** solo aquí.
- **Corrección:** en `operaFeria`, con el estricto encendido, que `$mf === ''` devuelva false. También se puede pasar el control por `AccesoAFeria`, que ya aplica el estricto.

### H3. Con el estricto apagado, vincular por HTTP a una feria sin municipio
- **Dónde:** `app/Ferias/Formularios/GestionFormularios.php:609` y `app/Ferias/FormularioSinFeria.php:111-121`. `feriasPublicables` (FirestoreRest) ofrece esas ferias como destino.
- **Vector:** un admin con permiso de formularios llama a `POST /formularios/{id}/vinculacion` con `feriaId` de una feria antigua sin municipio. Las inscripciones (datos de personas) se copian a esa feria. Antes esto solo se podía hacer por consola.
- **Por qué baja:** según los comentarios del código, el proyecto Firebase es de un solo municipio (no lo comprobé en producción).
- **Test:** con un fake de un formulario sin feria del municipio `graneros` y una feria `f-antigua` sin tenant, `POST .../vinculacion {"feriaId":"f-antigua","simular":true}` devuelve 200 con `aCopiar`. Lo esperado sería 422 `destino_invalido`.
- **Contagio:** solo aquí.
- **Corrección:** exigir `declaraTenant` al destino de la vinculación aunque el estricto esté apagado.

### H4. La lista negra no revisa las opciones de las preguntas de selección
- **Dónde:** `app/Ferias/ConfiguracionFormulario.php:486-491`. `esSensible` se aplica al id y a la etiqueta, no a `opciones`.
- **Vector:** un admin crea por el panel una pregunta con etiqueta «Grupo» y opciones `["Fonasa","Isapre"]`. Pasa la validación, y así el formulario pide un dato que la lista negra quería impedir. Ahora esto está al alcance de los admins por HTTP.
- **Test:** con `CrearFormularioRequest` y una configuración `preguntas[0]` así: `{id:'grupo', etiqueta:'Grupo', tipo:'seleccion', opciones:['Fonasa','Isapre']}`, lo esperado es 422 en `configuracion.preguntas.0.opciones`. Hoy devuelve 201.
- **Contagio:** no lo verifiqué en el front.
- **Corrección:** aplicar `esSensible` a cada opción.

### H5. Patrón de id con `$` en vez de `\z`
- **Dónde:** `app/Http/Requests/Ferias/VincularFormularioRequest.php:22` y `app/Ferias/FormularioSinFeria.php:23`.
- **Vector:** un `feriaId` de `"abc\n"` pasa la validación. Después `segmento()` lo rechaza y la respuesta es 503 `servicio` en vez de 422. No permite inyección; solo mete ruido en las alertas.
- **Corrección:** cambiar a `\z` o añadir el modificador `D`.

### Revisado sin hallazgos
- **IDOR entre municipios en formularios:** la comprobación de tenant de los formularios falla cerrada si falta el municipio, se aplica en cada ruta, y `vinculacion` llama a `ver` antes de responder.
- **Inyección en Firestore REST:** los filtros y la proyección son constantes, los ids se validan con regex y además con `segmento()`.
- **Campos dinámicos:** el modo estricto rechaza claves desconocidas, la escritura se limita a las claves de configuración (`CLAVES`), y no se pueden escribir `tenantId`, `sinFeria` ni `vinculadoA`.
- **Throttle:** el límite por IP `ferias-publico` más 60 peticiones por minuto por funcionario, con la clave en HMAC.
- **CSRF:** no aplica. Es un token Bearer, `supports_credentials=false`, y el middleware exige `FirebaseIdentity`.
- **Segundo factor:** se exige en el intercambio (activado por defecto).
- **Logs:** la traza solo guarda uid, rol e ids, sin datos de los inscritos.
- **Estricto apagado:** el refactor de `AccesoAFeria` se comporta igual que antes.

### Lo que no audité
- El front `venta-puestos`.
- No ejecuté los tests.
- Los cambios de `tests/Pest.php`.
- Qué perfiles de producción tienen `configurar_ferias`.
- La caducidad de `EstadoVinculacion` si se pierde un trabajo de la cola.