# Flota, Salud y Deriva Post-Actualización

[English](Fleet-Health-and-Drift) · **Español** · [Português (Brasil)](Frota-Saude-e-Deriva) · [Inicio de la Wiki](Home)

Supervisa todos los perfiles de una instalación Hermes desde una sola pantalla — sin invocar al agente ni consumir tokens.

## 1. Vista Unificada de Flota (`hermes evolution fleet`)

![Pestaña Fleet del panel en v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-fleet-en.png)

- **Todos los perfiles en una tabla:** Versión del plugin, modo (`Auto`, `Assist`, `Manual`, `config unread`, `off`), antigüedad de la última pasada, lecciones activas/pendientes, fallos 7d, turnos 7d (y lentos) y acciones automáticas 7d.
- **Interruptor Auto para toda la flota:** `hermes -p default evolution fleet auto on` activa el Modo Auto en cada perfil vía `hermes config set`, guardando los valores previos de cada perfil para `fleet auto off` (respetando `fleet_managed: false`).
- **Memoria del gateway vs. presupuesto de caché:** Compara memoria RSS/Anon, `MemoryHigh`/`MemoryMax` de systemd y límites cgroup v2 frente al presupuesto `agent_cache` de Hermes, sugiriendo ajustes exactos cuando los picos expulsan conversaciones.

![Salida en terminal de hermes evolution fleet en v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/terminal-fleet-en.png)

## 2. Control de Deriva Post-Actualización (`drift.py`)

Tras cada `hermes update` (y cada 6 horas), el perfil líder verifica:
1. **Overlays en memoria obsoletos:** Módulos cargados fuera del árbol de Hermes (`runtime-overlays.json`) cuyo archivo original cambió.
2. **Pines SHA-256 de generadores (`overlay_pins`):** Lee (jamás ejecuta) tus scripts generadores (`EXPECTED = "<sha256>"`) y alerta cuando el archivo de Hermes cambió.
3. **Stashes estacionados y plugins desactivados:** Cambios locales guardados en git stash y plugins apagados durante una actualización.
4. **Deriva de procedencia de plugins (`drift_plugin_provenance`, `0.14.2`):** Marca plugins cuya carpeta perdió `.git` según recibos `plugin-check`, evitando que `plugins update` los omita sin aviso.

## 3. Doctor Diario Offline, Reparación del Gateway y `apt` en Linux

![Pestaña Health en v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-health-en.png)

- **`hermes doctor` offline:** Corre 1×/día por perfil activo en un proceso aislado de `120 s` (sin red/SSH/contenedores, en pausa bajo `600 MB` de RAM libre).
- **Reparación de la unidad del gateway:** `hermes -p default evolution care fix-gateway` corrige `status=203/EXEC` cuando Hermes reemplaza su Python integrado, guardando copia `.bak` para `care undo-gateway`.
- **Actualizaciones Debian/Ubuntu seguras:** `evolution system check | plan | upgrade | repair | report` corre como root en una unidad systemd aislada con copia de `/etc` y verificación posterior de servicios.
