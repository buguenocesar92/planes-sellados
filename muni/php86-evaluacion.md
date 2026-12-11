# Evaluación PHP 8.6 — sistemas municipales (2026-11-28)

Solo evaluación. Las ramas son locales y no hay push, PR ni imágenes publicadas.

Fuentes:
- `php86-investigacion.md`: fuentes externas con URL.
- `php86-prueba-muni.md` y su carpeta `-evidencia/`: build y suites en el Xeon.


> **Corrección (28-nov, tarde):** la prueba de atencionvecino se hizo sobre un checkout local desactualizado
> (`develop` local en Laravel 12.70.0). `origin/develop` y `origin/main` están en **Laravel 13.42.0**. Por eso los
> fallos atribuidos a «Laravel 12 no soporta 8.6» no aplican al código real: hay que volver a medir atencionvecino
> sobre origin/develop. Lo que sigue en pie es subir a ≥ 13.44.1 (parche 8.6) y las restricciones de plataforma de
> composer, que se revisan de nuevo en el carril php86-base.

## Recomendación: **no adoptar todavía**. Revisar en enero de 2027

PHP 8.6.0 ya es estable (19-nov-2026) y la imagen base municipal compila y pasa su smoke test. Lo que falta es
el ecosistema alrededor:

| Bloqueo | Evidencia | Qué lo destraba |
|---|---|---|
| phpredis: la versión estable 6.3.0 no compila en 8.6; solo compila 6.4.0RC1 | build en `scaffold-laravel-filament-pwa/docker/base/` | que salga phpredis 6.4.0 estable |
| Laravel 12.x (atencionvecino 12.70) no soporta 8.6: faltan `create_sid()` en los handlers de sesión y salen 51.522 avisos de `spl_object_hash()`; 3 errores y 3 fallos nuevos | suite 8.4 frente a 8.6 | subir atencionvecino a Laravel 13 ≥ 13.44.1 |
| Laravel 13 recibió el parche para 8.6 recién en la 13.44.1; seguridad está en 13.36 y ferias-api en 13.38 | investigación (laravel/framework#61771) | subir a ≥ 13.44.1 |
| composer no instala en 8.6 por las restricciones de plataforma de phpspreadsheet, htmlpurifier, laminas-diactoros y octane | `composer install` en atencionvecino | que esos paquetes declaren soporte de 8.6 |
| Octane, Horizon y Livewire 4 no incluyen 8.6 en su CI | investigación | que lo agreguen (es riesgo, no bloqueo declarado) |

## Riesgos al migrar

- La imagen oficial 8.6 ya no trae `mbstring`. Hay que instalarla de forma explícita en la base.
- Cambian los valores por defecto de sesión (`strict_mode`, `httponly` y `samesite=Lax`). Hay que revisar los
  flujos de MFA y SSO.
- Hay `ValueError` y `TypeError` nuevos en gd, zip, intl y pcntl.
- Hay deprecaciones en el código propio: `PDO::MYSQL_ATTR_SSL_CA` en `config/database.php:61` y `:81` de
  atencionvecino. Es probable que lo mismo esté en otros repos que vienen del scaffold.
- ferias-api fija `config.platform.php = 8.5.12` en su `composer.json`.
- PHPStan nivel 8 no cambió con la versión: da los mismos 247 errores en 8.4 y en 8.6.

## Orden de adopción, cuando se destrabe

1. Imagen base `scaffold-laravel-filament-pwa/docker/base/`: añadir mbstring y phpredis estable, y correr
   smoke e `ImagenBaseTest` en CI.
2. Subir todos los repos a Laravel ≥ 13.44.1 todavía en PHP 8.5. Es un cambio independiente y conviene hacerlo
   primero.
3. Un repo piloto de bajo riesgo sin Octane, por ejemplo cas-graneros o dahua-reports si aplica.
4. Los repos con Octane y Horizon (seguridad, ferias-api) cuando Octane y Horizon declaren soporte de 8.6.
5. atencionvecino al final: antes requiere migrar de Laravel 12 a 13.

## Estado de lo hecho

- Rama local `feature/evaluar-php86` en el worktree `~/ai-worktrees/php86-muni-runtime`. Construyó haiku y
  revisó Opus, con 2 planes aprobados.
- atencionvecino quedó sin cambios en el repo. La imagen de prueba se armó fuera del árbol.
- Quedan imágenes locales `php86-eval/*` y los worktrees `php86-*`. Se pueden borrar.
- Nota: el repo `muni-php-runtime` no existe. La base municipal vive en el scaffold.
