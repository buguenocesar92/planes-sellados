VEREDICTO: CAMBIOS

# Crítica del plan `auditoria-anonimizar` (hefesto-probanza, base f23a341)

Hecha localmente, sin enviar nada a servicios externos. No se copia aquí ningún dato del cliente: solo archivo:línea.

Verificación del inventario: decodifiqué en local los patrones del test y corrí `git grep -n -i -I` mostrando solo
`archivo:línea`. Los patrones de nombre y ciudad aparecen exactamente en `README.md:404`, `docs/LIMITES.md:310`,
`tests/config.test.mjs:200` y `tests/mesa.test.mjs:45` (grupo A). La palabra del grupo B aparece en exactamente las 31
líneas que lista el plan. Busqué formas derivadas del dominio y no hay ninguna versionada: la etiqueta sin TLD solo en
esas cuatro líneas, sin base64, hex, invertido ni URL-codificado. Tampoco hay binarios en `git ls-files`, así que `-I` no
oculta nada. El nombre del test en `tests/mesa.test.mjs:290` coincide con el `sed` de la verificación final.

## BLOQUEANTE

### B1. El test de anonimato deja en el repositorio el nombre y la ciudad del cliente, codificados en base64
- Dónde: Tarea 1, contenido del test (plan:163-173, en particular `IDENTIDAD` en plan:165), y la regla de
  confidencialidad (plan:21-22).
- Qué falla: base64 no anonimiza, solo cambia la codificación. Cualquiera con acceso al repo recupera nombre y ciudad
  con `base64 -d`, y el comentario del propio test explica que esos patrones son los del cliente. Es exactamente la
  «forma derivada / codificación» que la tarea tiene que sacar del árbol. Además contradice plan:21, «no se escriben en
  texto legible»: base64 es legible para cualquier herramienta. `DETALLE` e `INFORME` (plan:170-173) dejan igual, en
  base64, la cita del manual, cifras e ids reales.
- Escenario: el PR se fusiona. El árbol de `main` ya no nombra al cliente en claro, pero `tests/anonimato.test.mjs` lo
  trae decodificable, para siempre y en todos los clones futuros. Eso pesa más que la historia: la historia es una
  decisión expresa de César, y este archivo sería contenido nuevo.
- Corrección, a elegir:
  - (a) Guardar en el test solo digests SHA-256 de los tokens normalizados (minúsculas, sin `[ ._-]`) y comparar contra
    ventanas de 1 a 3 tokens normalizados de cada línea de `git grep -n -I ''`. Un digest de un nombre corto se puede
    atacar con diccionario, pero no se lee a simple vista. Documentarlo así.
  - (b) Dejar la lista de patrones fuera del árbol, en un archivo no versionado del dueño, y que el test FALLE (no
    salte) si falta cuando corre en CI.

  Para las cifras e ids de `DETALLE`/`INFORME` vale lo mismo, o basta con buscar los textos de reemplazo.

## MENOR

- M1. El dominio de reemplazo `colegio.example` (tabla de plan:109) conserva el sector del cliente y obliga a la
  excepción `PERMITIDO` (plan:167), que debilita el detector de la palabra del grupo B. Usar `organizacion.example` o
  `example.org` y quitar `PERMITIDO`.
- M2. La Tarea 1 solo tiene entrada `--rojo` (plan:252). La compuerta del arquitecto marca «Tarea N sin verificación en
  verde» cuando falta una entrada en verde con su número. Agregar
  `bash $S/verificar.sh auditoria-anonimizar 1 "node --test --test-name-pattern='la búsqueda mira algo|ningún nombre de archivo' tests/anonimato.test.mjs"`,
  que pasa en la base.
- M3. Los patrones de identidad solo reconocen el nombre con su prefijo y separadores. La palabra principal sola, una
  traducción o las iniciales no los activarían. Hoy no queda ninguna de esas formas (las busqué: ninguna aparición
  fuera del grupo A), pero la regresión queda estrecha. Al rehacer B1, agregar el token principal suelto como patrón
  (como digest).
- M4. «Verde vacío»: la guarda (plan:224-228) comprueba que git funciona y que hay más de 20 archivos, y `buscar()`
  falla con un código de salida distinto de 0 y de 1, así que un grep roto no da verde. Lo que no comprueba es que cada
  patrón de identidad sea capaz de encontrar algo. El rojo de la Tarea 1 lo demuestra una sola vez. Con B1 en digests,
  agregar un caso que compruebe que la normalización y el digest reconocen un token conocido NO sensible (por ejemplo,
  el digest de `probanza` contra `README.md`). Así un cambio en la normalización no deja todo en verde.

## NOTA

- N1. Decisión del dueño 2 (plan:380-382): si el prefijo `SP-` y `spaudit` vienen de las iniciales del cliente, son
  justamente una «forma derivada del nombre» y siguen en `mesa/fixtures/entidad-ejemplo/informe-conformidad.json` (11
  apariciones), `docs/LIMITES.md`, `mesa/historia.mjs`, `mesa/correspondencias.mjs` y `tests/mesa.test.mjs`. El plan
  lo deja para otro PR por contrato público, lo que es razonable, pero César debería decidirlo antes de compartir el
  repo con alguien fuera de la empresa.
- N2. Ley 21.719 (plan:366-374): hasta donde sé, la ley rige 24 meses después de su publicación (diciembre de 2024), es
  decir, desde alrededor del 1-dic-2026, y no desde el 15-oct-2027 que da el plan. No lo verifiqué en una fuente en
  esta crítica. No cambia nada del plan, porque no se agrega texto sobre la ley, pero conviene que César confirme la
  fecha antes de usarla como regla en otros textos.
- N3. `tap-base.txt` y `fallos-*.txt` quedan en `.superpowers/` y pueden llevar nombres de test con texto del grupo B.
  Que nunca se commiteen (los commits usan `--only`, bien).
- N4. Reglas del flujo: 3 tareas, `## Fuera de alcance`, `PLAN_LISTO`, revisión solo con Claude y sin crítica externa:
  correctos para un árbol con datos de un cliente.
