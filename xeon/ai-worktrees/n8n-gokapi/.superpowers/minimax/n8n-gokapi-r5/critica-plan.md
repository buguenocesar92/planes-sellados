Leí el plan entero y lo contrasté con `.github/workflows/ci.yml`, `compose.yaml` y `docs/cifrado-y-limites.md`. Las citas son correctas:

- `compose.yaml:4` fija la versión v2.2.4.
- `compose.yaml:20` fija `TZ: America/Santiago`.
- `compose.yaml:31` trae `GOKAPI_DISABLE_API_MENU`.
- `docs/cifrado-y-limites.md:14` dice que la API está oculta a los no administradores.
- `ci.yml:16-19` es el bloque del checkout, `:21` es `setup-python` y `:101` es gitleaks.

Comprobé a mano que el test de CI acepta la inserción indicada: la sangría de 6 en las líneas `- `, `with:` en `setup+1` y `node-version` dentro del `with`. También confirmé que el cuerpo del correo pasa la lista blanca y que el escape `\\n` coincide con el chequeo `KIT_OK`. Encontré estas objeciones:

1. **`KIT_OK` exige un parámetro que la Tarea 2 no menciona (plan.md:487-490 frente a :606).** El chequeo pide que `Listar archivos.parameters` sea exactamente `{method, url, authentication, genericAuthType, options: {}}`. El paso 3 solo lista `method`, la URL, `authentication` y `genericAuthType`, y dice «sin `sendHeaders` ni `sendQuery`». Un implementador que siga el texto al pie de la letra no pone `options` y `KIT_OK` falla. Además, el plan prohíbe improvisar y manda escribir `bloqueo.md` y parar (:520-521).
   **Corrección:** en el paso 3, escribir el objeto literal `"parameters": {"method": "GET", "url": "={{ $('Config').first().json.url_base }}/api/files/list", "authentication": "genericCredentialType", "genericAuthType": "httpHeaderAuth", "options": {}}` y la frase «ninguna otra clave».

2. **La Tarea 3 exige una frase literal, pero su comando no la comprueba (plan.md:645-648 frente a :654).** El grep `grep -q "4 caracteres"` también lo cumple la prosa del punto anterior («el correo lleva solo 4 caracteres del `Id`», :628-629). Si el README omite la frase de seguridad, el comando pasa igual.
   **Corrección:** reemplazar ese grep por `grep -qF "la referencia muestra 4 caracteres del \`Id\`; no reduzca la longitud de los ids de Gokapi por debajo del valor por defecto ni reenvíe estos correos fuera del equipo administrador" n8n/README.md`. Hay que cuidar las comillas invertidas dentro de `bash -c`. Si se complica, usar `grep -qF "no reduzca la longitud de los ids de Gokapi"` junto con `grep -qF "fuera del equipo administrador"`.

3. **Varios requisitos del README de la Tarea 3 no se verifican (plan.md:620-642 frente a :654).** Ningún comando comprueba estos puntos:
   - la Header Auth con `Name` = `apikey`;
   - el permiso `LIST`;
   - el caso de respuesta `null`;
   - cómo cambiar la hora y la zona (`America/Santiago`);
   - que «nada por caducar» no se distingue de «no corrió»;
   - el cambio respecto de la descripción original (nunca el nombre).

   El implementador puede omitirlos y la tarea queda en verde.
   **Corrección:** añadir al comando de la Tarea 3 `grep -q apikey`, `grep -qw LIST`, `grep -q null`, `grep -q America/Santiago` y `grep -q triggerAtHour`, o el texto que se fije. También una frase literal obligatoria para el caso sin correo, por ejemplo «no distingue nada por caducar de no corrió», con su `grep -qF`.

4. **Los escáneres de cierre no tienen alcance definido (plan.md:663-664).** `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` revisan todo el repo: `scripts/`, `ops/`, `compose.yaml`. Si encuentran algo que ya existía, salen con 1, y la regla general dice «se corrige». Eso empujaría al implementador a tocar archivos que el plan declara fuera de alcance (:679-680).
   **Corrección:** añadir «Un hallazgo fuera de `n8n/` y `.github/workflows/ci.yml` no se corrige: se anota en `bloqueo.md` con archivo:línea y se sigue. Solo se corrigen los hallazgos dentro de esas rutas». Mejor aún, si los escáneres aceptan rutas, ejecutarlos solo sobre `n8n` y sobre `.github/workflows/ci.yml`.

5. **Las rutas de cada commit no están fijadas (plan.md:101-102).** Las reglas dan el formato `commit --only -- <rutas>`, pero ninguna tarea dice qué rutas lleva. El check de la Tarea 4 (`git status --porcelain … -- n8n .github` vacío) detecta lo que quedó sin commitear, pero no lo que entró en otro commit. Tampoco detecta que se haya commiteado algo de `.superpowers/` o de otra parte del repo.
   **Corrección:** fijar las rutas por tarea:
   - Tarea 1: `n8n/kit.json n8n/test/workflows.test.mjs`
   - Tarea 2: `n8n/workflows/archivo-por-caducar.json n8n/README.md .github/workflows/ci.yml`
   - Tarea 3: `n8n/README.md`

   Y agregar al cierre: `bash -c "test -z \"$(git diff --name-only f45fc2e..HEAD | grep -vE '^(n8n/|\.github/workflows/ci\.yml$|\.superpowers/)')\""`.

CRITICA: OBJECIONES
