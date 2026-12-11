# Verificación de interfaz calify-legal (6-dic-2026)
Rama 38e069d. Copia del worktree en scratchpad, Postgres 17 desechable, `artisan serve` :8391, MFA desactivado solo en esa copia local.
Capturas: privacidad-{borrador,aprobada}-{esc,mov}-{light,dark}.png, admin-detalle-*, admin-modal-*, tabla-foco-mov-*.
Resultados:
- Contraste pie (enlaces y texto): claro 5.94:1, oscuro 7.26:1. Texto 15.6/17.3. OK.
- axe público (WCAG 2.2 AA + best-practice), 8 corridas: solo landmark-unique (moderate).
- axe panel (detalle y con modal abierto): color-contrast SERIOUS (2.4:1 claro, 4.13:1 oscuro) + region moderate (solo escritorio).
- Modal: foco atrapado (Tab/Shift+Tab cicla Cancelar/Confirmar/textarea), Esc cierra, foco vuelve al botón disparador.
- Tabla: región enfocable por Tab, borde de foco visible, flechas desplazan (40px por pulsación); no atrapa.
Hallazgos:
1. SERIOUS (a11y): placeholder «BORRADOR — sin aprobar» del infolist, contraste 2.4:1 claro / 4.13:1 oscuro. app/Filament/Resources/LegalDocumentResource.php:89 (TextEntry approved_at ->placeholder). Dar color propio (ej. ->color('warning') o clase con contraste >=4.5).
2. Moderado: las tablas del texto comparten aria-label="Tabla" (landmark-unique). app/Support/Legal/MarkdownLegal.php:26. Usar etiqueta única (p. ej. con el encabezado de sección) o quitar role=region cuando no desborda.
3. Menor: `region` (contenido fuera de landmark) en .hf-sidebar-foot del panel (plugin HefestoPanel, no de esta rama).
4. Informativo: la página legal sale con Cache-Control public max-age=300; tras aprobar, la página tarda hasta 5 min en reflejarse en navegadores/proxies.
No verificado: panel con MFA real (se desactivó en local), tema "sistema" del panel, lector de pantalla, contraste de foco del textarea del modal por píxel (sin outline propio; ring de Filament visible en captura), contenido real de producción (VPN/tunnel).
