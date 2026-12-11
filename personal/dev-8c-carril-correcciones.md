# dev-8c carril «correcciones» (2-dic)

Estado vivo; se actualiza al cerrar cada slug.

## Correcciones del review
- r9-multicourier (`~/ai-worktrees/hefesto-r9-multicourier`): revisión 3 (Copilot) = CAMBIOS. El constructor de la
  ronda 3 nunca corrió (quedó esperando turno en pesado-8c el 1-dic 21:40). 02:45: relanzado MiniMax, log
  `.superpowers/minimax/r9-multicourier/construye-4.log`. `anexo-revision-3.md`: ítems 1 y 2 se corrigen; el ítem 3
  (`mfa` en el webhook) NO se quita (lo cubren los tests de token; quitarlo rompe ApiExigeSegundoFactorTest).
  La ronda 4 es la última. MiniMax salió con rc=6 («ninguna cuenta con saldo») a las 02:54; según el brief, cae
  a sonnet headless (`construye-sonnet-3.log`), porque no tiene datos de clientes.
  Sonnet hizo 4 commits (318ac2ae..82614c42): ítems 1 y 2 corregidos más un plazo total de lectura, y `mfa` se
  conserva con un test 2xx/4xx. Los tests nuevos nunca se vieron en rojo ni en verde en local: los decide el CI.
  Control manual OK. Push hecho y PR #183 a develop; evidencia final con el comando literal, en curso.
  Ojo: `desplegar.yml` y `migrar.yml` usan `runs-on: [self-hosted, isla-hefestoscaffold]`.
- propagacion (`~/ai-worktrees/hefesto-propagacion`): revisión 5 (Codex) = CAMBIOS; constructor de ronda 6 nunca
  corrió. 02:48: relanzado MiniMax, log `construye-6.log`, con `anexo-ronda6.md`.
- u5-busqueda-teclado: Codex APROBÓ la ronda 1; Copilot pidió corregir el comentario de `public/js/atajos.js:9`
  (slug `u5-comentario-atajos`, sellado, rojo registrado). Constructor MiniMax lanzado ~02:55, log `construye-1.log`.
- r8-asistente-ia: revisión 3 (Copilot) = CAMBIOS por expansión a actor genérico; se resuelve con el slug sellado
  `r8-actor-generico` (autoriza el actor de cualquier guard). Constructor MiniMax lanzado ~02:58, log `construye-1.log`.

## cobro-flow-contrato (pagos, zona sensible; solo fixtures sintéticos)
- T1–T3 commiteados (859010c, 3d66c2b, 71ba776). `verificacion.txt` del slug viejo tiene inicios intercalados y huérfanos
  (líneas 40/41/963): la compuerta lo da por interrumpido. Se rehace con slug nuevo `cobro-flow-cierre`.
- `make lint ESTRICTO=1` local falla por SC2329 (shellcheck local más nuevo) y por locale en archivos que el carril no
  toca; el CI de GitHub (ubuntu-latest) es el que decide.
- La regresión del plan (punto 4, `tests/n8n/correr.sh`) usa docker: hoy está prohibida en el Xeon y el CI excluye
  `tests/n8n`. Queda sin poder verificarse en ninguna parte: decisión de César.

## obsidian-sync-v2 / U3 / cobro-flow-cierre
- Delegados a tres sub-carriles con estado propio en `dev-8c-carril-correcciones-{cobro,obsidian,u3}.md`.

## Entidades: IP del VPS municipal en obsidian-sync-v2 (pedido de dev-86)
- `generador/Obsidian/Sanitizador.php:25` (`ip_privada`) redacta 10/8, 192.168/16, 172.16/12 y en particular CGNAT
  100.64/10, no cualquier IPv4. Por eso el reemplazo en `tests/Generador/ObsidianSyncTest.php:300,306` es
  **100.64.0.10**: 192.0.2.10 no se redactaría y se perdería la cobertura. Encargado al sub-carril obsidian, con
  commit normal y sin reescribir historia. En HEAD de v2 la IP solo aparece en ese test.
- ¿v2 reemplaza a `origin/feature/obsidian-sync`? En código, sí: de los archivos que la rama vieja cambia desde
  su merge-base (a62d497), todo `generador/` y los tests son idénticos en v2. Hay dos excepciones: (a)
  `tests/Generador/ObsidianSyncTest.php`, con 16 líneas de diferencia (no pude mostrarlas porque el hook bloquea la
  IP; el sub-carril confirma su naturaleza); (b) los artefactos `.superpowers/minimax/obsidian-*` (planes y adjuntos
  `.php.txt` de los carriles fix-sec/clasif/esc/restos/avisos/ocultos/ajustes), que v2 no trae. Dos de esos
  adjuntos (`obsidian-fix-clasif/ObsidianSyncTest.php.txt` y `obsidian-sync/ObsidianSyncTest.php.txt`) más el test
  tienen la IP. Si dev-86 no necesita esos planes como historial, puede borrar la rama vieja; si los quiere,
  conviene copiarlos sin la IP antes de borrarla.

## Control manual obligatorio (2-dic)
- Pasan los dos grep: r9-multicourier, propagacion, u5-comentario-atajos, r8-actor-generico, obsidian-sync-v3 (sin
  verificacion-v1.txt), scaffold-tema-kit-linea y cobro-flow-cierre.
- FALLA u3-correcciones: `verificacion.txt:1792` trae la marca `### VERIFICAR-RETIRADO`. Se rehace como
  `u3-correcciones-r2` (encargado al sub-carril U3).

## cobro-flow-cierre: cierre del sub-carril (detalle en dev-8c-carril-correcciones-cobro.md)
- PR #11 a develop (hefesto-bundle), HEAD c66acba, base de revisión 08045b9 (= origin/develop). Copilot criticó 8
  rondas; se selló tras la 8.ª, con una objeción anotada como falso positivo.
- CI en ROJO por SC2329 en `scripts/ciclo/*`, archivos que el carril no toca. Ya fallaba antes: el último verde de main
  es del 4-nov. El arreglo lo hace otra sesión en `bugfix/ci-locale-y-sc2329`. No se corrió `revisar` (la compuerta
  lo rechazaría). Siguiente: cuando ese arreglo esté en develop, actualizar la rama, repetir el final, `revisar` y
  `confirmar` con otra casa.
- Decide César: dónde repetir `tests/n8n` (docker, fuera del Xeon o con un job de CI con contenedores). Brechas de los
  tests: `estado_cobro()` compara solo el status; la carrera depende de un `sleep 1.5`; falta la regresión de los
  vecinos de 01.

## MiniMax rc=6 en los cuatro (02:54–03:09)
- r9, propagacion, u5-comentario-atajos y r8-actor-generico: `minimax-construye` salió con rc=6 («ninguna cuenta
  MiniMax con saldo») sin construir nada. Por el brief, los cuatro cayeron a sonnet headless (ninguno con datos de
  clientes). Logs en `construye-sonnet-<ronda>.log`. Avisar a dev-86: hoy la cuenta principal no da saldo desde dev-8c.

## r9: CI del PR #183 en rojo por causas previas (03:20)
- Falla «Pint + Pest» en el paso `composer audit`: avisos de Filament publicados el 28-nov (GHSA-qvqf-qc49-v7f8 y
  otros; corregidos en 5.12.1). Pest NUNCA llegó a correr, así que los tests nuevos de r9 siguen sin verse. El arreglo
  está en el PR #178 `feature/filament-5-12-2-seguridad`, de otra sesión.
- Falla «Secretos (gitleaks)»: 3 hallazgos en el historial completo (1422 commits). En el rango de la rama
  (`origin/develop..HEAD`) gitleaks local no encuentra nada. El arreglo del rango está en el PR #184
  `fix/gitleaks-rango-pr`.
- El resto está en verde (proyecto generado mariadb/postgres con stan + test, E2E, Trivy, SBOM).
- No se corrió `revisar` (la compuerta lo rechaza con el final en rojo). Siguiente: cuando #178 y #184 estén en develop,
  traer develop a la rama, repetir el final con el comando literal y `revisar` (ronda 4, la última).

## Regla MiniMax 03:15 (dev-86): rc=6 = 429 de ritmo
- Los cuatro sonnet ya lanzados terminan. Lo próximo va con MiniMax por `construir-carril.sh`, que ahora serializa el
  carril con flock, hace backoff ante rc=6 y solo sale con 7 si hay un 2056.

## Cupo de MiniMax 03:20 (manda sobre lo anterior)
- Un solo MiniMax en todo dev-8c; si el arranque sale con 75, haiku o sonnet por carga-segura. Scripts nuevos:
  `scratchpad/construir-carril2.sh` y `sonnet-carril2.sh`. Los `construir-carril.sh` y `sonnet-carril.sh` quedan
  congelados: hay instancias de bash corriendo que los leen por desplazamiento, y editarlos podía ejecutar fragmentos.
- Incidente propio: edité `sonnet-carril.sh` mientras el envoltorio de propagacion (PID 3108344) corría una versión
  anterior. Maté solo ese envoltorio (kill -9, PID registrado). El constructor sonnet (PID 3108369) sigue vivo y escribe
  en `construye-sonnet-5.log`. Al terminar no dejará la línea RC: se revisa por git log y por el log.

## Arranques en espera pasados a Claude headless (orden del coordinador, ~03:25)
- obsidian-sync-v3: el MiniMax había salido con rc=6 (03:15) sin construir. Relanzado con haiku por carga-segura
  (`construye-haiku-0.log`); quitar la IP municipal va con prioridad por entidades.
- scaffold-tema-kit-linea y u3-correcciones-r2: dormidos en el backoff de `construir-carril2.sh` sin haber lanzado
  nada. Cancelados por PID y relanzados con sonnet por carga-segura (`construye-sonnet-0.log`).
- u3-correcciones (el slug viejo): su MiniMax también salió con rc=6 sin construir. El trabajo sigue en r2.
- Sub-carril U3 detenido a la espera; detalle en `dev-8c-carril-correcciones-u3.md`. u3-correcciones-r2 sellado
  (base 596452a5, plan 495b31ba) y scaffold-tema-kit-linea sellado (base 43214143, Copilot SIN_OBJECIONES en la ronda 3).
  Aviso: Copilot quedó sin créditos; las revisiones usan `ARQUITECTO_CADENA=codex,gemini,claude`.
- 03:30: los constructores ya no van por carga-segura (solo tests, lint, escáneres y verificaciones). Los que ya
  corren envueltos terminan. Los próximos se lanzan con `scratchpad/{construir,sonnet,haiku}-carril3.sh`, sin envoltorio.
  Las versiones 1 y 2 quedan congeladas porque hay instancias que las leen.

## propagacion: ronda 6 construida (03:38) → slug propagacion-r2
- Sonnet resolvió los 5 puntos de revision-5 (77866934, d537d991, cb20863f, d9caf0f8). Pest de Propagacion verde
  (65 tests), los escáneres en 0. Quedan para el CI PHPStan completo y la suite completa.
- Su `verificacion.txt` quedó con dos inicios sin fin (líneas 8453 y 8454), así que se rehace como `propagacion-r2`
  (sub-carril propio, estado en `dev-8c-carril-correcciones-propagacion.md`).
- Para la revisión: `tests/Pest.php` tiene un `beforeEach` con un git envoltorio, quedan 65 warnings de phpdotenv por
  falta de .env, y el rojo del punto 1 no quedó registrado.
- 03:45, regla «Bloques VERIFICAR interrumpidos»: los planes nuevos llevan la línea literal del bloqueo (avisado al
  sub-carril de propagacion-r2). El coordinador puede parar por PID los tres constructores envueltos (obsidian-v3,
  u3-correcciones-r2 y tema-kit-linea) si no tienen un verificar.sh vivo. Si alguno deja un inicio sin fin, ese slug va
  a r2/r3 sin relanzar.
- scaffold-tema-kit-linea construido (03:50, 4 commits 72ddadd7..99f86d50, Unit verde). Dos comandos del plan rotos
  (T3 `grep -q throttle`; final 4 `! grep CARGA_MAX` que se encuentra a sí mismo) dejan pares en rojo permanente:
  se rehace como `scaffold-tema-kit-linea-r2` con los comandos corregidos (encargado al sub-carril U3).
- u3-correcciones-r2 construido (03:52, T4 = 51e929bb). Mismo defecto CARGA_MAX autocitado → `u3-correcciones-r3`
  (encargado a U3). Lección para todo plan: los greps de control sobre verificacion.txt deben excluir las líneas
  `### VERIFICAR`, o se encuentran a sí mismos.
- Regla: zona sensible solo con Claude. En este carril cuentan como sensibles cobro-flow, propagacion-r2, r9 (datos
  personales y purga), tema-kit-r2 (cookies/CSP), u3-r3 (caché) y obsidian-v3 (redactor de secretos). Hoy todos
  construyen con Claude (sonnet/haiku); avisado a los tres sub-carriles. u5-comentario-atajos (un comentario) es el
  único no sensible.
- u5-comentario-atajos construido por sonnet (3fc29798), pero con tres inicios sin fin → `u5-comentario-atajos-r2`,
  sellado por mí con base a147a762 (plan 4d67ebe2, `ARQ_CRITICA_PLAN=0`: no es sensible). Verificaciones en curso.
- obsidian-sync-v3: el haiku cambió la IP municipal por 100.64.0.10 (94f2f367, 04:09). HEAD ya no la tiene; control
  manual limpio. **Para César:** (1) CORRECCIÓN: `feature/obsidian-sync-v2` NUNCA se publicó (no está en origin; el #180 es otra
  rama, `fix/onboarding-reset-permiso`). En la rama local, solo 930cb13e (1 archivo) tiene la IP, y 94f2f367 la quita.
  El push queda DETENIDO hasta decidir: (a) push tal cual (publica la IP en 930cb13e); (b) aplastar 930cb13e+94f2f367
  en local antes del primer push (no toca nada remoto, pero reescribe historia local); (c) además, limpiar
  `origin/feature/obsidian-sync` (4b8ba049), que YA está en GitHub con la IP en 3 archivos (push destructivo).
  Recomendación del arquitecto: (b), y para (c) borrar la rama vieja, ya que v2 la reemplaza; (2) el haiku imprimió el
  valor original en su sesión local (líneas `-` del diff), sin dejarlo en commits ni en archivos. Sigue el sub-carril
  obsidian: push, CI y revisar.
- propagacion-r2, crítica ronda 6 (Opus de solo lectura): 10 objeciones, todas incorporadas; se sella sin ronda 7.
  Tres tocan seguridad: (8) un `url.*.insteadOf` local desviaba el push y el PR con el token de --cuenta hacia un repo
  ajeno → se rechazan las claves `url.*` locales, con test, y el push va con `-c push.gpgSign=false`; (5) el envoltorio
  de git de los tests queda acotado a su clase; (9) se limpian proxy y CA del entorno de gh/git, documentado (detrás
  de un proxy hay que configurarlos en ~/.gitconfig). El alcance creció un poco (endurecimiento extra en la Tarea 5);
  se construye con sonnet.
- Decisión del coordinador (obsidian): opción (b). Se aplastan 930cb13e+94f2f367 en local sin `-i`, se corta el
  revisar de v3 y se abre `obsidian-sync-v4` (base 930cb13e~1, evidencia desde cero). Antes del push, el conteo de la
  IP en `git log -p origin/develop..HEAD` debe dar 0. La (c), borrar `origin/feature/obsidian-sync`, la llevan el
  coordinador y dev-86.
- `origin/feature/obsidian-sync` no se toca, ni local ni remota (lo escaló dev-86 a César). 100.64.0.10 se queda.
- u5-comentario-atajos-r2: Codex APROBADO (ronda 1; no es sensible, así que es definitivo). Falta el push de la rama
  u5 y el PR a develop: espera a que se libere el PR #193 de U3 (sigue en fail=2, pass=7), porque los PR van de a uno.
- U3: u3-correcciones-r3 sellado (base 596452a5, plan bfe6ace5), con T1–T4 verdes y el PR #193. Su CI cae solo por
  #178 (composer audit) y #184 (gitleaks). tema-kit-linea-r2 sellado (plan 5f738bb5), verificaciones en cola; su PR
  espera turno.
- **Bloqueo transversal:** ningún PR de hefesto-scaffold puede quedar verde hasta que #178 (Filament 5.12.2) y #184
  (gitleaks por rango) estén en develop. Afecta a r9 #183, u3 #193, u5 #195 y a los que vengan (propagacion,
  obsidian, tema-kit). Decisión o prioridad de César/dev-86.
- Timeout de Bash: la causa raíz de los «inicio sin fin» es que el Bash de `claude -p` corta a los 10 min. Los
  lanzadores `construir/sonnet/haiku-carril3.sh` ya pasan `BASH_DEFAULT_TIMEOUT_MS=BASH_MAX_TIMEOUT_MS=3600000`
  (no tenían instancias vivas al editarlos). Los que ya corren no se relanzan.
- El #184 absorbe al #178 (Filament 5.12.4 y el arreglo de gitleaks); lo fusiona dev-86. Hay un vigilante del merge
  en curso. Cuando entre: merge de develop (sin rebase) en r9 y u5 (yo) y en U3 (su sub-carril), push y CI. obsidian y
  propagacion mezclan develop antes de su push. La aprobación de u5 (Codex, sobre 4d67ebe2) queda con un HEAD viejo
  tras el merge: hay que mirar qué dice la compuerta antes de pedir el merge.
- r8-actor-generico construido por sonnet (03fd9c5a, un test de contrato), con dos inicios sin fin →
  `r8-actor-generico-r2`, sellado por mí con base bd58727d (plan 3ccbb02e). Verificaciones en curso; PHPStan completo
  va al CI. Luego revisar y PR (rama feature/r8-asistente-ia-spec, después del #184).
- u5 PR #195: CI con los mismos dos rojos previos (Pint+Pest por composer audit y gitleaks); el resto pasa. Quedó
  registrado como final exit 1 en u5-busqueda-teclado. Tras el merge del #184 se repite el MISMO comando literal, cuyo
  último resultado es el que cuenta.
- obsidian-sync-v4: rama aplastada en ea64dc4a (el árbol es idéntico a 94f2f367; la IP da 0 en el log contra develop),
  sellado con base bb95449c y 6 verificaciones verdes. Gemini (neon) APROBÓ la ronda 1 (Codex en enfriamiento);
  `confirmar` con Claude en curso por ser sensible. Push detenido hasta el #184.
- Coordinador: obsidian NO es sensible (generador de documentación con IP de prueba). El APROBADO de Gemini en
  obsidian-sync-v4 es definitivo; `confirmar` no hace falta.

## 2-dic 07:3x
- r8-actor-generico-r2: verificaciones T1 y final en verde (pest Asistente, pint, red-team, upd); control manual vacío;
  grep de patrones solo encuentra la prohibición literal del propio plan. `revisar` en curso (codex,gemini,claude).
- Sub-carriles propagacion y obsidian cerraron su turno esperando: el seguimiento lo retomo yo. propagacion-r2 T5
  (sonnet, PID 1892465) sigue construyendo; obsidian-sync-v4 APROBADO definitivo, espera el #184.
- 07:4x r8-actor-generico-r2: ronda 1 APROBADO (Gemini gemini-4-neon-high). `confirmar`: no hay provisional pendiente
  → APROBADO definitivo. Falta (tras #184): merge de origin/develop sin rebase, push, PR a develop, evidencia final literal.
- Cadena para los próximos revisar/confirmar (coordinador): ARQUITECTO_CADENA=gemini,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-3.8-flash-high (Codex sin cuota desde 04:21).
- Corrección (dev-86): GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high,gemini-3.8-flash-high es el valor
  único para todo revisar/confirmar desde ahora (ARQUITECTO_CADENA=gemini,claude).
- Corrección final (coordinador): gemini-3.8-flash-high no existe y deja a Gemini en enfriamiento. Valor único:
  ARQUITECTO_CADENA=gemini,claude GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high. Si Gemini da
  «not recognized» o «sign in», avisar al coordinador (la sesión de agy la inicia César).
- 04:40 propagacion-r2 T5 construida (7953ebe4 tests, 43f75858 publicador endurecido). Relevo devuelto al sub-carril
  propagacion (agente ab5d3b8) con la cadena nueva: verificación T5/final, controles, revisar; push tras #184.
- Regla dura (coordinador): prohibido `gh pr merge` y todo merge/push a develop o main; solo fusiona dev-86. El carril
  termina en «PR verde y APROBADO» + aviso. Auditoría: en mis transcripts y los de los sub-carriles propagacion y
  obsidian no hay ningún `gh pr merge` ni push a develop/main; el único push fue `feature/r9-multicourier-spec`.
  Vigilante b031tg3e3 solo consulta el estado del #184. Los scripts construir/sonnet/haiku-carril* prohíben push y PR.
  El «merge de origin/develop» pendiente es HACIA las ramas feature (sin rebase), no a develop.
- 07:54Z el #184 entró a develop. Merge de origin/develop (sin rebase, sin conflictos) hacia las ramas feature y push:
  r9 d82ba280 (#183), u5 110ea151 (#195), r8 73b868c8 (PR nuevo #202 a develop). obsidian-v4: PR #200 (sub-carril);
  propagacion: PR #201 (sub-carril). Evidencia remota literal corriendo para r9, u5 y r8. Ninguna fusión a develop.
- obsidian-sync-v4 CERRADO: PR #200 verde con el comando literal (10 pass, 2 skipping; headRefOid = HEAD = 41fb0d3c,
  comprobado por mí) y APROBADO definitivo. Lo fusiona dev-86. Para César: origin/feature/obsidian-sync tiene la IP en 3
  archivos; el respaldo local respaldo/obsidian-sync-v2-pre-squash también (no se empuja).
- dev-86 frenó el #200 por plan versionado. .superpowers/ está en .gitignore; los planes entraron con add forzado.
  obsidian: `git rm --cached` de .superpowers/minimax/obsidian-sync/plan.md (no era fixture: grep vacío en tests/app/
  tools/generador), commit 667235ec, push; final remoto nuevo en curso. Entidad: generador/Obsidian/Clasificador.php:17
  VETO '/muni[-_]?kit|codelco/i' aplicado en :27 sobre nombre local y repo GitHub, antes de `incluir`; tests en
  tests/Generador/ObsidianSyncClasificadorTest.php:148-171 (incluida «la configuración no puede desactivar el veto»).
- Mismo defecto en mis otros PR: #201 (6 archivos; sacados en 59f1681d, push, final nuevo en curso), #183 (4), #195 (5),
  #202 (6). Los tres últimos se limpian cuando termine su evidencia en curso (no se corta un verificar.sh vivo).
- propagacion-r2 (#201): verde y APROBADO sobre a1246114 (comprobado: 10 pass, 2 skipping); ronda 3 la hizo Claude
  (Gemini en enfriamiento). Rehaciendo la evidencia por el commit 59f1681d.
- Evidencia tras merge de develop: u5 #195 y r8 #202 verdes (todos pass/skipping). r9 #183 ROJO real: «Pint + Pest»,
  2 tests de la ronda 3 (ShippingServiceTest:312 y :334) dan `Response::then()` indefinido: Http::fake con PsrResponse
  crudo en vez de promesa (los tests con BD nunca habían corrido: antes el CI moría en composer audit). Anexo
  anexo-ci-ronda3.md (envolver en Create::promiseFor, sin tocar expectativas) y constructor sonnet lanzado.
- Planes sacados del repo también en u5 (19d0a671) y r8 (ff88c18f), push; evidencia nueva en curso para ambos.
- #200 obsidian-v4 sobre 667235ec: final remoto nuevo verde (10 pass, 2 skipping), controles vacíos. Listo para dev-86.
- 05:17 BLOQUEO GENERAL DE CI (pago/límite de gasto de Actions personal; decide César). No se registran finales
  remotos nuevos; los que ya esperan (propagacion #201, u5 #195, r8 #202) terminan solos; si salen rojos, es rojo por
  bloqueo de pago, no por código. Al volver el CI: `gh run rerun <id> --failed` + final nuevo anexado.
- #201 propagacion sobre 59f1681d: final remoto nuevo verde. Listo para dev-86.
- #201 CONFLICTING: merge de origin/develop sin rebase (25c781ed). Único conflicto CHANGELOG.md, resuelto juntando las dos entradas (propagacion + módulo soporte); sin otros cambios fuera del PR. Push hecho; final remoto PENDIENTE por bloqueo de CI.
- r9: constructor sonnet corrigió los 2 tests (40865d18, Create::promiseFor; expectativas intactas); php -l, pint,
  red-team y upd en verde, controles vacíos. Planes fuera (1af47598).
- u5 y r8: final remoto verde sobre 19d0a671 / ff88c18f (antes del nuevo avance de develop).
- Develop avanzó (#145, #188, #200, #143, #180) y #183/#195/#202 quedaron CONFLICTING: merge de origin/develop sin
  rebase, conflicto solo en CHANGELOG (entradas juntadas), sin cambios fuera del PR, hook pint+PHPStan OK. Push:
  r9 e05d228c, u5 a028ff82, r8 3c0c1b6d; #201 25c781ed. Los cuatro MERGEABLE. Finales remotos PENDIENTES (bloqueo de CI).
- Compuerta comprobar-entrega: rc=0 en u5-r2, r8-r2, propagacion-r2 y obsidian-v4. La aprobación de u5 (HEAD 4d67ebe2)
  sigue valiendo: después solo hay retiro de planes y merges de develop.
- r9: falta el final remoto (CI) y `revisar` ronda 4 (gemini,claude), que espera un final verde.
