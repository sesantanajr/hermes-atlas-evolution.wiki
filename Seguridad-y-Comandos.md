# Seguridad, Protección en Tiempo Real y Comandos

[English](Security-and-Commands) · **Español** · [Português (Brasil)](Seguranca-e-Comandos) · [Inicio de la Wiki](Home)

## 1. Límites de Seguridad y Privacidad

- **Cero contenido de conversaciones almacenado:** Prompts, mensajes, argumentos de herramientas y líneas crudas de log jamás entran en SQLite. Solo se guardan contadores, identificadores filtrados de hasta 32 caracteres, hashes de sesión, lecciones, decisiones y fragmentos redactados de `<= 300` caracteres del reflector (14d) bajo `<perfil>/evolution/` (`0700` / `0600`).
- **Cero credenciales tocadas:** Jamás lee, mide ni respalda `.env`, `*.env` ni `auth.json`. Los procesos hijos eliminan siempre `HERMES_YOLO_MODE`, `HERMES_YOLO` y `HERMES_ACP_AUTO_APPROVE`.
- **Decisiones exclusivas del propietario:** Las aprobaciones, deshacer y ajustes en CLI comprueban ascendencia en `/proc`, cgroups y variables de sesión para rechazar cualquier shell del agente. Los dashboards sin login operan en solo lectura y ocultan textos escritos de lecciones.
- **Frontera de `config.yaml`:** Los ajustes que amplían permisos (`mode` != `manual`, `runtime_guard: false`, `tool_hints: true`, `agent_tools: true`, `owner_*`, `reflector_daily_limit > 6`, `overlay_pins`) cuentan **únicamente** desde `config.yaml`, nunca desde `<perfil>/evolution/settings.json`.
- **Protección en Tiempo Real (`guard.py`):** Veta comandos de terminal del agente (hasta `8` niveles anidados en `< 0,7 s`) que detendrían/matarían el gateway, borrarían Hermes/Python o desactivarían este plugin.

![Pestaña Settings en v0.14.2 mostrando Mode, fleet_managed y overlay_pins](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-settings-en.png)

## 2. Guía Rápida de Comandos

`hermes -p <perfil> evolution <comando> [--lang en|pt] [--format md|json]`

| Comando | Resumen |
|---|---|
| `evolution` / `evolution menu` | Menú interactivo de 15 pantallas en tu terminal (`status` en pipes/shells del agente) |
| `evolution status` | Atención prioritaria, Índice de Evolución (`0–100`) y causas, `p50`/`p95` de hooks, salud |
| `evolution fleet [show \| check \| auto \| report \| schedule]` | Tabla multiperfil, Modo Auto global, informe de 24h y cron diario |
| `evolution report [--days 7]` | Resumen semanal comparado con el periodo previo |
| `evolution learn` | Pasada inmediata de aprendizaje |
| `evolution lessons [list \| review \| approve \| retire \| add \| export \| import]` | Gestionar y compartir lecciones entre perfiles |
| `evolution proposals [list \| approve <id> \| reject <id>]` | Revisar y aplicar propuestas reversibles |
| `evolution decisions [list \| undo <id>]` | Historial auditable y deshacer en un paso |
| `evolution environment [show \| scan \| catalog]` | Auditoría multiperfil de plugins/skills y escaneo AST cero-conflicto |
| `evolution care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Comprobaciones de salud de Hermes y reparación del servicio del gateway |
| `evolution update [--all \| --list \| --install-missing]` | Actualiza el plugin en los perfiles con los comandos propios de Hermes |
| `evolution system [check \| plan \| upgrade \| repair \| report]` | Planificación, actualización y reparación `apt` en Debian/Ubuntu (como root) |
| `evolution owner` · `skills` · `experiments` · `usage` · `schedule-digest` | Tus chats, rotación de skills, veredictos, coste y cron semanal |
