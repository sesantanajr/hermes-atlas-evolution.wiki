![Atlas Evolution](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/banner.jpg)

# Hermes Atlas Evolution · Wiki (`v0.14.2`)

**English:** Zero-conflict self-improvement, multi-profile fleet observability, post-update drift care, and reversible maintenance for Hermes Agent (`>= 0.23.1`).
**Español:** Automejora sin conflictos, observabilidad multiperfil de flota, detección de deriva post-actualización y mantenimiento reversible para Hermes Agent (`>= 0.23.1`).
**Português (Brasil):** Automelhoria zero-conflito, observabilidade multiperfil da frota, detecção de deriva pós-atualização e cuidado reversível para o Hermes Agent (`>= 0.23.1`).

---

## Choose Your Language · Elige tu Idioma · Escolha seu Idioma

| Topic / Tema / Tópico | English | Español | Português (Brasil) |
|---|---|---|---|
| **1. Quick Start & Fleet Setup** | [Getting Started](Getting-Started) | [Primeros Pasos](Primeros-Pasos) | [Primeiros Passos](Primeiros-Passos) |
| **2. Evolution Loop & Index (`0–100`)** | [Evolution Loop & Index](Evolution-Loop-and-Index) | [Ciclo de Evolución e Índice](Ciclo-de-Evolucion-e-Indice) | [Ciclo de Evolução e Índice](Ciclo-de-Evolucao-e-Indice) |
| **3. Zero-Conflict Plugin Coexistence** | [Zero-Conflict Compatibility](Zero-Conflict-Compatibility) | [Compatibilidad Cero-Conflicto](Compatibilidad-Cero-Conflicto) | [Compatibilidade Zero-Conflito](Compatibilidade-Zero-Conflito) |
| **4. Fleet, Health, Memory & Drift** | [Fleet, Health & Drift](Fleet-Health-and-Drift) | [Flota, Salud y Deriva](Flota-Salud-y-Deriva) | [Frota, Saúde e Deriva](Frota-Saude-e-Deriva) |
| **5. Security, Guard & CLI Reference** | [Security & Commands](Security-and-Commands) | [Seguridad y Comandos](Seguridad-y-Comandos) | [Segurança e Comandos](Seguranca-e-Comandos) |

---

## At a Glance (`v0.14.2`)

![Dashboard Overview in v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-overview-en.png)

```bash
# Install from the Hermes catalog or GitHub, then inspect your fleet
hermes plugins install hermes-atlas-evolution && hermes plugins enable hermes-atlas-evolution
hermes -p default evolution fleet
hermes -p default evolution
```

- **Zero dependencies:** Python `3.11–3.14` standard library only; CI-verified on Linux, macOS, and Windows.
- **Zero conflict:** Cooperative `transform_tool_result` deferral + outcome-aware AST analysis (`ok` vs `error`).
- **Zero telemetry & zero network of its own:** Local SQLite WAL (`35 ms` hook budget, `250 ms` read-only prompt reads), `.env` / `auth.json` untouched.
