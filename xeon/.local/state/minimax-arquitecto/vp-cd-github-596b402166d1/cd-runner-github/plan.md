# Plan: el despliegue sale del Xeon y corre en un runner hospedado de GitHub

## Objetivo
César (2-dic): «nada de carga en este xeon nunca mas todo por github solo construccion de codigo».
El job `deploy` de `.github/workflows/ci-cd.yml` y los tres workflows manuales que usan la cuenta
de servicio (`backfill-grilla.yml`, `backfill-tenant.yml`, `diagnostico-cuentas.yml`) corren hoy en
`[self-hosted, munigraneros]`, un runner del Xeon que corre como `cesar`. Pasan a `ubuntu-latest`.

## Diagnóstico
- `.github/workflows/ci-cd.yml:652` `runs-on: [self-hosted, munigraneros]` (job `deploy`). El job solo
  usa Node 22, `npx firebase-tools@15.34.0`, el secreto `FIREBASE_SERVICE_ACCOUNT` y scripts de
  `app/scripts/*.mjs` que importan solo módulos `node:` y `fetch`. Nada depende del host.
- Comentarios que describen el runner propio: `ci-cd.yml:62-77` (cabecera, incluido el residual 4),
  `ci-cd.yml:~649-651` (comentario sobre `runs-on` del deploy) y el comentario del paso
  «Borrar credencial temporal» («es self-hosted y su disco lo ve el usuario `cesar`»).
- `.github/workflows/backfill-grilla.yml:21`, `backfill-tenant.yml:25`, `diagnostico-cuentas.yml:15`:
  `runs-on: [self-hosted, munigraneros]`.
- `.github/actionlint.yaml`: declara las etiquetas `munigraneros` y `despliegue`.
- Tests que fijan el runner viejo:
  - `app/tests/unit/ciAislamiento.test.js:4` (comentario), `:63-65`, `:66-70`, `:71-75`, `:207`;
  - `app/tests/unit/ciPoliticaRunners.test.js:399-402` (test 9) y `:403-408` (test 10);
  - `app/tests/unit/backfillGrillaWorkflow.test.js:13`, `app/tests/unit/backfillTenantWorkflow.test.js:13`.
- Docs: `docs/ci-y-despliegue.md:47`, `:78`, `:570`, `:599`, `:613`, `:646`, y la fila del residual 4
  (`:677`).

## Patrones de diseño (Refactoring Guru)
No aplica: es configuración declarativa de CI (cambiar `runs-on` y comentarios) y tests de texto sobre el YAML; no hay código con responsabilidades que reorganizar. Introducir un patrón sería sobreingeniería.

## Reglas para el constructor
- Prohibido Docker (no hay `## Docker permitido`). Prohibido subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- `verificacion.txt` solo se anexa, nunca se edita.
- No ejecutar las suites de emulador (`test:reglas`, `test:funciones`, `test:emulador`), `build` ni
  `npm run test` completo: la verificación pesada la hace el CI del PR en GitHub. Solo los archivos de
  test unitario nombrados abajo, con `npx vitest run <archivos>` desde `app/` (antes `npm ci` en `app/`).
- No tocar `.env*`, `.githooks`, secretos ni ningún otro job del workflow (las suites y `build`
  conservan su expresión `RUNS_ON_CI` tal cual).
- Commits locales por tarea con `git commit --only -- <rutas>`. Sin push.

## Tarea 1: el job `deploy` corre en `ubuntu-latest`

### Cambios
1. `ci-cd.yml`, job `deploy`: `runs-on: ubuntu-latest` (literal, sin expresión). Se conservan sin
   cambios el `if:` (workflow_dispatch + refs/heads/main + DEPLOY_FIREBASE), `environment: production`,
   el grupo de concurrencia, el paso «Verificar que el workflow que se ejecuta viene de main», el
   `umask 077` y el paso «Borrar credencial temporal» con `if: always()`.
2. Reescribir el comentario sobre `runs-on` del deploy: runner efímero de GitHub, de un solo uso; el
   secreto llega solo porque el job corre desde main con el environment `production` (política de
   rama main).
3. Cabecera `ci-cd.yml:62-77`: el deploy corre en `ubuntu-latest`; desde 2026-12-02 ningún job usa un
   runner con acceso a lo de `cesar`; el residual 4 queda cerrado cuando se desregistre el runner
   `munigraneros` (no lo hace este cambio).
4. Comentario del paso «Borrar credencial temporal»: ya no «self-hosted»; se borra igual por defensa
   en profundidad.

### Tests de aceptación (reemplazan a los actuales indicados)
En `app/tests/unit/ciAislamiento.test.js`:
- Comentario de la línea 4: «deploy → `ubuntu-latest` (runner hospedado de GitHub), siempre».
- Reemplazar el test «deploy corre solo en el runner de despliegue» por:
```js
  it("deploy corre en el runner hospedado de GitHub, sin expresión", () => {
    expect(runsOn(job("deploy"))).toBe("ubuntu-latest");
  });
```
- Reemplazar «el código de PR nunca toca el runner de despliegue» por:
```js
  it("ningún job del workflow nombra el runner retirado munigraneros", () => {
    const codigo = workflow.split("\n").filter((l) => !l.trim().startsWith("#")).join("\n");
    expect(codigo).not.toContain("munigraneros");
    expect(codigo).not.toMatch(/runs-on:.*self-hosted.*despliegue/);
  });
```
- Reemplazar «el runner hospedado sólo entra por la expresión de CI; el deploy nunca» por:
```js
  it("los jobs de CI eligen runner por la expresión y el deploy va fijo a ubuntu-latest", () => {
    const hospedados = workflow.split("\n").filter((l) => /^\s*runs-on:.*(ubuntu|windows|macos)/.test(l));
    expect(hospedados).toEqual([...Array(JOBS_CI.length).fill(`    runs-on: ${RUNS_ON_CI}`), "    runs-on: ubuntu-latest"]);
  });
  it("el deploy conserva sus candados: solo main, a mano, environment production y credencial borrada siempre", () => {
    const d = job("deploy");
    expect(d).toContain("github.event_name == 'workflow_dispatch'");
    expect(d).toContain("github.ref == 'refs/heads/main'");
    expect(d).toMatch(/^    environment: production$/m);
    expect(d).toContain("*@refs/heads/main)");
    expect(d).toContain("umask 077");
    const borrar = pasosDe(d).find((p) => p.startsWith("name: Borrar credencial temporal"));
    expect(borrar).toBeDefined();
    expect(borrar).toContain("if: always()");
  });
```
(Si el orden de `hospedados` no coincide porque `deploy` no es el último job, ajustar el orden
esperado al real del archivo, pero el contenido debe ser exactamente ese.)

En `app/tests/unit/ciPoliticaRunners.test.js`:
- Test 9 pasa a:
```js
  it("9. ningún job corre en munigraneros (runner del Xeon retirado el 2026-12-02)", () => {
    expect(jobsQueCorrenEn(WORKFLOW, "munigraneros")).toEqual([]);
    expect(campo(bloqueJob(WORKFLOW, "deploy"), "runs-on")).toBe("ubuntu-latest");
  });
```
- Test 10 pasa a:
```js
  it("10. sólo los jobs de CI y el deploy van a un runner hospedado; el deploy sin expresión", () => {
    expect(jobsQueCorrenEn(WORKFLOW, "ubuntu-")).toEqual([...JOBS_CI, "deploy"]);
    expect(campo(bloqueJob(WORKFLOW, "deploy"), "runs-on")).not.toContain("${{");
  });
```
(Mismo ajuste de orden que arriba si `jobsQueCorrenEn` devuelve otro orden.)

### Verificación
`cd app && npx vitest run tests/unit/ciAislamiento.test.js tests/unit/ciPoliticaRunners.test.js`
(con `--rojo` antes del cambio del YAML: los tests nuevos deben fallar contra `[self-hosted, munigraneros]`).

## Tarea 2: los workflows manuales salen del Xeon y actionlint olvida las etiquetas

### Cambios
1. `backfill-grilla.yml`, `backfill-tenant.yml`, `diagnostico-cuentas.yml`: `runs-on: ubuntu-latest`.
   Se conservan `environment: production`, el `on: workflow_dispatch` y el manejo de la credencial.
   Si algún comentario dice que corre en el runner propio o como `cesar`, actualizarlo.
2. `.github/actionlint.yaml`: quitar `munigraneros` y `despliegue` de `labels` y sus líneas de
   comentario; añadir una línea que diga que el despliegue y los workflows manuales corren en
   `ubuntu-latest` desde 2026-12-02.

### Tests de aceptación
- `backfillGrillaWorkflow.test.js:13` y `backfillTenantWorkflow.test.js:13`:
  `expect(yml).toMatch(/runs-on:\s*ubuntu-latest/);` y `expect(yml).not.toContain("munigraneros");`
  y `expect(yml).toMatch(/environment:\s*production/);`.
- Nuevo `app/tests/unit/workflowsSinRunnerXeon.test.js`:
```js
// Desde 2026-12-02 ningún workflow corre en un runner del Xeon con acceso a lo de `cesar`.
import { describe, it, expect } from "vitest";
import { readdirSync, readFileSync } from "node:fs";

const dir = new URL("../../../.github/workflows/", import.meta.url);
const archivos = readdirSync(dir).filter((f) => /\.ya?ml$/.test(f));
const codigo = (t) => t.split("\n").filter((l) => !l.trim().startsWith("#")).join("\n");

describe("workflows sin runner del Xeon", () => {
  it("hay workflows que revisar", () => {
    expect(archivos.length).toBeGreaterThan(3);
  });
  it.each(archivos)("%s no usa munigraneros ni despliegue", (f) => {
    const t = codigo(readFileSync(new URL(f, dir), "utf8"));
    expect(t).not.toContain("munigraneros");
    expect(t).not.toMatch(/runs-on:.*despliegue/);
  });
  it.each(["backfill-grilla.yml", "backfill-tenant.yml", "diagnostico-cuentas.yml"])(
    "%s corre en ubuntu-latest con el environment production",
    (f) => {
      const t = codigo(readFileSync(new URL(f, dir), "utf8"));
      expect(t).toMatch(/^    runs-on: ubuntu-latest$/m);
      expect(t).toMatch(/^    environment: production$/m);
    },
  );
  it("actionlint ya no declara las etiquetas del runner retirado", () => {
    const a = codigo(readFileSync(new URL("../../../.github/actionlint.yaml", import.meta.url), "utf8"));
    expect(a).not.toContain("munigraneros");
    expect(a).not.toMatch(/^\s*- despliegue$/m);
  });
});
```
(Si la indentación real de `runs-on`/`environment` en esos tres archivos no es de 4 espacios, ajustar
la expresión a la real; el valor debe ser exactamente `ubuntu-latest` y `production`.)

### Verificación
`cd app && npx vitest run tests/unit/workflowsSinRunnerXeon.test.js tests/unit/backfillGrillaWorkflow.test.js tests/unit/backfillTenantWorkflow.test.js`

## Tarea 3: documentación

### Cambios
- `docs/ci-y-despliegue.md`: en `:47`, `:78`, `:570`, `:613` decir que el `deploy` corre en
  `ubuntu-latest` (runner hospedado de GitHub, de un solo uso) desde 2026-12-02, y que el runner
  `munigraneros` del Xeon queda retirado. En `:599`, `:646` y en la fila del residual 4 (`:677`):
  el residual queda cerrado al desregistrar el runner `munigraneros`; hasta entonces sigue registrado
  pero sin jobs. Conservar la palabra `munigraneros` (como runner retirado) y todo lo demás que el test
  de documentación exige (`RUNNER_CI`, `ubuntu-latest`, `xeon-ci`, `IPAddressDeny`, las líneas
  «Vigente desde 2026-11-12» y «Respaldo»).
- `docs/bitacora.md`: entrada 2026-12-02 «El despliegue y los workflows manuales salen del Xeon»
  (motivo: orden de César; sin datos ni secretos).
- `CHANGELOG.md`: línea en la sección sin publicar.

### Tests de aceptación
En `app/tests/unit/ciAislamiento.test.js`, test «docs/ci-y-despliegue.md describe la topología real»,
añadir:
```js
    expect(docCi).toMatch(/`deploy`[^\n]{0,40}`ubuntu-latest`/);
    expect(docCi).toMatch(/munigraneros[^\n]{0,120}retirado|retirado[^\n]{0,120}munigraneros/);
    expect(docCi).not.toContain("| `deploy` | `[self-hosted, munigraneros]`");
```

### Verificación
`cd app && npx vitest run tests/unit/ciAislamiento.test.js tests/unit/ciPoliticaRunners.test.js tests/unit/workflowsSinRunnerXeon.test.js tests/unit/backfillGrillaWorkflow.test.js tests/unit/backfillTenantWorkflow.test.js`

## Verificación final
El mismo comando de la Tarea 3 (salida 0). Además `git diff --stat graneros/develop` solo debe mostrar
los archivos nombrados en este plan.

## Fuera de alcance
- Quitar la rama `xeon-ci` de la expresión `RUNS_ON_CI` de los jobs de CI (con `RUNNER_CI=github`
  no se usa; se decide aparte).
- Desregistrar o apagar el runner `munigraneros` (lo hace dev-1f después del despliegue).
- Mover los secretos de nivel repositorio al environment `production`.
- Cualquier cambio de la app, de las reglas o de las funciones.

PLAN_LISTO
