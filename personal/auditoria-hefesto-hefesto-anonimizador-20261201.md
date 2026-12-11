# Auditoría hefesto-anonimizador (1-dic-2026)
Rama y commit auditados: `origin/main` @ `8076929ecc0bdaf6a3c0397d1b7617c5eca28ec7` (14-nov-2026; no existe `origin/develop`) · worktree `~/ai-worktrees/auditoria-20261201/hefesto-anonimizador`
Stack: Python, FastAPI + uvicorn (1 proceso), Presidio + spaCy `es_core_news_md`, bge-m3 (sentence-transformers) · Qué hace: servicio interno que seudonimiza la pregunta del usuario del asistente de Hefesto antes de enviarla a la API de Claude, restituye los valores en la respuesta y calcula embeddings · Toca: auth (Bearer compartido) sí / cobro no / datos personales **sí** (todo lo que entra es potencialmente PII)
Alcance leído: `anonimizador/app.py`, `almacen.py`, `registro.py`, `config.py`, `principal.py`, `motor.py` (clase `MotorAnonimizacion`, verificación posterior, `_reemplazar`), `embeber.py` (parcial), `README.md` (contrato, modelo de amenazas, límites, mediciones), `Dockerfile`, `docker-compose.ejemplo.yml`. Historial completo con gitleaks (sin hallazgos).
No se leyó: `reconocedores.py`, `rut.py`, `otros.py`, `base.py` regla por regla (no se auditó la calidad de cada regex), los tests y corpus, `scripts/`. Sin interfaz: no aplica accesibilidad.

## ¿Realmente anonimiza?
No en sentido legal: **seudonimiza**, y de forma probabilística.
- Reversible por diseño: el mapa marcador→original vive en memoria del proceso (`almacen.py:19-58`), TTL 300 s, uso único, `ref` de 256 bits (`secrets.token_urlsafe(32)`); `/restituir` lo devuelve a quien tenga el Bearer y la `ref` (`app.py:239-252`). El mapa nunca sale del servicio ni va a logs. Esto está bien hecho, pero el texto enviado a Anthropic es **dato seudonimizado, que bajo la Ley 21.719 sigue siendo dato personal** si queda cualquier identificador residual.
- Cobertura: la detección estructurada (RUT, correo, teléfono) tiene verificación posterior fail-closed (`motor.py:661-683,685-696`), pero nombres y direcciones dependen de NER y heurísticas. El propio README registra la revisión ciega 4 (`README.md:181-184`): recall persona **0,65**, patente 0,556, fecha de nacimiento 0,667, RUT 0,925, teléfono 0,938, con veredicto «piloto interno sí con condiciones; datos reales de clientes, no». Los «Límites conocidos» (`README.md:104-130`) admiten nombres en minúscula sin léxico, apodos, direcciones sin palabra clave y datos indirectos (cargo + empresa + ciudad).
- Fugas en logs: no se encontraron. `registro.evento` descarta campos `texto/original/mapa/valor` (`registro.py:16,40-47`); el motivo de bloqueo es de un conjunto fijo (`motor.py:680-682`); 422/400/500 sin `detail` ni `input` (`app.py:184-204`); `AppSegura` impide que uvicorn registre trazas con el mensaje (`app.py:96-130`); rutas desconocidas se registran como `(ruta_desconocida)` (`app.py:136-140`); `access_log=False` (`principal.py:38`).

## Hallazgos

### [ALTA] AN-01 Los nombres y direcciones que el detector no ve llegan en claro a Anthropic (recall ciego de persona 0,65)
- Categoría: seguridad (datos personales a un tercero, transferencia internacional; Ley 21.719)
- Dónde: `anonimizador/motor.py:559-576` (detección por NER + heurísticas), `motor.py:706-726` (la verificación posterior de nombres usa los mismos detectores heurísticos, sin spaCy, así que no puede atrapar lo que estos no ven); límite documentado en `README.md:121-130,181-184`.
- Vector: un cliente final escribe en el asistente «mi contadora maite urzúa de rancagua no me contestó» o un nombre extranjero sin gatillo; `/anonimizar` responde 200 con el nombre intacto y el portal lo envía a la API de Claude. No requiere ataque: ocurre con uso normal en ~1 de cada 3 nombres según la medición ciega. El resultado es transferencia de datos personales a un encargado extranjero sin la anonimización que el diseño promete.
- Test que lo reproduce (pytest, sobre el corpus ciego reservado o casos equivalentes):
  ```python
  @pytest.mark.parametrize("frase,nombre", [
      ("mi contadora maite urzúa de rancagua no me contestó", "maite urzúa"),
      ("le escribí a pancho por lo del pedido", "pancho"),
      ("el gerente de ventas de Ferretería Los Andes en Coihaique", "gerente de ventas de Ferretería Los Andes"),
  ])
  def test_nombre_no_llega_en_claro(motor, frase, nombre):
      r = motor.anonimizar(frase)
      assert nombre.casefold() not in r.texto.casefold()  # hoy falla en parte de los casos
  ```
- Arreglo sugerido: no es arreglable solo con reglas. Mantener el veredicto del README como compuerta dura (sin datos reales de clientes hasta una nueva revisión ciega con recall de persona ≥ 0,90), tratar la salida como dato personal (base de licitud, contrato de encargo y transferencia internacional con Anthropic, aviso «no escribas datos personales» en el portal), y considerar un segundo detector NER independiente (p. ej. modelo `lg` o uno multilingüe) en la verificación posterior.

### [MEDIA] AN-02 `/embeber` solo rechaza RUT, correo y teléfono: nombres y direcciones en crudo se vectorizan
- Categoría: seguridad (datos personales)
- Dónde: `anonimizador/app.py:254-269` usa `motor.contiene_pii_estructurada` (`motor.py:640-653`), que solo corre `self._estructurados` (RUT, correo, teléfono y los deterministas nuevos), no los detectores de nombre/dirección ni el NER.
- Vector: el portal (o cualquier proceso con el Bearer) manda a `/embeber` un texto no anonimizado con nombres o direcciones (p. ej. un error de integración que embebe la pregunta original, o un documento del FAQ con datos de personas); el servicio lo vectoriza y el vector queda guardado en el índice del portal. Los embeddings densos de textos cortos son parcialmente invertibles: el índice pasa a contener datos personales sin que nadie lo note.
- Test que lo reproduce (pytest):
  ```python
  def test_embeber_rechaza_nombre_y_direccion_en_crudo(cliente, cabecera):
      r = cliente.post("/embeber", headers=cabecera,
                       json={"textos": ["Juan Pérez Soto vive en Av. Los Carrera 1234, Rancagua"]})
      assert r.status_code == 422  # hoy 200
  ```
- Arreglo sugerido: en `/embeber` exigir que el texto no cambie al pasar por `motor.anonimizar` (o al menos correr `_pii_completa_en_salida` y los heurísticos de nombre/dirección), y rechazar con 422 si cambia.

### [MEDIA] AN-03 `/embeber` y `/anonimizar` comparten el mismo pool de hilos sin prioridad: una ráfaga de lotes de embeddings deja sin servicio la anonimización
- Categoría: rendimiento (disponibilidad)
- Dónde: rutas síncronas (`def`) en `app.py:212-278`, que FastAPI ejecuta en el threadpool; `principal.py:37,43` (`workers=1`, `limit_concurrency=16`); compose con `cpus: 2` (`docker-compose.ejemplo.yml:18`); latencia medida en `README.md:204` (32 textos ≈ 2 s con `OMP_NUM_THREADS=2`). El portal usa un timeout corto de 3 s para `/anonimizar` (`README.md:43`).
- Vector: con carga real (reindexado del FAQ en lotes de 32 mientras hay usuarios), varias llamadas `/embeber` concurrentes saturan los 2 CPU; cada `/anonimizar` (~20 ms en vacío) espera CPU, supera los 3 s del portal y el asistente responde «no pude procesar tu pregunta». Es fail-closed (no fuga), pero degrada el servicio.
- Test que lo reproduce (pytest, con embebedor de prueba que consume CPU 2 s):
  ```python
  def test_anonimizar_no_espera_a_lotes_de_embeber(app_con_embebedor_lento):
      with ThreadPoolExecutor(20) as ex:
          for _ in range(16): ex.submit(cliente.post, "/embeber", headers=cab, json={"textos": ["hola"] * 32})
          t0 = time.monotonic(); r = cliente.post("/anonimizar", headers=cab, json={"texto": "hola"})
      assert r.status_code == 200 and time.monotonic() - t0 < 1.0  # hoy espera varios segundos
  ```
- Arreglo sugerido: limitar `/embeber` con un semáforo (p. ej. 1–2 lotes simultáneos, 503 si está lleno) o separar los embeddings del corpus en un proceso/servicio aparte.

### [BAJA] AN-04 Un poseedor del Bearer puede desalojar los mapas de otras peticiones
- Categoría: seguridad (disponibilidad)
- Dónde: `anonimizador/almacen.py:33-36` (al llegar a `max_mapas=10_000` se descarta el más antiguo).
- Vector: solo con el secreto compartido (portal comprometido o error de bucle): 10.000 llamadas a `/anonimizar` con un dato cada una desalojan los mapas vigentes y las restituciones de usuarios legítimos devuelven 404 (el portal muestra marcadores o texto fijo). Sin fuga de datos; documentado como decisión D5.
- Test: llenar el almacén con `max_mapas` refs y comprobar que `tomar(ref_inicial)` es `None` (comportamiento actual, esperado por diseño): sirve para fijar el umbral de alerta.
- Arreglo sugerido: emitir un evento/métrica `mapa_desalojado` para alertar cuando ocurra; el límite de tasa ya es responsabilidad del portal.

## Por confirmar
- Concurrencia de modelos: `motor.anonimizar` (Presidio + spaCy) y `EmbebedorBgeM3.embeber` (`embeber.py:49`) se llaman desde varios hilos del threadpool sin candado. spaCy no garantiza que un mismo `nlp` sea seguro entre hilos; con el GIL suele funcionar, pero no se verificó. Si hubiera interferencia, el fallo sería una excepción (→ 503, fail-closed), no una fuga. Un test de estrés con 16 hilos y comparación de salidas lo confirmaría.
- Escape de `</pregunta>` y render como texto plano escapado de la respuesta restituida: el servicio lo delega explícitamente al portal (`README.md:45-47,62-64`). Auditar `AnonimizadorClient.php`/`PromptBuilder` en el repo del portal.
- Swap del host: el mapa en memoria podría paginarse a disco (`README.md:115-116`); `memswap_limit = mem_limit` en el compose de ejemplo evita swap del contenedor, pero hay que confirmarlo en el host real.
- Licencia GPL-3.0 del modelo spaCy (señalada por el README como punto legal abierto, Ley 17.336): no es seguridad, pero bloquea distribución.

## Lo que está bien (breve)
- Fail-closed completo: sin token válido (≥ 32 caracteres, ≥ 16 distintos, archivo no escribible por grupo/otros) el proceso no arranca (`config.py:40-91`); cualquier excepción del motor → 503 sin texto; verificación posterior al menos tan fuerte como la detección para datos estructurados, más NFKC, decodificación de `%XX`, entidades, quoted-printable, UTF-7, base64 en capas y confusiones de OCR.
- Bearer comparado con `hmac.compare_digest` sobre la cabecera completa (`app.py:174-177`); `extra="forbid"`, `strict=True` y topes de longitud en todos los pedidos; cuerpo máximo 64 KiB con 413 antes de parsear; sin OpenAPI; marcadores escritos por el usuario se neutralizan (inyección contra el propio servicio).
- `ref` aleatoria de 256 bits, uso único, TTL; restitución solo de texto plano por lista permitida (evita que el modelo use un valor restituido para armar enlaces o HTML).
- Contenedor endurecido: uid 10001, FS de solo lectura, red Docker `internal: true` sin salida a Internet ni puertos publicados, topes de memoria/CPU/PIDs, modelos horneados (prohíbe descarga en caliente, `motor.py:518-521`).
- Sin secretos en el árbol ni en el historial (gitleaks sobre todas las ramas: 0 hallazgos). Sin SSRF (el servicio no hace peticiones salientes) ni SQL.
