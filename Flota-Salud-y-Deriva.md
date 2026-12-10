# Flota, Salud y Deriva Post-Actualización

[English](Fleet-Health-and-Drift) · **Español** · [Português (Brasil)](Frota-Saude-e-Deriva) · [Inicio de la Wiki](Home)

Supervisa todos los perfiles de una instalación **Hermes Agent (`0.23.1` – `1.0.0+`)** desde una sola pantalla — sin invocar al agente ni gastar tokens.

## 1. Vista Unificada de Flota y Drenaje Cortés (`hermes evolution fleet`)

![Pestaña Fleet del panel en v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-fleet-en.png)

- **Todos los perfiles en una tabla:** Versión del plugin, modo (`Auto`, `Assist`, `Manual`, `config unread`, `off`), antigüedad de la última pasada, lecciones activas/en espera, fallos en 7d, turnos en 7d (y lentos) y acciones automáticas en 7d.
- **Modo Auto global con un comando:** `hermes -p default evolution fleet auto on` activa el Modo Auto en todos los perfiles vía `hermes config set`, guardando los ajustes previos para `fleet auto off` (respetando `fleet_managed: false`).
- **Drenaje cortés (`polite drain`, `0.14.3`):** Pospone automáticamente las pasadas en segundo plano mientras `hermes update` está drenando o actualizando (`gateway_state: "draining"` / `.updating`).
- **Memoria del gateway vs. presupuesto de caché:** Compara memoria RSS/Anon, `MemoryHigh`/`MemoryMax` de systemd y límites cgroup v2 frente al presupuesto `agent_cache`.

![Salida en terminal de hermes evolution fleet en v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/terminal-fleet-en.png)

## 2. Cuidado de Deriva Post-Actualización (`drift.py`)

Tras cada `hermes update` (y cada 6 horas), el perfil líder verifica:
1. **Overlays en tiempo de ejecución obsoletos:** Módulos cargados fuera del árbol de Hermes (`runtime-overlays.json`) cuyo archivo original cambió.
2. **Pines SHA-256 (`overlay_pins`):** Lee (jamás ejecuta) tus scripts constructores (`EXPECTED = "<sha256>"`) y alerta cuando el archivo de Hermes cambió.
3. **Stashes git y plugins desactivados:** Cambios locales guardados en stashes y plugins apagados durante una actualización.
4. **Procedencia `.git` de plugins (`drift_plugin_provenance`):** Señala plugins cuya carpeta perdió `.git` según recibos `plugin-check`.

## 3. Doctor 1.0 Offline Diario, OverlayFS y `apt` en Linux

![Pestaña Health en v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-health-en.png)

- **`hermes doctor` 1.0 Offline (`0.14.3`):** Reconoce los controles de Hermes 1.0 (`custom_providers`, `retired_session_reset`, `dashboard_sign_in`), aísla claves ausentes en `tool_keys`, omite controles globales en perfiles secundarios, adopta el `system_check` más reciente del líder y comprueba `/proc/<pid>/fd` en contenedores OverlayFS.
- **Reparación de la unidad del gateway:** `hermes -p default evolution care fix-gateway` corrige `status=203/EXEC` cuando Hermes reemplaza su Python integrado, guardando copia `.bak` para `care undo-gateway`.
- **Actualizaciones Debian/Ubuntu seguras:** `evolution system check | plan | upgrade | repair | report` (como root) corre dentro de una unidad systemd dedicada con respaldo de `/etc` y verificación de servicios.
