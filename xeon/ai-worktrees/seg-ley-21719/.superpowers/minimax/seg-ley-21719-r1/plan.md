# seg-ley-21719-r1 — Los textos para el vecino dicen que el sistema está preparado para la Ley 21.719, que entra en vigencia el 15-oct-2027

Worktree `/home/cesar/ai-worktrees/seg-ley-21719`, rama `fix/ley-21719-vigencia`, base `origin/develop` (5b9a819a). Sin push.

## Diagnóstico

La Ley 21.855 (D.O. 23-nov-2026; BCN idNorma 1230520) posterga la entrada en vigencia de la Ley 21.719 al **15 de octubre de 2027**. Hoy rige la Ley 19.628. Hay tres textos visibles para el vecino que afirman que los datos «se tratan según la Ley 21.719», es decir, como si ya rigiera:

- `resources/views/components/sitio/pie.blade.php:23` — pie de todo el sitio público: «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el aviso que los pide.»
- `resources/views/components/denuncia/marco.blade.php:170-172` — denuncia sin JavaScript: «Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 21.719 sobre protección de datos personales. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.»
- `resources/js/publico/components/denuncia/Marco.tsx:253-255` — el mismo texto en la denuncia React.

Documentos internos con fechas viejas:
- `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:209-215` (1-dic-2026 y prórroga a 1-dic-2027).
- `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561` («vigencia 1-dic-2026, con prórroga en discusión»).
- `docs/manual/funcional/catalogo-tareas.md:132` (cita textual del pie).

**Decisión (César):** la mención a la 21.719 **se mantiene**. Solo cambia la vigencia, con la redacción exacta «el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». Nunca «ya rige» ni «ya cumple». Los controles (minimización, plazos, cifrado) no cambian. Los comentarios de código «(Ley 21.719)» no son visibles y no se tocan.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es un cambio de copy en tres vistas y tres documentos, sin estructura nueva.

## Tarea 1 — Textos para el vecino

Textos nuevos, exactos:
- **Pie** (`pie.blade.php:23`): «Los datos personales que se entregan en este sistema se tratan conforme a la Ley 19.628, solo para el aviso que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.»
- **Denuncia** (Blade `marco.blade.php` y React `Marco.tsx`, el mismo texto en ambos): «Tus datos se tratan solo para gestionar esta denuncia, conforme a la Ley 19.628 sobre protección de la vida privada. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.»

**Tests de aceptación (nuevos o ampliados; rojo primero):**
1. Pest feature: `GET` de la portada pública (la ruta que renderiza `x-sitio.pie`; buscarla en `routes/`) contiene «preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027» y «Ley 19.628», y **no** contiene «se tratan según la Ley 21.719».
2. Pest feature: la denuncia sin JavaScript (la ruta que usa `x-denuncia.marco`) cumple las mismas tres aserciones.
3. Vitest del `Marco.tsx` de la denuncia React (ubicar un test existente de `resources/js/publico/components/denuncia/` o crear `Marco.ley.test.tsx`): mismas tres aserciones sobre el texto renderizado.
4. Test de paridad: el párrafo legal de `marco.blade.php` y el de `Marco.tsx` dicen lo mismo, normalizando espacios. Si ya existe un test de paridad Blade/React de la denuncia, se amplía.
5. Ningún test existente que fije el texto viejo queda sin actualizar. Buscar con `grep -rn "según la Ley 21.719\|de acuerdo con la Ley 21.719" tests e2e resources/js`.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ley-21719-r1 1 [--rojo] '~/bin/carga-segura seg-ley-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ley-21719 tests/Feature'`
- `verificar.sh seg-ley-21719-r1 1 [--rojo] '~/bin/carga-segura seg-ley-vitest -- npx vitest run resources/js/publico'`

Commit: `fix(textos): el sitio dice que el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley 21.855), y que hoy se trata conforme a la Ley 19.628`.

## Tarea 2 — Documentos internos

- En los tres documentos del diagnóstico, reemplazar las fechas 1-dic-2026 y 1-dic-2027 por «15 de octubre de 2027 (Ley 21.855, D.O. 23-nov-2026)».
- Actualizar la cita del pie en `catalogo-tareas.md` al texto nuevo.
- Sin otros cambios de contenido.

**Test:** `grep -rnE "1 de diciembre de 202[67]|1-dic-202[67]" docs | grep -i "21.719"` no devuelve nada.

Verificación: `verificar.sh seg-ley-21719-r1 2 'bash -c "! grep -rnE \"1 de diciembre de 202[67]|1-dic-202[67]\" docs | grep -i 21.719"'`

Commit: `docs: la vigencia de la Ley 21.719 pasa al 15 de octubre de 2027 (Ley 21.855)`.

## Verificación final

- `verificar.sh seg-ley-21719-r1 final '~/bin/carga-segura seg-ley-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ley-21719 tests/Feature tests/Unit'`
- `verificar.sh seg-ley-21719-r1 final '~/bin/carga-segura seg-ley-vitest -- npx vitest run'`
- `verificar.sh seg-ley-21719-r1 final '~/bin/carga-segura seg-ley-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-ley-21719-r1 final '~/bin/carga-segura seg-ley-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-ley-21719-r1 final 'red-team-fuzzer .'`
- `verificar.sh seg-ley-21719-r1 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- Si un test **ajeno** vence por tiempo, repetir una vez; si sigue, anotar en `reporte.md` y detenerse sin tocarlo.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- No tocar comentarios de código ni controles.

## Fuera de alcance

Comentarios «(Ley 21.719)» en el código, la lógica de privacidad, los manuales de roles (se rehacen con el manual nuevo), push, PR y merge.

PLAN_LISTO
