# Bloqueo 2: i141-fix-importer-py-r5 (constructor Sonnet, 10-dic, reanudación)

**Falla de entorno previa.** Repetí la línea base Pest de la Tarea 1 (mismo comando literal, después de que el
arquitecto creara el `.env`) y volvió a salir con exit 1. Por la regla del plan (Tarea 1, «Línea base PHP») paro
antes de la Tarea 2. No toqué código, configuración, tests ni `node_modules`.

- `git rev-parse HEAD`: `a1d8e040bbed6547aae73abec6d8e9910792d776`. Árbol limpio.
- Comando: `~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador`
- Resultado: `Tests: 6 skipped, 552 passed (2690 assertions)`, exit 1. El bloque completo está en `verificacion.txt`, desde la
  línea 1599 (`### VERIFICAR fin tarea=1 rojo=0 exit=1`).

## Diagnóstico

El `.env` resolvió los warnings del dotenv (0 warnings, 552 en verde). Lo que queda son 6 saltos, todos en
`tests/Generador/Importador/ModuloTspCompilaTest.php` (líneas 50, 57 y 63, entre otras), que `--fail-on-skipped`
convierte en exit 1:

```
SKIPPED  Tests\Generador\Importador\ModuloTspCompilaTest > it el compilad…
SKIPPED  Tests\Generador\Importador\ModuloTspCompilaTest > it el modulo.t…   (x3)
SKIPPED  Tests\Generador\Importador\ModuloTspCompilaTest > it compila un…
SKIPPED  Tests\Generador\Importador\ModuloTspCompilaTest > it la compilac…
motivo: compilar TypeSpec necesita node y el compilador instalado en schemas/typespec; en CI no se omite: falla
```

- `node` está instalado (v22.23.4, nvm), pero `schemas/typespec/node_modules` no existe en el worktree (tampoco en el
  checkout principal `~/Dev/personal/hefesto-scaffold`).
- Remedio probable: `npm ci --prefix schemas/typespec` en el worktree (instala el compilador según el
  `package-lock.json` ya versionado; no cambia archivos rastreados). No lo corrí: necesita red y el plan la prohíbe al
  constructor («Prohibiciones del constructor»), además de decir «no se toca código, configuración ni tests».
  Decide el arquitecto: instalarlo antes de relanzar, o autorizarlo en el plan (también afecta los verdes Pest de las
  Tareas 3 y 5 y del final, que usan el mismo comando).

## Estado de la evidencia

- Paso 0 y todos los verdes no-Pest de la Tarea 1 siguen en exit 0 (no se repiten).
- El par Pest de la Tarea 1 tiene ahora dos bloques con exit 1 (líneas 979 y 1599). Repetir el mismo comando literal
  en verde lo limpia.
- Tareas 2 a 5: sin empezar. Los archivos de test de las Tareas 2 y 3 no se escribieron todavía.

## Marcador de sesión

`sesion` guarda el marcador en el `.git` común, así que es el mismo para todos los worktrees del repo. Al reanudar lo
tenía otra sesión con la misma identidad y otro worktree (`rama=fix/checker-canonico-robusto`,
`tarea=construir checker-canonico-robusto-r2`, desde 16:25). No lo tomé ni lo solté, para no borrar el aviso de esa
sesión; no hay conflicto real porque trabaja en otro worktree.
