Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a23fa4-116a-7643-b4ad-e5ccf87f102c
--------
user
Eres revisor de dependencias, en SOLO LECTURA: no edites archivos, no hagas commits ni push, no uses red ni composer update, no leas .env, auth.json ni credenciales.

Repo calify-fit-api (Laravel 13, Hefesto). El commit 2ea10e6 (sobre 6cd6672) sube laravel/framework de 13.42.0 a 13.45.0 para cerrar 14 avisos de composer audit. Solo debe cambiar composer.json y composer.lock.

Usa 'git diff 6cd6672 2ea10e6 --stat' y 'git diff 6cd6672 2ea10e6 -- composer.json composer.lock'. Comprueba:
(1) que solo cambian composer.json y composer.lock;
(2) que composer.json solo cambia laravel/framework de ^13.0 a ^13.45;
(3) que ningún paquete cambia de versión mayor;
(4) que el único paquete nuevo es symfony/polyfill-deepclone (lo pide symfony/http-foundation 8.2) y el único quitado symfony/polyfill-uuid; cualquier otro alta o baja es un hallazgo;
(5) que ningún paquete de primer nivel de composer.json distinto de laravel/framework (filament, livewire, spatie, hefesto/*, sentry, octane, etc.) cambia de versión;
(6) que las fuentes (source/dist url) de los paquetes que cambian siguen siendo github/packagist oficiales.

Lista los paquetes que cambian (antes -> después). Responde en español con hallazgos numerados o 'Sin hallazgos'. La ÚLTIMA línea debe ser exactamente 'VEREDICTO: APROBADO' o 'VEREDICTO: CAMBIOS'.
codex
Haré una revisión estrictamente de solo lectura: primero cargaré las reglas aplicables y después compararé exactamente ambos commits, incluyendo el diff de Composer y las fuentes `source/dist`. No leeré secretos ni ejecutaré operaciones de red o actualización.
exec
/bin/bash -lc "sed -n '1,240p' .ai/rules/index.md && printf '\\n--- MATCHING RULE FILES ---\\n' && rg --files .ai/rules | sort" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 0ms:
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Support/Csp/**, app/Http/Middleware/CabecerasDeEndurecimiento.php, app/Http/Middleware/NoncePorPeticion.php, config/csp.php | .ai/rules/cabeceras-y-csp.md |
| composer.json | .ai/rules/composer.md |
| config/**, .env.example, app/Services/**, app/Console/Commands/** | .ai/rules/configuracion.md |
| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
| config/octane.php, app/Providers/**, app/Services/**, app/Jobs/** | .ai/rules/octane.md |
| app/Policies/**, app/Models/** | .ai/rules/policies.md |
| bootstrap/app.php, config/proxies.php, app/Providers/AppServiceProvider.php, routes/** | .ai/rules/proxies-y-limites-por-ip.md |
| .ai/rules/**, boost.json, CLAUDE.md, AGENTS.md | .ai/rules/reglas-y-boost.md |
| routes/sitio.php, app/Http/Controllers/Sitio/**, app/Support/Sitio/**, resources/views/sitio/**, resources/views/components/sitio/**, resources/css/sitio.css, tools/paletas-de-entidad.php | .ai/rules/sitio-publico.md |
| tests/**, e2e/** | .ai/rules/tests.md |
| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |

--- MATCHING RULE FILES ---
.ai/rules/cabeceras-y-csp.md
.ai/rules/composer.md
.ai/rules/configuracion.md
.ai/rules/frontend-y-assets.md
.ai/rules/index.md
.ai/rules/middleware-del-panel.md
.ai/rules/octane.md
.ai/rules/policies.md
.ai/rules/proxies-y-limites-por-ip.md
.ai/rules/reglas-y-boost.md
.ai/rules/sitio-publico.md
.ai/rules/tests.md
.ai/rules/widgets-del-panel.md

exec
/bin/bash -lc "sed -n '1,240p' .ai/rules/composer.md && printf '\\n--- RULE SEARCH ---\\n' && rg -ni 'composer|dependenc|audit|package|lock' .ai/rules" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 0ms:
---
paths:
  - 'composer.json'
---

# Dependencias: el caret en 0.x no cruza el minor

`^0.17` significa `>=0.17 <0.18` y `^0.1` significa `>=0.1 <0.2`. En las versiones 0.x
el caret **no cruza el minor**, así que publicar 0.18.0 de un paquete propio no llega a
ningún consumidor con `composer update`: no falla, simplemente no actualiza. Eso da la
falsa sensación de que un arreglo de seguridad ya se propagó porque «el composer update
pasó sin error».

Casos vivos del ecosistema (verificado 2026-09-05):

- `hefesto/laravel-ui` en `^0.17` en los 8 consumidores.
- `hefesto/laravel-candados` en `^0.1` (require-dev) en 8 sistemas + este
  scaffold: el arreglo de `GuardaDeCredencialesDePlantilla` (0.2.x) no lo recibía nadie.

**En cada salto minor de un paquete 0.x hay que editar a mano el constraint del
`composer.json` de cada consumidor antes del `composer update`.** Cuando un paquete se
estabiliza, llevarlo a 1.x elimina el problema.

Al publicar un paquete propio: no tagues con el `CHANGELOG` sin publicar, o el `vendor/`
de quien lo instale dirá «Sin publicar».

--- RULE SEARCH ---
.ai/rules/composer.md:3:  - 'composer.json'
.ai/rules/composer.md:6:# Dependencias: el caret en 0.x no cruza el minor
.ai/rules/composer.md:10:ningún consumidor con `composer update`: no falla, simplemente no actualiza. Eso da la
.ai/rules/composer.md:11:falsa sensación de que un arreglo de seguridad ya se propagó porque «el composer update
.ai/rules/composer.md:21:`composer.json` de cada consumidor antes del `composer update`.** Cuando un paquete se
.ai/rules/index.md:8:| composer.json | .ai/rules/composer.md |
.ai/rules/index.md:10:| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
.ai/rules/frontend-y-assets.md:3:  - 'package.json'
.ai/rules/middleware-del-panel.md:46:escrito en el docblock de la clase. No la reintroduzcas. Candado: `VidaDeSesionTest`.

codex
Las reglas aplicables a `composer.json` no añaden restricciones que cambien el alcance; la revisión queda limitada a los dos archivos indicados. Ahora compararé los commits y extraeré el inventario de cambios del lockfile.
exec
/bin/bash -lc 'git diff 6cd6672 2ea10e6 --stat && git diff 6cd6672 2ea10e6 -- composer.json composer.lock' in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 0ms:
 composer.json |   2 +-
 composer.lock | 637 ++++++++++++++++++++++++++++++++--------------------------
 2 files changed, 352 insertions(+), 287 deletions(-)
diff --git a/composer.json b/composer.json
index 76c9ad0..6185310 100644
--- a/composer.json
+++ b/composer.json
@@ -19,7 +19,7 @@
         "filament/filament": "^5.12.2",
         "hefesto/laravel-shared": "^0.1",
         "hefesto/laravel-ui": "^0.1",
-        "laravel/framework": "^13.0",
+        "laravel/framework": "^13.45",
         "laravel/octane": "^2.15",
         "laravel/pennant": "^1.26",
         "laravel/sanctum": "^4.4",
diff --git a/composer.lock b/composer.lock
index 5445d66..435027a 100644
--- a/composer.lock
+++ b/composer.lock
@@ -4,7 +4,7 @@
         "Read more about it at https://getcomposer.org/doc/01-basic-usage.md#installing-dependencies",
         "This file is @generated automatically"
     ],
-    "content-hash": "6e90eb95b68aa4a93b6abc768d118433",
+    "content-hash": "d3d98b8f3dd6f6f248f0d3856f454fd4",
     "packages": [
         {
             "name": "anourvalar/eloquent-serialize",
@@ -2476,22 +2476,22 @@
         },
         {
             "name": "guzzlehttp/guzzle",
-            "version": "8.5.0",
+            "version": "8.6.2",
             "source": {
                 "type": "git",
                 "url": "https://github.com/guzzle/guzzle.git",
-                "reference": "f8aca40edffeae0ec508b92f4594766083c6e203"
+                "reference": "d55f64afcb060d98a911f6c078e87059092f2aea"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/guzzle/guzzle/zipball/f8aca40edffeae0ec508b92f4594766083c6e203",
-                "reference": "f8aca40edffeae0ec508b92f4594766083c6e203",
+                "url": "https://api.github.com/repos/guzzle/guzzle/zipball/d55f64afcb060d98a911f6c078e87059092f2aea",
+                "reference": "d55f64afcb060d98a911f6c078e87059092f2aea",
                 "shasum": ""
             },
             "require": {
                 "ext-json": "*",
-                "guzzlehttp/promises": "^3.1",
-                "guzzlehttp/psr7": "^3.4",
+                "guzzlehttp/promises": "^3.2",
+                "guzzlehttp/psr7": "^3.6",
                 "php": "^7.4 || ^8.0",
                 "psr/http-client": "^1.0",
                 "psr/http-factory": "^1.0",
@@ -2583,7 +2583,7 @@
             ],
             "support": {
                 "issues": "https://github.com/guzzle/guzzle/issues",
-                "source": "https://github.com/guzzle/guzzle/tree/8.5.0"
+                "source": "https://github.com/guzzle/guzzle/tree/8.6.2"
             },
             "funding": [
                 {
@@ -2599,20 +2599,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-13T03:12:32+00:00"
+            "time": "2026-12-01T23:28:28+00:00"
         },
         {
             "name": "guzzlehttp/promises",
-            "version": "3.1.0",
+            "version": "3.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/guzzle/promises.git",
-                "reference": "094d0ec418eb3b1411ea271a180ec95cae6ae933"
+                "reference": "a201cc78db93065f891278f86eaeaa1c97c5a158"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/guzzle/promises/zipball/094d0ec418eb3b1411ea271a180ec95cae6ae933",
-                "reference": "094d0ec418eb3b1411ea271a180ec95cae6ae933",
+                "url": "https://api.github.com/repos/guzzle/promises/zipball/a201cc78db93065f891278f86eaeaa1c97c5a158",
+                "reference": "a201cc78db93065f891278f86eaeaa1c97c5a158",
                 "shasum": ""
             },
             "require": {
@@ -2667,7 +2667,7 @@
             ],
             "support": {
                 "issues": "https://github.com/guzzle/promises/issues",
-                "source": "https://github.com/guzzle/promises/tree/3.1.0"
+                "source": "https://github.com/guzzle/promises/tree/3.2.0"
             },
             "funding": [
                 {
@@ -2683,20 +2683,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-18T12:48:16+00:00"
+            "time": "2026-11-21T03:48:02+00:00"
         },
         {
             "name": "guzzlehttp/psr7",
-            "version": "3.4.0",
+            "version": "3.6.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/guzzle/psr7.git",
-                "reference": "180bd6fcebd1dc289cbec5c576135f4b6f576e02"
+                "reference": "1fa0f8319c046b7dec80030460254283d851388e"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/guzzle/psr7/zipball/180bd6fcebd1dc289cbec5c576135f4b6f576e02",
-                "reference": "180bd6fcebd1dc289cbec5c576135f4b6f576e02",
+                "url": "https://api.github.com/repos/guzzle/psr7/zipball/1fa0f8319c046b7dec80030460254283d851388e",
+                "reference": "1fa0f8319c046b7dec80030460254283d851388e",
                 "shasum": ""
             },
             "require": {
@@ -2719,6 +2719,7 @@
                 "phpunit/phpunit": "^9.6.34"
             },
             "suggest": {
+                "ext-intl": "Convert internationalized hosts with Idna",
                 "laminas/laminas-httphandlerrunner": "Emit PSR-7 responses"
             },
             "type": "library",
@@ -2787,7 +2788,7 @@
             ],
             "support": {
                 "issues": "https://github.com/guzzle/psr7/issues",
-                "source": "https://github.com/guzzle/psr7/tree/3.4.0"
+                "source": "https://github.com/guzzle/psr7/tree/3.6.0"
             },
             "funding": [
                 {
@@ -2803,7 +2804,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-13T03:03:24+00:00"
+            "time": "2026-11-22T00:00:35+00:00"
         },
         {
             "name": "guzzlehttp/uri-template",
@@ -3286,16 +3287,16 @@
         },
         {
             "name": "laravel/framework",
-            "version": "v13.42.0",
+            "version": "v13.45.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/laravel/framework.git",
-                "reference": "f5c01f6b63803f16f38ebb31622c4fea412bd022"
+                "reference": "d511e1f6376ba37d2de4bd30cefc4acbd1b800ea"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/laravel/framework/zipball/f5c01f6b63803f16f38ebb31622c4fea412bd022",
-                "reference": "f5c01f6b63803f16f38ebb31622c4fea412bd022",
+                "url": "https://api.github.com/repos/laravel/framework/zipball/d511e1f6376ba37d2de4bd30cefc4acbd1b800ea",
+                "reference": "d511e1f6376ba37d2de4bd30cefc4acbd1b800ea",
                 "shasum": ""
             },
             "require": {
@@ -3350,6 +3351,7 @@
                 "voku/portable-ascii": "^2.0.2"
             },
             "conflict": {
+                "laravel/horizon": "<5.47.0",
                 "tightenco/collect": "<5.5.33"
             },
             "provide": {
@@ -3403,7 +3405,7 @@
                 "ext-gmp": "*",
                 "fakerphp/faker": "^1.24",
                 "intervention/image": "^4.2",
-                "jasonmccreary/double": "^1.1",
+                "jasonmccreary/double": "^1.2.1",
                 "laravel/pint": "^1.18",
                 "league/flysystem-aws-s3-v3": "^3.25.1",
                 "league/flysystem-ftp": "^3.25.1",
@@ -3514,7 +3516,7 @@
                 "issues": "https://github.com/laravel/framework/issues",
                 "source": "https://github.com/laravel/framework"
             },
-            "time": "2026-11-10T15:54:30+00:00"
+            "time": "2026-12-01T17:10:21+00:00"
         },
         {
             "name": "laravel/octane",
@@ -3936,16 +3938,16 @@
         },
         {
             "name": "league/commonmark",
-            "version": "2.10.7",
+            "version": "2.10.11",
             "source": {
                 "type": "git",
                 "url": "https://github.com/thephpleague/commonmark.git",
-                "reference": "8eb53e906fd60c67038d22f1f1cab420ed58b8be"
+                "reference": "6b3e51fc89ef73ae5f0178ebe4e426492c230c07"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/thephpleague/commonmark/zipball/8eb53e906fd60c67038d22f1f1cab420ed58b8be",
-                "reference": "8eb53e906fd60c67038d22f1f1cab420ed58b8be",
+                "url": "https://api.github.com/repos/thephpleague/commonmark/zipball/6b3e51fc89ef73ae5f0178ebe4e426492c230c07",
+                "reference": "6b3e51fc89ef73ae5f0178ebe4e426492c230c07",
                 "shasum": ""
             },
             "require": {
@@ -4039,7 +4041,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-31T13:35:37+00:00"
+            "time": "2026-12-01T12:13:14+00:00"
         },
         {
             "name": "league/config",
@@ -4875,16 +4877,16 @@
         },
         {
             "name": "monolog/monolog",
-            "version": "3.12.1",
+            "version": "3.13.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/Seldaek/monolog.git",
-                "reference": "d7059e4c691d05ea1222b5124bed0f961be46e15"
+                "reference": "1f5f55bb4a9a230ff6d8a4ceccea31d10b0142ac"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/Seldaek/monolog/zipball/d7059e4c691d05ea1222b5124bed0f961be46e15",
-                "reference": "d7059e4c691d05ea1222b5124bed0f961be46e15",
+                "url": "https://api.github.com/repos/Seldaek/monolog/zipball/1f5f55bb4a9a230ff6d8a4ceccea31d10b0142ac",
+                "reference": "1f5f55bb4a9a230ff6d8a4ceccea31d10b0142ac",
                 "shasum": ""
             },
             "require": {
@@ -4964,7 +4966,7 @@
             ],
             "support": {
                 "issues": "https://github.com/Seldaek/monolog/issues",
-                "source": "https://github.com/Seldaek/monolog/tree/3.12.1"
+                "source": "https://github.com/Seldaek/monolog/tree/3.13.0"
             },
             "funding": [
                 {
@@ -4976,7 +4978,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-09-29T19:21:12+00:00"
+            "time": "2026-11-16T10:43:05+00:00"
         },
         {
             "name": "mtdowling/jmespath.php",
@@ -5046,16 +5048,16 @@
         },
         {
             "name": "nesbot/carbon",
-            "version": "3.15.1",
+            "version": "3.15.2",
             "source": {
                 "type": "git",
                 "url": "https://github.com/CarbonPHP/carbon.git",
-                "reference": "ce0e5636fae7d1e99856eb70cae4c719a284aa08"
+                "reference": "43b160763c066ffa86450b215fde6253e5c866b1"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/CarbonPHP/carbon/zipball/ce0e5636fae7d1e99856eb70cae4c719a284aa08",
-                "reference": "ce0e5636fae7d1e99856eb70cae4c719a284aa08",
+                "url": "https://api.github.com/repos/CarbonPHP/carbon/zipball/43b160763c066ffa86450b215fde6253e5c866b1",
+                "reference": "43b160763c066ffa86450b215fde6253e5c866b1",
                 "shasum": ""
             },
             "require": {
@@ -5074,13 +5076,13 @@
             "require-dev": {
                 "doctrine/dbal": "^3.6.3 || ^4.0",
                 "doctrine/orm": "^2.15.2 || ^3.0",
-                "friendsofphp/php-cs-fixer": "^v3.87.1",
-                "kylekatarnls/multi-tester": "^2.5.3",
-                "phpmd/phpmd": "^3.0@dev",
+                "friendsofphp/php-cs-fixer": "^3.95.32",
+                "kylekatarnls/multi-tester": "^2.6.1",
+                "phpmd/phpmd": "^3.0.0",
                 "phpstan/extension-installer": "^1.4.3",
-                "phpstan/phpstan": "^2.1.22",
-                "phpunit/phpunit": "^10.5.53",
-                "squizlabs/php_codesniffer": "^3.13.4 || ^4.0.0"
+                "phpstan/phpstan": "^2.3.7",
+                "phpunit/phpunit": "^10.5.67",
+                "squizlabs/php_codesniffer": "^4.0.4"
             },
             "bin": [
                 "bin/carbon"
@@ -5148,7 +5150,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-25T14:32:48+00:00"
+            "time": "2026-12-02T10:25:43+00:00"
         },
         {
             "name": "nette/php-generator",
@@ -6762,16 +6764,16 @@
         },
         {
             "name": "ramsey/uuid",
-            "version": "4.9.4",
+            "version": "4.10.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/ramsey/uuid.git",
-                "reference": "75d73f48d02797c2c285a7e9f348fadc0102ffe2"
+                "reference": "f9aa3efc8015fcbc013d84d699583b268ccb593a"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/ramsey/uuid/zipball/75d73f48d02797c2c285a7e9f348fadc0102ffe2",
-                "reference": "75d73f48d02797c2c285a7e9f348fadc0102ffe2",
+                "url": "https://api.github.com/repos/ramsey/uuid/zipball/f9aa3efc8015fcbc013d84d699583b268ccb593a",
+                "reference": "f9aa3efc8015fcbc013d84d699583b268ccb593a",
                 "shasum": ""
             },
             "require": {
@@ -6783,23 +6785,22 @@
                 "rhumsaa/uuid": "self.version"
             },
             "require-dev": {
-                "captainhook/captainhook": "^5.25",
-                "captainhook/plugin-composer": "^5.3",
-                "dealerdirect/phpcodesniffer-composer-installer": "^1.0",
-                "ergebnis/composer-normalize": "^2.47",
-                "mockery/mockery": "^1.6",
-                "paragonie/random-lib": "^2",
-                "php-mock/php-mock": "^2.6",
-                "php-mock/php-mock-mockery": "^1.5",
+                "captainhook/captainhook": "^5.29.3",
+                "captainhook/plugin-composer": "^5.3.3",
+                "dealerdirect/phpcodesniffer-composer-installer": "^1.2.1",
+                "mockery/mockery": "^1.6.15",
+                "paragonie/random-lib": "^2.0.3",
+                "php-mock/php-mock": "^2.7.0",
+                "php-mock/php-mock-mockery": "^1.5.0",
                 "php-parallel-lint/php-parallel-lint": "^1.4.0",
                 "phpbench/phpbench": "^1.2.14",
-                "phpstan/extension-installer": "^1.4",
-                "phpstan/phpstan": "^2.1",
-                "phpstan/phpstan-mockery": "^2.0",
-                "phpstan/phpstan-phpunit": "^2.0",
-                "phpunit/phpunit": "^9.6",
-                "slevomat/coding-standard": "^8.18",
-                "squizlabs/php_codesniffer": "^3.13"
+                "phpstan/extension-installer": "^1.4.3",
+                "phpstan/phpstan": "^2.3.5",
+                "phpstan/phpstan-mockery": "^2.0.0",
+                "phpstan/phpstan-phpunit": "^2.1.2",
+                "phpunit/phpunit": "^9.6.39",
+                "slevomat/coding-standard": "^8.31.3",
+                "squizlabs/php_codesniffer": "^4.0.4"
             },
             "suggest": {
                 "ext-bcmath": "Enables faster math with arbitrary-precision integers using BCMath.",
@@ -6834,9 +6835,9 @@
             ],
             "support": {
                 "issues": "https://github.com/ramsey/uuid/issues",
-                "source": "https://github.com/ramsey/uuid/tree/4.9.4"
+                "source": "https://github.com/ramsey/uuid/tree/4.10.0"
             },
-            "time": "2026-09-16T11:39:30+00:00"
+            "time": "2026-11-14T23:23:20+00:00"
         },
         {
             "name": "roave/better-reflection",
@@ -8457,16 +8458,16 @@
         },
         {
             "name": "symfony/clock",
-            "version": "v8.1.9",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/clock.git",
-                "reference": "945ea3b64d6da9c1c2c354fe5c07b27455df6442"
+                "reference": "7e6b34563da2870b8041066a12f21e2f69101458"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/clock/zipball/945ea3b64d6da9c1c2c354fe5c07b27455df6442",
-                "reference": "945ea3b64d6da9c1c2c354fe5c07b27455df6442",
+                "url": "https://api.github.com/repos/symfony/clock/zipball/7e6b34563da2870b8041066a12f21e2f69101458",
+                "reference": "7e6b34563da2870b8041066a12f21e2f69101458",
                 "shasum": ""
             },
             "require": {
@@ -8510,7 +8511,7 @@
                 "time"
             ],
             "support": {
-                "source": "https://github.com/symfony/clock/tree/v8.1.9"
+                "source": "https://github.com/symfony/clock/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -8530,20 +8531,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-12T14:32:04+00:00"
+            "time": "2026-10-12T14:32:11+00:00"
         },
         {
             "name": "symfony/console",
-            "version": "v8.1.12",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/console.git",
-                "reference": "20d14376137e111569de1f62ba4274731a9c9345"
+                "reference": "ea1860277087a43c75a02591d71a5a217682f494"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/console/zipball/20d14376137e111569de1f62ba4274731a9c9345",
-                "reference": "20d14376137e111569de1f62ba4274731a9c9345",
+                "url": "https://api.github.com/repos/symfony/console/zipball/ea1860277087a43c75a02591d71a5a217682f494",
+                "reference": "ea1860277087a43c75a02591d71a5a217682f494",
                 "shasum": ""
             },
             "require": {
@@ -8555,7 +8556,7 @@
                 "symfony/string": "^7.4.6|^8.0.6"
             },
             "conflict": {
-                "symfony/dependency-injection": "<8.1",
+                "symfony/dependency-injection": "<8.2",
                 "symfony/event-dispatcher": "<8.1"
             },
             "provide": {
@@ -8564,7 +8565,7 @@
             "require-dev": {
                 "psr/log": "^1|^2|^3",
                 "symfony/config": "^7.4|^8.0",
-                "symfony/dependency-injection": "^8.1",
+                "symfony/dependency-injection": "^8.2",
                 "symfony/event-dispatcher": "^8.1",
                 "symfony/filesystem": "^7.4|^8.0",
                 "symfony/http-foundation": "^7.4|^8.0",
@@ -8610,7 +8611,7 @@
                 "terminal"
             ],
             "support": {
-                "source": "https://github.com/symfony/console/tree/v8.1.12"
+                "source": "https://github.com/symfony/console/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -8630,11 +8631,11 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-24T15:59:55+00:00"
+            "time": "2026-11-24T16:01:15+00:00"
         },
         {
             "name": "symfony/css-selector",
-            "version": "v8.1.10",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/css-selector.git",
@@ -8679,7 +8680,7 @@
             "description": "Converts CSS selectors to XPath expressions",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/css-selector/tree/v8.1.10"
+                "source": "https://github.com/symfony/css-selector/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -8774,23 +8775,23 @@
         },
         {
             "name": "symfony/error-handler",
-            "version": "v8.1.10",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/error-handler.git",
-                "reference": "84c6d73f990ae22dbd45625c056d7ff99ca6810d"
+                "reference": "ea571e24449e210a6b1f0d292f8374c95f63731f"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/error-handler/zipball/84c6d73f990ae22dbd45625c056d7ff99ca6810d",
-                "reference": "84c6d73f990ae22dbd45625c056d7ff99ca6810d",
+                "url": "https://api.github.com/repos/symfony/error-handler/zipball/ea571e24449e210a6b1f0d292f8374c95f63731f",
+                "reference": "ea571e24449e210a6b1f0d292f8374c95f63731f",
                 "shasum": ""
             },
             "require": {
                 "php": ">=8.4.1",
                 "psr/log": "^1|^2|^3",
                 "symfony/polyfill-php85": "^1.32",
-                "symfony/var-dumper": "^7.4|^8.0"
+                "symfony/var-dumper": "^8.1"
             },
             "conflict": {
                 "symfony/deprecation-contracts": "<2.5"
@@ -8831,7 +8832,7 @@
             "description": "Provides tools to manage errors and ease debugging PHP code",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/error-handler/tree/v8.1.10"
+                "source": "https://github.com/symfony/error-handler/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -8851,28 +8852,29 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-25T14:40:25+00:00"
+            "time": "2026-11-27T14:48:42+00:00"
         },
         {
             "name": "symfony/event-dispatcher",
-            "version": "v8.1.5",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/event-dispatcher.git",
-                "reference": "7458da64220376b2e0dc2d8451bf43382c1ad297"
+                "reference": "b18c4241475a44e262ceee9066eac8927324a64c"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/event-dispatcher/zipball/7458da64220376b2e0dc2d8451bf43382c1ad297",
-                "reference": "7458da64220376b2e0dc2d8451bf43382c1ad297",
+                "url": "https://api.github.com/repos/symfony/event-dispatcher/zipball/b18c4241475a44e262ceee9066eac8927324a64c",
+                "reference": "b18c4241475a44e262ceee9066eac8927324a64c",
                 "shasum": ""
             },
             "require": {
                 "php": ">=8.4.1",
                 "symfony/deprecation-contracts": "^2.5|^3",
-                "symfony/event-dispatcher-contracts": "^2.5|^3"
+                "symfony/event-dispatcher-contracts": "^3.8.1"
             },
             "conflict": {
+                "symfony/dependency-injection": "<8.2",
                 "symfony/security-http": "<7.4",
                 "symfony/service-contracts": "<2.5"
             },
@@ -8883,13 +8885,14 @@
             "require-dev": {
                 "psr/log": "^1|^2|^3",
                 "symfony/config": "^7.4|^8.0",
-                "symfony/dependency-injection": "^7.4|^8.0",
+                "symfony/dependency-injection": "^8.2",
                 "symfony/error-handler": "^7.4|^8.0",
                 "symfony/expression-language": "^7.4|^8.0",
                 "symfony/framework-bundle": "^7.4|^8.0",
                 "symfony/http-foundation": "^7.4|^8.0",
                 "symfony/service-contracts": "^2.5|^3",
-                "symfony/stopwatch": "^7.4|^8.0"
+                "symfony/stopwatch": "^7.4|^8.0",
+                "symfony/var-dumper": "^7.4|^8.0"
             },
             "type": "library",
             "autoload": {
@@ -8917,7 +8920,7 @@
             "description": "Provides tools that allow your application components to communicate with each other by dispatching events and listening to them",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/event-dispatcher/tree/v8.1.5"
+                "source": "https://github.com/symfony/event-dispatcher/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -8937,7 +8940,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-08-21T17:47:34+00:00"
+            "time": "2026-11-04T11:35:44+00:00"
         },
         {
             "name": "symfony/event-dispatcher-contracts",
@@ -9092,16 +9095,16 @@
         },
         {
             "name": "symfony/finder",
-            "version": "v8.1.13",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/finder.git",
-                "reference": "5dc8602a3ad3430a97efb70f9d7e9f0aec1410dc"
+                "reference": "79610bbc37de349047f9a85676f6aa5ce4308e51"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/finder/zipball/5dc8602a3ad3430a97efb70f9d7e9f0aec1410dc",
-                "reference": "5dc8602a3ad3430a97efb70f9d7e9f0aec1410dc",
+                "url": "https://api.github.com/repos/symfony/finder/zipball/79610bbc37de349047f9a85676f6aa5ce4308e51",
+                "reference": "79610bbc37de349047f9a85676f6aa5ce4308e51",
                 "shasum": ""
             },
             "require": {
@@ -9136,7 +9139,7 @@
             "description": "Finds files and directories via an intuitive fluent interface",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/finder/tree/v8.1.13"
+                "source": "https://github.com/symfony/finder/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -9156,7 +9159,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-27T14:07:58+00:00"
+            "time": "2026-11-27T14:09:33+00:00"
         },
         {
             "name": "symfony/html-sanitizer",
@@ -9232,21 +9235,22 @@
         },
         {
             "name": "symfony/http-foundation",
-            "version": "v8.1.13",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/http-foundation.git",
-                "reference": "d747c8ca49be1b4a7bdae31edbeefdb5d398e030"
+                "reference": "1685f3e33f16f0114c3232f470da627090d9ce48"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/http-foundation/zipball/d747c8ca49be1b4a7bdae31edbeefdb5d398e030",
-                "reference": "d747c8ca49be1b4a7bdae31edbeefdb5d398e030",
+                "url": "https://api.github.com/repos/symfony/http-foundation/zipball/1685f3e33f16f0114c3232f470da627090d9ce48",
+                "reference": "1685f3e33f16f0114c3232f470da627090d9ce48",
                 "shasum": ""
             },
             "require": {
                 "php": ">=8.4.1",
                 "symfony/deprecation-contracts": "^2.5|^3",
+                "symfony/polyfill-deepclone": "^1.43.1",
                 "symfony/polyfill-mbstring": "^1.1"
             },
             "conflict": {
@@ -9289,7 +9293,7 @@
             "description": "Defines an object-oriented layer for the HTTP specification",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/http-foundation/tree/v8.1.13"
+                "source": "https://github.com/symfony/http-foundation/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -9309,20 +9313,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-27T14:07:58+00:00"
+            "time": "2026-11-27T14:09:33+00:00"
         },
         {
             "name": "symfony/http-kernel",
-            "version": "v8.1.13",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/http-kernel.git",
-                "reference": "0a15946e4a9f4670e32f3913b181b6acff02e9c4"
+                "reference": "76872b19c99773485622d973cfa3c0a9bdf5f847"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/http-kernel/zipball/0a15946e4a9f4670e32f3913b181b6acff02e9c4",
-                "reference": "0a15946e4a9f4670e32f3913b181b6acff02e9c4",
+                "url": "https://api.github.com/repos/symfony/http-kernel/zipball/76872b19c99773485622d973cfa3c0a9bdf5f847",
+                "reference": "76872b19c99773485622d973cfa3c0a9bdf5f847",
                 "shasum": ""
             },
             "require": {
@@ -9330,17 +9334,20 @@
                 "psr/log": "^1|^2|^3",
                 "symfony/deprecation-contracts": "^2.5|^3",
                 "symfony/error-handler": "^7.4|^8.0",
-                "symfony/event-dispatcher": "^7.4|^8.0",
-                "symfony/http-foundation": "^7.4.24|^8.1.12",
+                "symfony/event-dispatcher": "^8.2",
+                "symfony/http-foundation": "^8.2",
                 "symfony/polyfill-ctype": "^1.8"
             },
             "conflict": {
-                "symfony/dependency-injection": "<8.1.12",
+                "symfony/console": "<8.2",
+                "symfony/dependency-injection": "<8.2",
                 "symfony/flex": "<2.10",
                 "symfony/http-client-contracts": "<2.5",
+                "symfony/rate-limiter": "<8.2",
+                "symfony/routing": "<8.2",
                 "symfony/serializer": "<7.4.15|>=8.0,<8.0.15|>=8.1,<8.1.2",
                 "symfony/translation-contracts": "<2.5",
-                "symfony/var-dumper": "<8.1",
+                "symfony/var-dumper": "<8.2",
                 "symfony/web-profiler-bundle": "<8.1",
                 "twig/twig": "<3.21"
             },
@@ -9348,28 +9355,35 @@
                 "psr/log-implementation": "1.0|2.0|3.0"
             },
             "require-dev": {
+                "phpstan/phpdoc-parser": "^1.0|^2.0",
                 "psr/cache": "^1.0|^2.0|^3.0",
                 "symfony/browser-kit": "^7.4|^8.0",
+                "symfony/cache": "^8.2",
                 "symfony/clock": "^7.4|^8.0",
                 "symfony/config": "^7.4|^8.0",
-                "symfony/console": "^7.4|^8.0",
+                "symfony/console": "^8.2",
                 "symfony/css-selector": "^7.4|^8.0",
-                "symfony/dependency-injection": "^8.1",
+                "symfony/dependency-injection": "^8.2",
                 "symfony/dom-crawler": "^7.4|^8.0",
-                "symfony/expression-language": "^7.4|^8.0",
+                "symfony/expression-language": "^8.2",
                 "symfony/finder": "^7.4|^8.0",
+                "symfony/http-client": "^7.4|^8.0",
                 "symfony/http-client-contracts": "^2.5|^3",
+                "symfony/json-streamer": "^7.4|^8.0",
+                "symfony/lock": "^7.4|^8.0",
+                "symfony/object-mapper": "^7.4|^8.0",
                 "symfony/process": "^7.4|^8.0",
                 "symfony/property-access": "^7.4|^8.0",
                 "symfony/rate-limiter": "^7.4|^8.0",
-                "symfony/routing": "^7.4|^8.0",
+                "symfony/routing": "^8.2",
                 "symfony/serializer": "^7.4|^8.0",
                 "symfony/stopwatch": "^7.4|^8.0",
                 "symfony/translation": "^7.4|^8.0",
                 "symfony/translation-contracts": "^2.5|^3",
+                "symfony/type-info": "^7.4|^8.0",
                 "symfony/uid": "^7.4|^8.0",
                 "symfony/validator": "^7.4|^8.0",
-                "symfony/var-dumper": "^8.1",
+                "symfony/var-dumper": "^8.2",
                 "symfony/var-exporter": "^7.4|^8.0",
                 "twig/twig": "^3.21|^4.0"
             },
@@ -9399,7 +9413,7 @@
             "description": "Provides a structured process for converting a Request into a Response",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/http-kernel/tree/v8.1.13"
+                "source": "https://github.com/symfony/http-kernel/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -9419,20 +9433,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-27T14:48:33+00:00"
+            "time": "2026-11-28T12:09:59+00:00"
         },
         {
             "name": "symfony/mailer",
-            "version": "v8.1.12",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/mailer.git",
-                "reference": "535515ab0bdc7efbfb7161fe23c6bf7434e26b93"
+                "reference": "b328a1749e4842ff2ded121aee5dcc45e5df80b7"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/mailer/zipball/535515ab0bdc7efbfb7161fe23c6bf7434e26b93",
-                "reference": "535515ab0bdc7efbfb7161fe23c6bf7434e26b93",
+                "url": "https://api.github.com/repos/symfony/mailer/zipball/b328a1749e4842ff2ded121aee5dcc45e5df80b7",
+                "reference": "b328a1749e4842ff2ded121aee5dcc45e5df80b7",
                 "shasum": ""
             },
             "require": {
@@ -9440,18 +9454,28 @@
                 "php": ">=8.4.1",
                 "psr/event-dispatcher": "^1",
                 "psr/log": "^1|^2|^3",
+                "symfony/deprecation-contracts": "^2.5|^3",
                 "symfony/event-dispatcher": "^7.4|^8.0",
-                "symfony/mime": "^7.4|^8.0",
+                "symfony/mime": "^8.2",
                 "symfony/service-contracts": "^2.5|^3"
             },
             "conflict": {
+                "symfony/config": "<8.2",
+                "symfony/console": "<8.2",
+                "symfony/dependency-injection": "<8.2",
                 "symfony/http-client-contracts": "<2.5"
             },
             "require-dev": {
-                "symfony/console": "^7.4|^8.0",
+                "symfony/clock": "^7.4|^8.0",
+                "symfony/config": "^8.2",
+                "symfony/console": "^8.2",
+                "symfony/dependency-injection": "^8.2",
                 "symfony/http-client": "^7.4|^8.0",
                 "symfony/messenger": "^7.4|^8.0",
-                "symfony/twig-bridge": "^7.4|^8.0"
+                "symfony/process": "^7.4|^8.0",
+                "symfony/rate-limiter": "^7.4|^8.0",
+                "symfony/twig-bridge": "^7.4|^8.0",
+                "symfony/webhook": "^8.2"
             },
             "type": "library",
             "autoload": {
@@ -9479,7 +9503,7 @@
             "description": "Helps sending emails",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/mailer/tree/v8.1.12"
+                "source": "https://github.com/symfony/mailer/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -9499,20 +9523,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-24T18:01:43+00:00"
+            "time": "2026-11-27T14:25:25+00:00"
         },
         {
             "name": "symfony/mime",
-            "version": "v8.1.12",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/mime.git",
-                "reference": "4bf4ecda5ac1f1db2e9a0793675d2fc69d7cc864"
+                "reference": "e25af849162db5d5a8cfc54f26c9294546ddef50"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/mime/zipball/4bf4ecda5ac1f1db2e9a0793675d2fc69d7cc864",
-                "reference": "4bf4ecda5ac1f1db2e9a0793675d2fc69d7cc864",
+                "url": "https://api.github.com/repos/symfony/mime/zipball/e25af849162db5d5a8cfc54f26c9294546ddef50",
+                "reference": "e25af849162db5d5a8cfc54f26c9294546ddef50",
                 "shasum": ""
             },
             "require": {
@@ -9523,18 +9547,25 @@
             "conflict": {
                 "egulias/email-validator": "~3.0.0",
                 "phpdocumentor/reflection-docblock": "<5.2|>=7",
-                "phpdocumentor/type-resolver": "<1.5.1"
+                "phpdocumentor/type-resolver": "<1.5.1",
+                "symfony/dependency-injection": "<8.1"
             },
             "require-dev": {
                 "egulias/email-validator": "^2.1.10|^3.1|^4",
                 "league/html-to-markdown": "^5.0",
                 "phpdocumentor/reflection-docblock": "^5.2|^6.0",
-                "symfony/dependency-injection": "^7.4|^8.0",
+                "symfony/clock": "^7.4|^8.0",
+                "symfony/config": "^7.4|^8.0",
+                "symfony/dependency-injection": "^8.1",
+                "symfony/filesystem": "^7.4|^8.0",
                 "symfony/process": "^7.4|^8.0",
                 "symfony/property-access": "^7.4|^8.0",
                 "symfony/property-info": "^7.4|^8.0",
                 "symfony/serializer": "^7.4.17|^8.1.5"
             },
+            "suggest": {
+                "symfony/process": "For PGP/MIME signing and encryption support"
+            },
             "type": "library",
             "autoload": {
                 "psr-4": {
@@ -9565,7 +9596,7 @@
                 "mime-type"
             ],
             "support": {
-                "source": "https://github.com/symfony/mime/tree/v8.1.12"
+                "source": "https://github.com/symfony/mime/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -9585,7 +9616,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-24T16:43:41+00:00"
+            "time": "2026-11-27T14:25:25+00:00"
         },
         {
             "name": "symfony/options-resolver",
@@ -9741,6 +9772,93 @@
             ],
             "time": "2026-04-10T16:19:22+00:00"
         },
+        {
+            "name": "symfony/polyfill-deepclone",
+            "version": "v1.43.2",
+            "source": {
+                "type": "git",
+                "url": "https://github.com/symfony/polyfill-deepclone.git",
+                "reference": "82274308b59f6e96f53a3fb37fc40877d843e5a5"
+            },
+            "dist": {
+                "type": "zip",
+                "url": "https://api.github.com/repos/symfony/polyfill-deepclone/zipball/82274308b59f6e96f53a3fb37fc40877d843e5a5",
+                "reference": "82274308b59f6e96f53a3fb37fc40877d843e5a5",
+                "shasum": ""
+            },
+            "require": {
+                "php": ">=8.1"
+            },
+            "provide": {
+                "ext-deepclone": "*"
+            },
+            "suggest": {
+                "ext-deepclone": "For best performance"
+            },
+            "type": "library",
+            "extra": {
+                "thanks": {
+                    "url": "https://github.com/symfony/polyfill",
+                    "name": "symfony/polyfill"
+                }
+            },
+            "autoload": {
+                "files": [
+                    "bootstrap.php"
+                ],
+                "psr-4": {
+                    "Symfony\\Polyfill\\DeepClone\\": ""
+                },
+                "classmap": [
+                    "Resources/stubs"
+                ]
+            },
+            "notification-url": "https://packagist.org/downloads/",
+            "license": [
+                "MIT"
+            ],
+            "authors": [
+                {
+                    "name": "Nicolas Grekas",
+                    "email": "p@tchwork.com"
+                },
+                {
+                    "name": "Symfony Community",
+                    "homepage": "https://symfony.com/contributors"
+                }
+            ],
+            "description": "Symfony polyfill for the deepclone extension",
+            "homepage": "https://symfony.com",
+            "keywords": [
+                "compatibility",
+                "deepclone",
+                "polyfill",
+                "portable",
+                "shim"
+            ],
+            "support": {
+                "source": "https://github.com/symfony/polyfill-deepclone/tree/v1.43.2"
+            },
+            "funding": [
+                {
+                    "url": "https://symfony.com/sponsor",
+                    "type": "custom"
+                },
+                {
+                    "url": "https://github.com/fabpot",
+                    "type": "github"
+                },
+                {
+                    "url": "https://github.com/nicolas-grekas",
+                    "type": "github"
+                },
+                {
+                    "url": "https://tidelift.com/funding/github/packagist/symfony/symfony",
+                    "type": "tidelift"
+                }
+            ],
+            "time": "2026-10-14T07:17:09+00:00"
+        },
         {
             "name": "symfony/polyfill-intl-grapheme",
             "version": "v1.43.3",
@@ -10567,106 +10685,30 @@
             ],
             "time": "2026-08-07T13:08:13+00:00"
         },
-        {
-            "name": "symfony/polyfill-uuid",
-            "version": "v1.43.0",
-            "source": {
-                "type": "git",
-                "url": "https://github.com/symfony/polyfill-uuid.git",
-                "reference": "b23ff8245cc5c4479ea2be3d0132d2e6dd433993"
-            },
-            "dist": {
-                "type": "zip",
-                "url": "https://api.github.com/repos/symfony/polyfill-uuid/zipball/b23ff8245cc5c4479ea2be3d0132d2e6dd433993",
-                "reference": "b23ff8245cc5c4479ea2be3d0132d2e6dd433993",
-                "shasum": ""
-            },
-            "require": {
-                "php": ">=7.2"
-            },
-            "provide": {
-                "ext-uuid": "*"
-            },
-            "suggest": {
-                "ext-uuid": "For best performance"
-            },
-            "type": "library",
-            "extra": {
-                "thanks": {
-                    "url": "https://github.com/symfony/polyfill",
-                    "name": "symfony/polyfill"
-                }
-            },
-            "autoload": {
-                "files": [
-                    "bootstrap.php"
-                ],
-                "psr-4": {
-                    "Symfony\\Polyfill\\Uuid\\": ""
-                }
-            },
-            "notification-url": "https://packagist.org/downloads/",
-            "license": [
-                "MIT"
-            ],
-            "authors": [
-                {
-                    "name": "Grégoire Pineau",
-                    "email": "lyrixx@lyrixx.info"
-                },
-                {
-                    "name": "Symfony Community",
-                    "homepage": "https://symfony.com/contributors"
-                }
-            ],
-            "description": "Symfony polyfill for uuid functions",
-            "homepage": "https://symfony.com",
-            "keywords": [
-                "compatibility",
-                "polyfill",
-                "portable",
-                "uuid"
-            ],
-            "support": {
-                "source": "https://github.com/symfony/polyfill-uuid/tree/v1.43.0"
-            },
-            "funding": [
-                {
-                    "url": "https://symfony.com/sponsor",
-                    "type": "custom"
-                },
-                {
-                    "url": "https://github.com/fabpot",
-                    "type": "github"
-                },
-                {
-                    "url": "https://github.com/nicolas-grekas",
-                    "type": "github"
-                },
-                {
-                    "url": "https://tidelift.com/funding/github/packagist/symfony/symfony",
-                    "type": "tidelift"
-                }
-            ],
-            "time": "2026-09-24T05:20:52+00:00"
-        },
         {
             "name": "symfony/process",
-            "version": "v8.1.12",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/process.git",
-                "reference": "4969fe2cf92f0075b070ab2bc0faef2734114bae"
+                "reference": "2c176461fd9614ffa1bb292ca7c95205d0e928c9"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/process/zipball/4969fe2cf92f0075b070ab2bc0faef2734114bae",
-                "reference": "4969fe2cf92f0075b070ab2bc0faef2734114bae",
+                "url": "https://api.github.com/repos/symfony/process/zipball/2c176461fd9614ffa1bb292ca7c95205d0e928c9",
+                "reference": "2c176461fd9614ffa1bb292ca7c95205d0e928c9",
                 "shasum": ""
             },
             "require": {
                 "php": ">=8.4.1"
             },
+            "conflict": {
+                "symfony/dependency-injection": "<8.1"
+            },
+            "require-dev": {
+                "symfony/config": "^7.4|^8.0",
+                "symfony/dependency-injection": "^8.1"
+            },
             "type": "library",
             "autoload": {
                 "psr-4": {
@@ -10693,7 +10735,7 @@
             "description": "Executes commands in sub-processes",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/process/tree/v8.1.12"
+                "source": "https://github.com/symfony/process/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -10713,7 +10755,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-23T09:20:57+00:00"
+            "time": "2026-11-23T09:50:06+00:00"
         },
         {
             "name": "symfony/psr-http-message-bridge",
@@ -10804,28 +10846,38 @@
         },
         {
             "name": "symfony/routing",
-            "version": "v8.1.12",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/routing.git",
-                "reference": "55df7515cdd7769113e46dbeba7942c1ccab8590"
+                "reference": "8011ee5bd1b7a9236b9f2292ca8e674ab2c8ca0a"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/routing/zipball/55df7515cdd7769113e46dbeba7942c1ccab8590",
-                "reference": "55df7515cdd7769113e46dbeba7942c1ccab8590",
+                "url": "https://api.github.com/repos/symfony/routing/zipball/8011ee5bd1b7a9236b9f2292ca8e674ab2c8ca0a",
+                "reference": "8011ee5bd1b7a9236b9f2292ca8e674ab2c8ca0a",
                 "shasum": ""
             },
             "require": {
                 "php": ">=8.4.1",
                 "symfony/deprecation-contracts": "^2.5|^3"
             },
+            "conflict": {
+                "symfony/config": "<8.2",
+                "symfony/console": "<8.2",
+                "symfony/dependency-injection": "<8.2",
+                "symfony/framework-bundle": "<8.2"
+            },
             "require-dev": {
+                "psr/container": "^1.1|^2.0",
                 "psr/log": "^1|^2|^3",
-                "symfony/config": "^7.4|^8.0",
-                "symfony/dependency-injection": "^7.4|^8.0",
+                "symfony/config": "^8.2",
+                "symfony/console": "^8.2",
+                "symfony/dependency-injection": "^8.2",
                 "symfony/expression-language": "^7.4|^8.0",
                 "symfony/http-foundation": "^7.4|^8.0",
+                "symfony/http-kernel": "^7.4|^8.0",
+                "symfony/service-contracts": "^2.5|^3",
                 "symfony/yaml": "^7.4|^8.0"
             },
             "type": "library",
@@ -10860,7 +10912,7 @@
                 "url"
             ],
             "support": {
-                "source": "https://github.com/symfony/routing/tree/v8.1.12"
+                "source": "https://github.com/symfony/routing/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -10971,16 +11023,16 @@
         },
         {
             "name": "symfony/string",
-            "version": "v8.1.13",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/string.git",
-                "reference": "ff6a90fe4c4e0e4de484d07189aa25d6d7f447be"
+                "reference": "24a5a339853a0742edfc8a456d55e3314d489555"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/string/zipball/ff6a90fe4c4e0e4de484d07189aa25d6d7f447be",
-                "reference": "ff6a90fe4c4e0e4de484d07189aa25d6d7f447be",
+                "url": "https://api.github.com/repos/symfony/string/zipball/24a5a339853a0742edfc8a456d55e3314d489555",
+                "reference": "24a5a339853a0742edfc8a456d55e3314d489555",
                 "shasum": ""
             },
             "require": {
@@ -11037,7 +11089,7 @@
                 "utf8"
             ],
             "support": {
-                "source": "https://github.com/symfony/string/tree/v8.1.13"
+                "source": "https://github.com/symfony/string/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -11057,20 +11109,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-27T13:27:33+00:00"
+            "time": "2026-11-27T13:28:56+00:00"
         },
         {
             "name": "symfony/translation",
-            "version": "v8.1.11",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/translation.git",
-                "reference": "d065adf56e5508293e80d7c140b0a9e043b63e9c"
+                "reference": "264c617ec5632d333b0802fa17c3736ecce72125"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/translation/zipball/d065adf56e5508293e80d7c140b0a9e043b63e9c",
-                "reference": "d065adf56e5508293e80d7c140b0a9e043b63e9c",
+                "url": "https://api.github.com/repos/symfony/translation/zipball/264c617ec5632d333b0802fa17c3736ecce72125",
+                "reference": "264c617ec5632d333b0802fa17c3736ecce72125",
                 "shasum": ""
             },
             "require": {
@@ -11080,6 +11132,10 @@
             },
             "conflict": {
                 "nikic/php-parser": "<5.0",
+                "symfony/config": "<8.2",
+                "symfony/console": "<8.2",
+                "symfony/dependency-injection": "<8.2",
+                "symfony/framework-bundle": "<8.2",
                 "symfony/http-client-contracts": "<2.5",
                 "symfony/service-contracts": "<2.5"
             },
@@ -11088,11 +11144,13 @@
             },
             "require-dev": {
                 "nikic/php-parser": "^5.0",
+                "psr/container": "^1.1|^2.0",
                 "psr/log": "^1|^2|^3",
-                "symfony/config": "^7.4|^8.0",
-                "symfony/console": "^7.4|^8.0",
-                "symfony/dependency-injection": "^7.4|^8.0",
+                "symfony/config": "^8.2",
+                "symfony/console": "^8.2",
+                "symfony/dependency-injection": "^8.2",
                 "symfony/finder": "^7.4|^8.0",
+                "symfony/framework-bundle": "^8.2",
                 "symfony/http-client-contracts": "^2.5|^3.0",
                 "symfony/http-kernel": "^7.4|^8.0",
                 "symfony/intl": "^7.4|^8.0",
@@ -11130,7 +11188,7 @@
             "description": "Provides tools to internationalize your application",
             "homepage": "https://symfony.com",
             "support": {
-                "source": "https://github.com/symfony/translation/tree/v8.1.11"
+                "source": "https://github.com/symfony/translation/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -11150,7 +11208,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-01T22:27:46+00:00"
+            "time": "2026-11-26T07:35:06+00:00"
         },
         {
             "name": "symfony/translation-contracts",
@@ -11236,24 +11294,30 @@
         },
         {
             "name": "symfony/uid",
-            "version": "v8.1.9",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/uid.git",
-                "reference": "cb487cf30380f0b0b090973bb9c0588193c06685"
+                "reference": "99e23541e3c9f3ef266be02ff7556671bbdd4544"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/uid/zipball/cb487cf30380f0b0b090973bb9c0588193c06685",
-                "reference": "cb487cf30380f0b0b090973bb9c0588193c06685",
+                "url": "https://api.github.com/repos/symfony/uid/zipball/99e23541e3c9f3ef266be02ff7556671bbdd4544",
+                "reference": "99e23541e3c9f3ef266be02ff7556671bbdd4544",
                 "shasum": ""
             },
             "require": {
-                "php": ">=8.4.1",
-                "symfony/polyfill-uuid": "^1.15"
+                "php": ">=8.4.1"
+            },
+            "conflict": {
+                "symfony/console": "<8.2",
+                "symfony/dependency-injection": "<8.1"
             },
             "require-dev": {
-                "symfony/console": "^7.4|^8.0"
+                "symfony/config": "^7.4|^8.0",
+                "symfony/console": "^8.2",
+                "symfony/dependency-injection": "^8.1",
+                "symfony/http-kernel": "^7.4|^8.0"
             },
             "type": "library",
             "autoload": {
@@ -11290,7 +11354,7 @@
                 "uuid"
             ],
             "support": {
-                "source": "https://github.com/symfony/uid/tree/v8.1.9"
+                "source": "https://github.com/symfony/uid/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -11310,20 +11374,20 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-12T14:32:04+00:00"
+            "time": "2026-10-22T16:53:57+00:00"
         },
         {
             "name": "symfony/var-dumper",
-            "version": "v8.1.12",
+            "version": "v8.2.0",
             "source": {
                 "type": "git",
                 "url": "https://github.com/symfony/var-dumper.git",
-                "reference": "f681b9e07afd027556e5b1eda96fcad5a27a2b98"
+                "reference": "459bfdcf52cdea470ff75ce9a81b91acf6b90964"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/symfony/var-dumper/zipball/f681b9e07afd027556e5b1eda96fcad5a27a2b98",
-                "reference": "f681b9e07afd027556e5b1eda96fcad5a27a2b98",
+                "url": "https://api.github.com/repos/symfony/var-dumper/zipball/459bfdcf52cdea470ff75ce9a81b91acf6b90964",
+                "reference": "459bfdcf52cdea470ff75ce9a81b91acf6b90964",
                 "shasum": ""
             },
             "require": {
@@ -11331,12 +11395,13 @@
                 "symfony/polyfill-mbstring": "^1.0"
             },
             "conflict": {
-                "symfony/console": "<7.4",
+                "symfony/console": "<8.2",
                 "symfony/error-handler": "<7.4"
             },
             "require-dev": {
-                "symfony/console": "^7.4|^8.0",
+                "symfony/console": "^8.2",
                 "symfony/http-kernel": "^7.4|^8.0",
+                "symfony/messenger": "^7.4|^8.0",
                 "symfony/process": "^7.4|^8.0",
                 "symfony/uid": "^7.4|^8.0",
                 "twig/twig": "^3.12|^4.0"
@@ -11377,7 +11442,7 @@
                 "dump"
             ],
             "support": {
-                "source": "https://github.com/symfony/var-dumper/tree/v8.1.12"
+                "source": "https://github.com/symfony/var-dumper/tree/v8.2.0"
             },
             "funding": [
                 {
@@ -11397,7 +11462,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-11-12T10:29:11+00:00"
+            "time": "2026-11-12T10:33:36+00:00"
         },
         {
             "name": "thecodingmachine/safe",
@@ -11668,16 +11733,16 @@
         },
         {
             "name": "vlucas/phpdotenv",
-            "version": "v5.8.0",
+            "version": "v5.8.1",
             "source": {
                 "type": "git",
                 "url": "https://github.com/phpdotenv/phpdotenv.git",
-                "reference": "96149103e62ac67e915f6d2ef59b72dee2e011e0"
+                "reference": "ba37876e98122ca15151247ce1187d20ee8bf4e0"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/phpdotenv/phpdotenv/zipball/96149103e62ac67e915f6d2ef59b72dee2e011e0",
-                "reference": "96149103e62ac67e915f6d2ef59b72dee2e011e0",
+                "url": "https://api.github.com/repos/phpdotenv/phpdotenv/zipball/ba37876e98122ca15151247ce1187d20ee8bf4e0",
+                "reference": "ba37876e98122ca15151247ce1187d20ee8bf4e0",
                 "shasum": ""
             },
             "require": {
@@ -11736,7 +11801,7 @@
             ],
             "support": {
                 "issues": "https://github.com/phpdotenv/phpdotenv/issues",
-                "source": "https://github.com/phpdotenv/phpdotenv/tree/v5.8.0"
+                "source": "https://github.com/phpdotenv/phpdotenv/tree/v5.8.1"
             },
             "funding": [
                 {
@@ -11748,7 +11813,7 @@
                     "type": "tidelift"
                 }
             ],
-            "time": "2026-10-25T16:26:19+00:00"
+            "time": "2026-11-23T00:53:11+00:00"
         },
         {
             "name": "voku/portable-ascii",
@@ -11826,16 +11891,16 @@
         },
         {
             "name": "webmozart/assert",
-            "version": "2.5.0",
+            "version": "2.5.1",
             "source": {
                 "type": "git",
                 "url": "https://github.com/webmozarts/assert.git",
-                "reference": "8a163706bbcac613733dba03f51e13b5eb1bb819"
+                "reference": "e578132c01bd0c64108386ab20d8217cd175ddec"
             },
             "dist": {
                 "type": "zip",
-                "url": "https://api.github.com/repos/webmozarts/assert/zipball/8a163706bbcac613733dba03f51e13b5eb1bb819",
-                "reference": "8a163706bbcac613733dba03f51e13b5eb1bb819",
+                "url": "https://api.github.com/repos/webmozarts/assert/zipball/e578132c01bd0c64108386ab20d8217cd175ddec",
+                "reference": "e578132c01bd0c64108386ab20d8217cd175ddec",
                 "shasum": ""
             },
             "require": {
@@ -11886,9 +11951,9 @@
             ],
             "support": {
                 "issues": "https://github.com/webmozarts/assert/issues",
-                "source": "https://github.com/webmozarts/assert/tree/2.5.0"
+                "source": "https://github.com/webmozarts/assert/tree/2.5.1"
             },
-            "time": "2026-10-05T23:14:19+00:00"
+            "time": "2026-11-15T13:41:13+00:00"
         }
     ],
     "packages-dev": [

exec
/bin/bash -lc "set -o pipefail
printf '%s\\n' '--- CHANGED PATHS ---'
git diff 6cd6672 2ea10e6 --name-status
printf '%s\\n' '--- TOP-LEVEL REQUIRE DIFF ---'
diff -u <(git show 6cd6672:composer.json | jq -S '.require') <(git show 2ea10e6:composer.json | jq -S '.require') || true
printf '%s\\n' '--- TOP-LEVEL REQUIRE-DEV DIFF ---'
diff -u <(git show 6cd6672:composer.json | jq -S '.\"require-dev\"') <(git show 2ea10e6:composer.json | jq -S '.\"require-dev\"') || true
printf '%s\\n' '--- PACKAGE VERSION CHANGES ---'
join -t "'$'"'\\t' -j 1 \\
  <(for c in 6cd6672 2ea10e6; do git show \""'$c":composer.lock | jq -r '"'.packages[], .packages_dev[] | [.name, .version] | @tsv' | sort -k1,1; done | sed -n '1p') \\
  <(git show 2ea10e6:composer.lock | jq -r '.packages[], .packages_dev[] | [.name, .version] | @tsv' | sort -k1,1) 2>/dev/null || true" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 0ms:
--- CHANGED PATHS ---
M	composer.json
M	composer.lock
--- TOP-LEVEL REQUIRE DIFF ---
--- /dev/fd/63	2026-12-04 03:01:25.666278438 -0300
+++ /dev/fd/62	2026-12-04 03:01:25.666278438 -0300
@@ -5,7 +5,7 @@
   "filament/filament": "^5.12.2",
   "hefesto/laravel-shared": "^0.1",
   "hefesto/laravel-ui": "^0.1",
-  "laravel/framework": "^13.0",
+  "laravel/framework": "^13.45",
   "laravel/octane": "^2.15",
   "laravel/pennant": "^1.26",
   "laravel/sanctum": "^4.4",
--- TOP-LEVEL REQUIRE-DEV DIFF ---
--- PACKAGE VERSION CHANGES ---
jq: error (at <stdin>:15568): Cannot iterate over null (null)
jq: error (at <stdin>:15633): Cannot iterate over null (null)
jq: error (at <stdin>:15633): Cannot iterate over null (null)
anourvalar/eloquent-serialize	1.3.12	1.3.12

exec
/bin/bash -lc "printf '%s\\n' '--- PACKAGE VERSION CHANGES ---'
join -t "'$'"'\\t' -j 1 \\
  <(git show 6cd6672:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | [.name, .version] | @tsv' | sort -k1,1) \\
  <(git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | [.name, .version] | @tsv' | sort -k1,1) \\
  | awk -F '\\t' '"'$2 != $3 { print $1 "'"\\t\" "'$2 "'"\\t\" "'$3 }'"'
printf '%s\\n' '--- ADDED PACKAGES ---'
comm -13 \\
  <(git show 6cd6672:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | .name' | sort) \\
  <(git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | .name' | sort)
printf '%s\\n' '--- REMOVED PACKAGES ---'
comm -23 \\
  <(git show 6cd6672:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | .name' | sort) \\
  <(git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | .name' | sort)" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 18ms:
--- PACKAGE VERSION CHANGES ---
guzzlehttp/guzzle	8.5.0	8.6.2
guzzlehttp/promises	3.1.0	3.2.0
guzzlehttp/psr7	3.4.0	3.6.0
laravel/framework	v13.42.0	v13.45.0
league/commonmark	2.10.7	2.10.11
monolog/monolog	3.12.1	3.13.0
nesbot/carbon	3.15.1	3.15.2
ramsey/uuid	4.9.4	4.10.0
symfony/clock	v8.1.9	v8.2.0
symfony/console	v8.1.12	v8.2.0
symfony/css-selector	v8.1.10	v8.2.0
symfony/error-handler	v8.1.10	v8.2.0
symfony/event-dispatcher	v8.1.5	v8.2.0
symfony/finder	v8.1.13	v8.2.0
symfony/http-foundation	v8.1.13	v8.2.0
symfony/http-kernel	v8.1.13	v8.2.0
symfony/mailer	v8.1.12	v8.2.0
symfony/mime	v8.1.12	v8.2.0
symfony/process	v8.1.12	v8.2.0
symfony/routing	v8.1.12	v8.2.0
symfony/string	v8.1.13	v8.2.0
symfony/translation	v8.1.11	v8.2.0
symfony/uid	v8.1.9	v8.2.0
symfony/var-dumper	v8.1.12	v8.2.0
vlucas/phpdotenv	v5.8.0	v5.8.1
webmozart/assert	2.5.0	2.5.1
--- ADDED PACKAGES ---
symfony/polyfill-deepclone
--- REMOVED PACKAGES ---
symfony/polyfill-uuid

codex
La comparación confirma que solo hay dos rutas modificadas y que `composer.json` solo cambia el constraint de `laravel/framework`. El lockfile, sin embargo, contiene más actualizaciones transitivas; estoy verificando ahora sus versiones, altas/bajas y cada URL de origen/distribución para separar hallazgos reales de una actualización normal del grafo.
exec
/bin/bash -lc "printf '%s\\n' '--- CHANGED PACKAGE SOURCES (old / new) ---'
join -t "'$'"'\\t' -j 1 \\
  <(git show 6cd6672:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | [.name, .version, (.source.url // \"\"), (.dist.url // \"\")] | @tsv' | sort -k1,1) \\
  <(git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | [.name, .version, (.source.url // \"\"), (.dist.url // \"\")] | @tsv' | sort -k1,1) \\
  | awk -F '\\t' '"'$2 != $5 { print $1 "'"\\n  old: \" "'$2 " | source=" $3 " | dist=" $4 "'"\\n  new: \" "'$5 " | source=" $6 " | dist=" $7 }'"'
printf '%s\\n' '--- ADDED PACKAGE DETAILS ---'
git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | select(.name == \"symfony/polyfill-deepclone\") | [.name, .version, (.source.url // \"\"), (.dist.url // \"\")] | @tsv'
printf '%s\\n' '--- REMOVED PACKAGE DETAILS ---'
git show 6cd6672:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | select(.name == \"symfony/polyfill-uuid\") | [.name, .version, (.source.url // \"\"), (.dist.url // \"\")] | @tsv'
printf '%s\\n' '--- NON-OFFICIAL URL HOSTS AMONG CHANGED RECORDS ---'
join -t "'$'"'\\t' -j 1 \\
  <(git show 6cd6672:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | [.name, .version, (.source.url // \"\"), (.dist.url // \"\")] | @tsv' | sort -k1,1) \\
  <(git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | [.name, .version, (.source.url // \"\"), (.dist.url // \"\")] | @tsv' | sort -k1,1) \\
  | awk -F '\\t' '"'$2 != $5 { print $1 "'"\\t\" "'$3 "'"\\t\" "'$4 "'"\\t\" "'$6 "'"\\t\" "'$7 }'"' \\
  | rg -v '("'^|'"\\t)https://github\\.com/|("'^|'"\\t)https://api\\.github\\.com/' || true" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 48ms:
--- CHANGED PACKAGE SOURCES (old / new) ---
guzzlehttp/guzzle
  old: 8.5.0 | source=https://github.com/guzzle/guzzle.git | dist=https://api.github.com/repos/guzzle/guzzle/zipball/f8aca40edffeae0ec508b92f4594766083c6e203
  new: 8.6.2 | source=https://github.com/guzzle/guzzle.git | dist=https://api.github.com/repos/guzzle/guzzle/zipball/d55f64afcb060d98a911f6c078e87059092f2aea
guzzlehttp/promises
  old: 3.1.0 | source=https://github.com/guzzle/promises.git | dist=https://api.github.com/repos/guzzle/promises/zipball/094d0ec418eb3b1411ea271a180ec95cae6ae933
  new: 3.2.0 | source=https://github.com/guzzle/promises.git | dist=https://api.github.com/repos/guzzle/promises/zipball/a201cc78db93065f891278f86eaeaa1c97c5a158
guzzlehttp/psr7
  old: 3.4.0 | source=https://github.com/guzzle/psr7.git | dist=https://api.github.com/repos/guzzle/psr7/zipball/180bd6fcebd1dc289cbec5c576135f4b6f576e02
  new: 3.6.0 | source=https://github.com/guzzle/psr7.git | dist=https://api.github.com/repos/guzzle/psr7/zipball/1fa0f8319c046b7dec80030460254283d851388e
laravel/framework
  old: v13.42.0 | source=https://github.com/laravel/framework.git | dist=https://api.github.com/repos/laravel/framework/zipball/f5c01f6b63803f16f38ebb31622c4fea412bd022
  new: v13.45.0 | source=https://github.com/laravel/framework.git | dist=https://api.github.com/repos/laravel/framework/zipball/d511e1f6376ba37d2de4bd30cefc4acbd1b800ea
league/commonmark
  old: 2.10.7 | source=https://github.com/thephpleague/commonmark.git | dist=https://api.github.com/repos/thephpleague/commonmark/zipball/8eb53e906fd60c67038d22f1f1cab420ed58b8be
  new: 2.10.11 | source=https://github.com/thephpleague/commonmark.git | dist=https://api.github.com/repos/thephpleague/commonmark/zipball/6b3e51fc89ef73ae5f0178ebe4e426492c230c07
monolog/monolog
  old: 3.12.1 | source=https://github.com/Seldaek/monolog.git | dist=https://api.github.com/repos/Seldaek/monolog/zipball/d7059e4c691d05ea1222b5124bed0f961be46e15
  new: 3.13.0 | source=https://github.com/Seldaek/monolog.git | dist=https://api.github.com/repos/Seldaek/monolog/zipball/1f5f55bb4a9a230ff6d8a4ceccea31d10b0142ac
nesbot/carbon
  old: 3.15.1 | source=https://github.com/CarbonPHP/carbon.git | dist=https://api.github.com/repos/CarbonPHP/carbon/zipball/ce0e5636fae7d1e99856eb70cae4c719a284aa08
  new: 3.15.2 | source=https://github.com/CarbonPHP/carbon.git | dist=https://api.github.com/repos/CarbonPHP/carbon/zipball/43b160763c066ffa86450b215fde6253e5c866b1
ramsey/uuid
  old: 4.9.4 | source=https://github.com/ramsey/uuid.git | dist=https://api.github.com/repos/ramsey/uuid/zipball/75d73f48d02797c2c285a7e9f348fadc0102ffe2
  new: 4.10.0 | source=https://github.com/ramsey/uuid.git | dist=https://api.github.com/repos/ramsey/uuid/zipball/f9aa3efc8015fcbc013d84d699583b268ccb593a
symfony/clock
  old: v8.1.9 | source=https://github.com/symfony/clock.git | dist=https://api.github.com/repos/symfony/clock/zipball/945ea3b64d6da9c1c2c354fe5c07b27455df6442
  new: v8.2.0 | source=https://github.com/symfony/clock.git | dist=https://api.github.com/repos/symfony/clock/zipball/7e6b34563da2870b8041066a12f21e2f69101458
symfony/console
  old: v8.1.12 | source=https://github.com/symfony/console.git | dist=https://api.github.com/repos/symfony/console/zipball/20d14376137e111569de1f62ba4274731a9c9345
  new: v8.2.0 | source=https://github.com/symfony/console.git | dist=https://api.github.com/repos/symfony/console/zipball/ea1860277087a43c75a02591d71a5a217682f494
symfony/css-selector
  old: v8.1.10 | source=https://github.com/symfony/css-selector.git | dist=https://api.github.com/repos/symfony/css-selector/zipball/9cfd588b8b07cf83e3426b030dbafd2291c132d9
  new: v8.2.0 | source=https://github.com/symfony/css-selector.git | dist=https://api.github.com/repos/symfony/css-selector/zipball/9cfd588b8b07cf83e3426b030dbafd2291c132d9
symfony/error-handler
  old: v8.1.10 | source=https://github.com/symfony/error-handler.git | dist=https://api.github.com/repos/symfony/error-handler/zipball/84c6d73f990ae22dbd45625c056d7ff99ca6810d
  new: v8.2.0 | source=https://github.com/symfony/error-handler.git | dist=https://api.github.com/repos/symfony/error-handler/zipball/ea571e24449e210a6b1f0d292f8374c95f63731f
symfony/event-dispatcher
  old: v8.1.5 | source=https://github.com/symfony/event-dispatcher.git | dist=https://api.github.com/repos/symfony/event-dispatcher/zipball/7458da64220376b2e0dc2d8451bf43382c1ad297
  new: v8.2.0 | source=https://github.com/symfony/event-dispatcher.git | dist=https://api.github.com/repos/symfony/event-dispatcher/zipball/b18c4241475a44e262ceee9066eac8927324a64c
symfony/finder
  old: v8.1.13 | source=https://github.com/symfony/finder.git | dist=https://api.github.com/repos/symfony/finder/zipball/5dc8602a3ad3430a97efb70f9d7e9f0aec1410dc
  new: v8.2.0 | source=https://github.com/symfony/finder.git | dist=https://api.github.com/repos/symfony/finder/zipball/79610bbc37de349047f9a85676f6aa5ce4308e51
symfony/http-foundation
  old: v8.1.13 | source=https://github.com/symfony/http-foundation.git | dist=https://api.github.com/repos/symfony/http-foundation/zipball/d747c8ca49be1b4a7bdae31edbeefdb5d398e030
  new: v8.2.0 | source=https://github.com/symfony/http-foundation.git | dist=https://api.github.com/repos/symfony/http-foundation/zipball/1685f3e33f16f0114c3232f470da627090d9ce48
symfony/http-kernel
  old: v8.1.13 | source=https://github.com/symfony/http-kernel.git | dist=https://api.github.com/repos/symfony/http-kernel/zipball/0a15946e4a9f4670e32f3913b181b6acff02e9c4
  new: v8.2.0 | source=https://github.com/symfony/http-kernel.git | dist=https://api.github.com/repos/symfony/http-kernel/zipball/76872b19c99773485622d973cfa3c0a9bdf5f847
symfony/mailer
  old: v8.1.12 | source=https://github.com/symfony/mailer.git | dist=https://api.github.com/repos/symfony/mailer/zipball/535515ab0bdc7efbfb7161fe23c6bf7434e26b93
  new: v8.2.0 | source=https://github.com/symfony/mailer.git | dist=https://api.github.com/repos/symfony/mailer/zipball/b328a1749e4842ff2ded121aee5dcc45e5df80b7
symfony/mime
  old: v8.1.12 | source=https://github.com/symfony/mime.git | dist=https://api.github.com/repos/symfony/mime/zipball/4bf4ecda5ac1f1db2e9a0793675d2fc69d7cc864
  new: v8.2.0 | source=https://github.com/symfony/mime.git | dist=https://api.github.com/repos/symfony/mime/zipball/e25af849162db5d5a8cfc54f26c9294546ddef50
symfony/process
  old: v8.1.12 | source=https://github.com/symfony/process.git | dist=https://api.github.com/repos/symfony/process/zipball/4969fe2cf92f0075b070ab2bc0faef2734114bae
  new: v8.2.0 | source=https://github.com/symfony/process.git | dist=https://api.github.com/repos/symfony/process/zipball/2c176461fd9614ffa1bb292ca7c95205d0e928c9
symfony/routing
  old: v8.1.12 | source=https://github.com/symfony/routing.git | dist=https://api.github.com/repos/symfony/routing/zipball/55df7515cdd7769113e46dbeba7942c1ccab8590
  new: v8.2.0 | source=https://github.com/symfony/routing.git | dist=https://api.github.com/repos/symfony/routing/zipball/8011ee5bd1b7a9236b9f2292ca8e674ab2c8ca0a
symfony/string
  old: v8.1.13 | source=https://github.com/symfony/string.git | dist=https://api.github.com/repos/symfony/string/zipball/ff6a90fe4c4e0e4de484d07189aa25d6d7f447be
  new: v8.2.0 | source=https://github.com/symfony/string.git | dist=https://api.github.com/repos/symfony/string/zipball/24a5a339853a0742edfc8a456d55e3314d489555
symfony/translation
  old: v8.1.11 | source=https://github.com/symfony/translation.git | dist=https://api.github.com/repos/symfony/translation/zipball/d065adf56e5508293e80d7c140b0a9e043b63e9c
  new: v8.2.0 | source=https://github.com/symfony/translation.git | dist=https://api.github.com/repos/symfony/translation/zipball/264c617ec5632d333b0802fa17c3736ecce72125
symfony/uid
  old: v8.1.9 | source=https://github.com/symfony/uid.git | dist=https://api.github.com/repos/symfony/uid/zipball/cb487cf30380f0b0b090973bb9c0588193c06685
  new: v8.2.0 | source=https://github.com/symfony/uid.git | dist=https://api.github.com/repos/symfony/uid/zipball/99e23541e3c9f3ef266be02ff7556671bbdd4544
symfony/var-dumper
  old: v8.1.12 | source=https://github.com/symfony/var-dumper.git | dist=https://api.github.com/repos/symfony/var-dumper/zipball/f681b9e07afd027556e5b1eda96fcad5a27a2b98
  new: v8.2.0 | source=https://github.com/symfony/var-dumper.git | dist=https://api.github.com/repos/symfony/var-dumper/zipball/459bfdcf52cdea470ff75ce9a81b91acf6b90964
vlucas/phpdotenv
  old: v5.8.0 | source=https://github.com/phpdotenv/phpdotenv.git | dist=https://api.github.com/repos/phpdotenv/phpdotenv/zipball/96149103e62ac67e915f6d2ef59b72dee2e011e0
  new: v5.8.1 | source=https://github.com/phpdotenv/phpdotenv.git | dist=https://api.github.com/repos/phpdotenv/phpdotenv/zipball/ba37876e98122ca15151247ce1187d20ee8bf4e0
webmozart/assert
  old: 2.5.0 | source=https://github.com/webmozarts/assert.git | dist=https://api.github.com/repos/webmozarts/assert/zipball/8a163706bbcac613733dba03f51e13b5eb1bb819
  new: 2.5.1 | source=https://github.com/webmozarts/assert.git | dist=https://api.github.com/repos/webmozarts/assert/zipball/e578132c01bd0c64108386ab20d8217cd175ddec
--- ADDED PACKAGE DETAILS ---
symfony/polyfill-deepclone	v1.43.2	https://github.com/symfony/polyfill-deepclone.git	https://api.github.com/repos/symfony/polyfill-deepclone/zipball/82274308b59f6e96f53a3fb37fc40877d843e5a5
--- REMOVED PACKAGE DETAILS ---
symfony/polyfill-uuid	v1.43.0	https://github.com/symfony/polyfill-uuid.git	https://api.github.com/repos/symfony/polyfill-uuid/zipball/b23ff8245cc5c4479ea2be3d0132d2e6dd433993
--- NON-OFFICIAL URL HOSTS AMONG CHANGED RECORDS ---

exec
/bin/bash -lc "printf '%s\\n' '--- LOCK COUNTS / DEPENDENCY EDGE ---'
for c in 6cd6672 2ea10e6; do
  printf '%s: ' \""'$c"
  git show "$c":composer.lock | jq '"'[((.packages // []) + (.\"packages-dev\" // [])) | .[]] | length'
done
git show 2ea10e6:composer.lock | jq -r '(.packages // [])[], (.\"packages-dev\" // [])[] | select(.name == \"symfony/http-foundation\") | {version, require}'
printf '%s\\n' '--- SAME-VERSION PACKAGE RECORD CHANGES (excluding time) ---'
php -r '
"'$old = json_decode(file_get_contents($argv[1]), true, 512, JSON_THROW_ON_ERROR);
$new = json_decode(file_get_contents($argv[2]), true, 512, JSON_THROW_ON_ERROR);
$map = static function (array $lock): array {
    $packages = array_merge($lock["packages"] ?? [], $lock["packages-dev"] ?? []);
    $result = [];
    foreach ($packages as $package) {
        $result[$package["name"]] = $package;
    }
    return $result;
};
$old = $map($old);
$new = $map($new);
foreach (array_intersect(array_keys($old), array_keys($new)) as $name) {
    if (($old[$name]["version"] ?? null) === ($new[$name]["version"] ?? null)) {
        $oldRecord = $old[$name];
        $newRecord = $new[$name];
        unset($oldRecord["time"], $newRecord["time"]);
        if (json_encode($oldRecord, JSON_SORT_KEYS) !== json_encode($newRecord, JSON_SORT_KEYS)) {
            echo $name, "'"\\t\", "'$old[$name]["version"], PHP_EOL;
        }
    }
}
'"' <(git show 6cd6672:composer.lock) <(git show 2ea10e6:composer.lock)" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 exited 255 in 59ms:
--- LOCK COUNTS / DEPENDENCY EDGE ---
6cd6672: 213
2ea10e6: 213
{
  "version": "v8.2.0",
  "require": {
    "php": ">=8.4.1",
    "symfony/deprecation-contracts": "^2.5|^3",
    "symfony/polyfill-deepclone": "^1.43.1",
    "symfony/polyfill-mbstring": "^1.1"
  }
}
--- SAME-VERSION PACKAGE RECORD CHANGES (excluding time) ---
PHP Warning:  file_get_contents(/dev/fd/63): Failed to open stream: No such file or directory in Command line code on line 2
PHP Fatal error:  Uncaught JsonException: Syntax error in Command line code:2
Stack trace:
#0 Command line code(2): json_decode()
#1 {main}
  thrown in Command line code on line 2

exec
/bin/bash -lc "printf '%s\\n' '--- SAME-VERSION PACKAGE RECORD CHANGES (excluding time) ---'
git show 6cd6672:composer.lock | php -r '
"'$old = json_decode(stream_get_contents(STDIN), true, 512, JSON_THROW_ON_ERROR);
$new = json_decode(shell_exec("git show 2ea10e6:composer.lock"), true, 512, JSON_THROW_ON_ERROR);
$map = static function (array $lock): array {
    $packages = array_merge($lock["packages"] ?? [], $lock["packages-dev"] ?? []);
    $result = [];
    foreach ($packages as $package) {
        $result[$package["name"]] = $package;
    }
    return $result;
};
$old = $map($old);
$new = $map($new);
foreach (array_intersect(array_keys($old), array_keys($new)) as $name) {
    if (($old[$name]["version"] ?? null) === ($new[$name]["version"] ?? null)) {
        $oldRecord = $old[$name];
        $newRecord = $new[$name];
        unset($oldRecord["time"], $newRecord["time"]);
        if (json_encode($oldRecord, JSON_SORT_KEYS) !== json_encode($newRecord, JSON_SORT_KEYS)) {
            echo $name, "'"\\t\", "'$old[$name]["version"], PHP_EOL;
        }
    }
}
'"'" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 exited 255 in 18ms:
--- SAME-VERSION PACKAGE RECORD CHANGES (excluding time) ---
PHP Fatal error:  Uncaught Error: Undefined constant "JSON_SORT_KEYS" in Command line code:19
Stack trace:
#0 {main}
  thrown in Command line code on line 19

exec
/bin/bash -lc "printf '%s\\n' '--- SAME-VERSION PACKAGE RECORD CHANGES (excluding time) ---'
git show 6cd6672:composer.lock | php -r '
"'$old = json_decode(stream_get_contents(STDIN), true, 512, JSON_THROW_ON_ERROR);
$new = json_decode(shell_exec("git show 2ea10e6:composer.lock"), true, 512, JSON_THROW_ON_ERROR);
$map = static function (array $lock): array {
    $packages = array_merge($lock["packages"] ?? [], $lock["packages-dev"] ?? []);
    $result = [];
    foreach ($packages as $package) {
        $result[$package["name"]] = $package;
    }
    return $result;
};
$sort = static function (&$value) use (&$sort): void {
    if (!is_array($value)) { return; }
    foreach ($value as &$child) { $sort($child); }
    unset($child);
    if (array_is_list($value)) { return; }
    ksort($value);
};
$old = $map($old);
$new = $map($new);
foreach (array_intersect(array_keys($old), array_keys($new)) as $name) {
    if (($old[$name]["version"] ?? null) === ($new[$name]["version"] ?? null)) {
        $oldRecord = $old[$name];
        $newRecord = $new[$name];
        unset($oldRecord["time"], $newRecord["time"]);
        $sort($oldRecord);
        $sort($newRecord);
        if (json_encode($oldRecord) !== json_encode($newRecord)) {
            echo $name, "'"\\t\", "'$old[$name]["version"], PHP_EOL;
        }
    }
}
'"'" in /home/cesar/ai-worktrees/calify-fit-api-laravel-1345
 succeeded in 26ms:
--- SAME-VERSION PACKAGE RECORD CHANGES (excluding time) ---

codex
1. Solo cambian `composer.json` y `composer.lock`; sin archivos adicionales.

2. `composer.json` solo modifica:
   `laravel/framework`: `^13.0` → `^13.45`.

3. Paquetes actualizados:

   `guzzlehttp/guzzle` 8.5.0 → 8.6.2; `guzzlehttp/promises` 3.1.0 → 3.2.0; `guzzlehttp/psr7` 3.4.0 → 3.6.0; `laravel/framework` v13.42.0 → v13.45.0; `league/commonmark` 2.10.7 → 2.10.11; `monolog/monolog` 3.12.1 → 3.13.0; `nesbot/carbon` 3.15.1 → 3.15.2; `ramsey/uuid` 4.9.4 → 4.10.0.

   `symfony/clock` v8.1.9 → v8.2.0; `symfony/console` v8.1.12 → v8.2.0; `symfony/css-selector` v8.1.10 → v8.2.0; `symfony/error-handler` v8.1.10 → v8.2.0; `symfony/event-dispatcher` v8.1.5 → v8.2.0; `symfony/finder` v8.1.13 → v8.2.0; `symfony/http-foundation` v8.1.13 → v8.2.0; `symfony/http-kernel` v8.1.13 → v8.2.0; `symfony/mailer` v8.1.12 → v8.2.0; `symfony/mime` v8.1.12 → v8.2.0; `symfony/process` v8.1.12 → v8.2.0; `symfony/routing` v8.1.12 → v8.2.0; `symfony/string` v8.1.13 → v8.2.0; `symfony/translation` v8.1.11 → v8.2.0; `symfony/uid` v8.1.9 → v8.2.0; `symfony/var-dumper` v8.1.12 → v8.2.0; `vlucas/phpdotenv` v5.8.0 → v5.8.1; `webmozart/assert` 2.5.0 → 2.5.1.

   No hay cambios de versión mayor.

4. Único paquete añadido: `symfony/polyfill-deepclone` v1.43.2, requerido por `symfony/http-foundation` v8.2.0. Único paquete eliminado: `symfony/polyfill-uuid`.

5. Los paquetes de primer nivel restantes no cambian de versión; `require-dev` tampoco cambia.

6. Las fuentes de todos los paquetes modificados, añadidos y eliminados apuntan a GitHub oficial; las distribuciones usan `api.github.com` oficial.

Sin hallazgos.

VEREDICTO: APROBADO
tokens used
56.011
1. Solo cambian `composer.json` y `composer.lock`; sin archivos adicionales.

2. `composer.json` solo modifica:
   `laravel/framework`: `^13.0` → `^13.45`.

3. Paquetes actualizados:

   `guzzlehttp/guzzle` 8.5.0 → 8.6.2; `guzzlehttp/promises` 3.1.0 → 3.2.0; `guzzlehttp/psr7` 3.4.0 → 3.6.0; `laravel/framework` v13.42.0 → v13.45.0; `league/commonmark` 2.10.7 → 2.10.11; `monolog/monolog` 3.12.1 → 3.13.0; `nesbot/carbon` 3.15.1 → 3.15.2; `ramsey/uuid` 4.9.4 → 4.10.0.

   `symfony/clock` v8.1.9 → v8.2.0; `symfony/console` v8.1.12 → v8.2.0; `symfony/css-selector` v8.1.10 → v8.2.0; `symfony/error-handler` v8.1.10 → v8.2.0; `symfony/event-dispatcher` v8.1.5 → v8.2.0; `symfony/finder` v8.1.13 → v8.2.0; `symfony/http-foundation` v8.1.13 → v8.2.0; `symfony/http-kernel` v8.1.13 → v8.2.0; `symfony/mailer` v8.1.12 → v8.2.0; `symfony/mime` v8.1.12 → v8.2.0; `symfony/process` v8.1.12 → v8.2.0; `symfony/routing` v8.1.12 → v8.2.0; `symfony/string` v8.1.13 → v8.2.0; `symfony/translation` v8.1.11 → v8.2.0; `symfony/uid` v8.1.9 → v8.2.0; `symfony/var-dumper` v8.1.12 → v8.2.0; `vlucas/phpdotenv` v5.8.0 → v5.8.1; `webmozart/assert` 2.5.0 → 2.5.1.

   No hay cambios de versión mayor.

4. Único paquete añadido: `symfony/polyfill-deepclone` v1.43.2, requerido por `symfony/http-foundation` v8.2.0. Único paquete eliminado: `symfony/polyfill-uuid`.

5. Los paquetes de primer nivel restantes no cambian de versión; `require-dev` tampoco cambia.

6. Las fuentes de todos los paquetes modificados, añadidos y eliminados apuntan a GitHub oficial; las distribuciones usan `api.github.com` oficial.

Sin hallazgos.

VEREDICTO: APROBADO
