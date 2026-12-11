No queda nada pendiente: el único ítem de la revisión anterior (`revision-3.md`) quedó corregido.

**Comprobaciones del ítem 1:**
- **Código:** `src/services/photoVault.ts:17` ahora pone `this.key=null;` al principio de `unlock()`. Así, un álbum que ya estaba abierto queda bloqueado si las iteraciones guardadas están dañadas, y el error se lanza antes de derivar la clave (`:21`, antes de `:24`).
- **Test:** `tests/photo-vault-kdf.test.ts:109-122` agrega el caso que pedí:
  - abre un `PhotoVault`, daña `calify:photos-kdf-iterations` y espía `crypto.subtle.deriveKey`;
  - comprueba que lanza el error de parámetros, que no se llama a `deriveKey` y que `isUnlocked()` queda en `false`;
  - restaura el espía en el `finally`. El `vi` está importado en `:2`.
- **El test caza el fallo:** en `verificacion.txt:1455-1490` falla contra el código anterior (`expected true to be false` en `:118`) y en `:1491-1501` pasa con la corrección.
- **Contrato del plan intacto:** el test es nuevo y los cuatro casos originales de la Tarea 2 siguen igual.
- **Suite completa después de la corrección (`:1502-1532`):** `npm test` da 153 passed (152 + el nuevo) y `npm run check` da 0 errores. El commit `161a2d1` toca solo esos dos archivos, no trae `Co-Authored-By` y el mensaje explica el motivo.

**Lo que no se volvió a correr tras esta corrección:** las pruebas de navegador (`npm run test:e2e`). La última corrida, con 32 passed, es anterior. Lo doy por suficiente porque el cambio es una sola línea en `unlock()` del álbum y la suite de Vitest cubre ese camino.

**Efecto lateral que acepto:** cualquier intento de desbloqueo fallido sobre un álbum ya abierto ahora lo deja bloqueado, también por contraseña corta o incorrecta. Es más seguro y cumple la regla del plan de que el álbum quede bloqueado.

**Seguridad:** sin hallazgos nuevos. El cambio no toca red, secretos ni datos del archivo importado.

VEREDICTO: APROBADO
