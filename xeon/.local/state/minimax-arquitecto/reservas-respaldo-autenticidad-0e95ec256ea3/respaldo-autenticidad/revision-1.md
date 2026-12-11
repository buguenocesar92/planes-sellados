## Revisión: respaldo-autenticidad, ronda 1

Revisé el plan, los tres archivos de test, el README, `scripts/respaldar.sh`, los dos `mutar*.sh` y el `verificacion.txt` completo en los tramos que importan. No encontré nada que corregir.

**Tarea 1 (incorporar los tres commits)**
- Los tres commits están, con su línea `-x` y sin ninguna atribución a una IA.
- `rutas_ajenas=[]` y `skips=0`. Bats da 28/28 `ok`, `respaldo_firma_permisos` da 4/4 y `tests/respaldo.test.mjs` tenía los 7 casos pedidos.

**Tarea 2 (pruebas del digest externo y de la firma)**
- `tests/respaldo.test.mjs`:
  - Los cuatro tests que ya existían llevan ahora `--sha256-esperado`, en las cuatro llamadas del test de manifiesto (`:43,46,48,53`).
  - Ninguna aserción de motivo ni de destino vacío se debilitó.
- A.4 (`:76-95`) prueba comportamiento de verdad:
  - Cada uno de `.envrc`, `.env.local` y `config.env` tiene su propio directorio temporal, se rechaza con `rechazado-secretos` y deja el destino vacío.
  - Se mantiene la comprobación complementaria de que `lib-comun.sh` usa `reglas_credenciales.py`.
- Los dos tests nuevos de A.5 (`:187-222`) cumplen la especificación.
- `tests/respaldo-firma-restauracion.test.mjs` cumple las reglas del plan:
  - Toma la raíz desde `import.meta.url`.
  - Trabaja sobre una copia del kit con un par de claves de usar y tirar, guardado en `base/claves`, fuera del kit.
  - Cada test se limpia con `t.after`.
  - Toda llamada a `restaurar.sh` lleva los argumentos completos y `--audit-log`.
  - Los 5 casos tienen los nombres y las aserciones del plan. El de clave ajena comprueba además que la clave pública del kit no cambió, y el del sha256 vacío usa `spawnSync` y revisa `stderr`.
- Las tres pruebas en rojo se corrieron en el orden pedido:
  - `mutar.sh` y `mutar-a.sh` imprimen `ROJO POR MUTACION`, sin `LINEA BASE ROJA`. Los dos scripts siguen siendo los del arquitecto.
  - La prueba en rojo del contrato da 4 fallos por `rechazado-sin-digest-externo` y ningún `ReferenceError`.
- En verde: 14 tests, 14 pasan.

**Tarea 3 (README)**
- `README.md:42` y el párrafo de `:45-55` coinciden literalmente con el plan.
- Lo que el README afirma existe en el código: `--clave-firma` y `HEFESTO_FIRMA_CLAVE` en `scripts/respaldar.sh:31,47,79`, y la línea `backup … sha256=… resultado=completed` en `:198`.
- El test de documentación primero falló por aserción, con los dos mensajes que el plan exigía, y después pasó con bats en verde.

**Tarea final**
- `npm test` da 69/69.
- `typecheck` y `lint` terminan sin errores; quedan 5 avisos, todos en archivos que esta rama no toca.
- Bats y shellcheck salen con código 0.
- `red-team-fuzzer` y `universal-pattern-detector`: 0 hallazgos.

**Seguridad y alcance**
- Los dos commits nuevos solo tocan `tests/` y `README.md`. Ninguno de los tres toca `.github/`, `package.json` ni `pnpm-*`.
- No hay secretos en el código, ninguna `.pem` en el repo y el working tree está limpio.

Dos cosas quedan fuera de esta revisión:
- **Pendientes que ya traía el plan:** la ayuda de `restaurar.sh:35` sigue anunciando una opción eliminada, la clave pública fijada es de desarrollo y hay que rotarla antes de producción, y falta corregir los saltos de línea en `--motivo`. Por eso la PR no debe mergearse a `main` todavía.
- **Una errata de texto:** el comentario de `scripts/respaldar.sh:182` dice "establishing". Viene de un commit traído de la propagación, así que no se corrige en este plan.

VEREDICTO: APROBADO
