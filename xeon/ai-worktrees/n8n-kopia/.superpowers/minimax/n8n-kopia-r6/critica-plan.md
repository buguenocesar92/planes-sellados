Terminé de revisar el plan contra el código. Comprobé esto y está bien:

- **Referencias del repo:** `compose.yaml:20` (Kopia 0.23.1), `compose.yaml:62` (`KOPIA_SERVER_CONTROL_USERNAME`), `compose.yaml:71-76` (advertencia de Traefik) y `compose.tls.yaml:44-45` (TLS) coinciden con lo que dice el plan.
- **Corrección anterior:** la objeción de la crítica previa (forzar `https://`) ya está incorporada en el nodo `Fuentes` y en su test.
- **Rojo de la Tarea 1:** los 10 tests llaman a `leer()`, así que los 10 fallan por `ENOENT`.
- **Expresiones de `Fuentes`:** `slice(4, indexOf(' }}'))` extrae bien el cuerpo de la URL. Ninguna expresión contiene un `}}` que la cierre antes de tiempo.
- **Escapes:** `\\/` se escribe igual en JS que en JSON, así que copiarlo literal del test al JSON da el mismo valor.
- **Comandos de verificación:** `verificar.sh` corre el comando con `bash -c` en la raíz del repo (`verificar.sh:175`), y el entrecomillado `\"` del chequeo en Python funciona así. Con `--rojo`, el script sale 0 ante cualquier código distinto de 0 (`verificar.sh:181-184`). El plan ya obliga a leer el `exit=1` real en `verificacion.txt`.

No pude comprobar las fuentes de Kopia v0.23.1, los SHA de las acciones de GitHub ni la opción `--base` de los escáneres: no encontré los binarios en `~/.local/bin`. Los tomo como mediciones del arquitecto.

## Objeciones

1. **El test de comportamiento no exige que las condiciones de `Atrasadas` lean el nodo `Config`** (`plan.md:116-121`). El `$` falso (`const config = () => (...)`) ignora el nombre que recibe. El test no fija el texto exacto de los `leftValue`: solo comprueba que el resultado sea el esperado. Por eso la condición c) pasaría el test aunque dijera `$('config')`, `$('Configuración')` o `$('Config ')`. En n8n eso falla en cada ejecución con «Referenced node doesn't exist»: el workflow nunca avisa y solo queda el `errorWorkflow`, si alguien lo asignó. Es un test que pasa con el código roto.
   **Corrección exacta:** en el test del Paso 1, reemplazar la línea 118 por
   `const config = (nombre) => { assert.equal(nombre, 'Config', 'las condiciones leen el nodo Config'); return { first: () => ({ json: { umbral_horas: umbral } }) }; };`
   Lo mismo en la línea 192, para que la evaluación de la URL también valide el nombre:
   `const url = (u) => new Function('$', `return ${cuerpo};`)((nombre) => { assert.equal(nombre, 'Config'); return { first: () => ({ json: { url_kopia: u } }) }; });`
   Con esto el ensayo en seco tiene que volver a dar 10/10.

2. **El README exigirá un certificado que ninguna de las dos opciones del kit entrega, y el plan no lo dice** (`plan.md:354-358` frente a `config/README.md:25-59`). El README de n8n pide que `url_kopia` apunte a la red interna (nunca al dominio público) y que el SAN del certificado sea exactamente ese host. Pero el kit solo documenta dos certificados:
   - la opción A, de una CA pública, emitido para el dominio público;
   - la opción B, autogenerado por Kopia, emitido para `127.0.0.1` (`config/README.md:58`).

   Ninguno incluye el nombre interno del servicio, así que con cualquiera de los dos el nodo `Fuentes` falla por TLS. Quien siga el README queda con un workflow que nunca funciona, y el constructor puede escribir un README que se contradice con `config/README.md`.
   **Corrección exacta:** agregar a `## Requisitos` del Paso 4 una frase literal más:
   «Ni el certificado público del dominio (opción A de `config/README.md`) ni el autogenerado por Kopia para `127.0.0.1` (opción B) sirven tal cual: el certificado tiene que incluir en su SAN el nombre interno del servicio que usa `url_kopia`; sin eso el nodo `Fuentes` falla por TLS.»
   Además, añadirla a la lista que comprueba el revisor (`plan.md:371-373`), junto a las tres frases de los límites.

CRITICA: OBJECIONES
