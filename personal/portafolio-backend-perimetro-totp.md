# portafolio-backend: perimetro-totp — aprobado (30-nov-2026)

**Estado:** aprobado en la ronda 5. Rama `feature/perimetro-totp` (4 commits sobre `6ea8958`, último `bb2019b`),
**solo en local** (el repo no tiene remoto) y sin integrar a `develop`.

## Qué quedó

- **TOTP obligatorio en el panel** (autenticación por app nativa de Filament, con códigos de recuperación), sin
  excepción por entorno.
- **Un solo segundo factor:** superar el desafío TOTP marca la sesión y satisface el control `'mfa'` del scaffold.
  Una cuenta sin TOTP no recibe esa marca. La primera vez se entra con `php artisan panel:codigo-de-rescate`.
- **Perímetro:** portada pública apagable con `SITIO_PUBLICO` (se evalúa en cada petición), y `.env.example` cerrado:
  API headless apagada, panel solo por VPN, API solo por túnel o VPN, puerto atado a `127.0.0.1`.

## Evidencia (corrida por el arquitecto sobre `bb2019b`)

- Suite completa: 884 pasan, 26 omitidos, 1 riesgoso, ninguno falla. PHPStan nivel 8 sin errores. Pint sin diferencias.
- Escáneres estáticos con alcance completo (`--base develop`, 24 archivos): 0 altos, 0 medios, 2 olores bajos.
- Pruebas nuevas: `TotpDelPanelTest` (5), `IngresoConTotpTest` (6), `PerimetroDelProyectoTest` (6).

## Quién hizo qué

- Construyó Claude (sonnet): MiniMax sin saldo.
- Revisó Claude: Fable la ronda 4 (pidió dos verificaciones), sonnet la ronda 5 (aprobó). Codex y Copilot sin cuota.
- Plan sellado sin crítica externa (DeepSeek sin saldo).

## Desvíos

- Nueve archivos de pruebas existentes tocados: ocho solo añaden el helper `conAppDeAutenticacion()` para entrar al
  panel con TOTP configurado; `EsquemaDiagramaTest` suma las dos columnas nuevas de `users`. Ninguna aserción cambió.
- `bind_host` añadido a `config/sitio.php` y un comentario de `docker-compose.yml` reformulado, ambos forzados por
  pruebas existentes.
- La Tarea final la registró el arquitecto (el constructor pierde verificaciones largas por el tope de 10 minutos).

## Pendiente

- `IngresoConTotpTest.php:126` no comprueba el código de salida de `panel:codigo-de-rescate` (observación del revisor).
- Una prueba «riesgosa» en la suite, sin identificar si es anterior al cambio.
- **Sin probar en navegador:** el alta de TOTP y el ingreso reales en el panel. Solo hay pruebas automáticas.
- Esta rama y `feature/contenido-exportador` salen ambas de `develop` y tocan `RolesSeeder`, `tests/Pest.php` y pruebas
  del panel: al integrarlas hay que correr la suite completa de nuevo sobre la unión.
- Barrido de calidad (`/security-review`, axe claro/oscuro del panel) antes del primer despliegue.
