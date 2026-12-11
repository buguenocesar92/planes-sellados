## Crítica del plan `asterisk-endurecido-r3`

**Lo comprobado contra el código, sin objeción:**
- Las rutas y líneas del diagnóstico coinciden con el árbol: `humo.sh:169-182` y `:225`, `infra.bats:23,93-94,361`, `webrtc.bats:126-127`, `certificado-lab.sh:7,19-20` y `softphone/app.js:13,16`.
- El camino de certificados de CI funciona. `clave-anexo-web.py:25` toma `LAB_CERT_MONTADO` y lo escribe como `TLS_CERT_DIR`, que es la variable que monta `docker-compose.asterisk.yml:50`.
- La compose usa `${ASTERISK_IMAGEN}` (`:9`), así que el `-t` del build y el `up --build` apuntan a la misma imagen.
- `.superpowers/` está ignorado (`.gitignore:45`). El regex escapado que contiene el plan no hace fallar `p-ip`.
- `docs/CI-RUNNERS-XEON.md` no contiene el id de la tailnet.

No pude ejecutar `git grep` ni `git show`: el subagente no tenía shell y el hook bloquea los globs dentro de `infra/asterisk/`. Por eso no confirmé que no haya apariciones fuera de `infra/asterisk/` ni leí los commits de referencia del r2.

### Objeciones

1. **Hay una regla sin tarea sobre el Dockerfile, y eso es ambiguo.** «Reglas para el constructor» dice que los cambios al Dockerfile o a `build/` van en commits separados, pero ninguna tarea los modifica. Un implementador literal puede leerlo como permiso para tocar el Dockerfile.
   **Corrección:** reemplazar esa línea por «`infra/asterisk/Dockerfile` y `infra/asterisk/build/` no se tocan en este plan; si una comprobación parece exigirlo, detenerse y anotarlo en `bloqueo.md`».

2. **La comprobación «sin `cdr_*` ni `cel_*`» puede fallar en Actions sin que el constructor pueda verlo.** `Dockerfile:158-162` deshabilita los cdr/cel uno por uno y la lista no incluye `cdr_syslog`. Si menuselect lo compila por omisión, la comprobación `! … grep -qE "^(cdr|cel)_"` falla después del push. El humo actual (`humo.sh:160`) solo exige que no estén *corriendo*, que es un criterio distinto. Lo marco como plausible: no pude confirmarlo sin un build.
   **Corrección:** antes de sellar, que el arquitecto confirme con el log del build del slug anterior que `cdr_syslog.so` no se instala. Si se instala, hay dos salidas:
   - agregar `--disable cdr_syslog` en una Tarea 0 propia, con su commit separado;
   - o relajar la comprobación a lo que exige `humo.sh`.

3. **El test `p-host` mira todo el repo, pero el reemplazo se limita a `infra/asterisk/` y no dice qué hacer con una aparición de afuera.** La Tarea 1 sí tiene la regla «si encuentra una fuera, se detiene y escribe en `bloqueo.md`»; la Tarea 3 no.
   **Corrección:** copiar esa regla en la Tarea 3: «Si `git grep -l -F` del id devuelve un archivo fuera de `infra/asterisk/`, no se edita: detener la tarea y listarlo en `bloqueo.md`».

4. **El criterio de éxito real (la imagen compila y el humo pasa) queda fuera de lo que `revisar` puede aprobar.** `ci-imagen.bats` solo hace grep sobre el YAML: pasaría con un workflow que nunca compila, por ejemplo si `humo.sh` falla por el timing de 4b (`< 2 s`, `humo.sh:270`) en un runner de 2 vCPU.
   **Corrección:** agregar en «Después de la revisión», paso 5: «El slug se cierra solo con el run de Actions en verde (`gh run view --exit-status`). Si sale rojo, se diagnostica con `gh run view --log-failed` y el arreglo va en un plan nuevo; no se aprueba ni se informa como cerrado antes».

5. **El paso 2.4 posterior a la revisión recorre todo el repo, no lo que se publica.** `git grep -nE '\b100\.(6[4-9]|…)'` sin ruta revisa todo develop: cualquier IP de tailnet de ejemplo en tests de Laravel la bloquearía, y no dice nada sobre el commit que se va a empujar.
   **Corrección:** usar `git diff "$(git merge-base HEAD origin/develop)" HEAD | grep -E '^\+' | grep -E '\b100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.[0-9]{1,3}\.[0-9]{1,3}\b' | grep -v '100\.64\.0\.10'`, que debe salir vacío. Lo mismo vale para el id de la tailnet y para `/home/`.

6. **El paso 4 posterior a la revisión está redactado de forma confusa.** Repite «sin PR» y mezcla la cuenta `muni-graneros` con la organización `Graneros-Municipalidad`, sin decir con qué `-R` se sigue el run.
   **Corrección:** «`git remote get-url origin` debe terminar en `Graneros-Municipalidad/seguridad-graneros.git`. Push con `git push origin ci/asterisk-endurecido-r2` (sin `-f`). Seguimiento con `GH_TOKEN="$(gh auth token --user muni-graneros)" gh run watch -R Graneros-Municipalidad/seguridad-graneros --exit-status <id>`. Sin PR».

7. **Algunas comprobaciones de `ci-imagen.bats` aceptan un workflow mal armado.**
   - El punto 7 comprueba que `LAB_CERT_SIN_TAILSCALE` y `ASTERISK_IMAGEN` estén en el archivo, no en el `env:` del paso de humo.
   - El punto 6 acepta un `down -v` en otro paso si queda a menos de 5 líneas.

   **Corrección:** extraer el bloque del paso que contiene `bash infra/asterisk/tests/humo.sh`, desde el `- name:` anterior hasta el siguiente, y exigir ahí las 12 variables de entorno listadas en el paso 6 del workflow. Del mismo modo, extraer el paso que contiene `if: always()` y exigir dentro `down -v` y `rm -f infra/asterisk/.env`.

8. **El diagnóstico clasifica mal `dialplan.bats`.** Lo pone entre los bats que llaman a Docker, pero `dialplan.bats:4-15` solo renderiza con `entrypoint.sh` y `envsubst`. El constructor deja de correr una batería que sí puede ejecutar, y que cubre las plantillas.
   **Corrección:** agregar `infra/asterisk/tests/dialplan.bats` a los verdes de las Tareas 1 y 3 y de la verificación final, o explicar por qué se excluye.

CRITICA: OBJECIONES
