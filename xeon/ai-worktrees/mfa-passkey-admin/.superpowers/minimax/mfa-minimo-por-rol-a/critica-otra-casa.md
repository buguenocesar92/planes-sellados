# Crítica de otra casa — mfa-minimo-por-rol-a (ronda 9)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 06:13 -0300
- Plan criticado: sha256 850ff8e58e366c8c

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T06:08:53-03:00 contexto: git archive HEAD 4bc09b0 + .superpowers/minimax/mfa-minimo-por-rol-a/plan.md tests
---
Se contrastó el plan [plan.md](file:///home/cesar/.cache/agy1.yJVTKQ/.superpowers/minimax/mfa-minimo-por-rol-a/plan.md) completo contra el código real del repositorio.

Verificaciones realizadas:
- **Rutas, contratos y citas de código**: verificados contra [config/muni-mfa.php](file:///home/cesar/.cache/agy1.yJVTKQ/config/muni-mfa.php), [PoliticaMfa.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/PoliticaMfa.php), [SelectorDeMetodos.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/SelectorDeMetodos.php), [MfaChannelRegistry.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/MfaChannelRegistry.php), [AjustesMfa.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/AjustesMfa.php), [AjusteMfaNoPermitido.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/AjusteMfaNoPermitido.php), [AjustesMfa.php (Livewire)](file:///home/cesar/.cache/agy1.yJVTKQ/src/Livewire/AjustesMfa.php), [VerificarMfa.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Livewire/VerificarMfa.php), [ExigirSegundoFactor.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Http/Middleware/ExigirSegundoFactor.php), [ReforzarSesionParaAjustes.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Http/Middleware/ReforzarSesionParaAjustes.php), [StepUp.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/StepUp.php), [CodigoPendiente.php](file:///home/cesar/.cache/agy1.yJVTKQ/src/Support/CodigoPendiente.php), [routes/web.php](file:///home/cesar/.cache/agy1.yJVTKQ/routes/web.php) y [verificar-mfa.blade.php](file:///home/cesar/.cache/agy1.yJVTKQ/resources/views/verificar-mfa.blade.php). Todas las firmas, imports existentes, líneas citadas, nombres de ruta y verbos coinciden.
- **Seguridad**: se confirmó el orden de guardas en `ExigirSegundoFactor` (revocación → `enabled` → `auth` → tokens personales → exenciones → marca de verificación → mínimo por rol), la protección de `/mfa/ajustes` tanto en `ReforzarSesionParaAjustes` (403 ante no-GET o no autorizado) como en `Livewire/AjustesMfa::boot()` y `guardar()`, el alcance acotado de `$rescateDelMapa` respecto del step-up y las 5 condiciones de `admiteRescatePorCorreo()` (sin bypass de mínimo global, correo no permitido, política propia ni método no registrable).
- **Tests y documentación**: todos los archivos de prueba referenciados existen; los helpers globales propuestos no colisionan con [tests/Pest.php](file:///home/cesar/.cache/agy1.yJVTKQ/tests/Pest.php) ni con los existentes; las aserciones sobre `mfa_settings`, memoización por petición/cuenta, proyección atómica de ajustes, Livewire persistente y [CHANGELOG.md](file:///home/cesar/.cache/agy1.yJVTKQ/CHANGELOG.md) / [DocumentacionTest.php](file:///home/cesar/.cache/agy1.yJVTKQ/tests/Feature/DocumentacionTest.php) son verificables y consistentes con los 5 entregables del objetivo.

No se encontraron objeciones de fondo ni de forma.

CRITICA: SIN_OBJECIONES
--- rc=0
