## Revisión de `scaffold-rls-pivotes-tenant-r3`, ronda 1

Revisé el plan sellado contra `diff.patch`, `log.txt` y `verificacion.txt`. Nada bloquea la aprobación.

**Tarea 1: los where del llamador se agrupan antes del filtro de tenant**
- `AlcanceDeTenantEmitter.php:435-443` reproduce el «Después» del plan.
- Mueve los `wheres` y los `bindings['where']` del llamador a un grupo anidado, con `forNestedWhere()` y `addNestedWhereQuery()`, y después agrega la condición de tenant. Así la consulta queda `(a OR b) AND tenant`.
- Como trabaja sobre `getQuery()`, también cubre `forceDelete`, que no aplica scopes.
- Si `soloDelTenantActual()` se llama dos veces sobre la misma consulta, el resultado sigue siendo correcto: solo agrega un nivel de agrupación más.
- El test, en `PivoteDelMismoTenantTest.php:540-566`, está tal cual el plan.
- La corrida en rojo falla donde debe: en la línea 554 el `update` reapunta la fila de t-a. Con el código, la corrida en verde pasa.

**Tarea 2: el upsert del pivote solo se admite sin columnas que actualizar**
- `upsert()` lanza la excepción si `$update !== []`, así que `null` y cualquier lista se rechazan. El docblock de la clase y el del método coinciden literalmente con el plan.
- Los cambios (a), (b) y (c) del test están aplicados.
- La corrida en rojo falla con `not thrown` con `['articulo_id']`, que es justo el hueco que el plan describe. La corrida en verde tiene 42 casos.

**Tarea 3: valores de prueba de baja entropía y huella en `.gitleaksignore`**
- `CredencialesModeloTest.php` ya no contiene `sintetica`: el control `! grep -q sintetica` dio exit 0.
- `.gitleaksignore` agrega solo la huella de `d34ec432…:154`, con su justificación.
- El test que fija la lista exacta de huellas está actualizado.
- Las tres corridas en rojo fallaron. En verde, `gitleaks dir` dio «no leaks found» y `strix-guard secreto` dio «sin secretos» antes y después del commit.

**Verificación final:** todos los controles dieron `exit=0`. Eso incluye la suite amplia, PHPStan, Pint, los fixtures dorados de veterinaria y academia sin cambios, exactamente 5 archivos tocados, exactamente 3 commits, nada de `phpstan-ignore`, nada de atribución a IA, ningún secreto, red-team con 0 hallazgos y el árbol limpio. Los avisos de Pest son el `file_get_contents(.env)` que el plan ya anticipaba.

**Seguridad y alcance:**
- El cambio cierra dos formas de alcanzar vínculos de otro tenant: un `orWhere` en escrituras en masa y el `DO UPDATE` del upsert sobre la fila que choca.
- No abre ninguna superficie nueva de inyección, SSRF ni secretos.
- Solo se tocaron las 5 rutas que el plan permite. No se tocaron `.gitleaks.toml`, `.githooks/` ni los fixtures.
- Los mensajes de commit son literales del plan.

**Observaciones que no bloquean:**
- El primer comando en rojo de la Tarea 3 se corrió con `env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` añadido, que el plan no traía literal. Igual falló por la aserción esperada (`toContain('d34ec432')`), así que discrimina lo mismo.
- `universal-pattern-detector` marca un hallazgo BAJO de clase grande en `AlcanceDeTenantEmitter.php`. El plan ya decidió que no amerita patrón.

VEREDICTO: APROBADO
