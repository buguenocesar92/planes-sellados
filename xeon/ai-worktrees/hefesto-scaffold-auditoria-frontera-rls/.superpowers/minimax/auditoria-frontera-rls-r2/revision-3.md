## Revisión ronda 3: `auditoria-frontera-rls-r2`

Esta ronda no trajo commits nuevos: `diff-incremental.patch` está vacío, el HEAD sigue en `daf0ea23` y `status.txt` no muestra cambios. Solo cambió la evidencia remota, y con eso queda resuelto el ítem 1 de la revisión anterior. El ítem 2 sigue abierto.

**Ítem 1 de la revisión 2, resuelto.** `verificacion.txt:262-278` registra `ci-github.sh` sobre `daf0ea2`: 14 checks, 14 verdes, salida 0.
- Pasaron «Pint + Pest» y «Proyecto generado (postgres, stan + test)». Como `FronteraVpnDelBackofficeTest` recorre todas las rutas, ninguna de las que trajo develop en el merge quedó sin frontera.
- El registro escribe la ruta expandida de la skill en vez de `$S`. El comando es el mismo, así que no lo cuento como defecto.
- Los conteos del log de Pest (9 pasados en `FronteraVpnDelBackofficeTest`; 4 pasados y 0 omitidos en `RlsDelMvpSupabaseTest`) el plan los deja anotados en el informe del orquestador (`plan.md:670,1163-1164`), no en `verificacion.txt`. No bloquean esta revisión.

**Lo que ya estaba bien sigue igual.** No hubo commits nuevos, así que T1, T2 y T3 están como los aprobó la revisión 1 y no aparece nada fuera de alcance. No veo secretos ni atribución a IA.

**CAMBIOS**

1. **[REPETIDO] El CHANGELOG quedó desactualizado con el merge** (`CHANGELOG.md:31-33`).
   - **Qué está mal:** sigue diciendo «En el PR solo lo vigila el candado de texto `ConsolaDetrasDeLaVpnTest`; el test funcional corre en `generador.yml` tras el push a develop». Eso ya no es cierto.
   - **Por qué:** en la rama, `.github/workflows/generador.yml:184-208` genera con `FRONTEND=inertia-react` también en `pull_request`. Además, `:260-287` instala el proyecto, prepara el entorno y lo prueba completo en PR para `matrix.db == 'postgres'`. Ese job salió `success` sobre `daf0ea2` (`verificacion.txt:272`).
   - **Corrección esperada:**
     - En `CHANGELOG.md:31-33`, reemplazar desde «En el PR solo lo vigila…» hasta «…antes de cualquier release.» por: «El test funcional corre también en el PR, en el job "Proyecto generado (postgres)" de `generador.yml`; en el PR lo vigila además el candado de texto `ConsolaDetrasDeLaVpnTest`.»
     - Commit con `git commit --only -- CHANGELOG.md`, mensaje en español y sin atribución a IA.
     - El orquestador anota en el informe y en la PR #191 que, en el log del paso de Pest del proyecto generado (job postgres, run `48659047583`), constan `ConsolaSoloPorVpnTest` y `FronteraVpnDelBackofficeTest` en verde. Con eso pasan de PENDIENTE a cumplidos los dos puntos de `plan.md:1196-1202`.
     - Si ese log no los muestra (por ejemplo, si salen omitidos), el texto del CHANGELOG se deja como está y el pendiente se anota en el informe y en la PR, como indicaba la revisión 2.
     - En los dos casos, empujar y volver a registrar `bash $S/verificar.sh auditoria-frontera-rls-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'` sobre el HEAD nuevo, con salida 0.

**Pendiente que no bloquea:** es zona sensible, así que la aprobación final necesita la confirmación de otra casa.

VEREDICTO: CAMBIOS
