# Rupturas de la suite — `deps-ultimo`

Una entrada por cada test que pasó en la línea base y falló después de la subida de
dependencias. La causa se cita con la línea del diagnóstico del plan; el arreglo
acompaña a cada una.

---

## 1. `tests/Feature/MfaProtegeAccionesTest` — 3 casos

**Casos afectados**

- `it sin el segundo factor, una acción real del panel no llega a ejecutarse`
- `it verificado el segundo factor, la acción real del panel sí pasa`
- `it la propia pantalla de verificación nunca queda bloqueada`

**Síntoma**: los tres devolvían **404** en vez de 302/200.

**Causa**: `filament/support` 5.12.0 exige `livewire/livewire ^4.4.9`, y el lock subió a
**Livewire 4.4.10**. En **Livewire 4.4.9** (publicada el 2026-11-20) el snapshot pasó a
llevar en su `memo` el **origen** (`origin`) y el **contexto de ruta** (`route`) de donde
salió el componente, y `PersistentMiddleware::getApplicablePersistentMiddleware()`
compara ese contexto con el de la ruta que resuelve `memo.path`: si no coinciden,
`abort(404)` **antes** de reaplicar middleware alguno.

El test tomaba un snapshot legítimo de `App\Livewire\VerificarMfa` y reetiquetaba sólo
`memo.path` y `memo.method` para simular un componente montado en `/admin/usuarios`
(su `memo.route` apuntaba al endpoint de pruebas de Livewire,
`livewire-unit-test-endpoint/...`). Con 4.4.10 ese `memo.route` ya no coincidía con la
ruta de destino y el 404 lo daba Livewire, no el segundo factor.

**Por qué NO es una regresión del scaffold**: la aplicación real no cambia. En el
navegador, el snapshot lo firma la página que lo sirvió, así que `memo.route` es siempre
el de la ruta desde la que se montó el componente, y coincide con el de la petición de
actualización. Lo que estaba desactualizado era el **truco del test**, que reetiquetaba
la ruta sin reetiquetar su contexto.

**Arreglo**: `tests/Feature/MfaProtegeAccionesTest.php`, función
`actualizacionLivewireDesde()`: ahora captura la ruta que resuelve `$path` (que ya
buscaba, para fallar con un mensaje útil si no existiera) y escribe
`$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()]`
antes de volver a firmar el snapshot con `Checksum::generate()`. El snapshot reetiquetado
pasa a ser indistinguible del que firmaría un navegador para esa ruta.

**El test sigue teniendo dientes**: con `TwoFactorAuthentication::class` comentado en
`app/Providers/AppServiceProvider.php` (línea 241), el archivo vuelve a rojo en 2
casos (`it el segundo factor está declarado como persistente en Livewire` e
`it sin el segundo factor, una acción real del panel no llega a ejecutarse`, que recibe
200 en vez de 302). Se comprobó y se revirtió.

---

## Rupturas de código de aplicación

**Ninguna.** La subida no rompió ninguna regla de `app/`, `config/`, `resources/` ni
`lang/`: no hizo falta corregir nada fuera de `tests/`, y no se tocó ningún archivo de
la lista «No tocar» del plan.
