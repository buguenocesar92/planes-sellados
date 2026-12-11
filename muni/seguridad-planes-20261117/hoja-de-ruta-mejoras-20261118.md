# Seguridad — hoja de ruta de mejoras (18-nov-2026)

Orden de trabajo acordado con César el 18-nov: primero se despliega lo pendiente; al terminar cada despliegue se
manda a construir el paso siguiente (MiniMax construye; Codex, Antigravity o Claude revisan; Claude confirma en
zona sensible). Cada paso es un plan sellado propio, con verificación completa, auditoría de seguridad y prueba en
navegador antes de publicar.

## Paso 0 — Despliegues en curso

| Entrega | Contenido | Estado al escribir | Migración |
|---|---|---|---|
| R4 (PR #274) | Denuncia con emergencia y fotos, callejero, sala al día, segundo factor de la app (apagado), ajustes de emergencia | CI verde con 3 correcciones; 4.ª corrección de pruebas en verificación | No |
| APK v1.3.7 | Etiqueta en `main` + `sincronizar-apk-vps.yml` | Después de R4 | — |
| R5 | Vista única del caso (+ajuste), teléfono identificado (+ajustes de auditoría), segundo factor fuerte de administradores (apagado), escenarios de terreno, evidencia sin señal | Ramas aprobadas o en última ronda | Sí (teléfonos): aplicar antes del código |
| R6 | Despliegue con menos corte + corrección (proceso lento aparte) | Corrección en construcción | No; cambia el propio despliegue: va solo |

## Paso 1 — Que un fallo no pase inadvertido (sin decisiones pendientes)

1. `vigilancia-de-avisos`: salud de la cola de avisos y alerta al agotarse el cupo del botón de emergencia.
2. `sesion-inactiva-y-corte-en-vivo`: cierre por inactividad real y corte de la conexión en vivo al revocar.

## Paso 2 — Pulido de uso (sin decisiones pendientes)

3. `pulido-sala-y-denuncia`: tripulación en la franja de patrullas, error de «¿Cuándo ocurrió?» visible en el celular,
   Enter en el diálogo de emergencia, tema oscuro de la denuncia.
4. `ayuda-en-pantalla`: guía breve en la sala y en la app de terreno.

## Paso 3 — Trazabilidad

5. `trazabilidad-y-retencion`: registro de quién abrió un caso; purga programada (apagada hasta que Jurídica fije plazos).

## Paso 4 — Gestión (funciones nuevas: diseño primero, César revisa antes de construir)

6. `tablero-de-gestion`: tiempos de respuesta (etapa 1), mapa de concentración (etapa 2), informe mensual PDF (etapa 3).
7. `denuncias-repetidas`: sugerencia de unión de denuncias del mismo hecho.

## Paso 5 — Operación (no es código del sistema)

8. Simulacro de restauración de respaldos.
9. Prueba de carga.
10. Limpieza de ramas y copias de trabajo en el servidor de desarrollo.
11. Rotación programada de claves.
12. Documentar decisiones vigentes (pánico sin audio, sin staging hasta 2027, interruptores apagados por defecto).

## En espera de una decisión

| Mejora | Qué falta | De quién |
|---|---|---|
| Alertas por correo | Correo o grupo de destino | César |
| APK en un paso | Dos tokens de GitHub | César |
| Aviso al vecino por cambio de estado | Canal, costo y tratamiento de datos | César y Jurídica |
| Pánico con respaldo por SMS | Número, costo | César |
| Batería y señal del teléfono en la sala | Si los teléfonos son municipales o personales | César y Jurídica |
| Plazos de retención | Plazo por tipo de dato | Jurídica |
| «Eventos» visible para el operador | Si debe verlo | César |
| Ambiente de prueba | Decidido: no hasta 2027 | — |

## Reglas de cada paso

- Plan sellado con tests de aceptación comprobados antes de sellar.
- Suite Pest en dos mitades; suite de navegador completa antes de publicar.
- Función nueva de riesgo: detrás de un interruptor apagado por defecto.
- Auditoría de seguridad de la rama antes de integrarla.
- Un despliegue a la vez; migraciones solo con `APLICAR_MIGRACIONES=true` para esa corrida y de vuelta a `false`.
- Segunda prueba de terreno después de R5, antes de construir el Paso 4.
