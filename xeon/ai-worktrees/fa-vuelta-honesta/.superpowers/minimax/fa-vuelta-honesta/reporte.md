# Reporte — la vuelta atrás dice la verdad y no construye en el servidor

Slug: `fa-vuelta-honesta`. Rama: `bugfix/claude-vuelta-atras-honesta-20261206`.
Base del plan: `323bcfcf7d38b683903b2afac6060cb2eec09330` (merge del PR #145).
Commit: `05be0bf` — `fix(despliegue): la vuelta atrás no anuncia que volvió si el up o la salud fallan, y nunca construye en el servidor`.

Archivos tocados (2, verificado contra la base con `git diff --name-only <base>...HEAD`):

- `.github/workflows/desplegar.yml` (11 líneas añadidas, 2 quitadas; `git diff --numstat` = `11 2`)
- `tests/Unit/VueltaAtrasHonestaTest.php` (nuevo)

## Qué cambió

1. `volver_atras()` revisa el código de salida del `up` de la imagen anterior. Si falla, emite
   `::error::La vuelta atrás a <SHA_ANTERIOR> FALLÓ: …`, corta la función antes de los `exec` y de la salud
   (no anuncia «El sitio volvió»), y el job sigue terminando con el código original (`exit "$rc"`).
2. El `up` de la vuelta atrás lleva `--no-build` (además de `--pull missing`). El `up` del despliegue normal no cambia.
3. El `::error::` de salud fallida ahora dice «La vuelta atrás a <SHA_ANTERIOR> FALLÓ» y conserva «TAMPOCO responde».

## Salidas (tal cual)

### Rojo (TDD, antes del cambio del workflow)

```
### VERIFICAR inicio tarea=1 rojo=1 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasHonestaTest.php
  Tests:    3 failed, 2 passed (14 assertions)
### VERIFICAR fin tarea=1 rojo=1 exit=1
```

Fallan el 1.º, el 3.º y el 4.º (falta `::error::La vuelta atrás a … FALLÓ` y falta `--no-build`);
pasan el 2.º y el 5.º (guardas: el anuncio cuando sí volvió y el despliegue normal sin `--no-build`).

### Verde

```
### VERIFICAR inicio tarea=1 rojo=0 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasHonestaTest.php
  Tests:    5 passed (23 assertions)
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

### No regresión (los 11 archivos que leen el workflow)

```
### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "bash .superpowers/minimax/fa-vuelta-honesta/contar.sh 92 …"
rc=0   Tests:    70 warnings, 22 passed (1121 assertions)
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

### Suite final (test nuevo + no regresión) y conteo exacto

```
### VERIFICAR inicio tarea=final rojo=0 cmd=bash -c "/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest … --exclude-filter=\"plantilla.*(no.puede|no_puede)\""
  Tests:    70 warnings, 27 passed (1144 assertions)
### VERIFICAR fin tarea=final rojo=0 exit=0

### VERIFICAR inicio tarea=final rojo=0 cmd=bash -c "bash .superpowers/minimax/fa-vuelta-honesta/contar.sh 97 …"
rc=0   Tests:    70 warnings, 27 passed (1144 assertions)
### VERIFICAR fin tarea=final rojo=0 exit=0
```

97 = 92 de la base + 5 del test nuevo.

### Controles de forma y de alcance

```
### VERIFICAR inicio tarea=1 rojo=0 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint --test tests/Unit/VueltaAtrasHonestaTest.php
{"tool":"pint","result":"passed"}
### VERIFICAR fin tarea=1 rojo=0 exit=0

### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "test \"$(git diff --numstat -- .github/workflows/desplegar.yml | cut -f1,2 | tr \"\t\" \" \")\" = \"11 2\""
### VERIFICAR fin tarea=1 rojo=0 exit=0

### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "test $(git diff -U0 -- .github/workflows/desplegar.yml | grep -E \"^\+[^+]\" | grep -cvE \"^\+( {14}| {18})[^ ]\") -eq 0"
### VERIFICAR fin tarea=1 rojo=0 exit=0

### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "git show HEAD:tests/Unit/VueltaAtrasHonestaTest.php | diff - tests/Unit/VueltaAtrasHonestaTest.php && git show HEAD:.github/workflows/desplegar.yml | diff - .github/workflows/desplegar.yml"
### VERIFICAR fin tarea=1 rojo=0 exit=0

### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "test \"$(git diff --name-only HEAD~1 HEAD | sort | tr \"\n\" \" \")\" = \".github/workflows/desplegar.yml tests/Unit/VueltaAtrasHonestaTest.php \""
### VERIFICAR fin tarea=1 rojo=0 exit=0

### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "test -z \"$(git status --short --untracked-files=all)\""
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

### Escáneres estáticos sobre el diff

```
### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base 323bcfcf7d38b683903b2afac6060cb2eec09330 .
Alcance:  diff contra 323bcfcf7d38 · 2 archivos analizados
Hallazgos: 0 ALTO, 0 MEDIO
Resultado: sin hallazgos en las reglas estáticas (esto no prueba ausencia de vulnerabilidades).
### VERIFICAR fin tarea=final rojo=0 exit=0

### VERIFICAR inicio tarea=final rojo=0 cmd=HOME=/home/cesar universal-pattern-detector --with-semgrep --base 323bcfcf7d38b683903b2afac6060cb2eec09330 .
Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO
Sin hallazgos (heurísticas limitadas: esto no certifica calidad ni seguridad).
### VERIFICAR fin tarea=final rojo=0 exit=0
```

## Advertencias y pendientes

- Los tests usan un `docker` falso: que `docker compose up --no-build` falle (y no construya) cuando la imagen falta
  en el servidor y en el registro no se probó con un daemon real.
- Prerrequisito PENDIENTE (no verificado en esta tarea) antes del merge a `main`: César, o quien opere el servidor,
  comprueba en el servidor que `docker compose up --help` lista `--no-build` y `--pull` (Compose v2). Con uno más
  viejo, la vuelta atrás falla con "unknown flag" y ahora lo dice con `::error::`.
- Los `exec` posteriores al `up` (`cache:clear`, `ferias:vigilar --simular`, `octane:reload`) siguen sin revisar su
  código: decide la salud pública, como antes.
- Si falla la vuelta del checkout a `SHA_ANTERIOR` (`desplegar.yml:367`), la vuelta atrás sigue con el compose del
  commit fallido; queda como mejora aparte.
- Si `--wait` falla solo por un servicio distinto de `app` (por ejemplo, el `worker`), la vuelta atrás se declara
  fallida sin revisar la salud pública, aunque `app` pueda estar sirviendo la versión anterior.

## Fuera de alcance (no se tocó)

- El `up` del despliegue normal (`$COMPOSE up -d --wait --wait-timeout 240` tras la trampa), `pull_policy: always` de
  `docker-compose.prod.yml` y el `$COMPOSE pull` del despliegue normal.
- La revisión del código de salida de la vuelta del checkout y de los `exec` dentro de `volver_atras()`.
- Reintentos o respaldo `|| up …` en la vuelta atrás.
- Quitar `build:` de `docker-compose.yml`.
- Editar tests existentes, `CHANGELOG.md`, README, push, PR, merge y despliegue.

PHPStan nivel 8 y las suites completas van al CI de GitHub sobre el commit publicado (`ci-github.sh`): el workflow
no se puede ejecutar de verdad sin Docker ni servidor.
