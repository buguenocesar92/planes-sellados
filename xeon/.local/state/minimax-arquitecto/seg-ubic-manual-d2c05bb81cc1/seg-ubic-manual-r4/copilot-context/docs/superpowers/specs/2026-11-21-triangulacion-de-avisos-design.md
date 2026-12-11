# Triangulación de avisos ciudadanos (fase 1: agrupación y confianza)

Fecha: 2026-11-21 · Sistema: seguridad-graneros · Entidad: Municipalidad de Graneros

## Intención

César quiere que los avisos de vecinos sobre un mismo hecho (robo, incendio, inundación, daños por sismo,
árbol o cable caído) se junten en un solo incidente, que el incidente diga cuántas fuentes independientes
lo respaldan y que la unidad que coordina emergencias vea lo suyo. La Muni no reemplaza a Bomberos ni a
Carabineros: coordina y tiene la foto de la comuna. Graneros está en el valle: maremoto no aplica.

## Qué existe (no se reconstruye)

- Aviso ciudadano: `RegistroDeDenunciaCiudadana` crea `Incidente` origen `Ciudadano`, estado `SinConfirmar`.
- `PosibleMismoHecho` (apagado por Pennant) sólo **sugiere** en la consola; no hay agrupación persistente.
- `emergenciaRepetida()` deduplica el botón de emergencia del mismo teléfono en 120 s.
- WhatsApp: `mensajeria-graneros` es el webhook municipal único; `atencionvecino` ya es cliente.
- Mapas MapLibre en `MapaOperativo` (panel) y consola.

## Fases

1. **(este documento) Agrupación y confianza**, tipos de emergencia y rol «Gestión de riesgo».
2. Canal WhatsApp: Seguridad como cliente de `mensajeria-graneros` (plan aparte; corregir antes las deudas
   de idempotencia que tiene el bot de atencionvecino, no copiarlas).
3. Capa de emergencias en el mapa y vista de situación para Gestión de riesgo.

## Diseño de la fase 1

- **Agrupar** = el aviso repetido se cierra con el `Despachador::cancelar()` existente (motivo
  «Agrupado en el folio X») y guarda `agrupado_en_id` → incidente principal. Así deja todas las bandejas,
  el escalamiento y los SLA sin tocar cada consulta. Siempre se aplana: el principal nunca está agrupado.
  Los avisos que ya colgaban del aviso pasan al principal. Un pánico no se agrupa.
- **Lote**: varios avisos seleccionados → el más antiguo abierto queda de principal.
- **Vecino**: quien hizo un aviso agrupado sigue viendo en `/consultar` y en la PWA el estado del
  principal, con la frase «Otro vecino avisó del mismo hecho: la central lo atiende en un solo caso.»
  Nunca el folio, la dirección ni datos del principal ni de otros vecinos.
- **Confianza** = fuentes distintas en el grupo (principal + agrupados). Clave por fuente: RUT
  normalizado; si no hay, `ip_hash`; si no hay (cámara, llamada, radio), cada aviso cuenta. Niveles: «Un
  aviso» (1), «2 fuentes» (2), «3 o más fuentes» (≥3). Columna en la tabla del panel.
- **Tipos de emergencia** (grupo «Emergencias»): incendio estructural y de pastizal (desvío 132),
  inundación o anegamiento, daños por sismo, árbol o cable caído.
- **Rol `gestion_riesgo`**: entra al panel, ve y agrupa sólo incidentes del grupo «Emergencias». La
  restricción vive en un solo lugar (`AlcanceDeIncidentes`) y la aplican la consulta del recurso y la
  policy (sin IDOR por URL). Si la persona tiene además un rol operativo, ve todo.

## Enfoques considerados

1. **Cancelar el repetido y enlazarlo (elegido)**: reusa transacción, bloqueo, auditoría y eventos del
   Despachador; no toca bandejas ni escalamiento.
2. Estado nuevo `agrupado` en `EstadoIncidente`: más expresivo, pero obliga a revisar cada `match`
   exhaustivo, tablero, SLA y reportes.
3. Tabla aparte de grupos sin cerrar el aviso: los repetidos seguirían escalando y saturando la cola,
   que es justo lo que se quiere evitar.

## No-objetivos y anti-objetivos

- Sin agrupación automática: siempre decide un humano (fase 1).
- Sin deshacer agrupación (un cancelado no reabre); se evalúa con uso real.
- Sin push a los vecinos de avisos agrupados cuando cambia el principal (lo ven al consultar).
- Anti-objetivo: que un vecino vea datos de otro, o que Gestión de riesgo vea robos o VIF.

## Privacidad y legal

Sin datos nuevos del vecino. El RUT se usa descifrado sólo en memoria para contar fuentes. Auditoría en
`activity('despacho')` sin datos personales. Base de licitud de la denuncia sigue pendiente de Jurídica
(`config/features.php:88`). Confirmar con la Muni quién es el encargado comunal de gestión del riesgo
(Ley 21.364) antes de asignar el rol.
