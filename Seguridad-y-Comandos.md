# Seguridad, Guardián Reforzado y Referencia de CLI

[English](Security-and-Commands) · **Español** · [Português (Brasil)](Seguranca-e-Comandos) · [Inicio de la Wiki](Home)

## 1. Límites de Seguridad y Privacidad (`0.14.3`)

- **Cero contenido de conversación almacenado:** Prompts, mensajes, argumentos de herramientas y líneas crudas de log jamás entran en SQLite. Solo contadores, identificadores filtrados de 32 caracteres, programas CLI de recuperación causal (`recovery_daily`), hashes de sesión, lecciones, decisiones y fragmentos redactados del reflector (`<= 300` caracteres, 14d) se guardan en `<perfil>/evolution/` (`0700` / `0600`).
- **Cero credenciales tocadas:** Jamás lee, consulta ni respalda `.env`, `*.env` ni `auth.json`. Abre `state.db` exclusivamente vía URI `?mode=ro` (Regla HX015 de Hermes). Los procesos hijos limpian `HERMES_YOLO_MODE`, `HERMES_YOLO` y `HERMES_ACP_AUTO_APPROVE`.
- **Escaneo de amenazas al restaurar memoria (`0.14.3`):** `memory_care.restore` verifica `_scan_memory_content` de Hermes 1.0 (`unsafe_content`) antes de restaurar entradas antiguas.
- **Decisiones exclusivas del operador y frontera de `config.yaml`:** Las aprobaciones/deshacer/ajustes verifican ancestros en `/proc`, cgroups y variables de sesión para rechazar cualquier shell del agente. Los dashboards sin inicio de sesión permanecen en solo lectura. Los ajustes que amplían confianza cuentan **únicamente** desde `config.yaml`, jamás desde `<perfil>/evolution/settings.json`.
- **Protección en Tiempo Real Reforzada (`guard.py`, `0.14.3`):** Inspecciona hasta `8` niveles anidados en `< 0,7 s`, extrayendo sustituciones de comando anidadas balanceadas, permitiendo sondas benignas `kill -0`, bloqueando señales letales y borrados en rutas protegidas en intérpretes inline (`python -c`, `node -e`, `ruby -e`, `perl -e`), y bloqueando subcomandos mutables `hermes evolution` invocados por el agente.

![Pestaña Settings en v0.14.3 mostrando Mode, fleet_managed y overlay_pins](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-settings-en.png)

## 2. Guía Rápida de Comandos

`hermes -p <perfil> evolution <comando> [--lang en|pt] [--format md|json]`

| Comando | Resumen |
|---|---|
| `evolution` / `evolution menu` | Menú interactivo de 15 pantallas (`status` en pipes o shells de agente) |
| `evolution status` | Atención prioritaria, Índice de Evolución en 5 partes (`0–100`), latencia `p50`/`p95` y salud |
| `evolution fleet [show \| check \| auto \| report \| schedule]` | Tabla multiperfil, Modo Auto global, informe 24h y cron diario |
| `evolution report [--days 7]` | Resumen semanal frente al periodo anterior |
| `evolution learn` | Pasada inmediata de aprendizaje |
| `evolution lessons [list \| review \| approve \| retire \| add \| export \| import]` | Gestiona y comparte lecciones (`%/llamada` o `/día`) |
| `evolution proposals [list \| approve <id> \| reject <id>]` | Revisa y aplica propuestas reversibles |
| `evolution decisions [list \| undo <id>]` | Historial de auditoría y deshacer en un paso |
| `evolution environment [show \| scan \| catalog]` | Auditoría multiperfil de plugins/skills y escaneo AST cero-conflicto de 51 hooks |
| `evolution care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Controles de salud de Hermes y reparación de la unidad del gateway |
| `evolution update [--all \| --list \| --install-missing]` | Actualiza el plugin en los perfiles vía comandos oficiales de Hermes |
| `evolution system [check \| plan \| upgrade \| repair \| report]` | Planificación, actualización y recuperación `apt` en Debian/Ubuntu (como root) |
| `evolution owner` · `skills` · `experiments` · `usage` · `schedule-digest` | Tus chats, rotación de skills, veredictos, coste y cron semanal |
