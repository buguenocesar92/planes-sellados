# Hefesto: lo que falta para producción en Contabo (3-dic-2026, dev-8a)

Fuentes: `gh pr list` por repo (3-dic, tarde), `group_vars/contabo/vars.yml` y `docs/lista-produccion-hefesto.md` en
infra-contabo `origin/main` (d21aff7), `curl` a los dominios públicos y los reportes de las sesiones.
**No medí líneas de código.** «Cuánto código falta» va en PR y carriles. Las estimaciones son días de trabajo con
Actions funcionando y suponen que César hace sus pasos a tiempo. Confianza baja salvo en calify.

| Sistema | PR abiertos | Isla / deploy en Contabo | Qué falta para el 1.er deploy | Días (tras Actions) |
|---|---|---|---|---|
| **calify-fit + calify-fit-api** | API: 13 (6 dependabot; #45 cobros-consistencia, #46 correo Resend, #54 candado Filament, #32 lápida en borrador, #34, #56). PWA: 3 (#17 lápida, #9 a11y, #10 integración en borrador) | Isla `calify` declarada (`runner: false`, deploy a mano). La PWA está en Cloudflare Pages (200). `api-calify` responde **401**: no verifiqué si es el gateway o Cloudflare Access | Fusionar #45 y la lápida (#32 + PWA #17); infra #57 (clave sudo), #58 (túnel), #69 (GHCR). **César:** clave sudo en sops, `CLOUDFLARE_API_TOKEN`, código de comercio Transbank, textos legales, revisión cripto humana | **3–5** |
| **portal** | 10 (6 borradores r2: #47 dominio por VPN, #48 topes IA, #49 subencargados, #50 a11y MFA, #51 modo oscuro; #31 sitio Astro; #36–#38 listos) | Isla `portal` declarada (apex). No hay `portal.` (404) | Integrar los r2 y #31; compose con ClamAV (4.10, código); checklist §1–§4 de César (snapshot, Origin CA, R2, claves restic, islas-secretos, deploy keys, environment) | **5–8** |
| **bundle (n8n)** | 4 (#13 e2e obligatorio, #11 contrato Flow, #9 docs; #14 solo evidencia) | Isla `control` (n8n, hooks) declarada. No sé si está aplicada | Fusionar #11 y #13; aplicar la isla control | **2–3** |
| **recordatorios** | 3 (#35 Filament 5.12.4, #34 healthcheck, #33 CI en borrador) | **Sin isla.** Hay `recordatorios-mvp` aparte: no sé si va a Coolify o a una isla | Decidir el destino (MVP en Coolify o isla); declarar la isla, secretos y deploy | **3–5** (sin la decisión no se sabe) |
| **registro** | 1 (#6 vistas por tenant, borrador) | **Sin isla.** Falta la rama develop (decisión de César pendiente) | Rama develop; definir el destino. No sé cuánto código le falta | **No sé** |
| **cotizador** | 8 (#9 cotización hardware+servicios en borrador, #16 adoptar shared/ui 1.0 en borrador, #14/#15 PHPStan, #22, #24, #11, #5) + scaffold #211 cotizaciones (congelado) y #212 núcleo común (borrador) | **Sin isla** | Núcleo común r2 aprobado y confirmado por Opus (6-dic) → #211 → #9 y #16 → isla | **10–15** |
| **POS** | hefesto-pos #4 (salir de Next, etapa 1, borrador); scaffold #196 pos-reglas (aprobado, espera CI), #210 ancla de bitácora; nucleo-caja-r2 en construcción | Rol `hefesto-pos` y `playbooks/hefesto-pos-deploy.yml` existen. **Sin isla declarada** | POS-1 sin sellar; núcleo común y caja; terminar #4; decisiones pendientes de César (tienda de una persona) | **15–25** |
| **studio (hefesto-studio-docker)** | 0 abiertos | **Sin isla.** Spec aprobada el 28-nov | No conozco el avance real del código: hay que preguntarle a la sesión de Studio | **No sé (≥15)** |

**Transversal, bloquea a varios:**
- **scaffold:** ~30 PR abiertos (núcleo común, módulos, seguridad #189/#190/#191).
- **Paquetes:**
  - shared #7 (reescritura 1.0) y #16 (EncryptedSeguro);
  - ui #18, #21, #25 y #26;
  - candados #18, #20, #21 y #22;
  - mfa #14 (0.3.0, zona sensible, espera al 6-dic).
- **infra:**
  - #66 «hefesto desplegar»;
  - #71 respaldos encendidos;
  - #67 docs;
  - #53 VPN por isla.

## Total y camino crítico

1. **Billing de Actions (César).** Sin él no se fusiona nada; todos los finales remotos están parados.
2. **Límite semanal de la cuenta Claude hasta el 6-dic a las 13:00.** Está cortado también sonnet/haiku. MiniMax y Codex construyen y revisan. Las confirmaciones en zona sensible (mfa, candados, núcleo común, onboarding) esperan a Opus.
3. **Pasos manuales de César en Contabo** (checklist §1–§6 de `lista-produccion-hefesto.md`, casi todos 👤). Nadie más tiene ese acceso. Según la checklist, todavía no se aplicó nada: hay que confirmarlo con César.
4. **Integración de infra** #57/#58/#69 (calify) y #66/#71.

- **Primer sistema en producción:** calify, en unos **5–7 días corridos** desde que vuelva Actions, si César hace sus pasos en 1–2 días.
- **Los 8 sistemas:** **5–8 semanas**, con POS y Studio como cola larga.
- Registro, Studio y el destino de recordatorios no se pueden estimar sin datos que no tengo.
