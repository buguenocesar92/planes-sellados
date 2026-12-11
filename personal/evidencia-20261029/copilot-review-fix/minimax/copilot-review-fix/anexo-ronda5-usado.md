# Anexo del coordinador (ronda de continuación)

El constructor anterior se cortó a mitad de la Tarea 5. Ya están commiteados los puntos 1 a 4
(92f8529, c011701, c9ad774, 93ef85c): NO los rehagas.

Falta el **punto 5**. En el working tree hay trabajo sin commitear que lo empieza:
- 6 tests de contrato al final de `tests/copilot-review.bats`;
- en `copilot-review`, el escape de `\n`/`\r` en los nombres de `OMITIDOS`.

Instrucciones:
1. Revisa ese trabajo y córrelo. Los tests que fallen por un hueco real en `copilot-review` se corrigen con el cambio
   mínimo. Ningún test se debilita para que pase.
2. Commitea con `git commit --only -- copilot-review tests/copilot-review.bats`.
3. Haz la verificación final del plan: `bats tests/copilot-review.bats tests/copilot-worker.bats` con 0 `not ok`, y
   `bash -n copilot-review`. Registra todo con `tee -a` en `verificacion.txt`.
4. No lances la suite en segundo plano: córrela en primer plano y espera el resultado. El corte anterior ocurrió porque
   quedó en segundo plano.
