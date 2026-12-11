# Plan ley-19628 — discapacidad-graneros: la Ley 21.719 entra en vigencia el 15 de octubre de 2027

Orden de César (1-dic-2026): «no sacarlo, sino que ya estamos preparados para eso, y solo cambiar a la nueva
fecha». La Ley 21.855 (Diario Oficial del 23-nov-2026) sustituyó la fecha del artículo primero transitorio de la
Ley 21.719: entra en vigencia el **15 de octubre de 2027**. Hasta esa fecha rige la **Ley 19.628**.

Solo cambia TEXTO. Ningún control, lógica, validación, ruta ni diseño cambia. La mención de la Ley 21.719 se
mantiene. Redacción obligatoria: «estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre
de 2027». Prohibido escribir «ya cumplimos», «cumple con la Ley 21.719» o que la 21.719 «rige» o está «vigente».

Base: `origin/develop` = `fb57327`. Worktree `/home/cesar/ai-worktrees/discapacidad-graneros-ley19628`, rama
`docs/claude-ley-19628-vigencia-20261201`.

## Diagnóstico

Barrido `git grep -nE '21[.]?719|19[.]?628|1 de diciembre de 2026|1-dic-2026|2026-12-01|diciembre de 2026|vigen' origin/develop`
revisado a mano. No hay ninguna fecha de vigencia escrita. Las menciones de la Ley 21.719 en comentarios, PHPDoc y
mensajes de operador describen lo que la ley pide y quedan. Lo que afirma que hoy se cumple o se trata conforme
a la Ley 21.719, o que «funciona» ya:

1. `resources/views/landing.blade.php:276` — **de cara al vecino** (pie de la landing pública): «Se tratan conforme
   a la <b>Ley 21.719</b>». Hoy rige la 19.628. Ningún test asserta este texto (`tests/Feature/RootRedirectTest.php`
   solo mira «Oficina de Inclusión»).
2. Videotutorial (narración y portadas que ve quien mira el video):
   - `demo/guiones/ley21719.mjs:69` — título de portada `'Ley 21.719, funcionando'`.
   - `demo/guiones/arcop-corp.mjs:28` — narración «La Ley 21.719 le da derechos sobre ellos».
   - `demo/guiones/administracion.mjs:37` — narración «…se registra, que es lo que exige la Ley 21.719.»
3. Comentarios y docs:
   - `demo/guiones/ley21719.mjs:10` — «cómo este sistema cumple la Ley 21.719».
   - `demo.config.mjs:2` — «Videotutorial de cumplimiento de la Ley 21.719…».
   - `README.md:120` — «(cumplimiento Ley 21.719)».

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón: el cambio es solo texto de una vista, un test, guiones de video y documentación; no hay
estructura de código nueva que organizar (anti-*patternitis*).

## Tarea 1 — Pie de la landing pública (vecino)

Archivos: `tests/Feature/RootRedirectTest.php`, `resources/views/landing.blade.php`.

### Test primero (rojo)

Agregar al final de `tests/Feature/RootRedirectTest.php` exactamente:

```php

it('la landing dice que rige la Ley 19.628 y que estamos preparados para la Ley 21.719', function () {
    $this->get('/')
        ->assertOk()
        ->assertSee('Se tratan conforme a la <b>Ley 19.628</b>', false)
        ->assertSee('Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.', false)
        ->assertDontSee('Se tratan conforme a la <b>Ley 21.719</b>', false);
});
```

### Cambio

En `resources/views/landing.blade.php:276`, reemplazar la línea completa:

```
                <div class="gob-footer__col"><h4>Tus datos</h4><p>Los datos de salud y discapacidad son <b>sensibles</b>. Se tratan conforme a la <b>Ley 21.719</b>, con acceso restringido por rol y sin salir del municipio.</p></div>
```

por exactamente (misma sangría de 16 espacios, una sola línea):

```
                <div class="gob-footer__col"><h4>Tus datos</h4><p>Los datos de salud y discapacidad son <b>sensibles</b>. Se tratan conforme a la <b>Ley 19.628</b>, con acceso restringido por rol y sin salir del municipio. Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.</p></div>
```

### Verificación

Rojo (ya ejecutado por el arquitecto antes de sellar):

```
bash $S/verificar.sh ley-19628 1 --rojo "! grep -n 'Se tratan conforme a la <b>Ley 21.719</b>' resources/views/landing.blade.php && grep -q 'Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.' resources/views/landing.blade.php"
```

Verde (sale 0):

```
bash $S/verificar.sh ley-19628 1 "! grep -n 'Se tratan conforme a la <b>Ley 21.719</b>' resources/views/landing.blade.php && grep -q 'Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.' resources/views/landing.blade.php"
bash $S/verificar.sh ley-19628 1 "/home/cesar/bin/carga-segura disc-ley-landing -- php artisan test --compact tests/Feature/RootRedirectTest.php"
```

Commit: `git commit --only -- tests/Feature/RootRedirectTest.php resources/views/landing.blade.php` con mensaje
«Landing: rige la Ley 19.628 y la 21.719 entra en vigencia el 15-oct-2027».

## Tarea 2 — Videotutorial, README y CHANGELOG

Archivos: `demo/guiones/ley21719.mjs`, `demo/guiones/arcop-corp.mjs`, `demo/guiones/administracion.mjs`,
`demo.config.mjs`, `README.md`, `CHANGELOG.md`. Reemplazos exactos (solo el texto entre comillas o la línea de
comentario; nada más de la línea ni del archivo cambia):

1. `demo/guiones/ley21719.mjs:10`
   - antes: ` * Videotutorial: cómo este sistema cumple la Ley 21.719.`
   - después: ` * Videotutorial: cómo este sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.`
2. `demo/guiones/ley21719.mjs:69-70`
   - antes:
     ```
                             titulo: 'Ley 21.719, funcionando',
                             subtitulo: 'Registro de tratamiento, derechos ARCOP y plazos legales',
     ```
   - después:
     ```
                             titulo: 'Preparados para la Ley 21.719',
                             subtitulo: 'Entra en vigencia el 15 de octubre de 2027 · Registro de tratamiento, derechos ARCOP y plazos legales',
     ```
3. `demo/guiones/arcop-corp.mjs:28`, el valor de `narrar:`
   - antes: `'El vecino es dueño de sus datos. La Ley 21.719 le da derechos sobre ellos, y el sistema los gestiona con plazos y trazabilidad.'`
   - después: `'El vecino es dueño de sus datos. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 y le da derechos sobre ellos: el sistema ya los gestiona con plazos y trazabilidad.'`
4. `demo/guiones/administracion.mjs:37`, el valor de `narrar:`
   - antes: `'Y todo queda auditado: cada acción sobre los datos —quién la hizo, cuándo y qué cambió— se registra, que es lo que exige la Ley 21.719.'`
   - después: `'Y todo queda auditado: cada acción sobre los datos —quién la hizo, cuándo y qué cambió— se registra. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.'`
5. `demo.config.mjs:2`
   - antes: ` * Videotutorial de cumplimiento de la Ley 21.719 en el sistema de discapacidad.`
   - después: ` * Videotutorial de la Ley 21.719 en el sistema de discapacidad: estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.`
6. `README.md:120`
   - antes: `  **no** existan tablas de *Feria* en esta base (cumplimiento Ley 21.719).`
   - después: `  **no** existan tablas de *Feria* en esta base (preparación para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027).`
7. `CHANGELOG.md`: agregar como primer ítem de `### Cambiado` (línea 69, dentro de `## Sin publicar`), justo después
   de la línea `### Cambiado` y su línea en blanco, exactamente:
   ```
   - La landing pública ya no dice que los datos se tratan conforme a la Ley 21.719: la Ley 21.855 movió
     su entrada en vigencia. Ahora dice que se tratan conforme a la Ley 19.628, que es la que rige, y que
     estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. El videotutorial
     y el README quedaron con la misma redacción. Solo texto: ningún control cambia.

   ```

### Verificación

Rojo (ya ejecutado por el arquitecto antes de sellar):

```
bash $S/verificar.sh ley-19628 2 --rojo "! grep -rnE 'Ley 21.719, funcionando|cumple la Ley 21.719|cumplimiento (de la )?Ley 21.719|le da derechos sobre ellos, y|que es lo que exige la Ley 21.719' demo demo.config.mjs README.md && grep -q '15 de octubre de 2027' demo/guiones/ley21719.mjs && grep -q '15 de octubre de 2027' demo/guiones/arcop-corp.mjs && grep -q '15 de octubre de 2027' demo/guiones/administracion.mjs && grep -q '15 de octubre de 2027' CHANGELOG.md"
```

Verde (sale 0):

```
bash $S/verificar.sh ley-19628 2 "! grep -rnE 'Ley 21.719, funcionando|cumple la Ley 21.719|cumplimiento (de la )?Ley 21.719|le da derechos sobre ellos, y|que es lo que exige la Ley 21.719' demo demo.config.mjs README.md && grep -q '15 de octubre de 2027' demo/guiones/ley21719.mjs && grep -q '15 de octubre de 2027' demo/guiones/arcop-corp.mjs && grep -q '15 de octubre de 2027' demo/guiones/administracion.mjs && grep -q '15 de octubre de 2027' CHANGELOG.md"
bash $S/verificar.sh ley-19628 2 "node --check demo/guiones/ley21719.mjs && node --check demo/guiones/arcop-corp.mjs && node --check demo/guiones/administracion.mjs && node --check demo.config.mjs"
```

Commit: `git commit --only -- demo/guiones/ley21719.mjs demo/guiones/arcop-corp.mjs demo/guiones/administracion.mjs demo.config.mjs README.md CHANGELOG.md`
con mensaje «Videotutorial y README: preparados para la Ley 21.719, que entra en vigencia el 15-oct-2027».

## Verificación final

Preparación del worktree (no es verificación): si falta `vendor/`, correr
`/home/cesar/bin/carga-segura disc-ley-composer -- composer install --no-interaction --no-progress`; nunca se copia el `.env`
real. La base de pruebas va por variables de entorno `DB_*` exportadas en el shell (como el CI), contra una MariaDB
efímera de pruebas, y si hace falta archivo de entorno se usa la plantilla (`.env.testing.example` o `.env.example`).

```
bash $S/verificar.sh ley-19628 final "! git grep -nE 'conforme a la <b>Ley 21.719</b>|Ley 21.719, funcionando|(^|[^n])cumple la Ley 21.719|21[.]719[^.]{0,40}(ya rige|está vigente|en vigor)' -- resources app demo demo.config.mjs README.md CHANGELOG.md && grep -q '15 de octubre de 2027' resources/views/landing.blade.php"
bash $S/verificar.sh ley-19628 final "/home/cesar/bin/carga-segura disc-ley-suite -- php artisan test --compact"
bash $S/verificar.sh ley-19628 final "/home/cesar/bin/carga-segura disc-ley-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G"
bash $S/verificar.sh ley-19628 final "red-team-fuzzer --base fb57327 ."
bash $S/verificar.sh ley-19628 final "universal-pattern-detector --with-semgrep --base fb57327 ."
```

Todas salen 0. Si la suite completa tiene un rojo que también falla en `fb57327` sin estos cambios, se documenta en
`verificacion.txt` con la prueba (mismo test rojo en la base) y no se toca: está fuera de alcance.

## Fuera de alcance

- Nada en `~/.claude`, el arnés, `verificar.sh`, `CARGA_MAX_*` ni `.env` (solo se copia, nunca se lee ni edita).
- No tocar el worktree `discapacidad-graneros-filament5122` de otro carril.
- Ningún control, lógica, validación, migración ni diseño. Ningún comentario, PHPDoc ni mensaje de operador que
  cite la Ley 21.719 sin afirmar fecha, vigencia ni cumplimiento (p. ej. «incumple la Ley 21.719» en los candados).
- Las vistas que citan «Consentimiento Firmado (Ley 19.628)» y el pie de `persona-ficha.blade.php` (ya correctos).
- Informes y reportes fechados de `.superpowers/` y `docs/superpowers/`, `reporte.md`.
- Sin push, PR ni merge.

PLAN_LISTO
