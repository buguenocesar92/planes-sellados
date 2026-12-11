# Reporte menores-sin-shield-r2

Commit: df93645 chore(deps): menores de laravel, filament y spatie sin filament-shield 4.3 (reemplaza a #166)

Nota: public/vendor/muni-ui/filament.css (asset de muni-ui republicado por post-autoload-dump, desfasado en develop, no relacionado con el bump) se restauró con git checkout y no entra al commit.

## Script de alcance (sin-shield-ni-ui.sh)
```
cambian: filament/actions v5.12.3->v5.12.5; filament/filament v5.12.3->v5.12.5; filament/forms v5.12.3->v5.12.5; filament/infolists v5.12.3->v5.12.5; filament/notifications v5.12.3->v5.12.5; filament/query-builder v5.12.3->v5.12.5; filament/schemas v5.12.3->v5.12.5; filament/support v5.12.3->v5.12.5; filament/tables v5.12.3->v5.12.5; filament/upgrade v5.12.3->v5.12.5; filament/widgets v5.12.3->v5.12.5; guzzlehttp/guzzle 7.17.0->7.17.2; guzzlehttp/psr7 2.13.6->2.13.7; laravel/boost v2.10.4->v2.11.1; laravel/framework v13.44.1->v13.45.0; laravel/mcp v1.2.0->v1.3.0; laravel/roster v1.0.0->v1.1.0; league/commonmark 2.10.10->2.10.11; livewire/livewire v4.4.10->v4.4.11; nesbot/carbon 3.15.1->3.15.2; orchestra/sidekick None->v1.2.23; phpstan/phpstan 2.3.7->2.4.0; rector/rector 2.9.2->2.9.3; spatie/laravel-activitylog 5.1.5->5.1.6; spatie/laravel-backup 10.5.0->10.5.1; symfony/polyfill-deepclone v1.43.2->v1.44.1; symfony/polyfill-intl-grapheme v1.43.3->v1.44.1; symfony/polyfill-mbstring v1.43.3->v1.44.1; symfony/polyfill-php83 None->v1.44.1; symfony/polyfill-php86 v1.43.0->v1.44.1
```

## git diff --stat origin/develop HEAD
```
 .github/workflows/ci.yml                           |  17 +-
 .github/workflows/secretos.yml                     |   2 +-
 composer.lock                                      | 535 +++++++++++++--------
 public/css/filament/filament/app.css               |   4 +-
 public/fonts/filament/filament/inter/index.css     |   2 +-
 .../inter-cyrillic-ext-wght-normal-RDJLJC7W.woff2  | Bin 0 -> 25652 bytes
 .../inter-cyrillic-wght-normal-AEIMKLZJ.woff2      | Bin 0 -> 18692 bytes
 .../inter-greek-ext-wght-normal-VYKKCRCB.woff2     | Bin 0 -> 11152 bytes
 .../inter/inter-greek-wght-normal-BLU4I5SU.woff2   | Bin 0 -> 18756 bytes
 .../inter-latin-ext-wght-normal-UHIVCJJC.woff2     | Bin 0 -> 89176 bytes
 .../inter/inter-latin-wght-normal-BYOWESKO.woff2   | Bin 0 -> 68068 bytes
 .../inter-vietnamese-wght-normal-WBZBF442.woff2    | Bin 0 -> 11344 bytes
 public/js/filament/forms/components/code-editor.js |  47 +-
 .../filament/forms/components/date-time-picker.js  |   2 +-
 public/js/filament/forms/components/file-upload.js |  31 +-
 .../filament/forms/components/markdown-editor.js   |  50 +-
 public/js/filament/forms/components/rich-editor.js | 133 ++---
 public/js/filament/forms/components/select.js      |   2 +-
 public/js/filament/schemas/components/tabs.js      |   2 +-
 public/js/filament/support/support.js              |  10 +-
 .../filament/tables/components/columns/select.js   |   2 +-
 public/js/filament/tables/tables.js                |   2 +-
 public/js/filament/widgets/components/chart.js     |  12 +-
 .../components/stats-overview/stat/chart.js        |  10 +-
 tests/Unit/CiSinXeonTest.php                       |  63 ---
 25 files changed, 512 insertions(+), 414 deletions(-)
```

## verificacion.txt (tal cual)
```
### VERIFICAR inicio tarea=1 rojo=0 cmd=bash .superpowers/minimax/menores-sin-shield-r2/sin-shield-ni-ui.sh
cambian: filament/actions v5.12.3->v5.12.5; filament/filament v5.12.3->v5.12.5; filament/forms v5.12.3->v5.12.5; filament/infolists v5.12.3->v5.12.5; filament/notifications v5.12.3->v5.12.5; filament/query-builder v5.12.3->v5.12.5; filament/schemas v5.12.3->v5.12.5; filament/support v5.12.3->v5.12.5; filament/tables v5.12.3->v5.12.5; filament/upgrade v5.12.3->v5.12.5; filament/widgets v5.12.3->v5.12.5; guzzlehttp/guzzle 7.17.0->7.17.2; guzzlehttp/psr7 2.13.6->2.13.7; laravel/boost v2.10.4->v2.11.1; laravel/framework v13.44.1->v13.45.0; laravel/mcp v1.2.0->v1.3.0; laravel/roster v1.0.0->v1.1.0; league/commonmark 2.10.10->2.10.11; livewire/livewire v4.4.10->v4.4.11; nesbot/carbon 3.15.1->3.15.2; orchestra/sidekick None->v1.2.23; phpstan/phpstan 2.3.7->2.4.0; rector/rector 2.9.2->2.9.3; spatie/laravel-activitylog 5.1.5->5.1.6; spatie/laravel-backup 10.5.0->10.5.1; symfony/polyfill-deepclone v1.43.2->v1.44.1; symfony/polyfill-intl-grapheme v1.43.3->v1.44.1; symfony/polyfill-mbstring v1.43.3->v1.44.1; symfony/polyfill-php83 None->v1.44.1; symfony/polyfill-php86 v1.43.0->v1.44.1
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:/home/cesar/.local/bin:/home/cesar/.local/bin:/home/cesar/bin:/home/cesar/.local/bin:/home/cesar/.nvm/versions/node/v22.23.4/bin:/home/cesar/.claude/local/node_modules/@anthropic-ai/claude-code/bin:/home/cesar/.local/bin:/home/cesar/.claude/bin:/home/cesar/.config/composer/vendor/bin:/home/cesar/.vscode-server/cli/servers/Stable-661626d0e72f97806550790a98fb87116c9db825/server/bin/remote-cli:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/cesar/.vscode-server/extensions/vscjava.vscode-java-debug-0.60.0/bundled/scripts/noConfigScripts:/home/cesar/.vscode-server/data/User/globalStorage/github.copilot-chat/debugCommand:/home/cesar/.vscode-server/cli/servers/Stable-661626d0e72f97806550790a98fb87116c9db825/server/bin/copilot-shim:/home/cesar/.npm-global/bin composer audit --locked --no-dev"
No security vulnerability advisories found.
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base origin/develop .
red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
Objetivo: /home/cesar/ai-worktrees/feria-menores-sin-shield
Alcance:  diff contra 6771b92743c6 · 24 archivos analizados
Hallazgos: 0 ALTO, 0 MEDIO

Resultado: sin hallazgos en las reglas estáticas (esto no prueba ausencia de vulnerabilidades).
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=universal-pattern-detector --with-semgrep --base origin/develop .
universal-pattern-detector: aviso: no analizado public/js/filament/forms/components/code-editor.js: semgrep: Timeout
universal-pattern-detector: aviso: no analizado public/js/filament/forms/components/file-upload.js: semgrep: Timeout
universal-pattern-detector: aviso: no analizado public/js/filament/forms/components/markdown-editor.js: semgrep: Timeout
universal-pattern-detector: aviso: no analizado public/js/filament/forms/components/rich-editor.js: semgrep: Timeout
universal-pattern-detector: aviso: no analizado public/js/filament/support/support.js: semgrep: Timeout
universal-pattern-detector: aviso: no analizado public/js/filament/widgets/components/chart.js: semgrep: Syntax error
universal-pattern-detector: aviso: no analizado public/js/filament/widgets/components/stats-overview/stat/chart.js: semgrep: PartialParsing
universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
Objetivo: /home/cesar/ai-worktrees/feria-menores-sin-shield
Alcance:  diff contra 6771b92743c6 · 12 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
Hallazgos: 0 ALTO, 11 MEDIO, 33 BAJO

[1] [MEDIO] public/js/filament/forms/components/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[2] [MEDIO] public/js/filament/forms/components/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[3] [MEDIO] public/js/filament/forms/components/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[4] [MEDIO] public/js/filament/forms/components/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[5] [MEDIO] public/js/filament/forms/components/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[6] [MEDIO] public/js/filament/tables/components/columns/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[7] [MEDIO] public/js/filament/tables/components/columns/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[8] [MEDIO] public/js/filament/tables/components/columns/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[9] [MEDIO] public/js/filament/tables/components/columns/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[10] [MEDIO] public/js/filament/tables/components/columns/select.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[11] [MEDIO] public/js/filament/tables/tables.js:1
    detalle:  [semgrep js-innerhtml-variable] Asignación de innerHTML/outerHTML con valor no literal (XSS).
    ajuste:   NO conviene → N/A (hallazgo de seguridad)
    umbral:   no aplica
    motivo:   Es un hallazgo de seguridad de semgrep, no un olor de código: aquí no aplica un patrón de diseño.
    ref:      https://refactoring.guru/smells

[12] [BAJO] public/js/filament/forms/components/code-editor.js:11
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 773 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 773)
    motivo:   El condicional evalúa 773 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[13] [BAJO] public/js/filament/forms/components/code-editor.js:13
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 158 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 158)
    motivo:   El condicional evalúa 158 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[14] [BAJO] public/js/filament/forms/components/code-editor.js:14
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 375 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 375)
    motivo:   El condicional evalúa 375 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[15] [BAJO] public/js/filament/forms/components/code-editor.js:16
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 2 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   NO conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 2)
    motivo:   El condicional evalúa solo 2 ramas: no conviene un patrón, un if basta y el switch es más legible que una jerarquía de clases.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[16] [BAJO] public/js/filament/forms/components/code-editor.js:20
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 6 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 6)
    motivo:   El condicional evalúa 6 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[17] [BAJO] public/js/filament/forms/components/code-editor.js:32
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'constructor' evalúa 23 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 23)
    motivo:   El condicional evalúa 23 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[18] [BAJO] public/js/filament/forms/components/code-editor.js:36
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'constructor' evalúa 15 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 15)
    motivo:   El condicional evalúa 15 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[19] [BAJO] public/js/filament/forms/components/date-time-picker.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 145 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 145)
    motivo:   El condicional evalúa 145 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[20] [BAJO] public/js/filament/forms/components/file-upload.js:4
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 23 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 23)
    motivo:   El condicional evalúa 23 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[21] [BAJO] public/js/filament/forms/components/file-upload.js:41
    olor:     Acoplamiento Directo a API Externa (Inappropriate Intimacy / Coupler)
    detalle:  Llamada HTTP externa directa ('fetch(') incrustada en la capa de entrada.
    patrón:   Adapter Pattern / Gateway Pattern (https://refactoring.guru/design-patterns/adapter)
    ajuste:   SÍ conviene → Adapter
    umbral:   llamada HTTP directa en la capa de entrada (controlador, job, comando, ruta, acción, vista o componente) y sin capa HTTP propia en el proyecto (medido: capa de entrada = sí, capa propia = no)
    motivo:   La llamada HTTP externa está incrustada en la capa de entrada y el proyecto no tiene capa HTTP propia: un Adapter/Gateway la aísla del dominio.
    ref:      https://refactoring.guru/es/design-patterns/adapter

[22] [BAJO] public/js/filament/forms/components/markdown-editor.js:32
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 39 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 39)
    motivo:   El condicional evalúa 39 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[23] [BAJO] public/js/filament/forms/components/markdown-editor.js:32
    olor:     Acoplamiento Directo a API Externa (Inappropriate Intimacy / Coupler)
    detalle:  Llamada HTTP externa directa ('curl_exec') incrustada en la capa de entrada.
    patrón:   Adapter Pattern / Gateway Pattern (https://refactoring.guru/design-patterns/adapter)
    ajuste:   SÍ conviene → Adapter
    umbral:   llamada HTTP directa en la capa de entrada (controlador, job, comando, ruta, acción, vista o componente) y sin capa HTTP propia en el proyecto (medido: capa de entrada = sí, capa propia = no)
    motivo:   La llamada HTTP externa está incrustada en la capa de entrada y el proyecto no tiene capa HTTP propia: un Adapter/Gateway la aísla del dominio.
    ref:      https://refactoring.guru/es/design-patterns/adapter

[24] [BAJO] public/js/filament/forms/components/markdown-editor.js:32
    olor:     Acoplamiento Directo a API Externa (Inappropriate Intimacy / Coupler)
    detalle:  Llamada HTTP externa directa ('curl_init') incrustada en la capa de entrada.
    patrón:   Adapter Pattern / Gateway Pattern (https://refactoring.guru/design-patterns/adapter)
    ajuste:   SÍ conviene → Adapter
    umbral:   llamada HTTP directa en la capa de entrada (controlador, job, comando, ruta, acción, vista o componente) y sin capa HTTP propia en el proyecto (medido: capa de entrada = sí, capa propia = no)
    motivo:   La llamada HTTP externa está incrustada en la capa de entrada y el proyecto no tiene capa HTTP propia: un Adapter/Gateway la aísla del dominio.
    ref:      https://refactoring.guru/es/design-patterns/adapter

[25] [BAJO] public/js/filament/forms/components/markdown-editor.js:32
    olor:     Acoplamiento Directo a API Externa (Inappropriate Intimacy / Coupler)
    detalle:  Llamada HTTP externa directa ('curl_setopt') incrustada en la capa de entrada.
    patrón:   Adapter Pattern / Gateway Pattern (https://refactoring.guru/design-patterns/adapter)
    ajuste:   SÍ conviene → Adapter
    umbral:   llamada HTTP directa en la capa de entrada (controlador, job, comando, ruta, acción, vista o componente) y sin capa HTTP propia en el proyecto (medido: capa de entrada = sí, capa propia = no)
    motivo:   La llamada HTTP externa está incrustada en la capa de entrada y el proyecto no tiene capa HTTP propia: un Adapter/Gateway la aísla del dominio.
    ref:      https://refactoring.guru/es/design-patterns/adapter

[26] [BAJO] public/js/filament/forms/components/markdown-editor.js:32
    olor:     Acoplamiento Directo a API Externa (Inappropriate Intimacy / Coupler)
    detalle:  Llamada HTTP externa directa ('curl_setopt') incrustada en la capa de entrada.
    patrón:   Adapter Pattern / Gateway Pattern (https://refactoring.guru/design-patterns/adapter)
    ajuste:   SÍ conviene → Adapter
    umbral:   llamada HTTP directa en la capa de entrada (controlador, job, comando, ruta, acción, vista o componente) y sin capa HTTP propia en el proyecto (medido: capa de entrada = sí, capa propia = no)
    motivo:   La llamada HTTP externa está incrustada en la capa de entrada y el proyecto no tiene capa HTTP propia: un Adapter/Gateway la aísla del dominio.
    ref:      https://refactoring.guru/es/design-patterns/adapter

[27] [BAJO] public/js/filament/forms/components/rich-editor.js:10
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 3 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 3)
    motivo:   El condicional evalúa 3 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[28] [BAJO] public/js/filament/forms/components/rich-editor.js:14
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 4 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 4)
    motivo:   El condicional evalúa 4 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[29] [BAJO] public/js/filament/forms/components/rich-editor.js:138
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 4 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 4)
    motivo:   El condicional evalúa 4 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[30] [BAJO] public/js/filament/forms/components/rich-editor.js:143
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 9 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 9)
    motivo:   El condicional evalúa 9 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[31] [BAJO] public/js/filament/forms/components/rich-editor.js:151
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 7 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 7)
    motivo:   El condicional evalúa 7 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[32] [BAJO] public/js/filament/forms/components/rich-editor.js:154
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 16 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 16)
    motivo:   El condicional evalúa 16 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[33] [BAJO] public/js/filament/forms/components/rich-editor.js:155
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 4 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 4)
    motivo:   El condicional evalúa 4 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[34] [BAJO] public/js/filament/forms/components/rich-editor.js:155
    olor:     Acoplamiento Directo a API Externa (Inappropriate Intimacy / Coupler)
    detalle:  Llamada HTTP externa directa ('fetch(') incrustada en la capa de entrada.
    patrón:   Adapter Pattern / Gateway Pattern (https://refactoring.guru/design-patterns/adapter)
    ajuste:   SÍ conviene → Adapter
    umbral:   llamada HTTP directa en la capa de entrada (controlador, job, comando, ruta, acción, vista o componente) y sin capa HTTP propia en el proyecto (medido: capa de entrada = sí, capa propia = no)
    motivo:   La llamada HTTP externa está incrustada en la capa de entrada y el proyecto no tiene capa HTTP propia: un Adapter/Gateway la aísla del dominio.
    ref:      https://refactoring.guru/es/design-patterns/adapter

[35] [BAJO] public/js/filament/forms/components/select.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 24 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 24)
    motivo:   El condicional evalúa 24 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[36] [BAJO] public/js/filament/schemas/components/tabs.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 11 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 11)
    motivo:   El condicional evalúa 11 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[37] [BAJO] public/js/filament/support/support.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 49 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 49)
    motivo:   El condicional evalúa 49 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[38] [BAJO] public/js/filament/support/support.js:14
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 3 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 3)
    motivo:   El condicional evalúa 3 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[39] [BAJO] public/js/filament/support/support.js:25
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 14 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 14)
    motivo:   El condicional evalúa 14 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[40] [BAJO] public/js/filament/tables/components/columns/select.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 24 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 24)
    motivo:   El condicional evalúa 24 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[41] [BAJO] public/js/filament/tables/tables.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 5 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 5)
    motivo:   El condicional evalúa 5 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[42] [BAJO] public/js/filament/widgets/components/chart.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 193 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 193)
    motivo:   El condicional evalúa 193 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[43] [BAJO] public/js/filament/widgets/components/chart.js:3
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 175 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 175)
    motivo:   El condicional evalúa 175 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[44] [BAJO] public/js/filament/widgets/components/stats-overview/stat/chart.js:1
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'archivo' evalúa 17 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 17)
    motivo:   El condicional evalúa 17 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

7 archivo(s) sin analizar (ver avisos en stderr): este resultado no cubre todo el alcance.
### VERIFICAR fin tarea=final rojo=0 exit=0
```
