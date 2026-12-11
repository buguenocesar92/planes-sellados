# Desviaciones del plan sellado

Plan: `refactoring-guru-arquitecto` (base `051c30c`).
Este archivo registra, como exige la revisión, lo que se implementó distinto de
lo que dice el plan, y por qué. Nada aquí se aplicó "en silencio": el plan
sellado no se editó.

## 1. El motor del extractor: parser determinista, no la herramienta de terceros

**Qué dice el plan** (Tarea 1): "Implementar un extractor automatizado que
utilice `uvx reverse-api-engineer` (en modo `collector` o `agent` headless) con
fallback de parsing estructurado (BeautifulSoup/httpx) hacia
`https://refactoring.guru/es`". Es decir: la herramienta primero, el parsing
como red de seguridad.

**Qué se implementó**: el orden está invertido. El **parser determinista**
(httpx + caché HTML local) es el motor y produce el catálogo;
`reverse-api-engineer` queda como **apoyo opcional** que solo corre con
`--reverse-api`, nunca por defecto, y **nunca se ha ejecutado con éxito en esta
máquina** (la ruta se probó solo hasta el punto de degradar sin romper; el
directorio `~/Dev/api-exports/refactoring-guru/reverse-api/` que dejó una
corrida quedó vacío y se eliminó).

**Por qué**: el catálogo es el insumo de una decisión de arquitectura —el
arquitecto cita su regla de conveniencia en un plan— y tiene que ser
reproducible. Un agente LLM que sintetiza un cliente API desde el tráfico de un
navegador no da esa garantía: su salida depende del modelo, de la cuota y de
que el sitio se haya servido igual. Además `reverse-api-engineer` arrastra
`playwright`/`claude-agent-sdk` y necesita navegador, y su modo `collector`
exige el extra `beautifulsoup4`; en un pipeline de CI eso es una dependencia
pesada para extraer texto de un sitio estático. Con el parser determinista, el
catálogo es byte-idéntico entre corridas (salvo `meta.generado`), se puede
versionar en el repo y sirve de snapshot cuando no hay red: eso es lo que
permite que la suite pase en un clon limpio.

**Qué haría falta para cumplir el plan al pie de la letra**: instalar el
paquete (`uv tool install "reverse-api-engineer[collector]"`), revisarlo por
seguridad (es código de terceros con permisos de navegador y red), decidir si
su salida es estable y comparable con la del parser, y solo entonces volver a
ponerlo como motor principal con el parser como fallback.

**Dónde está escrito también**: en el docstring de
`extract-refactoring-guru.py` (secciones 2 y el modo `--reverse-api`) y en la
ficha de `patron` de la skill, que dice lo mismo.

## 2. La revisión la hicieron subagentes MiniMax, no la cadena de proveedores

**Qué dice el skill**: `claude-arquitecto.sh revisar` consulta la cadena
`claude → claude-api → codex → minimax → copilot`, y lo que aprueban los
respaldos queda **APROBADO-PROVISIONAL** hasta que Claude lo confirme.

**Qué se hizo**: la revisión se hizo con **subagentes MiniMax en local**, sin
mandar el diff a ningún proveedor externo (César lo pidió el 2026-10-27: "usa
minimax con sub agentes"). Es decir: más MiniMax del que la cadena contempla
en su tramo final, y por lo tanto **aprobación provisional**, con la misma
obligación de `confirmar` que aplica a Codex o a MiniMax en la cadena oficial.

Las dos rondas quedaron escritas en `revision-1.md` y en la bitácora
`verificacion.txt`, con los comandos que las sostienen.

## 3. La Tarea 4 vive en otro repo

**Qué dice el plan**: los archivos de la Tarea 4 están bajo
`/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/`.

**Qué se hizo**: igual, porque el plan lo pedía así. Pero la revisión del
arquitecto solo ve el repo donde vive el plan (`scripts`), así que en
`.superpowers/minimax/refactoring-guru-arquitecto/tarea4/` quedan **copias** de
lo instalado y el **diff real** de los commits (`bbdc212`, `34f033a`,
`7fc80a0`), con un README que explica qué es cada cosa. La rama de
`~/.config-claude` contiene solo el delta de esta tarea: el trabajo sin
commitear de otra sesión (la cadena de Copilot) quedó intacto en su working
tree.

## 4. Commit aislado en `~/.config-claude`: git con índice temporal

Para no arrastrar el trabajo ajeno de otra sesión, los commits se construyeron
con `git read-tree` + `git update-index --cacheinfo` sobre un `GIT_INDEX_FILE`
temporal, en vez de `git add`. El resultado: commits que contienen solo el
delta de la Tarea 4, verificado con `git diff feature/minimax-patron-arquitecto`.
