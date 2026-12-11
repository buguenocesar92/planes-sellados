# Verticales `hefesto-app-*`: similitud, estado real y diseño de la conversión a Astro + React

Fecha: 2026-11-14. Entidad: Hefesto / KraftDo SpA (cuenta `buguenocesar92`).
Método: clon superficial (`--depth 1`) de los 27 repos, solo lectura, sin ejecutar nada de su contenido ni instalar
dependencias. Clones en
`/tmp/claude-1000/-home-cesar-Dev/58242034-1df3-4a13-a14b-604d48b3c601/scratchpad/verticales/`; scripts de medición en
`/tmp/claude-1000/-home-cesar-Dev/58242034-1df3-4a13-a14b-604d48b3c601/scratchpad/scripts/` (`sim.py`, `sim2.py`).
Las rutas `repo/…:línea` de este informe son relativas a esa carpeta de clones, sin el prefijo `hefesto-app-`.

## 0. Conclusiones en una página

1. **La hipótesis «salen de una plantilla» es falsa.** Entre los 27 repos no hay **ni un solo archivo de código
   idéntico**: de 4.002 contenidos distintos, solo 23 se repiten en 2 o más repos (son `.gitignore`, `tsconfig.json`,
   `app.vue` de 4 líneas y similares). No existe repo plantilla ni generador entre ellos. Lo que comparten es un
   **mismo encargo de arquitectura reescrito a mano 27 veces** (misma estructura de carpetas y de documentos, código
   distinto).
2. **No son 27 copias de un producto: son 27 dominios distintos** (odontograma, bodega por oleadas, expedientes
   notariales, tandas de panadería…) con ~241.000 líneas de PHP y ~63.000 de frontend. No se pueden «consolidar por
   configuración».
3. **Ninguna se ha ejecutado nunca.** Las 27 lo declaran en su README o en `docs/10-PRUEBAS-Y-ESTADO.md`. 22 de 27 no
   tienen `artisan` ni `public/index.php`; ninguna tiene `composer.lock`, lockfile de npm ni CI. No hay evidencia de
   ningún despliegue.
4. Por lo tanto «convertir Nuxt → Astro + React» está mal planteado como tarea: **no hay un frontend que funcione y
   cuya paridad haya que preservar**. Lo que hay es un borrador sin compilar. El costo dominante no es Vue → React,
   es **hacer arrancar cada `api/` por primera vez**.
5. **Recomendación:** no convertir las 27. Construir una vez la base común (cascarón Astro + React con BFF y paquete
   PHP base con el núcleo), validar con **un piloto (veterinaria)** y convertir el resto **solo por demanda**
   (cuando haya cliente). Convertir todo cuesta del orden de **70–75 planes sellados**; base + piloto son **7**.
6. **Riesgo no pedido:** los 27 repos son **públicos** (`isPrivate: false` en `gh repo list`). Ver §8.

## 1. Inventario (API de GitHub + clon)

Todos: rama `main`, públicos, sin `.github/`, 1 a 3 commits (verificado en 3: clinica-dental 3, ferreteria 1, vina 3;
resto no verificado). Último push: 2026-10-18 (17 repos) o 2026-10-22 (10 repos).

| Vertical | Push | Págs. | `.vue` | LOC web | Modelos | Migr. | Rutas API | LOC PHP | Tests API (métodos) | `artisan` | Nuxt | Laravel |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|:---:|---|---|
| agencia-viajes | 10-18 | 6 | 10 | 1.475 | 17 | 18 | 25 | 8.711 | 45 | no | 4.x | ^13.37 |
| almacen | 10-18 | 12 | 14 | 2.972 | 18 | 12 | 56 | 9.184 | 40 | no | 4.x | ^13.37 |
| clinica-dental | 10-18 | 13 | 15 | 4.298 | 18 | 21 | 32 | 12.987 | 59 | no | ^4.6.2 | ^13.37 |
| clinica-salud | 10-18 | 5 | 7 | 1.447 | 14 | 16 | 10 | 8.001 | 32 | no | 4.x | ^13.37 |
| colegio | 10-18 | 9 | 11 | 2.507 | 20 | 20 | 38 | 10.202 | 45 | no | 4.x | ^13.37 |
| control-obras | 10-18 | 4 | 7 | 1.136 | 11 | 14 | 33 | 7.140 | 37 | no | ^3.15.4 | ^13.37 |
| escuela-musica | 10-18 | 12 | 14 | 2.606 | 16 | 21 | 34 | 7.932 | 37 | no | 4.x | ^13.37 |
| estudio-abogados | 10-18 | 5 | 9 | 1.124 | 17 | 21 | 34 | 7.751 | 44 | no | ^3.19.2 | ^13.37 |
| ferreteria | 10-18 | 11 | 13 | 3.701 | 19 | 14 | 68 | 11.905 | 83 | no | 4.x | ^13.37 |
| flota-vehiculos | 10-18 | 2 | 4 | 739 | 17 | 15 | 37 | 7.756 | 42 | sí | 3.13.2 | ^12.0 |
| fotografia | 10-22 | 11 | 13 | 3.688 | 17 | 12 | 48 | 11.690 | 52 | no | 4.x | ^13.37 |
| gimnasio | 10-22 | 4 | 6 | 949 | 13 | 16 | 30 | 6.728 | 69 | no | 4.x | ^13.37 |
| guarderia | 10-22 | 10 | 12 | 3.673 | 13 | 14 | 32 | 9.688 | 51 | no | 4.x | ^13.37 |
| imprenta | 10-22 | 11 | 13 | 3.090 | 13 | 15 | 34 | 8.152 | 49 | no | 4.x | ^13.37 |
| inmobiliaria | 10-22 | 4 | 6 | 1.784 | 11 | 13 | 11 | 9.409 | 57 | sí | 4.x | ^13.37 |
| notaria | 10-22 | 5 | 8 | 1.849 | 16 | 21 | 38 | 7.773 | 50 | no | 4.x | ^13.37 |
| optica | 10-22 | 14 | 16 | 3.242 | 13 | 16 | 49 | 11.435 | 63 | no | 4.x | ^13.37 |
| panaderia | 10-18 | 10 | 13 | 3.031 | 19 | 9 | 66 | 10.574 | 42 | no | 4.x | ^13.37 |
| panel-operacion-cliente | 10-18 | 5 | 9 | 583 | 7 | 8 | 8 | 3.921 | 35 | sí | 4.x | ^12.0 |
| parqueadero | 10-18 | 11 | 13 | 2.666 | 14 | 17 | 50 | 10.766 | 53 | no | 3.20.1 | ^13.37 |
| peluqueria | 10-18 | 11 | 13 | 5.160 | 16 | 20 | 52 | 11.081 | 53 | no | 4.x | ^13.37 |
| portal-autoservicio | 10-18 | 9 | 12 | 2.267 | 8 | 11 | 18 | 5.971 | 25 | no | 4.x | ^13.37 |
| portal-onboarding | 10-18 | 3 | 5 | 696 | 8 | 7 | 16 | 6.882 | 33 | sí | 4.x | ^12.0 |
| psicologia | 10-18 | 11 | 13 | 3.217 | 17 | 23 | 65 | 11.892 | 63 | no | 4.x | ^13.37 |
| restaurante | 10-18 | 4 | 6 | 1.401 | 22 | 14 | 23 | 6.969 | 55 | sí | 4.x | ^12.0 |
| veterinaria | 10-22 | 4 | 5 | 1.091 | 16 | 18 | 15 | 10.358 | 67 | no | 4.x | ^13.37 |
| vina | 10-22 | 6 | 9 | 2.852 | 10 | 6 | 35 | 6.561 | 51 | no | 4.x | ^13.37 |
| **Total** | | **212** | **276** | **63.244** | | | **957** | **241.419** | **1.332** | **5/27** | | |

Notas de la tabla: «Rutas API» cuenta líneas `Route::get|post|put|patch|delete` en `api/routes/*.php` (subestima si
hay `apiResource`). «LOC web» = `.vue` + `.ts` + `.css` dentro de `web/`. «Nuxt 4.x» = `4.6.2` o `^4.6.2` salvo
`^4.2.1` (2), `^4.3.0` (1) y `4.0.0` (1). Solo se desglosó por nombre la versión de los cuatro repos en Nuxt 3.

## 2. Similitud medida

### 2.1 Archivos idénticos (ruta + hash)

| Ámbito | Jaccard medio entre los 351 pares | Máximo | Pares con algún archivo idéntico |
|---|---:|---:|---:|
| Repo completo | 0,001 | 0,018 (panaderia ~ vina, 5 archivos) | 111 / 351 |
| `web/` | 0,008 | 0,077 (panaderia ~ vina, 3 archivos) | 92 / 351 |
| `api/` | 0,000 | 0,009 (clinica-salud ~ veterinaria, 2 archivos) | 10 / 351 |
| `deploy/` | 0,002 | 0,053 | 18 / 351 |

De los 65 nombres de archivo presentes en 10 o más repos, **ninguno** tiene una versión mayoritaria: `README.md`,
`api/composer.json`, `web/nuxt.config.ts`, `web/package.json`, `api/tests/TestCase.php`… aparecen en 27 repos con
**27 contenidos distintos**. La única excepción son archivos triviales (`web/app/app.vue`: 14 variantes, la mayor
compartida por 9; `web/tsconfig.json`: 9 variantes).

### 2.2 Estructura (solo nombres de ruta)

| Ámbito | Jaccard medio de rutas | Máx. | Mín. |
|---|---:|---:|---:|
| Repo completo | 0,170 | 0,343 | 0,083 |
| `web/` | 0,298 | 0,700 | 0,057 |
| `api/` | 0,088 | 0,249 | 0,038 |

2.261 rutas distintas en total; solo **8** existen en los 27 repos y 43 en 20 o más. El `api/` es casi todo dominio
propio (0,088).

### 2.3 Parecido del código en los archivos de nombre común

Similitud de líneas de código (sin comentarios ni espacios, `difflib` línea a línea) entre todos los pares:

| Archivo | Repos | Media | Mediana | Lectura |
|---|---:|---:|---:|---|
| `api/composer.json` | 27 | 0,79 | 0,79 | mismas dependencias, versiones con deriva |
| `api/app/Http/Middleware/ResolverTenant.php` | 23 | 0,74 | 0,80 | misma idea, casi mismo código |
| `web/package.json` | 27 | 0,69 | 0,67 | |
| `api/bootstrap/app.php` | 25 | 0,62 | 0,66 | |
| `api/app/Services/Tenancy/ContextoTenant.php` | 21 | 0,60 | 0,61 | |
| `web/nuxt.config.ts` | 27 | 0,58 | 0,59 | |
| `api/app/Models/Usuario.php` | 26 | 0,51 | 0,52 | |
| `deploy/web/Dockerfile` | 24 | 0,50 | 0,47 | |
| `web/app/middleware/auth.ts` | 18 | 0,44 | 0,31 | |
| `deploy/docker-compose.prod.yml` | 24 | 0,31 | 0,24 | |
| `web/app/composables/useSesion.ts` | 22 | 0,30 | 0,24 | mismo rol, código distinto |
| `api/app/Http/Controllers/AuthController.php` | 20 | 0,27 | 0,25 | OIDC reimplementado 20 veces |
| `web/server/api/[...ruta].ts` (proxy BFF) | 20 | 0,22 | 0,08 | |
| `web/app/layouts/default.vue` | 23 | 0,20 | 0,16 | |
| `web/app/pages/entrar.vue` | 19 | 0,16 | 0,15 | |
| `web/app/tipos/api.ts` | 19 | 0,08 | 0,08 | tipos del dominio: nada en común |

### 2.4 Agrupación

- **Núcleo común idéntico: no existe** (0 archivos de código).
- **Núcleo común conceptual** (misma función, reescrita en cada repo): tenancy por RLS de PostgreSQL
  (`FORCE ROW LEVEL SECURITY` y `set_config` en los 27), login OIDC contra Authentik con sesión de Laravel
  (`openid` en 24; `Auth::login` en 8 detectados por grep, el resto usa otras formas, no verificado una a una),
  proxy BFF en el servidor de Nuxt, `useSesion` con capacidades, layout con navegación por rol, `deploy/` (Caddy +
  Dockerfiles + compose + respaldos) y un juego de documentos `docs/00…10`. Equivale a ~8 archivos de `web/` y
  ~10 de `api/` por repo.
- **Específico de cada rubro: todo lo demás** — modelos, migraciones, servicios, políticas, páginas, tipos y textos.
  En `web/` es, en promedio, el **85–90 %** de las líneas (212 páginas y 4.742 líneas de `tipos/api.ts` escritas a
  mano, sin repetición entre repos).
- **Atípicos de estructura:** `gimnasio` (sin directorio `app/`: `web/pages`, sin `server/`), `portal-onboarding`
  (sin `server/`, sin layout), `optica` (`ssr: false`), `flota-vehiculos`, `panel-operacion-cliente`,
  `portal-onboarding` y `restaurante` (Laravel ^12 y esqueleto con `artisan`; las dos primeras autentican con token
  propio, `flota-vehiculos/api/app/Http/Middleware/AutenticarConToken.php:74`), y cuatro en Nuxt 3
  (`control-obras`, `estudio-abogados`, `parqueadero`, `flota-vehiculos`).
- **Plantilla o generador:** no identificado. El inventario ya registra 5 repos duplicados sin prefijo
  (`flota-vehiculos`, `fotografia`, `gimnasio`, `guarderia`, `imprenta`) con README idéntico al de su `hefesto-app-*`;
  no se clonaron en esta tarea (no verificado si su código también es idéntico).

## 3. Radiografía de la arquitectura común (representativo: `clinica-dental`)

| Aspecto | Hallazgo | Evidencia |
|---|---|---|
| Nuxt / Vue | Nuxt `^4.6.2`, Vue `^3.5.44`, vue-router `^5.4.0`; **solo esas tres dependencias** | `clinica-dental/web/package.json:14-18` |
| Versiones en la flota | Nuxt 4.6.2 (19 repos), otras 4.x (4), Nuxt 3 (4). npm publica hoy `nuxt` 4.6.4 y `vue` 3.5.45 (consultado con `npm view`) | §1 |
| Modo | SSR (`ssr: true`) en 24; `optica` es SPA (`ssr: false`); 2 sin declarar (no verificado el efecto) | `clinica-dental/web/nuxt.config.ts:13` |
| Caché | `cache-control: no-store` en todas las rutas; `robots: noindex` | `clinica-dental/web/nuxt.config.ts:42,56` |
| Páginas y componentes | 13 páginas (45–567 líneas; 3.498 con layout y CSS); **0 componentes**. En toda la flota: 212 páginas y solo **11 componentes** en 8 repos | `clinica-dental/web/app/pages/pacientes/[id].vue` (567 líneas) |
| Estado | Sin Pinia en ninguna (0 `defineStore`). `useState` de Nuxt (21 repos) dentro de `useSesion` | `clinica-dental/web/app/composables/useSesion.ts:14` |
| Cliente HTTP | `$fetch` (25 repos, 452 usos), `useAsyncData` (8 repos), `useFetch` (11 repos). Sin axios | `clinica-dental/web/app/pages/pacientes/index.vue:26-37` |
| Conexión con `api/` | BFF: el navegador llama a `/api/*` de Nuxt, que reenvía a `/api/v1/*` de Laravel con la cookie de sesión y `X-XSRF-TOKEN`. Sin tokens en el navegador | `clinica-dental/web/server/api/[...ruta].ts:25-41`, `clinica-dental/web/server/utils/api.ts:55-60`, `clinica-dental/web/nuxt.config.ts:22` |
| Variante del BFF | 20 repos con proxy comodín; `veterinaria`, `clinica-salud`, `inmobiliaria`, `flota-vehiculos`, `panel-operacion-cliente` con un archivo por ruta; 2 sin BFF | `veterinaria/web/server/api/` |
| Auth | OIDC Authentik en Laravel → `Auth::login` + sesión; `GET /api/v1/auth/usuario` devuelve usuario y capacidades | `clinica-dental/api/app/Http/Controllers/AuthController.php:46-92` |
| Tipos | Escritos a mano en `web/app/tipos/api.ts` (19 repos, 4.742 líneas). No se generan desde el API | `clinica-dental/web/app/tipos/api.ts:21-40` |
| UI kit | **Ninguno.** Sin Tailwind (0 menciones), sin librería de componentes. CSS propio (`main.css`, 633 líneas) más `<style>` en 155 de 276 `.vue`. Clases repetidas por convención: `.boton` (14 repos), `.aviso` (12), `.campo` (11), `.tarjeta` (8), `.vacio` (8) | `clinica-dental/web/app/assets/css/main.css` |
| Tests `web/` | **Cero** en los 27 (sin Vitest, sin Playwright, sin script `test`) | `clinica-dental/web/package.json:7-13` |
| Tests `api/` | 1.332 métodos en total (25–83 por repo): aislamiento entre tenants, RLS, permisos y unidades de dominio. 24 exigen PostgreSQL real; 2 usan sqlite `:memory:`. **Nunca ejecutados** | `clinica-dental/api/tests/Feature/Aislamiento/RowLevelSecurityTest.php` |
| Laravel / PHP | `laravel/framework ^13.37` (23) o `^12.0` (4); PHP `^8.3` (21) o `^8.4` (6); `firebase/php-jwt ^7.2` (23), `predis ^3.7` (23), `socialite` (12), `phpunit ^13.4` (14) | `clinica-dental/api/composer.json` |
| Paquetes `hefesto/*` | **Ninguno.** `hefesto/…` solo aparece como nombre del propio paquete | `clinica-dental/api/composer.json:2` |
| Esqueleto Laravel | Solo 5 tienen `artisan` y `public/index.php`; solo 2 tienen `config/app.php`. El resto asume que el esqueleto se añade al instalar | conteo en §1 |
| Rutas | Todo bajo `api/v1` en `routes/web.php` (sesión `web`, no `routes/api.php`) | `clinica-dental/api/routes/web.php:51-68` |
| Tenancy | RLS con `set_config(…, true)` por transacción | `clinica-dental/api/app/Services/Tenancy/ContextoTenant.php:51`, `clinica-dental/api/database/migrations/2026_02_10_000020_activar_row_level_security.php:165-168` |
| CI | **No hay** `.github/` en ninguno | conteo |
| Despliegue | `deploy/` con Caddy, Dockerfiles (Node 24 alpine), compose dev/prod y scripts de respaldo, todo sin construir | `clinica-dental/deploy/` |

### Estado real

- **¿Compilan?** No se sabe; nadie lo intentó. `clinica-dental/docs/10-PRUEBAS-Y-ESTADO.md:14-22`: «Esta aplicación
  no se ha ejecutado nunca… Las migraciones no se corrieron. Las pruebas no se corrieron. Las imágenes de Docker no
  se construyeron. La interfaz no se compiló». Las 27 tienen una declaración equivalente (búsqueda por patrón en
  README y `docs/`; ningún repo quedó sin coincidencia). Lo único ejecutado, según ese documento, son dos scripts de
  Python que revisan caracteres. En esta tarea tampoco se compiló nada (instrucción de no ejecutar su contenido).
- **Versiones no verificadas:** `laravel/framework ^13.37`, `phpunit ^13.4`, `firebase/php-jwt ^7.2` y
  `vue-router ^5.4.0` no se contrastaron con Packagist/npm. Como el código se escribió sin instalar nada, es posible
  que alguna restricción no resuelva.
- **¿Desplegadas?** Sin evidencia de ninguna. No hay workflows; los únicos dominios nombrados son
  `imprenta.hefesto.cl` y `onboarding.hefesto.cl` como ejemplos de configuración. No se consultó DNS ni Coolify
  (no verificado).
- **Cobertura del frontend sobre el API:** parcial. Ejemplo: `veterinaria` expone ventas de mostrador
  (`veterinaria/api/routes/web.php:175-178`) y su `web/` tiene 4 páginas, ninguna de venta.
- **Legal:** los documentos citan la Ley 19.628 (`docs/07-SEGURIDAD-Y-LEY-19628.md` en 14 repos); la norma de
  referencia de Hefesto es la 21.719. Varias verticales tratan datos de salud y de menores.

## 4. Lógica que el núcleo reemplazaría

El núcleo expone hoy a JavaScript `rutClean/rutNormalize/rutFormat/rutValidate/rutValidateStrict` e
`ivaFromNet/ivaFromGross` (`hefesto-scaffold@origin/develop:core-rs/crates/hefesto-wasm-bindings/src/chile.rs:8-68`);
el paquete `@hefesto/core-wasm` está marcado «EXPERIMENTAL… sin revisión criptográfica humana»
(`core-rs/npm/core-wasm/package.json`). `hefesto/laravel-nucleo` no existe en ese árbol (no verificado en otro repo).

| Lógica | Dónde está hoy | Verticales | Observación |
|---|---|---:|---|
| Validación de RUT con módulo 11 (producción) | `fotografia/api/app/Http/Requests/GuardarClienteRequest.php:84-108` | **1** | única validación real del dígito verificador |
| RUT validado solo por expresión regular | `clinica-dental/api/app/Http/Requests/GuardarPacienteRequest.php:39`; `clinica-salud/…/GuardarPacienteRequest.php:33`; `control-obras/…/StoreUsuarioRequest.php:37`; `optica/…/GuardarPacienteRequest.php:32`; `peluqueria/…/GuardarClientaRequest.php:26` | 5 | cinco expresiones distintas; la de `clinica-salud` trae la regla mal escrita (`'max', '20'`) |
| RUT sin validar (`string`, `max`) | `colegio/…/CatalogoController.php:160,274`; `escuela-musica/…/StoreAlumnoRequest.php:47`; `flota-vehiculos/…/ConductorController.php:38`; `notaria/…/ParteController.php:114`; `psicologia/…/PacienteController.php:88,121`; `veterinaria/…/TutorController.php:111`; `veterinaria/…/ProfesionalController.php:66` | 6 | `veterinaria` lo exige `required` y `unique` sin comprobar dígito |
| Módulo 11 duplicado en datos de prueba | `colegio/api/database/factories/AlumnoFactory.php:61`; `colegio/…/ColegioDemoSeeder.php:768`; `escuela-musica/…/AlumnoFactory.php:71` | 2 | generadores de RUT para semillas |
| RUT en `web/` | no hay validación ni formato; solo se muestra o se busca (`optica/web/app/pages/pacientes/index.vue:118`) | 0 | |
| Cálculo de IVA | **no existe** en `api/app` ni en `web/` de ninguna | 0 | la palabra aparece 5 veces en 4 repos, fuera de `app/` |
| Totales de venta (`precio × cantidad`, sin IVA) | `panaderia/…/RegistradorDeVenta.php:137`; `restaurante/…/ServicioCuentas.php:66`; `veterinaria/…/VentaController.php:130`; `peluqueria/api/app/Models/VentaItem.php:85`; `vina/…/RegistradorDeVenta.php:93`; `parqueadero/…/CalculadoraTarifa.php:108` | 6 | candidatos a `sale`/`iva` del núcleo; `panaderia` redondea a 2 decimales, el núcleo usa pesos enteros |
| Hash de contraseñas | `panel-operacion-cliente/api/app/Models/User.php:51` y seeder `:57`; `flota-vehiculos/api/app/Models/Usuario.php:45`; `guarderia/api/app/Models/Usuario.php:157` (`Hash::make('')`) | 3 | el resto delega la identidad en Authentik: no hay contraseñas locales |
| Hash de correo / RUT (índice ciego) | no existe | 0 | hay SHA-256 de tokens (`portal-autoservicio/api/app/Models/Invitacion.php:76`, `flota-vehiculos/…/AutenticarConToken.php:74`, `panel-operacion-cliente/…/AutenticarConToken.php:51`) y de documentos (`estudio-abogados/…/ReceptorDeDocumento.php:275`) |
| Cifrado | `portal-onboarding/api/app/Models/Empresa.php:55` (`encrypted`); `estudio-abogados/…/ProveedorOidcAuthentik.php:74,93` (`Crypt`) | 2 | RUT, datos clínicos y de menores se guardan **en claro** en las demás |

Lectura: el núcleo **reemplaza poco código** (1 validador, 5 expresiones, 6 sumas) pero **cubre huecos reales**:
11 verticales guardan RUT sin validar el dígito, ninguna calcula IVA y casi ninguna cifra datos sensibles.

## 5. Qué ofrece hoy el scaffold para el destino Astro + React

`~/Dev/personal/hefesto-scaffold`, `origin/develop` (`e04b8f2`, 2026-11-14):

- `presets/astro-react/archivos/frontend-astro/`: Astro `^6 || ^7`, React 19.2, Tailwind 4, **`output: 'static'`**
  (`astro.config.mjs`), pensado para sitio público SSG sobre el API headless de Filament y Cloudflare Pages.
  Componentes: `Button.tsx`, `Reveal.tsx`, `ResourceExplorer.tsx` y un `BaseLayout.astro`. Trae generación de
  cliente desde OpenAPI (`scripts/generate-api-client.mjs`) y validadores de accesibilidad, licencias y presupuesto.
  **No trae** adaptador de servidor, sesión, proxy BFF, guardia de autenticación, formularios ni tablas
  (búsqueda de `@astrojs/node`/`adapter`/`output: 'server'` sin resultados).
- `presets/inertia-react/…/consola/components/ui/`: `Boton`, `Campo`, `Marco`, `Modal`, `Tabla`, `SelectorDeTema`,
  con tests de Vitest. Es React puro y se puede reutilizar dentro de islas de Astro.

Equivalencias: las verticales no tienen componentes que traducir (11 en total); lo que tienen son clases CSS
(`.boton`, `.campo`, `.aviso`, `.tarjeta`, `.vacio`, tablas HTML). `Boton`, `Campo`, `Tabla` y `Modal` existen en el
preset Inertia; faltan `Aviso`, `Tarjeta` y `Vacio`. **El cascarón de aplicación autenticada en Astro no existe y
hay que construirlo.**

Advertencia de encaje: estas aplicaciones son paneles internos, autenticados, `noindex` y `no-store`. Astro aporta
poco ahí (su ventaja es contenido estático); cada página será una carcasa `.astro` con una isla React que ocupa toda
la pantalla, sobre Astro en modo servidor con adaptador Node para conservar el BFF. Es viable y cumple la decisión
del 2026-11-14, pero conviene saber que se usa Astro como servidor de una SPA por rutas.

## 6. Diseño de la conversión: opciones y costo

Unidad de costo: plan sellado de 6 tareas o menos. Supuestos, válidos para las tres opciones:

- **Arranque del `api/`** (esqueleto Laravel, `composer.lock`, migraciones y tests en verde sobre PostgreSQL):
  1 plan por vertical como mínimo. Es la partida más incierta: 241.000 líneas que nunca se ejecutaron. Puede ser 2.
- **Páginas:** a razón de 2–3 páginas por tarea, 1 plan para las 13 verticales con 6 páginas o menos y 2 planes para
  las 14 restantes: **41 planes**.
- El API «no cambia» solo sobre el papel: como nunca corrió, el contrato hay que **fijarlo primero** (tests de
  contrato sobre el JSON real) antes de escribir React contra él.

### (a) Base común una vez + portar las 27 sobre ella

- **Se reutiliza:** el diseño (BFF, sesión por cookie, capacidades), los textos y la maquetación HTML de cada
  página, las clases CSS como referencia visual, los 1.332 tests de API y los documentos.
- **Se reescribe:** el 100 % del código de `web/`. Común (10–15 %, se escribe **una vez**): proxy BFF, sesión,
  guardia, layout, kit de UI. Específico (85–90 %, **a mano por vertical**): las 212 páginas y los tipos (que pasan
  a generarse desde el API).
- **Costo:** base web 3 + base PHP 2 + arranque de API 27 + páginas 41 = **~73 planes** (hasta ~100 si el arranque
  del API cuesta 2 por vertical).
- **Riesgos:** la base se diseña con un solo caso y luego no calza con los atípicos (auth por token, BFF por ruta);
  deriva de 27 repos que dependen de una base versionada.

### (b) Conversión repo por repo, sin base compartida

- Cada repo vuelve a escribir cascarón, BFF, sesión y kit: +1 plan por vertical respecto de (a) y sin ahorro de base.
- **Costo:** 27 × (1 cascarón + 1 API + ~1,5 páginas) = **~95 planes**, y reproduce en React la duplicación actual.
- **Solo tiene sentido** para una vertical suelta que se necesite ya, antes de que exista la base.

### (c) Consolidar en una sola aplicación multi-rubro

- **No aplica como «configuración por vertical».** Los datos lo descartan: similitud de rutas en `api/` de 0,088,
  2.261 rutas distintas, tipos con 0,08 de parecido. No son 27 repos casi iguales; son 27 dominios distintos. La
  deuda no es producto duplicado sino **infraestructura duplicada** (OIDC, tenancy, BFF, despliegue, 27 veces).
- **Variante viable:** monorepo con una plataforma (paquete PHP base + cascarón Astro + un solo CI y despliegue) y
  un módulo por rubro. Ahorra operación (1 CI, 1 pipeline, 1 actualización de dependencias en vez de 27), no
  ahorra el portado del dominio.
- **Costo:** plataforma 5–6 + módulos ~2,5 cada uno = **~70 planes**. Riesgo: tenancy y RLS compartidos entre
  rubros con datos de salud y de menores obligan a una revisión de aislamiento más exigente; un fallo afecta a todos.

### Verificación de paridad (común a las tres)

No hay paridad que medir contra el Nuxt actual, porque nunca corrió. La verificación es contra el **contrato**:

1. Tests de contrato del API por vertical (forma del JSON de cada endpoint que consume el frontend), escritos al
   hacer arrancar el `api/` y congelados antes de tocar React.
2. Tipos TypeScript generados desde el API; `tsc --noEmit` falla si una pantalla usa un campo inexistente.
3. E2E con Playwright por flujo: ingreso, listado, alta, y el flujo de permisos (un rol sin capacidad no ve ni
   ejecuta la acción). Incluye accesibilidad WCAG 2.2 AA.
4. Vectores del núcleo: los mismos casos de RUT e IVA en PHP y en Wasm, con resultado idéntico.
5. Los tests de aislamiento entre tenants ya escritos, por fin ejecutados contra PostgreSQL real.

## 7. Recomendación y piloto

**Recomendación: opción (a) acotada.** Construir la base, validar con un piloto y convertir por demanda. No lanzar
la conversión de las 27: son 70–75 planes para un catálogo sin usuarios ni despliegues. Mientras tanto, dejar las
otras 26 congeladas y **privadas**. Decidir entre repos separados y monorepo (c) **después** del piloto, con el costo
real de arranque medido.

**Piloto: `hefesto-app-veterinaria`.**

- Frontend más chico con dominio completo: 4 páginas, 1.091 líneas de `web/`, 15 rutas de API.
- Mejor red de seguridad relativa: 67 tests de API.
- Ejercita el núcleo de verdad: RUT obligatorio y único sin validar dígito
  (`veterinaria/api/app/Http/Controllers/TutorController.php:111`) y venta de mostrador con totales
  (`veterinaria/api/app/Http/Controllers/Mostrador/VentaController.php:130`), que además no tiene pantalla.
- Es representativa del caso malo: no tiene `artisan` (como 22 de 27) y su BFF es por ruta, así que mide el costo
  real y no el mejor caso. Si se prefiere el arranque más rápido, la alternativa es `restaurante` (tiene esqueleto,
  4 páginas, totales de cuenta), pero es Laravel 12 y no usa RUT.
- Sin datos de salud humana ni de menores: menor exposición legal para un primer despliegue.

**Secuencia del piloto (7 planes):**

| Plan | Entrega | Verificación |
|---|---|---|
| 1. Arranque del API de veterinaria | Esqueleto Laravel, `composer.lock`, migraciones aplicadas en PostgreSQL, los 67 tests ejecutados (verdes o con fallos catalogados), PHPStan nivel 8 | `php artisan migrate`, suite completa, `phpstan analyse` |
| 2. Contrato y núcleo en el API | Tests de contrato de los endpoints que usa el frontend; regla de RUT y totales de venta desde el núcleo (o validador provisional con los mismos vectores si `hefesto/laravel-nucleo` aún no está) | tests de contrato + vectores RUT/IVA |
| 3. Cascarón Astro + React | Astro en modo servidor con adaptador Node, proxy BFF con cookie y XSRF, sesión, guardia, layout | e2e de ingreso contra el API real |
| 4. Kit de UI | `Boton`, `Campo`, `Tabla`, `Modal` tomados del preset Inertia más `Aviso`, `Tarjeta`, `Vacio`; claro y oscuro | Vitest + revisión de accesibilidad |
| 5. Tipos y cliente | Tipos generados desde el API, cliente tipado, `tsc --noEmit` en CI | compilación |
| 6. Páginas de veterinaria | agenda, tutores, ficha de mascota e ingreso, más la pantalla de venta que falta | Playwright por flujo y por rol |
| 7. Cierre | CI en el Xeon, imagen, retiro de `web/` Nuxt, plantilla del proceso para la siguiente vertical | pipeline verde |

**Qué entrega el primer plan:** el `api/` de veterinaria arrancando por primera vez, con el resultado real de sus 67
tests y la lista de lo que hubo que corregir para que resolviera `composer install`. Ese número (¿1 plan o 3?) es el
dato que hoy falta para dimensionar las otras 26, y es independiente del framework de frontend.

## 8. Riesgos señalados sin que se pidieran

- **Los 27 repos son públicos.** Exponen el diseño de tenancy, de permisos y de despliegue de aplicaciones para
  salud, colegios y guarderías. No se abrieron `.env` ni se buscaron secretos en esta tarea (no verificado); conviene
  pasarlos a privados y correr un escáner de secretos sobre el historial.
- **Datos sensibles en claro:** solo 2 verticales usan cifrado; fichas clínicas, datos de menores y RUT no pasan por
  ningún cast cifrado. Con la Ley 21.719 eso debe resolverse antes de cualquier dato real.
- **Dependencias sin fijar:** sin lockfiles, cualquier instalación resuelve versiones distintas cada vez.
- **Tests que afirman seguridad sin haber corrido:** los de aislamiento y RLS son la garantía central del diseño y
  no se han ejecutado nunca.

## 9. Límites de este análisis

- No se ejecutó, instaló ni compiló nada de los repos.
- Se leyó en detalle `clinica-dental` y partes de `veterinaria` y `fotografia`; el resto se midió con scripts y
  búsquedas por patrón. Los conteos por `grep` pueden omitir variantes de nombre.
- No verificado: existencia en Packagist/npm de las versiones declaradas (salvo `nuxt` y `vue`), número de commits
  de 24 repos, estado de DNS o de despliegues, contenido de los 5 repos duplicados sin prefijo, y la existencia de
  `hefesto/laravel-nucleo` fuera del scaffold.
- Las estimaciones en planes son órdenes de magnitud; el piloto es lo que las convierte en medida.
