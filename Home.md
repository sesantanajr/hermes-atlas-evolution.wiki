![Atlas Evolution](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/banner.jpg)

# Hermes Atlas Evolution · Wiki (`v0.14.3`)

**English:** Causal self-improvement, sub-millisecond multi-profile fleet observability, zero-conflict plugin coexistence, post-update drift care, and reversible maintenance for **Hermes Agent (`0.23.1` – `1.0.0+`)**.
**Español:** Automejora causal, observabilidad sub-milisegundo multiperfil de flota, coexistencia cero-conflicto, detección de deriva post-actualización y mantenimiento reversible para **Hermes Agent (`0.23.1` – `1.0.0+`)**.
**Português (Brasil):** Automelhoria causal, observabilidade sub-milissegundo multiperfil da frota, coexistência zero-conflito, detecção de deriva pós-atualização e cuidado reversível para o **Hermes Agent (`0.23.1` – `1.0.0+`)**.

---

## Choose Your Language · Elige tu Idioma · Escolha seu Idioma

| Topic / Tema / Tópico | English | Español | Português (Brasil) |
|---|---|---|---|
| **1. Quick Start, Fleet Setup & `0.14.3` Upgrade** | [Getting Started](Getting-Started) | [Primeros Pasos](Primeros-Pasos) | [Primeiros Passos](Primeiros-Passos) |
| **2. Causal Evolution Loop & 5-Part Index (`0–100`)** | [Evolution Loop & Index](Evolution-Loop-and-Index) | [Ciclo de Evolución e Índice](Ciclo-de-Evolucion-e-Indice) | [Ciclo de Evolução e Índice](Ciclo-de-Evolucao-e-Indice) |
| **3. Hermes 1.0 & Zero-Conflict Plugin Coexistence** | [Zero-Conflict Compatibility](Zero-Conflict-Compatibility) | [Compatibilidad Cero-Conflicto](Compatibilidad-Cero-Conflicto) | [Compatibilidade Zero-Conflito](Compatibilidade-Zero-Conflito) |
| **4. Fleet, Polite Drain, Memory & Drift** | [Fleet, Health & Drift](Fleet-Health-and-Drift) | [Flota, Salud y Deriva](Flota-Salud-y-Deriva) | [Frota, Saúde e Deriva](Frota-Saude-e-Deriva) |
| **5. Hardened Security, Guard & CLI Reference** | [Security & Commands](Security-and-Commands) | [Seguridad y Comandos](Seguridad-y-Comandos) | [Segurança e Comandos](Seguranca-e-Comandos) |

---

## At a Glance (`v0.14.3`)

![Dashboard Overview in v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-overview-en.png)

```bash
# Install from the Hermes catalog or GitHub, then inspect your fleet
hermes plugins install hermes-atlas-evolution && hermes plugins enable hermes-atlas-evolution
hermes -p default evolution fleet
hermes -p default evolution
```

- **Zero dependencies:** Python `3.11–3.14` standard library only (including `yaml_lite`); CI-verified on Linux, macOS, and Windows.
- **Sub-millisecond hot path:** `8 ms` optimistic savepoint-free WAL batching, off-thread AST prewarm, and single-connection `?mode=ro` reads.
- **Hermes 1.0 & Zero-Conflict:** Multiplex `profile_routes` & `auto_resume` lineage, prompt-cache-safe `lesson.id` ordering, cooperative `transform_tool_result` deferral, and 51-hook outcome-aware AST scanning.
- **Zero telemetry & zero network of its own:** `.env` / `auth.json` untouched, `plugin-guard-v16` install scan `safe`.
