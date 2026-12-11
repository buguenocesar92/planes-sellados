# dev-8c sub-carril U3 (2-dic)

## u3-correcciones (`~/ai-worktrees/hefesto-u3-primer-uso`, feature/u3-primer-uso)
- T1–T3 en verde; el rojo de T4 está registrado. No hay inicios sin fin (el bloque de T3 retirado lleva la marca
  «VERIFICAR-RETIRADO», que la compuerta no cuenta), así que no hace falta un slug nuevo.
- El cambio sin commit `tests/Feature/Sitio/CacheDeLaPortadaTest.php` es la copia literal de la aceptación de T4
  (comprobado con diff). Se conservó.
- ~03:00: constructor MiniMax relanzado (ronda 1, log `.superpowers/minimax/u3-correcciones/construye-4.log`) para que
  retome T4.
- Verificación: el verde de T4 y los puntos 2 a 5 del final (pest con MariaDB, suite, PHPStan y Pint) los hace el CI del
  PR, con el comando literal «Evidencia remota» del brief. En local solo se corren los escáneres y el grep de
  CARGA_MAX.
- Son pantallas nuevas: PR a develop sí, a main nunca (parada de César).
- 03:13: el constructor (construir-carril.sh) salió con rc=6 sin construir nada.
- El control manual OBLIGATORIO falla en el grep 2 por la línea 1792, `### VERIFICAR-RETIRADO`. Se rehízo como
  **u3-correcciones-r2**:
  - plan `.superpowers/minimax/u3-correcciones-r2/plan.md`, commit 495b31ba;
  - SELLADO con base declarada 596452a5 (base del slug viejo; `checkout --detach` y vuelta a la rama) y
    ARQ_CRITICA_PLAN=0, porque no cambia diseño ni alcance;
  - T1–T3 citadas por commit (3b374dd4, eac1716d, 7c1ed8e0) y verificadas en liviano bajo r2, las tres exit=0;
  - T4 a cargo de `construir-carril2.sh hefesto-u3-primer-uso u3-correcciones-r2 1`, log `construye-1.log`;
  - el final se cierra con el comando literal de «Evidencia remota» tras el PR a develop.
- ~03:20: el coordinador (a0a97dc2) canceló por PID mis dos `construir-carril2.sh`, que dormían en el backoff sin haber
  lanzado nada, y relanzó él con sonnet headless (`sonnet-carril2.sh`, log `construye-sonnet-0.log` en cada slug).
  Lo siguiente a cargo de este carril, cuando avise que terminó cada uno:
  - verificación liviana de T4 bajo r2, y luego el control manual;
  - push único y PR a develop;
  - el final con el comando literal y después `ARQ_REPLAN_AUTO=0` `revisar`, con `ARQUITECTO_CADENA=codex,gemini,claude`
    porque Copilot no tiene créditos;
  - antes de revisar, `git diff -- plan.md` tiene que salir vacío.
- Regla nueva: los constructores ya no van por carga-segura. Si hay que relanzar, se usan `construir-carril3.sh`,
  `sonnet-carril3.sh` o `haiku-carril3.sh`. Los dos sonnet de ahora terminan como están.
- 03:52: el r2 quedó construido por sonnet (T4 en 51e929bb), pero su chequeo de CARGA_MAX se contaba a sí mismo y
  quedó en rojo permanente. Se rehízo como **u3-correcciones-r3**:
  - SELLADO con base declarada 596452a5; el plan está en bfe6ace5 (antes se commiteó el anexo de r2 en ceb7d365
    para poder hacer el detach);
  - T1–T4 y los finales locales (1, 1b, escáneres y CARGA_MAX) salen todos con exit 0;
  - el control manual sale vacío.
  - Push único y **PR #193** a develop (https://github.com/buguenocesar92/hefesto-scaffold/pull/193). El final
    literal corre en segundo plano con `scratchpad/final-remoto.sh`.
- scaffold-tema-kit-linea:
  - construido por sonnet (T1 72ddadd7, T2 c69089b9, T3 693bc444, T4 99f86d50);
  - tenía dos comandos rotos (`grep -q throttle` y el CARGA_MAX que se cuenta a sí mismo), así que se rehízo como
    **scaffold-tema-kit-linea-r2**, sellado con base 43214143 y plan en 5f738bb5;
  - las verificaciones T1–T4 se están registrando;
  - el PR va después de que termine el CI de #193 (de a uno).
- 04:13: el **final literal de #193 salió con exit 1** (registrado en `u3-correcciones-r3/verificacion.txt`). Fallan
  solo los dos rojos que develop ya trae:
  - «Pint + Pest» cae en `composer audit`: 18 avisos de filament/* (GHSA-qv43-q4qj-j3gv, <5.12.1), conocido como #178.
    Pint y PHPStan nivel 8 pasan, pero **Pest no llegó a correr**, así que los tests con base de U3 siguen sin evidencia.
  - «Secretos (gitleaks)»: `gitleaks git .` recorre todo el historial y da 3 hallazgos redactados del historial viejo
    (conocido como #184, rango de PR).
  - Todo lo demás pasa o queda en skipping: E2E Playwright, Proyecto generado mariadb/postgres, Trivy y SBOM.
  - Por orden del coordinador, **no se revisa todavía**. Cuando develop arregle #178 y #184: actualizar la rama (un
    push), repetir el final literal y recién entonces correr `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,claude
    revisar u3-correcciones-r3`.
- scaffold-tema-kit-linea-r2:
  - la verificación de T1 (pest Unit) estaba en la cola de carga-segura a las 04:15 (pid 775220); la registra
    `scratchpad/verif_tkl_r2.py 1 2 3 4`, y faltan las finales locales (`verif_tkl_r2.py final`);
  - después vienen el control manual, el push y el PR a develop;
  - el PR no se abre hasta resolver #193 (de a uno); en el CI caerá por los mismos #178 y #184.
- scaffold-tema-kit-linea-r2: T1–T4 y los finales locales (pest Unit, escáneres y CARGA_MAX) salen todos con exit 0, y
  el control manual sale vacío. Sin push: espera a que entre el #184 en develop, luego merge de origin/develop, push
  único y PR a develop. Va después de #193.
- Coordinador: el #184 absorbe al #178 (trae Filament 5.12.4 y el arreglo de gitleaks); lo fusiona dev-86 y avisa.
  Cuando avise:
  - en feature/u3-primer-uso: `git merge origin/develop` (sin rebase, commit en español sin atribución) y push;
  - repetir el final literal de u3-correcciones-r3, el control manual y la compuerta, y luego `revisar`;
  - tema-kit-linea-r2: merge de origin/develop antes del primer push.
- Antes de cada `revisar` y de cada merge se repiten los dos grep del control manual. scaffold-tema-kit-linea los
  pasa.

## scaffold-tema-kit-linea (worktree propio `~/ai-worktrees/hefesto-tema-kit-linea`, feature/tema-kit-linea desde origin/develop a62d497a)
- El borrador decía «worktree propio desde develop»: se creó así, de modo que no compite con U3 por el mismo worktree.
  El vendor se copió de deps-hefesto-scaffold (mismo composer.lock).
- Plan terminado en `.superpowers/minimax/scaffold-tema-kit-linea/plan.md`, con 4 tareas y el contrato de dev-2c.
- Hallazgo al planificar: con el ETag sin nonce y el 304, un script que dependa solo del nonce quedaría bloqueado
  (cuerpo viejo, CSP nueva). El plan agrega el hash sha256 del script a `script-src`, además del nonce, y nunca
  `unsafe-inline`.
- Lo que agrega el plan:
  - la ruta POST `/tema` (CSRF y throttle 30/min), que escribe la cookie con los atributos del contrato;
  - redirección sin JS solo al propio `app.url`, para evitar la redirección abierta de `back()`.
- Dependencia visual: «sin atributo = oscuro» lo da la paleta kit-linea-original, que no está publicada. Este slug no
  cambia nada visible porque no agrega un selector.
- Crítica de Copilot:
  - ronda 1: OBJECIONES (5), corregidas;
  - ronda 2: OBJECIONES (4), corregidas;
  - ronda 3: SIN_OBJECIONES.
- Plan commiteado (43214143, con add -f porque `.superpowers/` está en .gitignore de develop) y SELLADO con
  ARQ_CRITICA_PLAN=0, base 43214143.
- Constructor MiniMax lanzado (log `construye-1.log`). Va en otro worktree, así que no choca con u3-correcciones.
- Pendiente:
  - PR a develop y verde del CI con el comando literal «Evidencia remota», después de la revisión.
  - Parada de pantallas antes de main.
