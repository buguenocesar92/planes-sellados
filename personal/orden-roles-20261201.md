César, 1-dic 13:00 (vía coordinador dev-ec), para TODAS las sesiones: «dale con todo; ya volvió MiniMax con mucho
margen; Opus 5.5 de arquitecto, MiniMax construye, Codex revisa, Antigravity critica, Copilot review; usa la máxima
cantidad de subagentes en todos los chats, pero la prioridad es seguridad».

Roles:
- Arquitecto: Opus 5.5. Planifica y sella. Con ARQ_REPLAN_AUTO=0 en la zona sensible, y diff del plan contra git antes
  de revisar.
- Constructor: MiniMax (minimax-construye.sh). Si la sonda da sin saldo o la CLI falla: haiku o sonnet headless.
- Crítica del plan: Antigravity (en muni con ARQ_GEMINI_MUNI=1; si agy no está autenticado, Opus y avisar).
- Revisión de código: Codex. Code review: Copilot, solo en Hefesto (muni no tiene Copilot; nunca la cuenta personal).
  Codex y Copilot no se confirman entre sí. Sin cuota de Codex, revisa Opus.
- Máximos subagentes y carriles en paralelo, con estas guardas:
  - todo lo pesado va por ~/bin/carga-segura, sin subir CARGA_MAX;
  - no lanzar nada nuevo si `free -g` da menos de 8 GB disponibles o la carga pasa de 30.

Prioridad (CI y máquina): seguridad-graneros → inventario → resto de la muni → Hefesto. Si una sesión ajena compite con
seguridad por la carga, la que cede es la ajena.

Reglas de siempre:
- Sin Co-Authored-By.
- Sin credenciales.
- Entidades sin mezclar.
- Verde estricto.
- Releases sin --delete-branch.
- Tag solo después de un merge verificado.
- No tocar .env ni .githooks.
- Ramas de docs con nombre feature/docs-….
- Telegram solo con estado y nombres.

AGREGADO 1-dic ~13:10 (César), SOLO PARA HEFESTO («me refiero a hefesto»): «que avancen lo más posible en código, funcionalidades nuevas, completen lo que les falta; la
idea es gastar todos los tokens posibles; mejorar lo más posible en todo». Cada sesión Hefesto trabaja en SUS repos (la muni sigue en seguridad primero):
1) cerrar lo pendiente propio (PR abiertos, docs/PENDIENTE, specs aprobados sin construir);
2) mejoras con evidencia: tests faltantes, PHPStan, accesibilidad, rendimiento y seguridad;
3) funcionalidades nuevas en carriles paralelos, cada una con su spec.
Límites:
- Una pantalla nueva de app pública, o un cambio de alcance, lleva parada con César por medio de dev-ec.
- A producción solo se va por el flujo normal.
- Antes de tomar algo de otra sesión, se coordina con ella.
Con la guarda de carga y la prioridad del CI de siempre (seguridad primero).

AGREGADO 1-dic ~13:15 (César), MUNI: «en seguridad y Graneros solo lo que ya está hecho: terminarlo y dejarlo en producción».
Sin funcionalidades nuevas en la muni. Lo que está en curso (release 2, release 3, 3b, F5b y hallazgos ya asignados) se
termina y se publica por el flujo normal (develop → main con AUTORIZAR_MAIN=1, verde estricto, prerrequisitos de
despliegue). Lo que esté en develop sin publicar se lleva a producción.

AUTORIZACIÓN 1-dic ~13:30 (César, a dev-ec, textual): «autorizo todo dale con todo el power».
Cubre lo que las sesiones dejaron pendiente de su autorización:
- merges a main y despliegues con AUTORIZAR_MAIN, por repo y por runbook;
- tags tras un merge verificado;
- releases;
- levantar el «solo lectura» de dev-34 y dev-e7;
- el PR #9 de hefesto-laravel-ui y #55/0.24.0 de muni-ui;
- el primer despliegue de inventario.
NO cubre lo que es un dato o una decisión de fondo que nadie puede inferir: razón social, precios, plazos legales, abogado,
dominio, mapeo recinto→dirección de la DAF. Eso sigue abierto, se construye lo que no depende de ello y, ante la duda,
se elige la opción más conservadora (minimización, Ley 21.719).
