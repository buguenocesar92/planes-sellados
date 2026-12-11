# portafolio-backend: Filament 5.12.2 por avisos de seguridad — aprobado (30-nov-2026)

**Estado:** aprobado. Dos ramas, **solo en local** (remoto vacío, subida bloqueada por decisiones de César):

- `feature/filament-5-12-2-seguridad` (2 commits sobre `develop`, último `c740280`): la actualización sola.
- `feature/fase1-filament-5-12-2` (último `dd6b8ec`): la actualización unida a toda la fase 1 (integración →
  endurecimiento → importador). **Es la punta vigente del trabajo.**

## Qué quedó

- Filament `5.11.0 → 5.12.2`. `composer audit` pasó de 18 avisos (salto de autorización en acciones montadas,
  enumeración de correos en el ingreso, verificación de correo ajeno, entre otros) a 0. Shield sigue en `4.2.0`.
- La resolución arrastró Laravel `13.42.0 → 13.44.1`, Livewire `4.4.8 → 4.4.10` y Symfony `8.1.x → 8.2.0`.
- Livewire 4.4.10 responde 404 si un snapshot se reenvía declarando una ruta que no es la suya. Dos ajustes de
  preparación en `tests/Feature/MfaProtegeAccionesTest.php`; ninguna aserción existente cambió y se añadió una prueba:
  con el código verificado pero sin TOTP configurado, una acción del panel redirige a configurarlo.

## Evidencia (corrida por el arquitecto)

- Sobre `c740280` (base `develop`): suite 867 pasan, 26 omitidos, 1 riesgoso; PHPStan sin errores; audit 0.
- Sobre `dd6b8ec` (unión): suite 944 pasan, 26 omitidos, 1 riesgoso; PHPStan nivel 8 sin errores; Pint sin
  diferencias; `composer audit` 0; escáneres con `--base develop` sin hallazgos altos.

## Quién hizo qué

- Construyó Claude (sonnet); revisó Claude (Fable). Copilot no pudo: el diff del lock supera su tope de contexto.
- Planes sellados sin crítica externa (DeepSeek sin saldo). La unión de ramas la hizo el arquitecto (sin conflictos).

## Pendiente

- **Symfony 8.2.0** se publicó el 28-nov; las demás sesiones de Hefesto se quedaron en 8.1.13. Aquí se dejó 8.2 para
  no añadir una restricción que el scaffold no tiene. Mirar el arranque real antes del primer despliegue.
- Semgrep no analizó 6 bundles minificados de Filament (timeout); los 22 avisos medios de `innerHTML` son de esos bundles.
- La fila de `spatie/laravel-csp` en `CLAUDE.md` dice 3.29.0 y el lock tiene 3.28.3 (heredado del scaffold).
- No se probó el panel en navegador con las versiones nuevas.
