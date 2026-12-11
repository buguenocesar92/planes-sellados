# Plan: hallazgos tratados del 6-dic en Riesgos y DRP (instrumentos-v2)

## Datos de cliente: no

Repo `Graneros-Municipalidad/ciberseguridad-graneros`, rama `feature/hallazgos-6dic` (desde `develop` 77296cf).
Leer completo `instrumentos/REGLAS.md`; manda sobre este plan salvo su línea 12: aquí el constructor sí regenera
los PDF. El constructor no abre `~/Dev/reports/` ni otros repos: este Diagnóstico es su única fuente. Nada de rutas,
nombres de sistemas, de cuentas, de herramientas ni valores de secretos.

## Diagnóstico

El coordinador muni pidió registrar cuatro hallazgos del 6-dic-2026, ya tratados, por categoría:

- **H-1. Volcados de base de datos sin cifrar en el servidor:** respaldos previos a migraciones, volcados manuales y
  archivos comprimidos de respaldo de una aplicación que no tenía clave de archivo. Tratamiento: se cifraron 62
  archivos y se eliminaron de forma segura los originales, con autorización; el registro guarda huella (hash) y
  fecha, sin contenido. En curso: corregir los procesos automáticos que los generaban. Pendiente: un sistema sin
  clave de archivo configurada.
- **H-2. La credencial de la copia de respaldo fuera del servidor tenía más permisos de lectura de los necesarios.**
  Tratamiento: acotada a solo los respaldos en 8 sistemas; los 7 restantes, el 7-dic-2026.
- **H-3. Credencial de acceso a la plataforma de código en texto plano** en archivos de configuración local de
  desarrollo. Tratamiento: revocada, 20 archivos borrados de forma segura y ahora se obtiene del gestor de
  credenciales. Cerrado.
- **H-4. El indicador de «última copia» del respaldo fuera del servidor no se actualizaba desde octubre** por un
  error que no generaba aviso. Tratamiento: corregido. Lección: **un control de respaldo tiene que fallar de forma
  visible**.

Dónde va cada cosa (`instrumentos/5-gestion-riesgos/documento.md`, estado en 77296cf):
- Registro 14.1 (l.186-204) y 14.2 (l.206-224): filas nuevas R-16 y R-17; R-13 (l.202, l.222) y R-15 (l.204,
  l.224) se amplían con H-3 y H-2; sus celdas P, I y nivel no cambian.
- 14.3 (l.226-232): R-16 y R-17 entran en la fila Alto.
- Nueva `### 14.4 Hallazgos tratados (6-dic-2026)` después de 14.3 y antes de `## 15`.
- `instrumentos/4-plan-recuperacion-desastres/documento.md` 13.1 «Lecciones registradas» (l.264): lección de H-4.
- El Procedimiento de Incidentes no lleva casos reales: su registro y bitácora se mantienen fuera del documento
  (l.96, l.270). No se toca.

Extensión: Riesgos tiene 4.702 palabras (13 páginas) y el DRP 4.763 (15). `REGLAS.md:46` fija una extensión
**orientativa** de 6 a 14 páginas; el test tolera 16 páginas y sube el tope de palabras a 5.300 (`wc -w` también
cuenta las barras de las tablas). Presupuesto: 14.4 ≤ 150 palabras de texto; cada celda nueva de 14.2 ≤ 25 palabras.

Detalle explotable: `5-gestion-riesgos/documento.md:180` prohíbe en el registro «detalles técnicos explotables».
En 14.4 no van cifras de sistemas o archivos, nombres ni fechas de cierre de lo que sigue abierto (el test lo
comprueba). Las cifras del Diagnóstico son contexto para el constructor, no texto para el documento.

H-1 y la Ley N° 21.719: los volcados pueden contener datos personales. No consta que se haya evaluado como posible
brecha; el documento lo dice así, con «[verificar]», y el arquitecto lo pregunta al coordinador.

## Nota sobre la crítica del plan

Opus criticó el plan dos veces (Copilot y DeepSeek están vetados en repos municipales) y todas sus objeciones
quedaron incorporadas en el plan y en el test. Se sella con `ARQ_CRITICA_PLAN=0` para no gastar una tercera
ronda en un cambio de texto acotado; la revisión Opus de la entrega lo comprueba contra este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son cambios de texto en dos documentos Markdown.

## Reglas para el constructor

- Español formal de Chile, sin emojis. Solo se editan los archivos que nombra cada tarea.
- Control del documento de Riesgos y DRP: fila `| Versión | 0.2 (borrador) |` (reemplaza la de 0.1) y fila
  nueva después de «Fecha»: `| Historial | 0.1: versión inicial. 0.2: hallazgos tratados del 6-dic-2026. |`.
- PDF: `informe-graneros instrumentos/<d>/documento.md -o instrumentos/<d>/<d>.pdf --linea "Departamento de Informática · Ciberseguridad" --clasificacion "Reservado / confidencial" --fecha 2026-12-06 --version 0.2`
  (Riesgos y DRP son «Reservado / confidencial»).
- Verificar con `bash $S/verificar.sh instrumentos-v2 <N|final> [--rojo] '<comando>'`. Commit por tarea con
  `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin `--no-verify`. Sin push.

## Tarea 1: test actualizado

- `scripts/verificar-instrumentos.sh` pasa a ser copia byte a byte de `.superpowers/minimax/instrumentos-v2/aceptacion.sh`.
- `bash $S/verificar.sh instrumentos-v2 1 'cmp scripts/verificar-instrumentos.sh .superpowers/minimax/instrumentos-v2/aceptacion.sh'`
- `bash $S/verificar.sh instrumentos-v2 1 --rojo 'bash scripts/verificar-instrumentos.sh'` (rojo esperado).

## Tarea 2: Riesgos

`instrumentos/5-gestion-riesgos/documento.md`:
- 14.1, filas nuevas (las columnas son las de la tabla; el nombre corto contiene la palabra indicada):
  - `| R-16 | Volcados de base de datos sin cifrar en el servidor | Copias de respaldo y bases de datos | Jefatura del Departamento de Informática | 3 | 4 | 12 Alto |`
  - `| R-17 | Controles de respaldo que fallan en silencio | Copias de respaldo | Jefatura del Departamento de Informática | 3 | 4 | 12 Alto |`
- 14.2, celdas literales (descripción con la fórmula de la sección 4, ≤ 25 palabras):
  - R-16: Descripción «Debido a respaldos y volcados generados sin cifrar, una persona con acceso al servidor puede
    leer bases de datos con datos personales.»; Controles «Cifrado de los archivos existentes (en curso)»; Opción
    «Reducir»; Residual «4 Bajo».
  - R-17: Descripción «Debido a controles de respaldo que no avisan cuando fallan, la Municipalidad puede creer que
    tiene copias vigentes que no existen.»; Controles «Indicador de última copia corregido»; Opción «Reducir»;
    Residual «6 Medio».
  Tratamientos:
  R-16: todo volcado o archivo de respaldo se genera cifrado; los procesos automáticos no dejan copias sin cifrar;
  revisión periódica de archivos sin cifrar en los servidores. R-17: todo control de respaldo avisa cuando falla o
  cuando su indicador no se actualiza en el plazo esperado; revisión de que los avisos llegan.
- R-13: en 14.1 el nombre pasa a «Credenciales en texto plano en una planilla compartida y en configuración
  local» (celdas `| 3 | 4 | 12 Alto |` sin cambio); en 14.2 se agrega el caso H-3 (credencial de la plataforma de
  código en archivos de configuración local, revocada y trasladada al gestor de credenciales). R-15: 14.1 no cambia;
  en 14.2 se agrega que la credencial tenía más lectura de la necesaria y se está acotando a solo los respaldos (H-2).
- Toda mención «R-11 a R-15» (aviso de §14, l.184, y Decisiones pendientes, l.259) pasa a «R-11 a R-17».
- Párrafo de 14.3 (l.235): una frase que diga que siguen R-16 y R-17, ambos de respaldos y ya en tratamiento.
- 14.3: fila Alto exacta `| Alto (10 a 15) | R-01, R-02, R-04, R-06, R-10, R-11, R-13, R-16, R-17 |`.
- `### 14.4 Hallazgos tratados (6-dic-2026)`: una frase de introducción (hallazgos identificados por el
  Departamento de Informática y ya tratados; se registran para seguimiento del Comité) y una tabla con columnas
  `| ID | Hallazgo | Riesgo | Tratamiento aplicado | Estado | Pendiente |` y exactamente cuatro filas `H-1` a
  `H-4` con el contenido del Diagnóstico (H-1 → R-16; H-2 → R-15; H-3 → R-13; H-4 → R-17). Estados: H-1 «En
  curso», H-2 «En curso», H-3 «Cerrado», H-4 «Cerrado». Pendiente: H-1 «Completar el cifrado en los sistemas
  restantes y corregir los procesos automáticos»; H-2 «Completar la restricción en los sistemas restantes»; H-3 y
  H-4 «Ninguno». La Pendiente de H-1 es exactamente: «Completar el cifrado en los sistemas restantes, corregir los procesos
  automáticos y evaluar la exposición como posible brecha de datos personales según el Procedimiento de Gestión y
  Notificación de Incidentes de Ciberseguridad [verificar]». Decisiones pendientes de Riesgos, punto nuevo al final:
  «Evaluar si los volcados sin cifrar (H-1) constituyen una brecha de datos personales que deba notificarse
  conforme a la Ley N° 21.719, considerando su entrada en vigencia [verificar].» En H-4, la columna Tratamiento incluye la lección literal
  «un control de respaldo tiene que fallar de forma visible».
- PDF regenerado (≤ 16 páginas).

Verificación: `bash $S/verificar.sh instrumentos-v2 2 'out=$(bash scripts/verificar-instrumentos.sh 2>&1); echo "$out"; grep -q "^RESULTADO:" <<<"$out" && ! grep -qE "^FALLA: 5-gestion" <<<"$out"'`

## Tarea 3: DRP

`instrumentos/4-plan-recuperacion-desastres/documento.md`, 13.1 «Lecciones registradas»: una lección nueva con
el caso H-4 (indicador de última copia sin actualizarse durante semanas por un error que no avisaba) y la regla:
«un control de respaldo tiene que fallar de forma visible: si no puede comprobar la copia, avisa». Remitir a R-17.
PDF regenerado (≤ 16 páginas).

Verificación: `bash $S/verificar.sh instrumentos-v2 3 'out=$(bash scripts/verificar-instrumentos.sh 2>&1); echo "$out"; grep -q "^RESULTADO:" <<<"$out" && ! grep -qE "^FALLA: 4-plan" <<<"$out"'`

## Tarea 4: verificación final y estado

- `instrumentos/ESTADO.md`: palabras (`wc -w`, formato chileno, p. ej. 4.830) y páginas (`pdfinfo <pdf> | awk
  '/^Pages:/{print $2}'`) de Riesgos y DRP actualizadas, y la línea del comando de PDF indica `--version 0.2` para
  esos dos. Verificación:
  `bash $S/verificar.sh instrumentos-v2 4 'for x in 4:4-plan-recuperacion-desastres 5:5-gestion-riesgos; do n=${x%%:*}; d=${x#*:}; w=$(wc -w <instrumentos/$d/documento.md | sed -E "s/([0-9])([0-9]{3})$/\1.\2/"); p=$(pdfinfo instrumentos/$d/$d.pdf | awk "/^Pages:/{print \$2}"); grep -qE "^\| $n \|.*\| $w \| $p \|" instrumentos/ESTADO.md || { echo "ESTADO.md fila $n sin $w / $p"; exit 1; }; done; grep -qF -- "--version 0.1 (0.2 para DRP y Riesgos)" instrumentos/ESTADO.md'`
  En la línea 8 de `ESTADO.md`, después de `--version 0.1`, agregar literal « (0.2 para DRP y Riesgos)».
- `bash $S/verificar.sh instrumentos-v2 final 'bash scripts/verificar-instrumentos.sh'` → `RESULTADO: OK (6 instrumentos)`.
- `bash $S/verificar.sh instrumentos-v2 final 'red-team-fuzzer .'` y `bash $S/verificar.sh instrumentos-v2 final 'universal-pattern-detector --with-semgrep .'`.

## Fuera de alcance

- El Procedimiento de Incidentes y los otros cuatro instrumentos.
- Corregir los hallazgos en los sistemas (ya los trató el coordinador).
- Push y PR (los hace el arquitecto).

PLAN_LISTO
