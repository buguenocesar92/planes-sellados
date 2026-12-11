# Desviaciones de verificación (v6-ci-nucleo)

## 6 tests omitidos en el contenedor (334 passed + 6 skipped en vez de 340)
Imagen hefesto-php-runtime:local, sin git ni npm. Motivos literales de la salida -v:
- it genera un proyecto con la consola Inertia + React y los locks sincronizados → npm no está en el PATH de este entorno: la generación con la consola necesita npm, node y composer reales para sincronizar los locks.
- it add aplica el opcional, lo verifica y lo anota en la meta → add exige git
- it si add falla a medias dice cómo volver atrás con git → add exige git
- it add se niega con el árbol git sucio → add exige git
- it add sin git en el proyecto termina con 1 sin tocar nada → add exige git
- it con git en el origen registra commit y rama reales → sin git en este entorno (dentro del contenedor no hay)
Con el PHP del host (git y npm presentes, APP_KEY temporal; sin ella fallan 2 tests de HigieneDeDespliegueTest por entorno, no por código): 340 passed, 0 omitidos (1888 aserciones). Registrado en verificacion.txt.

## universal-pattern-detector con --base: 0 archivos analizados
Salida literal: "Alcance:  diff contra 07c9e94fa1ca · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml / Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO".
Extensiones del diff (git diff --name-only 07c9e94 HEAD): .yaml (1), .yml (9), .md (1), .php (1), .sh (2).
El detector no analiza esas extensiones (solo olores de código de otros lenguajes); red-team-fuzzer sí: 14 archivos analizados, 0 ALTO, 0 MEDIO.
