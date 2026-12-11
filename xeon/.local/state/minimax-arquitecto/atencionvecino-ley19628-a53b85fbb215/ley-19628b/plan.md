# Plan ley-19628b — atencionvecino: la Ley 21.719 entra en vigencia el 15 de octubre de 2027

Orden de César (1-dic-2026): «no sacarlo, sino que ya estamos preparados para eso, y solo cambiar a la nueva
fecha». La Ley 21.855 (Diario Oficial del 23-nov-2026) sustituyó la fecha del artículo primero transitorio de la
Ley 21.719: entra en vigencia el **15 de octubre de 2027**. Hasta esa fecha rige la **Ley 19.628**.

Solo cambia TEXTO. Ningún control, lógica, validación, ruta ni diseño cambia. La mención de la Ley 21.719 se
mantiene. Redacción obligatoria: «estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre
de 2027». Prohibido escribir «ya cumplimos», «cumple con la Ley 21.719» o que la 21.719 «rige» o está «vigente».

Base: `origin/develop` = `545ad26`. Worktree `/home/cesar/ai-worktrees/atencionvecino-ley19628`, rama
`docs/claude-ley-19628-vigencia-20261201`.


> **Por qué existe `ley-19628b`.** Es el mismo plan que `ley-19628`, corregido por el arquitecto antes de la revisión
> de fondo: el barrido final no mira `CHANGELOG.md` (su entrada cita a propósito la frase reemplazada) y este repo no
> tiene PHPStan. El `verificacion.txt` de `ley-19628` es solo-anexar y conserva rojos de comandos que ya no están en
> el plan (PHPStan inexistente, el barrido viejo y una copia con una comilla de más), que la compuerta no puede dar por
> superados. Las tareas 1 y 2 ya están construidas y commiteadas (`7ed91ce`, `5bda4c6`); los rojos de TDD quedaron
> registrados en `.superpowers/minimax/ley-19628/verificacion.txt`. En este slug solo se registran las verificaciones
> en verde.

## Diagnóstico

Barrido `git grep -nE '21[.]?719|19[.]?628|1 de diciembre de 2026|1-dic-2026|2026-12-01|diciembre de 2026|vigen' origin/develop`
revisado a mano. Las menciones de la Ley 21.719 en comentarios, PHPDoc y mensajes de operador describen lo que la ley
pide (trazabilidad, minimización) y no afirman fecha ni vigencia: quedan. Solo dos afirmaciones de vigencia o de
conformidad actual:

1. `resources/views/publico/nuevo-requerimiento.blade.php:163-164` — **de cara al vecino**: el aviso de privacidad
   que el vecino acepta dice que sus datos se tratan «en conformidad con la Ley N° 21.719», ley que todavía no rige.
   Lo asserta `tests/Feature/VistasPublicoTest.php:40` (`assertSee('Ley N° 21.719')`, sigue siendo verdad).
2. `docs/privacidad/INFORME_RAT_REVISION_JURIDICA_2026-09-01.md:225-227` — dice que la Ley 21.719 «entra en plena
   vigencia el 1 de diciembre de 2026». Es el informe para la Dirección Jurídica, que se lee hoy: se actualiza.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón: el cambio es solo texto de una vista, un test y documentación; no hay estructura de código
nueva que organizar (anti-*patternitis*).

## Tarea 1 — Aviso de privacidad del formulario público (vecino)

Archivos: `tests/Feature/VistasPublicoTest.php`, `resources/views/publico/nuevo-requerimiento.blade.php`.

### Test primero (rojo)

En `tests/Feature/VistasPublicoTest.php`, reemplazar el método `test_muestra_el_formulario_publico_de_ingreso`
(líneas 34-41) por exactamente:

```php
    public function test_muestra_el_formulario_publico_de_ingreso(): void
    {
        $this->get(route('publico.requerimientos.crear'))
            ->assertOk()
            ->assertViewIs('publico.nuevo-requerimiento')
            ->assertSee('Ingresa tu solicitud')
            ->assertSee('Ley N° 21.719')
            ->assertSee('conforme a la Ley N° 19.628.')
            ->assertSee('Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.')
            ->assertDontSee('en conformidad con la Ley N° 21.719');
    }
```

### Cambio

En `resources/views/publico/nuevo-requerimiento.blade.php`, reemplazar las líneas 163-164:

```
                        He leído y tomo conocimiento de que mis datos personales serán tratados para la gestión y
                        resolución de este requerimiento, en conformidad con la Ley N° 21.719.
```

por exactamente estas tres líneas (misma sangría de 24 espacios):

```
                        He leído y tomo conocimiento de que mis datos personales serán tratados para la gestión y
                        resolución de este requerimiento, conforme a la Ley N° 19.628.
                        Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.
```

Nada más cambia en la vista (ni el `<input>`, ni `name="aviso_privacidad"`, ni clases).

### Verificación

Rojo (antes del cambio, ya ejecutado por el arquitecto):

```
bash $S/verificar.sh ley-19628b 1 --rojo "! grep -n 'en conformidad con la Ley N° 21.719' resources/views/publico/nuevo-requerimiento.blade.php && grep -q 'Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.' resources/views/publico/nuevo-requerimiento.blade.php"
```

Verde (después del cambio, sale 0):

```
bash $S/verificar.sh ley-19628b 1 "! grep -n 'en conformidad con la Ley N° 21.719' resources/views/publico/nuevo-requerimiento.blade.php && grep -q 'Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.' resources/views/publico/nuevo-requerimiento.blade.php"
bash $S/verificar.sh ley-19628b 1 "/home/cesar/bin/carga-segura av-ley-vistas -- php artisan test --filter=test_muestra_el_formulario_publico_de_ingreso"
```

Criterios: el test pasa; la vista mantiene «Ley N° 21.719» y ya no dice «en conformidad con la Ley N° 21.719».

Commit: `git commit --only -- tests/Feature/VistasPublicoTest.php resources/views/publico/nuevo-requerimiento.blade.php`
con mensaje «Aviso de privacidad: rige la Ley 19.628 y la 21.719 entra en vigencia el 15-oct-2027».

## Tarea 2 — Informe RAT para Jurídica, CHANGELOG

Archivos: `docs/privacidad/INFORME_RAT_REVISION_JURIDICA_2026-09-01.md`, `CHANGELOG.md`.

### Cambio en el informe

Reemplazar las líneas 225-227:

```
- La afirmación de que la Ley 21.719 **entra en plena vigencia el 1 de diciembre de 2026** y crea la
  Agencia de Protección de Datos Personales proviene de la documentación de diseño del paquete
  compartido, no del texto legal citado en el código.
```

por exactamente:

```
- La afirmación original de que la Ley 21.719 tenía como fecha de entrada en vigencia el 1 de diciembre
  de 2026 y crea la Agencia de Protección de Datos Personales proviene de la documentación de diseño del
  paquete compartido, no del texto legal citado en el código. **Actualización del 1 de diciembre de 2026:**
  la Ley 21.855 (Diario Oficial del 23 de noviembre de 2026) sustituyó esa fecha. Estamos preparados para
  la Ley 21.719, que entra en vigencia el 15 de octubre de 2027; hasta esa fecha rige la Ley 19.628.
```

### CHANGELOG

En `CHANGELOG.md`, insertar justo después de la línea 3 (`## [Sin publicar]`) y su línea en blanco, antes de
`### Corregido`, exactamente:

```
### Cambiado

- El aviso de privacidad del formulario público de ingreso ya no dice que los datos se tratan
  «en conformidad con la Ley N° 21.719»: la Ley 21.855 movió su entrada en vigencia. Ahora dice que se
  tratan conforme a la Ley N° 19.628, que es la que rige, y que estamos preparados para la
  Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027. El informe RAT para Jurídica quedó con
  la misma fecha. Solo texto: ningún control cambia.

```

### Verificación

```
bash $S/verificar.sh ley-19628b 2 --rojo "! grep -rn 'plena vigencia el 1 de diciembre de 2026' docs/privacidad/ && grep -q 'que entra en vigencia el 15 de octubre de 2027' docs/privacidad/INFORME_RAT_REVISION_JURIDICA_2026-09-01.md"
bash $S/verificar.sh ley-19628b 2 "! grep -rn 'plena vigencia el 1 de diciembre de 2026' docs/privacidad/ && grep -q 'que entra en vigencia el 15 de octubre de 2027' docs/privacidad/INFORME_RAT_REVISION_JURIDICA_2026-09-01.md && grep -q '15 de octubre de 2027' CHANGELOG.md"
```

(El `--rojo` lo ejecutó el arquitecto antes de sellar; el constructor corre el verde.)

Commit: `git commit --only -- docs/privacidad/INFORME_RAT_REVISION_JURIDICA_2026-09-01.md CHANGELOG.md` con mensaje
«Informe RAT y CHANGELOG: la Ley 21.719 entra en vigencia el 15-oct-2027».

## Verificación final

Preparación del worktree (no es verificación): si falta `vendor/`, correr
`/home/cesar/bin/carga-segura av-ley-composer -- composer install --no-interaction --no-progress`; nunca se copia el `.env`
real. La base de pruebas va por variables de entorno `DB_*` exportadas en el shell (como el CI), contra una MariaDB
efímera de pruebas, y si hace falta archivo de entorno se usa la plantilla (`.env.testing.example` o `.env.example`).

```
bash $S/verificar.sh ley-19628b final "! git grep -nE 'en conformidad con la Ley N° 21.719|plena vigencia el 1 de diciembre de 2026|21[.]719[^.]{0,40}(ya rige|está vigente|en vigor)' -- resources app docs/privacidad && grep -q '15 de octubre de 2027' resources/views/publico/nuevo-requerimiento.blade.php"
bash $S/verificar.sh ley-19628b final "/home/cesar/bin/carga-segura av-ley-suite -- php artisan test"
bash $S/verificar.sh ley-19628b final "php -l tests/Feature/VistasPublicoTest.php"
bash $S/verificar.sh ley-19628b final "red-team-fuzzer --base 545ad26 ."
bash $S/verificar.sh ley-19628b final "universal-pattern-detector --with-semgrep --base 545ad26 ."
```

Corrección del arquitecto antes de la revisión: el barrido no mira `CHANGELOG.md`, porque su entrada cita a
propósito la frase vieja que se reemplazó. Este repo no tiene PHPStan (ni `phpstan/phpstan` ni `larastan` en
`composer.json`, ni `phpstan.neon`): instalarlo está fuera de alcance; el único PHP tocado es un test, y se comprueba
con `php -l` más la suite completa.

Todas salen 0. Si la suite completa tiene un rojo que también falla en `545ad26` sin estos cambios, se documenta en
`verificacion.txt` con la prueba (mismo test rojo en la base) y no se toca: está fuera de alcance.

## Fuera de alcance

- Nada en `~/.claude`, el arnés, `verificar.sh`, `CARGA_MAX_*` ni `.env` (solo se copia, nunca se lee ni edita).
- Ningún control, lógica, validación, migración ni diseño. Ningún comentario o PHPDoc que cite la Ley 21.719 sin
  afirmar fecha ni vigencia.
- Planes y specs históricos de `docs/superpowers/` y las auditorías fechadas de `docs/seguridad/`.
- Sin push, PR ni merge.

PLAN_LISTO
