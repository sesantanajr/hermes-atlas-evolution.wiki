# Primeros Pasos

[English](Getting-Started) · **Español** · [Português (Brasil)](Primeiros-Passos) · [Inicio de la Wiki](Home)

Configura **Atlas Evolution `0.14.2`** en un perfil individual o en toda una instalación multiperfil de Hermes en menos de cinco minutos.

## 1. Requisitos

- **Hermes Agent `>= 0.23.1`** (verificado hasta `0.23.6`, listo para gateway multiperfil).
- `git` (utilizado por el instalador oficial de plugins de Hermes).
- Cero dependencias externas en Python (solo biblioteca estándar de Python `3.11–3.14`).

## 2. Instalación

```bash
# Un perfil — desde el Catálogo de Plugins de Hermes (versión revisada)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution

# O directamente desde GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable

# Todos los perfiles a la vez — vía install.sh (ejecuta solo comandos propios de Hermes; ayuda en español)
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --yes --install-missing
```

La instalación se carga en caliente en un gateway en ejecución sin reiniciarlo. Dos minutos tras cargar (o al instante con `hermes -p default evolution learn`), la primera pasada reproduce hasta **14 días** del historial local (`state.db`, solo lectura) para arrancar con métricas y lecciones reales.

## 3. Explora el Menú de Terminal y el Panel Web

![Menú interactivo de 15 pantallas en terminal en v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/terminal-menu-en.png)

```bash
hermes -p default evolution                # menú interactivo de 15 pantallas en terminal
hermes -p default evolution fleet          # todos los perfiles, memoria del gateway y deriva post-actualización
hermes -p default evolution fleet auto on  # Modo Auto en todos los perfiles (deshacer: fleet auto off)
hermes -p default evolution owner          # registra tus IDs en Telegram / Discord / API
```

![Vista general del panel en v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-overview-en.png)

Siguientes pasos: [Ciclo de Evolución e Índice](Ciclo-de-Evolucion-e-Indice) · [Compatibilidad Cero-Conflicto](Compatibilidad-Cero-Conflicto)
