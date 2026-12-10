# Primeros Pasos

[English](Getting-Started) · **Español** · [Português (Brasil)](Primeiros-Passos) · [Inicio de la Wiki](Home)

Configura o actualiza **Atlas Evolution `0.14.3`** en un solo perfil o en toda una instalación multiperfil de **Hermes Agent (`0.23.1` – `1.0.0+`)** en menos de cinco minutos.

## 1. Requisitos

- **Hermes Agent `>= 0.23.1`** (optimizado hasta **`1.0.0+` "The Olympus Release"**, listo para el gateway multiplex de proceso único).
- `git` (utilizado por el instalador oficial de plugins de Hermes).
- Cero dependencias externas de Python (solo biblioteca estándar de Python `3.11–3.14`, incluyendo `yaml_lite` autónomo).

## 2. Instalar o Actualizar a `0.14.3`

```bash
# Un perfil — desde el catálogo oficial de Hermes (pin revisado)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution

# O directamente desde GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable

# Todos los perfiles a la vez — vía install.sh o evolution update
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --yes --install-missing
# O cuando ya está instalado en default:
hermes -p default evolution update --all --yes
```

La instalación se activa en caliente sin reiniciar el gateway y precarga en segundo plano los metadatos AST de transformaciones. Dos minutos después de cargar (o al instante con `hermes -p default evolution learn`), la primera pasada reproduce hasta **14 días** del historial local `state.db` vía URI `?mode=ro` para arrancar con métricas y lecciones reales.

## 3. Explora el Menú de Terminal y el Panel Web

![Menú interactivo de 15 pantallas en terminal en v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/terminal-menu-en.png)

```bash
hermes -p default evolution                # menú interactivo de 15 pantallas en terminal
hermes -p default evolution fleet          # todos los perfiles, memoria del gateway y deriva
hermes -p default evolution fleet auto on  # Modo Auto en todos los perfiles (deshacer: fleet auto off)
hermes -p default evolution owner          # registra tus IDs de Telegram / Discord / API
```

![Vista general del panel en v0.14.3 con el desglose de las 5 partes del Índice de Evolución](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-overview-en.png)

Siguiente: [Ciclo de Evolución e Índice](Ciclo-de-Evolucion-e-Indice) · [Compatibilidad Cero-Conflicto](Compatibilidad-Cero-Conflicto)
