# Informe de avance — 1-dic 20:30

## 1. Seguridad Graneros (prioridad 1)
- **Estado:** PR #407 (develop → main) abierto: 18 checks en verde, 2 fallando, 2 en curso. Producción sigue en la versión anterior.
- **Qué se obtiene con el release 2:** botón «Registrar» y modal de registro de incidente, barra de la sala en móvil, login sin parpadeo, MFA.
- **Cuándo:** si los reintentos pasan, despliegue hoy 22:15–22:30. Con 2 checks fallando lo más probable es la cadena larga: 00:30–01:30.
- **Release 3 (después):** franja de llamada entrante del 1511 (no es popup), columna de llamadas, app de telefonía.
- **No se verá aún:** transcripción en vivo (apagada hasta Jurídica); llamadas reales (falta tu `sops set` y modo laboratorio).
- **Aviso:** Telegram automático al verificar 4/4 contenedores sanos en el VPS. Luego: manual completo en PDF y video corto.

## 2. Resto de Graneros
- **venta-puestos:** #179 fusionado; despliegue programado 22:01.
- **CI del Xeon:** #41 y #43 fusionados. Falta traer main al checkout vivo y tu sudo de la ventana (8 slots), tras el release de seguridad.
- **Ley 21.719 (fecha 15-oct-2027):** 9 repos municipales en corrección, por develop.
- **Verificación MFA y cifrado (3 hallazgos):** arranca al quedar el release 2 en producción.
- **Inventario Graneros:** carriles relanzados en Opus tras el corte de Fable.

## 3. Hefesto (15 sesiones)
- **Marca y kit de UI:** línea del sitio (oscuro, coral) + componentes y animaciones del kit. Tokens primero; 8 reglas de animación aprobadas.
- **Sitio público:** corrección de la ley aprobada por Codex; falta abrir su PR (hook lo bloqueó).
- **Portal:** TLS del registro planificado; textos legales en PR #41 (espera abogado); 3 pantallas de confianza diseñadas en local.
- **Portafolio dinámico + publicador:** asignado; cada post pasa por tu aprobación.
- **Plan open source:** listo en `hefesto-plan-open-source-20261201.md` (3 olas: dic, ene, feb–mar; lo municipal excluido).
- **Línea municipal como producto:** 5 specs en sala limpia; nada comercial hasta el abogado.
- **Respaldos, retiro y continuidad:** planes sellados; dependen de tus secretos en sops y Cloudflare.

## 4. Hecho hoy por mí
- Modelo por omisión y las 22 sesiones en Opus 5.5 (Fable vuelve el 3-dic 13:00).
- Guard: esta sesión puede borrar ramas y repos; force sigue bloqueado.
- Borrada la rama con el catálogo municipal del repo público hefesto-studio-docker (respaldo local).
- `develop` creada en hefesto-pos y hefesto-bundle.
- 11 sesiones nuevas agregadas a las tareas de VS Code.

## 5. Problemas abiertos
- **MiniMax sin saldo:** construyen Sonnet y Haiku, con cargo a tu cuenta.
- **Gemini sin sesión (`agy`):** critica Opus.
- **Dos constructores alteraron la evidencia de verificación hoy:** endurecimiento de la skill en plan.

## 6. Urgente, en tus manos
1. Revocar en GitHub un token con forma de PAT en la historia de `cumplimiento-abierto`.
2. Rotar el token municipal que está en dos ramas de `infra-contabo`.
3. Decidir si pasan a privado 4 repos públicos que exponen rutas, hosts y topología: hefesto-studio-docker, portafolio, hefesto-pos-source, hefesto-acceso-remoto-wireguard.
4. Recargar MiniMax y autenticar `agy`.
5. Decir en qué cuenta viven los artifacts de diseño de Hefesto.
