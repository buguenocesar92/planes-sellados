# hefesto-laravel-ui y hefesto-laravel-mfa: medición de similitud con lo municipal (23-nov)

Método: el mismo de la reescritura limpia (`hefesto-reescritura-limpia-anexos/similitud.sh`).
- Herramienta: jscpd 4.0.5 con `--skipLocal`, mínimo 40 tokens y 4 líneas. Solo cuenta coincidencias entre árboles
  distintos, nunca dentro de un mismo árbol.
- Alcance: archivos versionados de `src`, `resources`, `routes`, `config`, `database` y `tests`.
- Ramas medidas: el checkout de hoy de cada repo. Los dos están en `plan/<repo>` y tienen cambios locales ajenos.
- Medición liviana y local: no se usó CPU del Xeon ni el CI.

| Repo Hefesto | contra | Bloques | Líneas compartidas | src | resources | tests |
|---|---|---|---|---|---|---|
| hefesto-laravel-ui | laravel-muni-ui | **1.117** | **32.687** | 476 de 1.761 (~27 %) | 9.786 de 17.599 (~56 %) | 22.425 de 46.964 (~48 %) |
| hefesto-laravel-mfa | laravel-muni-mfa | **201** | **4.340** | 1.034 de 1.620 (~64 %) | 254 de 429 (~59 %) | 3.052 de 4.418 (~69 %) |

Los porcentajes son aproximados: jscpd puede solapar bloques. Igual muestran el orden de magnitud. Las coincidencias van
mucho más allá de listas de `use` y cabeceras. Son lógica y vistas compartidas en serio, igual que pasaba con
hefesto-laravel-shared antes de reescribirlo.

**Conclusión: los dos derivan del código municipal y corresponde reescribirlos desde cero con sala limpia.** Se empieza
mañana, cuando dev-b4 reactive el CI personal.

## Plan para mañana (mismo método)

1. **Contrato desde los consumidores, uno por repo.** Lo arman subagentes que no abren el paquete ni el código
   municipal. Consumidores de ui:
   - calify-fit-api, hefesto-scaffold, hefesto-cotizador y cas-graneros;
   - hefesto-laravel-mfa (pide `hefesto/laravel-ui` `^0.2`);
   - componentes Blade y Livewire usados en las vistas.

   Consumidores de mfa: los sistemas que lo requieran, a confirmar con grep.
2. **Construcción.** Repos sin historia en `/tmp/ai-worktrees/limpio/`, con un constructor headless en `caja-limpia.sh`.
   Planes de ≤ ~25 KB, con crítica de Antigravity/Copilot (a ritmo moderado, para no dejar Copilot en enfriamiento) y
   revisión `revisar`.
3. **Pruebas.** MariaDB en docker por cada carril, `red-team-fuzzer --todo`, y jscpd contra laravel-muni-* y contra la
   versión Hefesto derivada antes de integrar.
4. **Integración.** `feature/reescritura-limpia` → PR a develop. Nada va a main sin César.
5. **Orden y alcance.**
   - mfa primero: es más chico y depende de ui `^0.2`, así que hay que fijar el contrato de ui que usa.
   - ui después. Es grande: la mitad de sus 47 mil líneas de tests coincide. Hay que acotar a lo que usan los
     consumidores, que probablemente es bastante menos que el paquete completo.
   - Las vistas de ui pasan por `blade-livewire-design` y por verificación en navegador.

Evidencia: `scratchpad/similitud-ui-antes/` y `similitud-mfa-antes/`. Se copiarán a los anexos al cerrar.

## Avance (23-nov tarde, pausado a pedido de César para priorizar seguridad-graneros)

**hefesto-laravel-ui 1.0.0 — PR #9 a develop.** Se reescribieron solo las 12 piezas que usan los consumidores (de 90): el
proveedor, la hoja `hefesto-ui.css` en CSS plano, los componentes `button`, `otp-input`, `alert` y los 9 del muestrario,
los plugins `HefestoPanel` y `PanelArcopPlugin` y el recurso ARCOP. Revisaron 11 planes; Antigravity volvió y aprobó
varios en forma provisional, y Claude los confirmó. Pest pasa 133 tests y PHPStan nivel 8 no reporta errores.
- Similitud con laravel-muni-ui: antes 1.117 bloques y 32.687 líneas; ahora 2 bloques y 23 líneas, solo cabeceras y
  `namespace`/`use`.

**hefesto-laravel-mfa 1.0.0 — rl-m-1..9 aprobados, local, sin PR.** Pest pasa 163 tests en SQLite y la base pasa en
MariaDB. La revisión encontró y corrigió:
- un DDL con commit implícito de MariaDB que rompía la suite;
- una fecha ilegible que producía un 500.

Falta: la similitud contra laravel-muni-mfa, la integración en el repo real (rama `feature/reescritura-limpia`) y la PR.

**Correcciones en shared 1.0, ya en shared #7:**
- `verificacion_identidad` ahora va cifrada (`encrypted:array`). En 0.x estaba cifrada; fue un error mío dejarla pasar en
  1.0.
- La bitácora inmutable guarda un código acotado (`rechazada_por_el_maestro`) y ya no el texto libre del maestro de
  personas.
- Se comparó cada cast cifrado de 0.x contra 1.0: ningún otro campo perdió el cifrado.

**Adopción 1.0 en los consumidores (PR en borrador hasta que exista el tag 1.0.0):**
- hefesto-arcop-open-gen-auditor #5 y arcop-open-gen-auditor-sistema-completo #5, apilados sobre sus #4. Además se
  quitó el vocabulario municipal que había quedado en los dobles de prueba; error mío del carril sin-muni, que solo
  buscaba «muni».
- hefesto-cotizador #16: verificador por documento y migración de paso que solo agrega columnas.
- hefesto-laravel-acceso #10: ui ^1.0 y CI en el Xeon. Tiene 3 tests de `CandadosDeAccesoTest` que fallan igual en
  develop (404 en la ruta de acción de Livewire). Es un defecto preexistente; conviene un carril aparte.
- hefesto-scaffold: en pausa, 5 commits locales sin push.
- calify-fit-api: en pausa, sin commits. El plan 2 reconstruye solo las tablas `privacidad_*`. César confirmó que no
  hay datos reales y la migración aborta sola si encuentra una fila que no sea semilla. Antes del deploy, dev-d0 tiene
  que hacer un COUNT en producción.
- cas-graneros quedó excluido: usa `Muni\Ui` y es municipal.

**Orden del CI:**
1. shared #7 en verde y fusionado a develop.
2. Relanzar el panel #7 y ui #9, que hacen checkout de shared develop.
3. Taguear 1.0.0, que necesita la autorización de César.
4. Actualizar los locks de los PR de adopción y sacarlos de borrador.

**Errores míos en este tramo:**
- El brief de adopción pedía `--todo` en los escáneres, y eso marca hallazgos preexistentes de cada repo. Se corrigió
  con `--base` y hubo que volver a sellar cotizador y acceso.
- Detuve contenedores `--rm` de los constructores de calify y scaffold para liberar memoria, y se perdieron. Al
  reanudar, los constructores los tienen que recrear.
