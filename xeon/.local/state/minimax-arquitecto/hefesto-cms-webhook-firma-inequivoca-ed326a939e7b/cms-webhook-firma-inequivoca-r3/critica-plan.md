Revisé el plan contra `.githooks/pre-commit`, `CHANGELOG.md` en `b198c814` y la lista de los 17 archivos de r2 que trae el propio plan. Hay dos pasos que fallan aunque todo salga bien, y los dos terminan en un `bloqueo.md` que no corresponde.

1. **Paso 3b, `git diff --name-only` tiene que salir vacío, pero nunca lo hará (plan.md:72).** En el paso 3 el script de Python reescribe `CHANGELOG.md`, pero el archivo no se agrega hasta el paso 4 (plan.md:75). Durante el 3b el índice sigue teniendo `CHANGELOG.md` como no resuelto (con sus versiones de base, de un lado y del otro). Un archivo así siempre aparece en `git diff --name-only`, así que la comprobación imprime `CHANGELOG.md` y el constructor se detiene con `bloqueo.md`.
   **Corrección:** mover `git -C $W add -- CHANGELOG.md` al final del paso 3, antes del 3b, y dejar en el paso 4 solo el `commit`. Alternativa: acotar la comprobación a `git -C $W diff --name-only -- . ':(exclude)CHANGELOG.md'`.

2. **Paso 4, la comprobación posterior al commit falla siempre (plan.md:80).** La lista de archivos sale de `git diff --name-only b198c814 1b1f1fea -- "*.php"`. Ese diff junta los cambios de los dos lados, así que además del código de develop incluye los 6 `.php` de r2:
   - `app/Services/HeadlessApi/CloudflareGitRebuilder.php`
   - `app/Services/HeadlessApi/CmsWebhookSignature.php`
   - `config/headless.php`
   - `packages/hefesto-php/tests/Vectores.php`
   - `tests/Feature/HeadlessRebuildWebhookTest.php`
   - `tests/Generador/Contrato/FirmaVectoresTest.php`

   Están en la lista del verde de plan.md:105. En esos 6 archivos `HEAD` tiene la versión de r2 y `1b1f1fea` no, así que `git diff --quiet 1b1f1fea HEAD -- …` sale con 1 y se dispara un bloqueo falso. El «20 `.php`» del diagnóstico (plan.md:21-22) también los cuenta. Con esa medición mal hecha no queda claro si el hook re-agrega archivos de develop o de r2.
   **Corrección:** calcular la lista desde la base común, para que entre solo lo que trajo develop:
   `'git diff --quiet 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD -- $(git diff --name-only "$(git merge-base b198c81459d402596538bd03923a7ad6361f7ea4 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230)" 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 -- "*.php")'`
   Antes de eso, un paso previo que compruebe que esa lista no está vacía: sin rutas, `git diff --quiet A B --` compara el árbol entero y vuelve a fallar. Hay que corregir también el conteo y la descripción de plan.md:21-22.

3. **(Menor) `carga-segura` en el paso 3b (plan.md:70) no tiene límite de espera.** Según experiencia previa con este flujo (está anotada), su espera por memoria del slice puede no abrirse en horas, y el plan no dice qué hacer en ese caso.
   **Corrección:** fijar un tope (por ejemplo `timeout 1800 env -C $W ~/bin/carga-segura …`). Si se vence: `bloqueo.md` y parar, sin `merge --abort`, como en los otros cortes del paso.

Sin problemas en lo demás:
- El bloque de `CHANGELOG.md` es el correcto: líneas 8-12 de `b198c814`, que en Python son `[7:12]`, empiezan con `### Firma v2…`, y la línea anterior a `### Corregido: la auditoría…` está en blanco.
- La comprobación de Pint del 3b mira los mismos archivos que el hook: `git diff --cached` contra `HEAD`, que solo trae lo de develop.
- Los verdes de plan.md:103-107 están bien armados.

CRITICA: OBJECIONES
