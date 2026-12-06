# Atlas Evolution · Wiki Oficial / Official Wiki

**A camada de automelhoria, saúde e cuidado multiperfil do Hermes Agent — sem gastar tokens e sem entrar em conflito com nenhum plugin.**  
**The self-improvement, health, and multi-profile care layer for Hermes Agent — zero token overhead and zero plugin conflicts.**

[![Release v0.14.2](https://img.shields.io/badge/release-v0.14.2-2ea44f)](https://github.com/sesantanajr/hermes-atlas-evolution/releases/tag/v0.14.2)
[![Hermes Agent >= 0.23.1](https://img.shields.io/badge/Hermes%20Agent-%E2%89%A5%200.23.1-6f42c1)](https://github.com/NousResearch/hermes-agent)
[![Python 3.11-3.14](https://img.shields.io/badge/python-3.11%20%E2%80%93%203.14-3776ab)](https://github.com/sesantanajr/hermes-atlas-evolution)

---

```mermaid
flowchart LR
    A["Turnos e Ferramentas (Hooks)"] --> B["Observador SQLite WAL (35 ms)"]
    B --> C["Rodada de Aprendizado (Autopilot)"]
    C --> D["Lições Medidas (Poisson + Índice 0-100)"]
    C --> E["Saúde, Doctor Offline e Memória do Gateway"]
    C --> F["Frota Multiperfil e Deriva Pós-Update"]
    D --> G["Prompt / Dica Cooperativa Zero-Conflito"]
    E --> H["Menu Terminal (15 telas) + Aba Evolution Web"]
    F --> H
```

---

## Navegação em Português (Brasil)

| Guia | O que você encontra |
|---|---|
| **[Primeiros Passos](Primeiros-Passos)** | Instalação (Catálogo, GitHub, `install.sh` para todos os perfis), modos **Assistido**, **Auto** e **Manual**, configuração de dono e painel web. |
| **[Ciclo de Evolução e Índice](Ciclo-de-Evolucao-e-Indice)** | Como falhas recorrentes viram lições de uma frase, teste estatístico de Poisson, subnota provisória no Índice de Evolução (`0–100`), refletor e saúde de skills. |
| **[Compatibilidade Zero-Conflito](Compatibilidade-Zero-Conflito)** | Arquitetura da `0.14.2`: desfechos disjuntos (`ok` vs `error`), análise estática de múltiplos helpers e predicados regex, cessão cooperativa em tempo de execução (`transform_tool_result` → `pre_llm_call`), commits fixados no líder e preservação de builds `+local`. |
| **[Frota, Saúde e Deriva](Frota-Saude-e-Deriva)** | `hermes evolution fleet`, Modo Auto para toda a frota, memória do gateway contra o orçamento, deriva pós-atualização (`overlay_pins`, stashes, `plugin-check`), `hermes doctor` offline e atualizações Linux (`apt`). |
| **[Segurança e Comandos](Seguranca-e-Comandos)** | Modelo de ameaça, Proteção do Hermes (`pre_tool_call`), política de zero leitura de credenciais (`.env`, `auth.json`), retenção de dados e referência completa de comandos. |

### Destaques da Versão `0.14.2`

- **Zero conflito com qualquer plugin do ecossistema Hermes:** analisa desfechos disjuntos (`ok` vs `error`), desembrulha callbacks em wrappers, acompanha múltiplos helpers com predicados/regex e, quando outro plugin carregado depois também transforma erros da mesma ferramenta, **cede o `transform_tool_result` em tempo de execução** e entrega a lição de forma aditiva via `pre_llm_call`.
- **Latência mínima e SQLite não bloqueante:** respeita o `busy_timeout` exato de cada caminho (`35 ms` nos ganchos, `250 ms` `mode=ro` na seção de prompt, `5 s` nos comandos), reutiliza cache de prompt sem reexecutar subconsultas quando as lições ativas não mudaram e pondera o `p50`/`p95` pelo volume de chamadas.
- **Frota multiperfil inteligente:** preserva builds locais com sufixo SemVer/PEP 440 (`+atlas.1`, `+local`), reconhece cópias fixadas (`--ref`) que já estão no commit do perfil líder, espalha os minutos dos crons semanais (`01`–`55`), detecta deriva de origem de plugins (`pm_*-plugin-check-*.json`) e protege leituras de `config.yaml` em escopos hospedados (`ScopeSwitchRefused`).

---

## Navigation in English

| Guide | What it covers |
|---|---|
| **[Getting Started](Getting-Started)** | Installation (Catalog, GitHub, `install.sh` across multi-profile fleets), **Assist**, **Auto**, and **Manual** modes, owner identity, and the Web Dashboard. |
| **[Evolution Loop & Index](Evolution-Loop-and-Index)** | How recurring tool failures become one-sentence lessons, Poisson statistical verdicts, provisional Evolution Index (`0–100`) scoring, reflector drafts, and skill churn. |
| **[Zero-Conflict Compatibility](Zero-Conflict-Compatibility)** | Deep dive into `0.14.2`: outcome-disjoint transforms (`ok` vs `error`), multi-helper & regex-predicate AST analysis, runtime cooperative deferral (`transform_tool_result` → `pre_llm_call`), lead-commit pin alignment, and `+local` build preservation. |
| **[Fleet, Health & Drift](Fleet-Health-and-Drift)** | `hermes evolution fleet`, fleet-wide Auto mode, gateway memory vs. cache budget, post-update drift (`overlay_pins`, stashes, `plugin-check` provenance), offline `hermes doctor`, and Linux `apt` care. |
| **[Security & Commands](Security-and-Commands)** | Threat model, Runtime Guard (`pre_tool_call`), zero-credential-touch guarantee (`.env`, `auth.json`), retention windows, and full CLI/Menu/Dashboard reference. |
