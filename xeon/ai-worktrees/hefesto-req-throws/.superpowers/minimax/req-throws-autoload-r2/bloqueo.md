# Bloqueo: la evidencia remota del PR #213 no se puede registrar — GitHub no arranca ningún job

## El comando que no se puede dejar en verde

El de la «Verificación final» del plan:

```bash
gh pr checks 213 -R buguenocesar92/hefesto-scaffold --watch --interval 300 \
  && test "$(gh pr view 213 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" \
  && b="$(gh pr checks 213 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" \
  && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"
```

Sale con **exit 1** en esta corrida: 9 jobs en `fail` y 2 en `skipping`.

## La causa NO es el código de la rama

GitHub no arranca **ningún** job de los runners alojados por GitHub para esta cuenta.
La anotación de los jobs (`gh run view 47152020250`):

> The job was not started because recent account payments have failed or your spending limit needs to be increased. Please check the 'Billing & plans' section in your settings

Indicios de que el bloqueo es de la cuenta y no del repo:

- Los jobs terminan en **1-4 s** con `steps: []` y `runner_name: ""`: nunca llegaron a ejecutarse
  (el código no llegó a correr, no falló).
- Runs afectados del PR #213: `47152020250` (PR Preview), `47152020257` (CI), `47152020315`
  (Supply chain), `47152020430` (Generador).
- **Todas** las corridas del repo de hoy (2026-12-03 16:33-17:03) fallan igual, en ramas que no
  son de este carril: `feature/calidad-a11y-20261201`, `feature/calidad-onboarding-selector-20261201`,
  `feature/calidad-terreno-cola-20261201`.
- El último run con jobs ejecutados de verdad es del **2026-12-02 02:26** (`46795053200`,
  «Imágenes base», `main`, mismo label `ubuntu-24.04`, runner «GitHub Actions 1000008955»,
  conclusión `success`): los runners alojados funcionaban el 2 y dejaron de arrancar el 3.

Lo que sí se cumple hoy de ese comando: `headRefOid` del PR #213 =
`42fa9349d955ac1a097f738257e6e551f03e3fbe` = `git rev-parse HEAD`. El PR está en la punta de la rama.

## Por qué este carril no la registra

Registrar ese comando dejaría un bloque `rojo=0 exit=1` que ningún comando puede volver a poner
en verde (el bloqueo es de la cuenta de GitHub, no del repo), y la compuerta de entrega
(`comprobar-entrega.sh`, regla 3) exige que el último bloque de cada par (tarea, cmd) salga con 0.

Además, el propio plan dice: «Evidencia remota del PR #213, **que la registra el arquitecto cuando
vuelva Actions**». Es el arquitecto quien la registra cuando Actions vuelva; este carril verificó
lo que el plan le asigna (la Tarea 1 y los tres comandos de cierre que sí pueden salir en verde).

## Lo que el arquitecto puede hacer

1. **Replanificar (r3)** sin el comando remoto, dejando la evidencia del PR #213 pendiente hasta
   que se regularice el pago o el spending limit de la cuenta de GitHub.
2. **Registrar la evidencia remota él mismo** cuando Actions vuelva, con el comando tal cual está
   en la «Verificación final» del plan.

Nota para quien lo arregle: el aviso es de la **cuenta** (`buguenocesar92`), no del repositorio
— no hay nada que corregir en el repo ni en los workflows.
