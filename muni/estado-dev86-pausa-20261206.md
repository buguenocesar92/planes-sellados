# dev-86 [b0d207], carril muni: estado al pausar (6-dic, orden de César vía dev-9e: pausa hasta el 10-dic)

## Hecho hoy
- laravel-muni-ui #51 (docs al día, 0.24.0): fusionado en develop con ci-github.sh 4/4 verdes, head ecc7d8a2.
- credenciales-graneros release #107 develop→main: fusionado (ci-github 5/5, head 1cdd8554, AUTORIZAR_MAIN de César para los repos Filament 5.12.3). El repo no tiene workflow de despliegue. Sin tag.
- rrhh #147 y credenciales #102 (shared 1.27.3): cerrados por reemplazo; develop ya exige ^1.27.3 con el lock en 1.27.4 (#149 / #105). Ramas conservadas.
- credenciales #72 (tailwindcss 4): cerrado con razón. Es una migración (plugin PostCSS/Vite y configuración CSS-first), no un bump.
- rrhh: main ya tiene todo develop y CD verde el 5-dic. No hay release pendiente.
- paginaweb: el despliegue está verificado en el VPS (6-dic). Corren la app y el worker con la imagen f3388943 (main actual, release del 5-dic, que incluye #205 8a23631e), los dos healthy y recreados el 5-dic a las 23:31Z; /up responde 200; el contenedor trae shared v1.27.4, mfa v1.26.2 y muni-ui v0.22.4, igual que el lock de main.

## Pausado (se retoma el 10-dic)
- control-acceso #196, licencias #191 y credenciales #106 (grupos «menores» de Dependabot): fallaban por filament-shield 4.2→4.3.1, que rompe los permisos (zona sensible).
  Se comentó `@dependabot ignore bezhansalleh/filament-shield minor version` para que Dependabot rearme los grupos sin shield.
  Quedan además los tests que fijan versiones exactas (control-acceso MfaVersion1262Test y MuniUiVersion0222Test) y la accesibilidad de licencias (posible efecto de muni-ui 0.24). Revisar el CI cuando se rearmen.
  La subida de shield 4.3 la evalúa Codex.
- laravel-muni-ui #57 (foco + ARCOP + IDOR/tope, 0.24.1, zona sensible): CI 4/4 verde en 78946a36 tras update-branch.
  codex-idor-throttle-r3 quedó con el bloque final en exit=1 porque entonces no había CI. Falta el slug r4 (evidencia final con ci-github.sh) y la revisión de Codex.
- laravel-muni-ui #54 (spec del kit React): borrador; espera tres decisiones de César (escritas en el cuerpo del PR). No se fusiona.
- dispositivos #135 (muni-ui 0.22.2, 45 commits atrás): se reemplaza por el carril `muni-ui-024`.
  Worktree /home/cesar/ai-worktrees/dispositivos-graneros-muniui024, rama chore/claude-muni-ui-024-20261206 (sin commits, nada que empujar).
  Plan en .superpowers/minimax/muni-ui-024/plan.md, SIN SELLAR. La crítica de Opus objetó 10 rondas; se corrigió todo hasta la ronda 10 y falta leer la crítica 11 (critica-plan.md).
  Ayudante nuevo: /home/cesar/ai-worktrees/dev26/composer-muni.sh (Composer 2.11.3 con sha256 + COMPOSER_AUTH de muni-graneros, sin imprimir el token).
  Fuera de alcance anotado: `implements DescribeComoSeBusca` en BuscadorDePersonas antes de muni-ui 0.25.0, y las filas 440-441 de CLAUDE.md.
- Pedido de dev-ac (sincronizar con /design-sync los 3 pendientes de muni-ui): no iniciado.

## Notas
- Todo `sellar` lleva ARQ_CRITICOS=copilot,deepseek,opus hasta que se instale agy-token-vuelta. Antes de recibir ese aviso hubo 7 sellados sin la variable; todos registran a opus como crítico.
- Sin agentes ni procesos en segundo plano corriendo.
