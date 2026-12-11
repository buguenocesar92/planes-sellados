cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:09:45-03:00 contexto: git archive HEAD c81c193 + .superpowers/minimax/crypto-shredding/plan.md
---
- **[FONDO] `plan.md:301-303, 601-604`** — Si el resolutor devuelve `null`, `POR_TENANT` cifra en v1 sin avisar; además, el binding por omisión devuelve `null`. Una integración sin resolver el tenant puede pasar datos destinados al borrado por tenant a la clave global, y `recifrar` puede terminar con código 0 mientras los cuenta como `sin_tenant`. **Corrección:** para columnas `POR_TENANT`, hacer que la ausencia de tenant falle por omisión; permitir v1 solo mediante una optativa explícita para modelos realmente sin tenant. Añadir una prueba de integración sin binding que exija error y ningún v1.

- **[FONDO] `plan.md:350-352, 897-899`** — R8 deja una vía para escribir después de destruir: al asignar `dato` antes de `tenant`, el cast cifra en v1; al asignar luego el tenant destruido, el dato puede guardarse y seguir legible con `APP_KEY`. Eso contradice R3; `recifrar` lo clasifica como `sin_proteger`, no lo borra. **Corrección:** comprobar el tenant definitivo al persistir (o diferir el cifrado hasta entonces) y rechazar la escritura si está destruido. Añadir una prueba que use ese orden de asignación tras destruir y exija que no se guarde ningún v1 legible.

- **[FONDO] `plan.md:245-249, 568-571`** — La prueba de `ClaveDeTenant` no cubre `var_export($clave, true)`. `__debugInfo()` protege `print_r` y `var_dump`, pero no `var_export`, que puede incluir la propiedad privada con la DEK en el resultado. **Corrección:** no mantener la DEK en claro como estado exportable del objeto y añadir una prueba que verifique que `var_export` no la revela.

- **[FONDO] `plan.md:389-410, 740-742`** — `--referencia` acepta texto libre y se copia literalmente a la bitácora; la instrucción documental de no incluir tenant ni PII no impide que el operador pase, por ejemplo, el tenant como referencia. Así la bitácora puede revelar el identificador que R4 prohíbe. **Corrección:** aceptar solo identificadores de referencia opacos con formato restringido, rechazar explícitamente el tenant y probar ambos casos; no persistir texto libre.

CRITICA: OBJECIONES
--- rc=0
