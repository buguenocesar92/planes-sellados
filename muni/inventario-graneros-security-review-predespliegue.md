# Security review previo al primer despliegue público de inventario-graneros (1-dic)

Auditor: subagente auditor-seguridad (Opus, solo lectura), sobre PR #12 (`bugfix/dev-68-fase0-despliegue`, HEAD 07a3666)
y la superficie pública (`route:list`, 68 rutas propias). No se corrieron pruebas: todo sale de leer el código.
Lo guardó dev-68 tal cual lo entregó el auditor, que no puede escribir archivos.

## Veredicto: NO APTO por ahora

No hay críticos ni altos confirmados. Bloquean el despliegue:
1. Falta la revisión de permisos por rol (6 roles de RolesSeeder, policies y Shield), incluido el encargado fuera de su dirección.
2. Confirmar en GitHub que el environment `produccion` tiene revisor obligatorio (el registro del 16-oct lo tenía sin revisor).
3. Confirmar que `TRUSTED_PROXIES` del servidor es la puerta de enlace de la red del compose, no `127.0.0.1` (M-1).

## Hallazgos

| # | Sev. | Qué pasa | Dónde |
|---|---|---|---|
| M-1 | media | La guarda de arranque solo exige que `TRUSTED_PROXIES` no esté vacío. Con `127.0.0.1` (incorrecto en Docker rootless) arranca igual, todo internet comparte una IP y 20 intentos fallidos por minuto bloquean el ingreso a todo el municipio. | `app/Support/Seguridad/ArranqueDeProduccion.php` (`problemasDeLosProxies`); `app/Filament/Pages/Auth/Ingresar.php:219,262` |
| M-2 | media (latente) | El MFA de terreno siempre usa código por correo, sin mirar `metodos_permitidos`, `metodo_minimo` ni el interruptor del correo, y llama a `MarcaDeVerificacion::marcar()` sin método. Esa marca vale también para `/admin`. Si un super_admin apaga el correo o fija TOTP como mínimo, quien tenga la contraseña y el buzón entra al panel. | `app/Http/Controllers/Terreno/MfaTerrenoController.php:66-153`; `app/Actions/Terreno/VerificarSegundoFactorTerrenoAction.php` |
| M-3 | media (A2 conocido) | `environment: produccion` solo en el job `desplegar`. Quien escriba en cualquier rama puede subir otro workflow con `runs-on: [self-hosted, despliegue]` sin environment, y corre en el VPS con la llave age y el `.env`. | `.github/workflows/desplegar.yml` |
| M-4 | media (Ley 21.719) | El respaldo previo vuelca la base completa, con los responsables de recinto, en `respaldos/*.sql` sin cifrar durante 37 días. No usa `BACKUP_ARCHIVE_PASSWORD`. | `desplegar.yml` (paso de respaldo) |
| B-1 | baja | Si falta el repositorio de secretos, el despliegue sigue con el `.env` viejo y sale en verde. | `desplegar.yml` (materializar secretos) |
| B-2 | baja | `/api/v1/health` es anónimo, expone el estado de la base, Redis, la cola y el OCR, y cada visita lanza consultas (hasta 3 s contra el OCR). | `app/Http/Controllers/Api/V1/SaludController.php` |
| B-3 | baja | 5 intentos de ingreso por minuto por cuenta, unas 7.200 contraseñas al día. Lo compensa el MFA obligatorio. | `Ingresar.php:218` |
| B-4 | baja (funcional) | Sin estructura sembrada, la telemetría lanza `RuntimeException` y responde 500 a cada PC hasta que la DAF cargue el mapeo. | `app/Actions/Inventario/RegistrarTelemetriaPcAction.php` |
| B-5 | baja | El registro de Caddy no tapa la `signature` de los enlaces firmados. Impacto bajo: la descarga exige sesión, MFA y policy de dueño. | `docs/caddy-publico.caddyfile` |
| I-1 | info | `.env.example:253` dice `/apps/*` para el WebSocket; es `/app/*`. | `docker/caddy/estaticos.caddyfile:76` |

## Arreglos sugeridos

- **M-1:** en producción, rechazar `127.0.0.1` y `::1` en `TRUSTED_PROXIES`. Tras desplegar, comprobar que la IP que ve la app ante un `X-Forwarded-For` público no es la del proxy.
- **M-2:** consultar `SelectorDeMetodos::disponibles()` antes de mandar o aceptar el código por correo, y llamar a `marcar('email')`.
- **M-3:** pasar a un despliegue por timer que baje la versión y verifique la firma del tag. Mientras tanto, revisor obligatorio y reglas de rama en el environment.
- **M-4:** cifrar el volcado con age o la clave de respaldo, o sacarlo del disco del runner.
- **B-1:** que falte el archivo cifrado sea error una vez migrado a secretos cifrados.

## Tests propuestos (no escritos)

```php
// M-1
it('rechaza TRUSTED_PROXIES de loopback en producción', function () {
    app()->detectEnvironment(fn () => 'production');
    config(['proxies.confiables' => ['127.0.0.1']]);
    expect(\App\Support\Seguridad\ArranqueDeProduccion::problemas())
        ->toContain(fn ($p) => str_contains($p, 'TRUSTED_PROXIES'));
}); // hoy pasa (debería fallar)

// M-2
it('terreno no verifica por correo si el correo no está permitido', function () {
    config(['muni-mfa.metodos_permitidos' => ['passkey', 'totp', 'recuperacion']]);
    // generar código pendiente, confirmar → 422 y sesión sin marca
}); // hoy da 200 y marca la sesión
```

## Revisado sin problemas

Archivos privados con firma (`storage/{path}`); descarga de actas y exportaciones DAF (firma, sesión, MFA, gate de
dueño, tope 30/min); fotos con `can('view')`; acreditación ARCOP (PDF, imagen sin SVG, 10 MB, disco privado);
herramientas de desarrollo fuera de la imagen (`--no-dev`); Reverb, base, Redis y OCR sin puertos publicados y app en
`127.0.0.1:8000`; compose de producción con `environment: !override`; token de ghcr por `env:` y sesión propia;
guardas de arranque de cookies y topes; MFA por correo de terreno con topes y regeneración de sesión; telemetría con
hash en tiempo constante, topes y 413; canales de Reverb por id y rol; URL del OCR solo desde configuración.

## Sin revisar (abierto, no limpio)

- **Permisos por rol** (6 roles, policies y Shield de cada recurso Filament; encargado fuera de su dirección). **Bloqueante.**
- Controladores de la API de terreno y `api/v1` (`auditorias/{id}`, `activos/{codigo}`, `cola`, `maestro`, `elementos`): búsqueda sin acotar por dirección.
- Subida al OCR (`RegistrarOcrRequest`) y alta con foto (`GuardarActivoRequest`).
- Fórmulas en exportaciones DAF/CSV y XSS en Blade, React y Filament.
- CSP y cabeceras de `/consola`, `/terreno` y la portada.
- Propiedades y métodos públicos de los componentes Livewire.
- `SolicitarRecuperacion` y el restablecimiento de contraseña.
- `legacy/qr` (redirección relativa fija, sin verificar).

---

# Complemento: permisos por rol, IDOR y API de terreno (segundo auditor, mismo HEAD)

**Veredicto:** el bloqueante de permisos está **CERRADO para el inventario** (activos, auditorías, traslados, movimientos y
documentos van acotados por `direccion_id`, sin IDOR) y **ABIERTO para el padrón de terreno** (elementos y visitas).

| ID | Sev. | Qué | Dónde |
|---|---|---|---|
| A-1 | **alta** | El padrón y las visitas se separan por nombre de rol, no por dirección: todos los `encargado_direccion` comparten un mismo «sector» y ven los elementos (RUT, nombre, ubicación) y las fotos de visitas de los encargados de otras direcciones con una búsqueda normal | `app/Support/Ambitos.php` (`de()`, `sectoresDe()`); `app/Models/Elemento.php:80-95`; `app/Policies/VisitaPolicy.php`; `RegistrarElementoTerrenoAction.php:93,123` |
| A-2 | media-alta | Un elemento con `ambito` nulo (lo da de alta un super_admin o un administrator) lo ve cualquier cuenta con sesión y MFA, incluido el rol `user`; las rutas del padrón no exigen un rol de inventario o terreno. Además `administrator` ve el padrón entero, aunque por minimización no tiene acceso al inventario | `app/Policies/ElementoPolicy.php` (`ver`); `Elemento.php:89` |
| M-5 | media (latente) | `POST /terreno/maestro` entrega nombre, dirección y sector por RUT a cualquier rol. Hoy el resolver devuelve null; queda abierto el día que se conecte un maestro real | `routes/terreno.php:244`; `RegistroController.php:237-275` |
| M-6 | media (Ley 21.719) | `elementos.documento` (RUT) en texto plano, buscado con `LIKE` | `app/Models/Elemento.php:40,53-58`; `BuscarElementoTerrenoAction.php:31` |
| B-6 | baja | Oráculo de existencia en auditorías (404 si no existe, 403 si es ajeno) | `AuditoriaRecintoController.php:43-44,73-75` |
| B-7 | info | `/consola` muestra conteos agregados de cuentas y eventos a encargados | `Consola/EscritorioController.php` |

**Contagio:** `Ambitos` por nombre de rol viene del preset `terreno` de `scaffold-laravel-filament-pwa`
(`presets/terreno/archivos/app/Support/Ambitos.php`). En `~/Dev/muni` solo aparece en inventario y en el scaffold, pero
todo sistema futuro que se genere con ese preset lo hereda.

**Sigue sin revisar:** `RegistrarOcrRequest` y `GuardarActivoRequest` (tipo, tamaño, re-codificación), `TelemetriaPcController`
y `FotoController` por dentro, `UserResource`/`ActivityResource`/`OnboardingTourResource`, props de `ListadoController` y
`HistorialController`, `AprobarValorOcrAction`.
