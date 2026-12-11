# CERRADO: seg-ley-21719-r1 (fix/ley-21719-vigencia)

- Fecha: 2026-12-10
- Motivo: SUPERADO por develop. `git cherry origin/develop HEAD` no da equivalentes (los parches difieren), pero el contenido ya está en develop por la PR #424 (`feature/manual-vigente-ley-21719-docs`, MERGED) y la release 1.3.13/#425:
  - `Marco.tsx:253-255`, `marco.blade.php:170-172` y `sitio/pie.blade.php:23` en develop ya dicen «preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027».
  - `catalogo-tareas.{md,json}`, el análisis de grabación de audio y el spec MDM en develop ya citan 2027 y la Ley 21.855.
  - develop tiene su propio test: `tests/Feature/Documentacion/Ley21719VigenciaTest.php`.
- Lo único que la rama tiene y develop no: el título de la Ley 19.628 («sobre protección de la vida privada», nombre oficial, en vez de «sobre protección de datos personales») en `Marco.tsx` y `marco.blade.php`, y el test `VigenciaDeLaLey21719EnLosTextosTest.php`. Es un ajuste de redacción: queda anotado para César, no amerita una PR con conflictos en 4 archivos (la rama va 158 commits atrás).
- La revisión r1 CAMBIOS fue mecánica (verificación Pest interrumpida y vitest final en rojo); no se reconstruye.
