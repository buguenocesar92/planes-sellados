# Textos sobre la Ley 21.719 a corregir (solo anotados, nada editado)

Fórmula correcta: «el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». Hoy rige la Ley 19.628. Nunca «ya rige» ni «ya cumple».
Rutas relativas a `/home/cesar/ai-worktrees/seg-e2e-develop`.

## Visibles para el vecino (afirman que la 21.719 ya se aplica)
- `resources/views/components/sitio/pie.blade.php:23` — «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719…» (pie de todo el sitio público).
- `resources/views/components/denuncia/marco.blade.php:170` — «…de acuerdo con la Ley 21.719» (denuncia sin JavaScript).
- `resources/js/publico/components/denuncia/Marco.tsx:253` — mismo texto en la denuncia React.
- `docs/manual/funcional/catalogo-tareas.md:132` — cita textual del pie anterior; también encabezados «Ley 21.719» en las secciones 6 y AUT-07 (líneas ~1863 y 1944).

## Fecha 1-dic-2026 o vigencia tratada como hecho (documentos internos)
- `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:209-215` — fecha «1 de diciembre de 2026» y prórroga a «1 de diciembre de 2027» (ambas distintas de la fecha vigente 15-oct-2027, Ley 21.855).
- `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561` — «Ley 21.719 (vigencia 1-dic-2026, con prórroga en discusión)».

## Menciones sin fecha (revisar redacción al compilar el manual)
- Comentarios de código «(Ley 21.719)» en `app/` y `config/` no son visibles; los textos de manuales `docs/manual/roles/*.md` mencionan la ley sin fecha: usar la fórmula de arriba al compilar.
- No se encontró «ya rige» referido a la 21.719 en código ni docs.
