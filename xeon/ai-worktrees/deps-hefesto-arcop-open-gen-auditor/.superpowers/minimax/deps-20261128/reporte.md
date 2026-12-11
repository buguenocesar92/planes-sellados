# Reporte: deps-20261128 (hefesto-arcop-open-gen-auditor)

Rama: `chore/deps-20261128` (worktree `~/ai-worktrees/deps-hefesto-arcop-open-gen-auditor`).
Base: `5a592b7` (`origin/develop`). Commit del cambio: `229c17b`.

## Tarea 1 — `actions/checkout` v4 → v7 (CI)

Cambio único, el que pide el plan:

```diff
--- a/.github/workflows/ci.yml
+++ b/.github/workflows/ci.yml
@@ -9,7 +9,7 @@ jobs:
     name: Pint + PHPStan + Pest
     runs-on: ubuntu-latest
     steps:
-      - uses: actions/checkout@v4
+      - uses: actions/checkout@v7
       - uses: shivammathur/setup-php@v2
```

No se tocó `setup-php`, ni ningún `run:`, ni el YAML del workflow. `v7` no cambia
inputs usados acá, así que no hay cambio de comportamiento del paquete.

### Rojo (antes del cambio)

El comando de verificación del plan, corrido con `--rojo` (debe fallar):

```
### VERIFICAR fin tarea=1 rojo=1 exit=1
```

Falló exactamente en la aserción que discrimina — `AssertionError` en
`assert "actions/checkout@v7" in str(d)` — con `pint`, `phpstan`, `pest` (86
passed / 1 skipped) y `composer audit` en verde antes de llegar ahí.

> Nota: el primer registro rojo de `verificacion.txt` (líneas 1–140) falló antes,
> en `pest`, por el test inestable que se describe más abajo (no por este
> cambio). Se repitió el rojo hasta que discriminara por la razón correcta;
> ese segundo registro es el válido (líneas 141–269).

### Verde (después del cambio)

```
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

`pint --test` passed · `phpstan` (nivel 8, sin baseline) sin errores ·
`pest` **86 passed / 1 skipped** (473 assertions) · `composer audit --no-dev` sin
avisos · última línea `workflow ok`.

### Verificación final

```
### VERIFICAR fin tarea=final rojo=0 exit=0
```

`composer install` OK · `pint --test` passed · `phpstan` sin errores ·
`pest` 86 passed / 1 skipped · `composer audit` sin avisos ·
`red-team-fuzzer .` → **0 ALTO, 0 MEDIO** ·
`universal-pattern-detector --with-semgrep .` → **0 ALTO, 0 MEDIO, 0 BAJO**.

## Estado

- Rama con 2 commits sobre `origin/develop`: `4ed658d` (plan, del arquitecto) y
  `229c17b` (el cambio de la tarea 1).
- Working tree limpio. No hay push, PR, CI ni merge: el plan los deja fuera de
  alcance y así quedó.
- `composer.lock` no se versiona (el repo lo excluye a propósito); `vendor/` y
  `.superpowers/` quedan fuera del índice.
- PR de dependabot #6 en GitHub no se tocó.

---

# Hallazgo fuera del alcance de este plan: test inestable (preexistente)

**No lo introduce este cambio** y **no bloqueó el plan**: la base `5a592b7` tiene
exactamente la misma tasa de fallo. Se deja escalado, no se tocó: el commit del
plan está acotado a `.github/workflows/ci.yml`. Es un defecto real del repo que
merece un carril propio (el CI del repo corre `pest`, así que se rompe solo).

## Causa exacta

`tests/RecepcionSinEnumeracionTest.php:43` falla de forma intermitente:

```php
expect($html)->not->toContain('/privacidad/solicitudes/recibir/'.$this->vecino->getKey())
    ->and($html)->toMatch('#/privacidad/solicitudes/recibir/[0-9a-f]{32}#');
```

En una base SQLite nueva el vecino creado en el `beforeEach`
(`tests/RecepcionSinEnumeracionTest.php:30`) recibe la clave `1`. La referencia
opaca del enlace la genera `src/Recepcion/TitularesBuscados.php:56` como
`bin2hex(random_bytes(16))` → 32 caracteres hexadecimales.

`toContain` es una búsqueda de **subcadena**, no de segmento de ruta: si la
referencia empieza por `1` (probabilidad `1/16` = 6,25%), la URL del enlace
`/privacidad/solicitudes/recibir/1951d19c1…` **contiene** el prefijo
`/privacidad/solicitudes/recibir/1`, que es justo lo que la aserción prohíbe. La
aserción se dispara contra la referencia opaca que ella misma exige, no contra
una fuga real.

## Evidencia

- Tasa observada: **4 fallos en 40 corridas** del test aislado
  (`pest --filter="la lista de resultados enlaza"`).
- Tasa teórica medida sobre el mecanismo real, 200 000 iteraciones:
  **12 610 colisiones = 6,30%** (lo esperado: `hex[0] == '1'` es 1/16 = 6,25%).
- El primer registro rojo de `verificacion.txt` falló por esto, no por el
  cambio: `Expecting '…' not to contain '/privacidad/solicitudes/recibir/1'`.
- No es una fuga de datos: el test sigue pasándole a quien no lo ejecuta. El
  daño es que un fallo indistinguible de una regresión real ensucia el CI.

## Arreglo propuesto (para un carril propio)

Sustituir la comprobación de subcadena por la de **segmentos de ruta**: todo lo
que siga a `/privacidad/solicitudes/recibir/` en el HTML debe ser una
referencia opaca de 32 hex, y ninguna puede ser la clave del titular.

```php
preg_match_all('#/privacidad/solicitudes/recibir/([^"\'\s]+)#', $html, $coincidencias);
$referencias = $coincidencias[1] ?? [];

expect($referencias)->not->toBeEmpty();
foreach ($referencias as $referencia) {
    expect($referencia)->toMatch('/^[0-9a-f]{32}$/');
}
expect($referencias)->not->toContain((string) $this->vecino->getKey());
```

Así la aserción sigue detectando una fuga real (un enlace con la clave cruda: el
segmento capturado no sería de 32 hex, y `toContain` con la clave entera
tampoco colisiona) y deja de dispararse contra la referencia opaca. Un arreglo
más chico —`(?![0-9a-f])` como lookahead— también funciona, pero deja un caso
ambiguo cuando la clave tiene más de un dígito y la referencia empieza con esos
dígitos.

## Pendiente de decisión

- Si abrir un carril para el test inestable (recomendado: el CI del repo es
  flaky hoy).
- Si el arreglo va solo en `tests/` o si conviene además endurecer la generación
  de la referencia (p. ej. un prefijo no hexadecimal que disuelva la colisión con
  claves numéricas) — esto último tocaría `src/` y es un cambio de
  comportamiento del paquete, fuera del alcance de este plan.
- Revisar en el mismo carril si otros tests comparan la clave del titular contra
  una URL con referencia opaca (`tests/CicloArcopTest.php` usa el ayudante
  `referenciaDe` de `tests/Pest.php:45`).
