# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-diagnostico-r2 <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Nota del arquitecto (1-dic): firmas públicas consumidas por el carril 4 (dev-cf)
El carril 4 (rescate-extraccion) se apila sobre esta rama y consume tal cual: `PaginaLeida`, `ReglaDeDestino`,
`plan_preliminar`, `ServidorDeFixtures` y el formato de `sitio.json`. Implementa sus firmas EXACTAMENTE como las fija
el plan. Si alguna no puede quedar así, no la cambies por tu cuenta: escribe `bloqueo.md` con la firma propuesta y el motivo.

# Crítica del plan (1-dic, crítico Opus de solo lectura; DeepSeek sin saldo) — OBLIGATORIA
Lee `critica-opus.md` (en esta carpeta) y aplica TODOS sus hallazgos 1–10 como parte de las tareas que correspondan
(tests en rojo primero), con estas decisiones del arquitecto donde el crítico remitía a César:
- Hallazgo 7: corrige el código del gap (`LimiteAlcanzado`, no `ApiNoResponde`) con su test. Reiniciar el presupuesto
  al reintentar queda FUERA de alcance (no toques `AccionesDeCesar` ni `PresupuestoDeRescate`); anótalo en reporte.md,
  no en bloqueo.md.
- Hallazgo 11: antes de salir a la red, el trabajo exige `prueba_vence_en > now()`. Si venció, no hace ninguna petición y
  deja el rescate en `diagnostico_fallido` con el gap `prueba_de_dominio_vencida` (agrégalo al contrato y al schema).
  Test con la prueba vencida: cero peticiones.
Registra cada corrección en su tarea y en `final`; resume en reporte.md cómo cerraste cada hallazgo.
- Campo propio para el carril 4 (dev-cf): el diagnóstico expone `origen_https` (bool, OBLIGATORIO en el schema
  `rescate-diagnostico-v1`), true solo si la portada final se sirvió por https sin bajar a http en ninguna redirección.
  El gap `origen_sin_https` sigue existiendo y se reserva antes del corte de 500 (hallazgo 5), pero el carril 4 decide
  con el campo, no con la lista. Tests: sitio solo-http → false + gap; https → true; https que redirige a http → false.

# Regla de César (2-dic 02:30): nada de carga en el Xeon; la verificación pesada la hace el CI de GitHub — OBLIGATORIA, MANDA SOBRE EL PLAN
Cita: «nada de carga en este xeon nunca más, todo por github, solo construcción de código».
- En local corre SOLO el test puntual de cada tarea (el archivo de test que nombra su línea de verificación, p. ej.
  `bats tests/<archivo>.bats` o `pest tests/.../<Archivo>Test.php`), con `verificar.sh <slug> <N> [--rojo] '<cmd>'`.
  Tú NO corres dentro de `carga-segura`: el comando de test va envuelto, `verificar.sh <slug> <N> '~/bin/carga-segura <nombre> -- bats …'`.
  Nunca envuelvas a un constructor ni subas `CARGA_MAX` (regla del coordinador, 2-dic: interbloqueo de cupos).
- PROHIBIDO en local: `make test` o cualquier suite completa, PHPStan completo, E2E/Playwright, docker (incluidos los
  tests de integración con Docker real: quedan en `skip` y NO se corren), builds de imagen, `composer install/update`
  o `npm install` pesados, ansible-lint/yamllint/`make shellcheck`/`make secretos` de todo el repo.
- Las verificaciones del `## Final` del plan que caen en esa lista NO las corres: las cubre el CI del PR (bats completo,
  yamllint, ansible-lint, shellcheck, gitleaks, PHPStan, Pest). En `final` solo registras, sobre el último commit:
  `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (la compuerta los exige).
- Si una tarea exigía Docker o una suite para su verde, registra su test puntual con stubs y anota en `reporte.md` qué
  verificación queda para el CI o para la máquina destino.
- El arquitecto empuja la rama, abre el PR y registra la evidencia final del CI con
  `verificar.sh <slug> final 'gh pr checks <N> --watch --fail-fast -R <dueño>/<repo>'`. Tú nunca haces push ni PR.

# Regla del coordinador (2-dic) — OBLIGATORIA
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Bloqueo de CI (2-dic, 05:17)
- GitHub Actions de la cuenta personal no arranca jobs (facturación; lo decide César). PROHIBIDO correr o registrar
  cualquier comando con `gh pr checks`, `gh run` o el final remoto: lo corre el arquitecto cuando vuelva el CI.
  Termina tareas, verdes puntuales y escáneres; luego PARA y deja en reporte.md que falta el final remoto.
