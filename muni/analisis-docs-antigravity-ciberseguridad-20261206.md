# Análisis de los documentos de Antigravity: parte de ciberseguridad municipal (6-dic-2026)

Resumen del análisis que hizo CEREBRO. Los documentos originales están en el Google Drive de César, carpeta «proyectos» (id 1Q_BCUvltx2ljIOb7KqrzMWV9M2glg3Ac), y se leen con el conector de Drive:
- INFORME TÉCNICO V2: Creación y Designación del Encargado de Ciberseguridad Municipal (1RRwEz-pmsy6mEVgiw6dKtbfkPXtsoeXx7IdJ0kPgsoI).
- Plan Maestro de Adopción Hefesto & Ciberseguridad Municipal 2027 (1egYcq56BCBL7wvZE_WMIQNr8_j8T0wXa99JkWxYY9Wc).
- Guía Maestra de Normalización Open-Source Municipal (1nO0b6_ep9B9P39qZZL_V1MjsFy1qS5kpnafDrx_g1Gk).
- Catálogo Maestro de Prompts Operativos 2027 (1Habxf0Y7QEx0yj3HWQh04LFYtER7LmbFDHdMVTJjJvQ).
Son propuestas de una IA, no fuentes oficiales. Contrasta todo con la Ley 21.663 (marco de ciberseguridad), las instrucciones de la ANCI y la Ley 21.719.

## Lo que César aprobó, para ciberseguridad muni
1. **Seis instrumentos formales**, en borrador: Política de Seguridad, Procedimiento de Incidentes con notificación a la ANCI (alerta temprana a las 3 h, informe a las 72 h e informe final a los 15 días), PCO, DRP, Gestión de Riesgos e Inventario de Activos. El Informe V2 reconoce que hoy están al 0%.
2. **Diseño de VLAN** (6 segmentos) y corte de la red plana hacia CAS Chile: solo el plan. Ver ~/Dev/reports/muni/diseno-vlan-corte-cas-20261206.md (dev-9e).
3. **Respaldos:** en el VPS municipal solo se verifica la integridad, sin restaurar (decisión de César). Hay 14 islas con respaldo diario cifrado con age. R2 está pendiente: lo carga César. Ver ~/Dev/reports/muni/vps-respaldos-integridad-20261206.md.
4. **Passkeys** obligatorias para los roles administrativos (laravel-muni-mfa; el push lo hace César).
5. **Plazo ARCOP** configurable (días corridos o hábiles); el valor actual no cambia hasta que Jurídica confirme.

## Hechos del entorno que los instrumentos deben reflejar
- **Red plana:** los clientes de CAS entran como `sa` (riesgo crítico; va en Riesgos).
- **Inventario de equipos:** unos 209 equipos, 4 servidores y 9 dependencias (cifras del Informe V2; verifícalas con el sistema de inventario, que tiene unos 408 activos cargados desde las planillas).
- **Credenciales en planilla:** había una planilla con contraseñas en texto plano (correos, AnyDesk, reloj control y wifi). Se le restringieron los permisos y César las está pasando a la bóveda y rotándolas. Va como incidente o hallazgo en Riesgos y Activos, sin valores.
- **Retención de imágenes:** se borraron por agenda unas 898 versiones de imágenes GHCR entre el 11-oct y el 29-nov (antes de la transferencia a la org). La producción no se afectó, pero se perdió la posibilidad de volver atrás a versiones viejas. Va como lección en el DRP.
- **Respaldos fuera del servidor:** no los hay todavía (R2 pendiente). Va como brecha en el PCO y el DRP.

## Lo que NO se adopta (descartado)
Fábrica autónoma sin revisión humana, Samba AD/802.1X en los 209 equipos ahora, Wazuh en todo el parque desde el primer trimestre (se parte por los 4 servidores), auto-revocación de credenciales en segundos sin aprobación humana y envío de datos municipales a LLM externos sin seudonimizar. Las cifras de ahorro de los documentos son de marketing: no se citan.

## Decisiones municipales pendientes (no son de código)
- Designación formal del Encargado de Ciberseguridad (decreto) y quién es la contraparte de la ANCI (disponibilidad y compensación).
- PRIVACIDAD_DELEGADO (Ley 21.719) y validación jurídica de las finalidades del RAT.
- Ventana de corte de las VLAN (recomendación: sáb 16-ene, 14-18 h).
