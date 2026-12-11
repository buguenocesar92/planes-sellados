cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:27:12-03:00 contexto: git archive HEAD 89a8375 + .superpowers/minimax/mfa-oss-fase1/plan.md
---
En este checkout todavía no hay implementación; el propio plan registra que solo existen documentos (`.superpowers/minimax/mfa-oss-fase1/plan.md:54-55`). Sí hay fallos verificables en los pasos y criterios propuestos:

1. **[FONDO]** El test de códigos mal formados incluye `050471`, pero con `RFC_KEY` y el instante `1111111111` ese es precisamente el TOTP válido de seis dígitos: el plan espera `null` en la línea 371, mientras usa ese instante y clave para el vector de ocho dígitos `14050471` en las líneas 340-341. **Corrección:** quitar `050471` de los casos mal formados y añadirlo como caso válido que `match()` acepta para ese paso.

2. **[FONDO]** El ejecutor debe usar `verificar.sh` bajo `/home/cesar/.claude/skills/...` (`plan.md:84`), aunque la regla de sala limpia permite solo una ruta externa distinta (`plan.md:34-37`). **Corrección:** incluir explícitamente ese verificador como excepción limitada a su ejecución y documentar sus accesos, o sustituirlo por un verificador ubicado en una ruta permitida.

3. **[FONDO]** La interfaz del chequeador es contradictoria: `CLEANROOM.md:75-87` documenta un solo argumento —el export del paquete original—, pero el plan manda pasar dos (`plan.md:43` y `528`). Tal como está documentado, los comandos del plan no corresponden a la interfaz y la verificación remota puede fallar o revisar el directorio equivocado. **Corrección:** fijar una única firma y ordenar los argumentos en el plan y la documentación; para el flujo descrito en `CLEANROOM.md`, pasar solo el directorio exportado desde la raíz del repo.

4. **[FONDO]** Los tests no comprueban el autodescubrimiento Laravel que dicen aceptar: `TestCase` registra manualmente el provider (`plan.md:157-159`), y el primer test solo comprueba que ya esté registrado (`:170-172`). **Corrección:** probar el arranque a partir de los metadatos Composer sin registrar manualmente el provider; conservar el test de `extra.laravel.providers` como comprobación separada.

5. **[FONDO]** La aceptación de `Crockford::random()` no verifica el requisito de CSPRNG: comprobar longitud, alfabeto y que aparezcan los 32 símbolos (`plan.md:493-497`) también lo supera una secuencia determinista. Además, exigir que aparezcan todos los símbolos introduce una condición probabilística. **Corrección:** retirar esa exigencia probabilística y añadir un criterio comprobable de que cada símbolo se obtiene mediante `random_int(0, 31)` —por revisión explícita o una prueba con una fuente inyectable—.

6. **[FONDO]** El contrato Base32 prohíbe `=` en medio, pero no define relleno final válido ni bits de relleno canónicos; los tests solo cubren unos pocos caracteres y longitudes (`plan.md:423-459`). Un decodificador que acepte, por ejemplo, `MY=====` o `MZ======` aún podría pasar esa suite pese a no respetar la codificación canónica RFC 4648. **Corrección:** exigir longitudes y cantidades de `=` válidas, bits sobrantes en cero, y tests que rechacen ambos ejemplos además de cubrir sus formas válidas.

CRITICA: OBJECIONES
--- rc=0
