# configsync PR #4: claude-free (10-dic)

- Plan de revisión retrospectiva, 5 rondas de crítica Opus (sellado forzado), aprobado por Opus en la ronda 1.
- Correcciones: fuera los .old_* versionados; bin/claude-free limpio en shellcheck y cubierto por el CI; la clave de
  OpenRouter ya no se exporta al entorno de claude (solo va a CCR).
- Pendiente de César: el agente aún puede leer la clave por /proc/<pid CCR>/environ o el SQLite de CCR durante la
  sesión; avisar al arrancar que el proveedor gratuito puede usar los prompts (Hefesto/personal).
- Develop traído por merge (2f6aa6c). Fusionado a develop: 45e74ac (head 219ce03).
