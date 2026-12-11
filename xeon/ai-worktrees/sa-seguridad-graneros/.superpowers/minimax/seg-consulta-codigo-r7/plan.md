# seg-consulta-codigo-r7 — el test del hotfix #393 se adapta al diseño de código único sin perder el caso de César

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo`, base = HEAD actual (tras fusionar `origin/develop`, que trae el hotfix #393). Sin push.

## Diagnóstico

- El hotfix #393 agregó `tests/Feature/Publico/ConsultaConCredencialSucioTest.php`, que prueba la regla vieja (folio + RUT **o** código). Con RUT y código, manda el código.
- Este rediseño deja `/consultar` **solo con el código**. El RUT solo sirve en el canje (`/consultar/recuperar`).
- Tras la fusión falla un caso: «c3: solo RUT correcto → encuentra». En el diseño nuevo eso ya no aplica.
- **Pedido de César (vía dev-ec):** adaptar sin borrar la cobertura. El caso que la motivó debe seguir cubierto: un RUT autocompletado o basura en cualquier campo sobrante del formulario **no** debe impedir consultar con un código válido.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: solo se adapta un test.

## Tarea 1 — Adaptar el test

En `ConsultaConCredencialSucioTest.php`, sin tocar código de la app:
1. **Casos que se reescriben:**
   - **(c1, caso de César):** `POST /consultar` con un código válido **más** un campo `rut` sobrante con un RUT válido de otra persona, como lo pondría el autocompletado, y también con basura: espacios, NBSP, U+2060, texto. Encuentra el aviso con 200 y sin errores de sesión.
   - **(c1b):** lo mismo en `POST /consultar/dato` con un `dato` válido: agrega el dato.
   - **(c2):** código inválido con un RUT correcto del titular da la respuesta uniforme de «no encontrado». El RUT **no** abre nada.
   - **(c3, nuevo):** solo un RUT, sin código, en `/consultar` no encuentra el aviso. Responde el error de forma del código o la respuesta uniforme, la que dé hoy el diseño (medirla y fijarla). El RUT solo sirve en el canje.
   - **(c6):** ninguna respuesta contiene «Escribe solo uno».
2. Conservar los casos de invisibles y basura que sigan teniendo sentido con el campo único.
3. **Comentario del archivo:** explicar el origen (hotfix #393 del 30-nov) y por qué el caso de César se mantiene: el RUT autocompletado no repintado.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r7 1 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico tests/Feature/ConsultaDeFolioTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/Sitio'`

Commit: `test(consulta): el caso del RUT autocompletado sigue cubierto con el código único`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r7 final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-consulta-codigo-r7 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. **No** cambiar código de `app/`: si un caso falla por la app, anotarlo en `reporte.md` y detenerse.

## Fuera de alcance

Código de la app, otros tests, push, PR y merge.

## Crítica del plan

Adaptación de un test por la fusión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
