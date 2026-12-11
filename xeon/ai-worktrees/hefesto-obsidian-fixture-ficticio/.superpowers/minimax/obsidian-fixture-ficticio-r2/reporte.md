# Reporte de construcción — obsidian-fixture-ficticio-r2

Worktree: `~/ai-worktrees/hefesto-obsidian-fixture-ficticio`, rama `fix/obsidian-fixture-ficticio`, base `c4830398`.

## Qué quedó hecho

| Tarea | Estado | Commit |
|---|---|---|
| 1 — guardián `tests/Generador/SinNombresDeOtraEntidadTest.php` | ya construida en r1, verificada en r2 | `b80a4c88` |
| 2 — fixtures con nombres ficticios en los cuatro archivos de test | hecha | `3d3fb7e8` |

**Tarea 2** — la tabla de reemplazo del plan quedó aplicada completa en
`tests/Generador/ObsidianSyncTest.php`, `tests/Generador/ObsidianSyncEscritorTest.php`,
`tests/Generador/ObsidianSyncClasificadorTest.php` y `tests/Generador/AegisFactoryTest.php`:

| Real | Ficticio |
|---|---|
| `cas-P` / `seguridad-P` / `informe-P` / `plane-P` / `manuales-P` | `cas-ejemplo` / `seguridad-ejemplo` / `informe-ejemplo` / `plane-ejemplo` / `manuales-ejemplo` |
| dueño `muni-P` | `org-ejemplo` |
| remoto `git@github-P:muni-P/<repo>.git` | `git@github-ejemplo:org-ejemplo/<repo>.git` |
| `repo_github: "muni-P/cas-P"` | `repo_github: "org-ejemplo/cas-ejemplo"` |
| carpeta literal `'02-Muni-P'` | `Dominio::Muni->carpeta()` |
| MOC literal `MOC-MUNI-P` | `Dominio::Muni->moc()` |
| `'Automatización P'` | `'Automatización Ejemplo'` (+ aserción de `manifiesto.nombre`) |

Además, como lo pide la regla 2, cada config JSON que los tests escriben declara sus dueños
(`obsDuenos()` en `ObsidianSyncTest.php`, `escDuenos()` en `ObsidianSyncEscritorTest.php`); la config inválida a
propósito (`'{no es json'`) quedó igual.

**No cambió ninguna expectativa de comportamiento**: los conteos por dominio siguen siendo
`['hefesto' => 5, 'muni' => 3, 'oss' => 0, 'infra' => 1]`, la redacción sigue redactada, el veto muni-kit/Codelco
sigue igual y el aislamiento entre dominios se sigue probando con las mismas aserciones (un repo del dueño
`org-ejemplo` bajo la raíz hefesto cae en Muni; el MOC de Muni no enlaza `[[hefesto-pos]]` y el de Hefesto no
enlaza `[[seguridad-ejemplo]]`). Ningún test se borró, saltó ni debilitó.

El guardián de la Tarea 1 quedó **sin tocar** (su blob en `HEAD` es idéntico al de `b80a4c88`) y ahora pasa: en
todo el repo versionado quedan exactamente 13 líneas con la palabra de otra entidad, y son las 13 excepciones que
el propio guardián autoriza (3 en `generador/Obsidian/Dominio.php`, 1 en `EscritorDeBoveda.php`, 1 en
`CompiladorDeMocs.php`, 1 en `Configuracion.php`, 2 en los catálogos CUT de comunas y 6 en specs históricos).
Ninguna en `tests/`.

## Desviaciones del plan

### 1. El paso 0b de la Tarea 2 es insatisfacible (ver `bloqueo.md`)

El comando literal del plan sale 1 y no puede salir 0: prohíbe `file_get_contents` en el diff, pero las cuatro
líneas del diff que lo contienen son justamente las cuatro que hay que cambiar para que el guardián de la Tarea 1
pase. El diagnóstico completo, la incompatibilidad y el arreglo mínimo propuesto están en `bloqueo.md`.

Se registró **el comando literal** (rojo, `exit=1`) y **el comando que expresa la intención** —el mismo control con
`file_get_contents` comprobado por balance en vez de por presencia— (verde, `exit=0`). Los dos están en
`verificacion.txt`, en orden. Es el único bloque en rojo de toda la evidencia.

### 2. La evidencia se rehizo tres veces, y por qué

- **Primera**: escribí mal el nombre del archivo del guardián (`SinNombresDeotraEntidadTest.php`) y quedó un bloque
  rojo por un archivo inexistente.
- **Segunda**: pasé cinco rutas al `universal-pattern-detector`, que acepta una sola: exit 2.
- **Tercera**: el plan tiene verificaciones que **sólo valen en vuelo** — el paso 4 de la Tarea 1 (`git diff
  --name-only c4830398 HEAD` = el guardián solo) y el paso 0b de la Tarea 2 (`git diff HEAD` de los cuatro archivos,
  que el propio plan pide correr «ANTES del commit»). Con el commit de la Tarea 2 ya hecho, esos comandos ya no
  pueden dar lo que el plan espera.

Para rehacer la evidencia en el orden que el plan indica, moví el puntero de la rama un commit hacia atrás con
`git update-ref refs/heads/fix/obsidian-fixture-ficticio b80a4c88` (**sin tocar el índice ni el árbol de trabajo**:
los cuatro archivos siguen con sus cambios sin commitear), corrí las 13 verificaciones del plan en ese estado, y
volví a commitear la Tarea 2 con el mismo contenido y el mismo mensaje. El estado final es idéntico al que habría
quedado con una sola pasada; sólo cambia el SHA del commit (`3d3fb7e8`).

Las tres veces se borraron `verificacion.txt` y su espejo antes de empezar, para que ningún bloque contaminado
quedara en la cadena. Los bloques que hay ahora son todos de corridas limpias, y el espejo es idéntico byte a byte
al archivo del repo.

### 3. Un test ajeno es flaky (preexistente, no lo causa este cambio)

En una corrida, `ObsidianSyncRestosTest > it T2 huérfanas, auditoría y validador no siguen enlaces` falló con seis
hallazgos de tipo `telefono` en las fichas `hefesto-pos.md`, `hefesto-notas.md` y `hefesto-laravel-shared.md`.
La causa es el propio test: el temporal se llama `obsidian-rst-<12 hex>` y ese camino va a la ficha (línea 6:
`repo_local`, línea 21: `- Repo local: ...`). Si los hex caen en `9` seguido de ocho dígitos, el patrón de teléfono
de `Sanitizador.php:27` (`/(?<!\d)(?:\+?56\s?)?9\s?\d{4}\s?\d{4}(?!\d)/`) casa por casualidad — el mismo regex que
también casa con un RUT, por lo que el hallazgo no distingue. Es una pieza de ~0,15 % por temporal. No lo causa este
cambio: el archivo no se tocó y ni el `Sanitizador` ni `generador/` están en el diff. Volvió a pasar en las
corridas siguientes (47 warnings, 254 aserciones, sin fallos) y la verificación quedó en verde.

## Verificaciones

Los 13 comandos del plan están registrados con su código de salida real, más 3 complementarios. Un solo bloque
queda en rojo: el 0b literal (ver arriba).

- Tarea 1: los 5 pasos del plan, en verde.
- Tarea 2: los 8 pasos del plan (0, 0b, 1, 2, 3, 4, 6, 7), en verde salvo el 0b literal; más el 0b por balance.
- Final: `red-team-fuzzer .` (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep .` (0 ALTO, 0 MEDIO,
  0 BAJO), más una corrida archivo por archivo sobre los cinco archivos cambiados (el `.` sólo analiza el diff y
  excluye `tests/`, por lo que reportaba «0 archivos analizados»).

Los dos BAJO que reporta el detector sobre `ObsidianSyncTest.php` y `ObsidianSyncEscritorTest.php`
(`large-class` sobre el archivo de 561 líneas y `long-parameter-list` sobre el helper `obsRepo`) son **preexistentes**:
el archivo ya medía 555 líneas antes de este cambio y la firma de `obsRepo()` no se tocó. El plan decidió que la
solución no amerita patrón de diseño, así que quedan anotados y no se siguen.

## Estado final

- Rama `fix/obsidian-fixture-ficticio`, dos commits sobre `c4830398`, árbol de trabajo limpio y sin archivos sin
  rastrear.
- El diff contra la base nombra sólo los cinco archivos de test del plan.
- No se usó Docker, `composer`, `gh`, red, `git stash` ni `push`: el push, el PR y el merge los hace el arquitecto
  (Fuera de alcance del plan).
