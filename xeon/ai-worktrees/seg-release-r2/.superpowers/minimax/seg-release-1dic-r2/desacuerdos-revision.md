# Desacuerdos registrados con la revisión de Codex del release (2026-12-03)

Revisión: `/home/cesar/ai-worktrees/_logs/codex-revision-release-r2.log` (SHA_REVISADO=b2cbe0b1, VEREDICTO: CAMBIOS).

## Hallazgo 1 — `IMAGEN` vía `$GITHUB_ENV` leída como `${{ env.IMAGEN }}`: no se corrige (desacuerdo)

Fundamento (arquitecto y coordinador Brain, de acuerdo):
- Lo que un step escribe en `$GITHUB_ENV` queda en el contexto `env` de los steps **siguientes del mismo job**. Es el
  comportamiento documentado de `GITHUB_ENV`: el step que escribe no ve el valor, todos los posteriores del job sí. Por
  eso `${{ env.IMAGEN }}` en `with:` y en `env:` de un step posterior funciona. Solo fallaría en el mismo step que lo
  escribe, en campos a nivel de job (`runs-on`, `if:` del job, `jobs.<id>.env`, `outputs`) o en otro job.
- Comprobado en `.github/workflows/imagen.yml` del release:
  - job `construir` (líneas 58-259): IMAGEN se define en el primer step (línea 79). Todos los usos de `${{ env.IMAGEN }}`
    están en steps posteriores del mismo job: 161-162 «Construir la imagen», 176 «Comprobar que la imagen no lleva
    credenciales», 194 «Comprobar que la imagen arranca y sirve», 228 «Publicar la imagen», 246-247 «Mover la etiqueta latest».
  - job `desplegar` (260+): IMAGEN se define en su primer step (línea 327) y solo se usa como variable de shell `${IMAGEN}`.
  - Ningún `runs-on`, `if:`, `env:` ni `outputs` a nivel de job lee IMAGEN.
- La prueba real es el build de la imagen al fusionar en main. Si fallara, el deploy no corre (está después del build) y
  producción no cambia. `puerta-post-merge.sh` lo detecta: exige la etiqueta `<sha>` publicada y corriendo en los 4 contenedores.

## Hallazgo 2 — salvaguarda de `vars.RUNNER_ANDROID` y `COMPOSER_HOME` temporal: se posterga (riesgo residual)

Hoy `vars.RUNNER_ANDROID=ubuntu-4-cores` es un larger runner hosted por GitHub (efímero, verificado en el run 47231733880).
Así, `COMPOSER_GH_TOKEN` no queda en ninguna máquina persistente. El riesgo aparece solo si alguien cambiara la variable a
un runner self-hosted. Por orden de Brain, la salvaguarda queda para el carril de modernización del CI, después de producción.
No bloquea el release.

## Ronda 2 (2026-12-04): Codex retira los hallazgos 1 y 2 y abre uno nuevo

### Hallazgo 3 — `timeout-minutes` de `tests` no mira `RUNNER_CI_LIVIANO` ni `inputs.runner`: no bloquea (riesgo latente)

- Es real como inconsistencia: con `RUNNER_CI=xeon` y `RUNNER_CI_LIVIANO=github` el job corre en `ubuntu-latest` con
  tope de 50 en vez de 55.
- No aplica a este release. Variables actuales del repo (`gh variable list`, 2026-12-04): `RUNNER_CI=github`, sin
  `RUNNER_CI_LIVIANO`. La expresión da 55 y el CI del Xeon está apagado desde el 2-dic.
- Aunque se diera esa combinación, el tope de 50 sobra para los fragmentos actuales en `ubuntu-latest`. El más lento de
  #412 tardó 25,3 min (run 47216756379: 8,5/15,0/25,3/15,3) y #407 quedó en verde con 26/26 checks: margen ~2x.
- Se corrige en el carril de modernización del CI, después de producción, junto con la salvaguarda de `RUNNER_ANDROID`:
  el tope pasa a depender del runner efectivo.
