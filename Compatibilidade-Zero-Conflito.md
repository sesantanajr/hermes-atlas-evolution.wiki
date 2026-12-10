# Hermes 1.0 e Compatibilidade Zero-Conflito

[English](Zero-Conflict-Compatibility) · [Español](Compatibilidad-Cero-Conflicto) · **Português (Brasil)** · [Início da Wiki](Home)

No Hermes Agent, vários plugins podem assinar `pre_llm_call` e `post_tool_call` de forma aditiva, **mas `transform_tool_result` (além de `transform_api_error_classification` e `pre_verify` no Hermes 1.0) mantém apenas o primeiro retorno diferente de `None`**. O Atlas Evolution `0.14.3` foi projetado para coexistência sub-milissegundo e zero-conflito do **Hermes `0.23.1` ao `1.0.0+`**.

## 1. Cessão Cooperativa e Pré-Aquecimento Assíncrono (`integration.py`, `hints.py`)

```mermaid
sequenceDiagram
    participant T as Chamada com Falha
    participant AE as Atlas Evolution (with_lesson)
    participant LP as Plugin Posterior (transform_tool_result)
    participant LLM as Próximo pre_llm_call

    T->>AE: status in ("error", "blocked") e não {"success": true}
    alt Plugin posterior ativo transforma erros nessa ferramenta (pré-aquecido)
        AE-->>LP: return None (cede o transform_tool_result em ~0 ms!)
        LP-->>LLM: Transformação do plugin posterior preservada intacta
        AE->>LLM: Entrega a dica de forma aditiva no pre_llm_call
    else Nenhum plugin posterior transforma erros nessa ferramenta
        AE-->>LLM: Anexa dica de 1 linha uma vez por sessão
    end
```

- **Zero trava fria no AST (`0.14.3`):** `compute_later_transforms()` pré-aquece em background na thread `_preload` e cede de forma conservadora se a configuração ainda não foi lida — zero varredura AST síncrona no meio do turno.
- **Estritamente em erros e seguro para JSON:** `hints.attach()` pula chamadas `ok` e recusa envelopes `{"success": true}`, deixando plugins só de sucesso (`atlas-token-cache`, `security-guidance`, `atlas-jev-research`) intactos.
- **Linhagem Multiplex do Hermes 1.0:** `_process_lineage` global no processo + fallback somente leitura no `state.db` preservam a confiança do dono entre `profile_routes` (`advanced-delegation`), `delegation.auto_resume` e rotinas continuadas da Inbox sem vazar para terceiros.

## 2. Scanner AST de 51 Hooks por Desfecho e `BoolOp` (`environment.py`, `knowledge/`)

A varredura estática analisa até `4 MB` dos arquivos `.py` de cada plugin via `ast` (sem importar nem executar):

| Camada de Análise | O que a `0.14.3` Entende | Resultado |
|---|---|---|
| **51 hooks do Hermes 1.0 e wrappers** | `register_hook` posicional/nomeado, wrappers `measured(...)`, `_tool_vars_of` por parâmetros reais | Escopo exato sem contaminação falsa de variáveis |
| **Disjunção por desfecho e `BoolOp`** | Guardas `BoolOp(Or/And)`, cadeias `elif`, plugins só de `ok` vs só de `error` | `atlas-token-cache` + `security-guidance` + `tool_hints` = **zero conflito** |
| **Reescritores, Skills Hub e `+local`** | Binários `atlas-rtk` / `rtk-rewrite`, `name` no frontmatter de `SKILL.md`, `.hub/lock.json`, SemVer 2.0, builds `+local` | Zero falsas lições `missing_dependency` ou sobrescrita de patches locais |

![Aba Ambiente na v0.14.3 mostrando doctor 1.0 offline e varredura zero-conflito](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-environment-pt.png)
