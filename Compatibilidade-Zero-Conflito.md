# Compatibilidade Zero-Conflito

[English](Zero-Conflict-Compatibility) · [Español](Compatibilidad-Cero-Conflicto) · **Português (Brasil)** · [Início da Wiki](Home)

No Hermes Agent, múltiplos plugins podem assinar `pre_llm_call` e `post_tool_call` de forma aditiva, **mas `transform_tool_result` mantém apenas a primeira mudança diferente de `None`**. O Atlas Evolution `0.14.2` foi projetado para nunca sobrescrever nem bloquear seus outros plugins — e nunca disparar falsos alarmes de conflito.

## 1. Cessão Cooperativa em Tempo de Execução (`integration.py`, `hints.py`)

```mermaid
sequenceDiagram
    participant T as Ferramenta com Falha
    participant AE as Atlas Evolution (with_lesson)
    participant LP as Plugin Posterior (transform_tool_result)
    participant LLM as Próximo pre_llm_call

    T->>AE: status in ("error", "blocked") e não {"success": true}
    alt Plugin ativo carregado depois transforma falhas desta ferramenta
        AE-->>LP: return None (cede o transform_tool_result!)
        LP-->>LLM: Transformação do plugin posterior preservada intacta
        AE->>LLM: Entrega a dica de forma aditiva no pre_llm_call
    else Nenhum plugin posterior transforma falhas desta ferramenta
        AE-->>LLM: Anexa dica curta de 1 linha uma vez por sessão
    end
```

- **Desligado por padrão (`tool_hints: false`):** `transform_tool_result` nem sequer é registrado a menos que você ative `tool_hints: true` no `config.yaml`.
- **Estritamente em falhas e seguro para JSON:** Mesmo com `tool_hints: true`, `hints.attach()` ignora chamadas `ok` e recusa envelopes JSON com `{"success": true}` — preservando plugins que atuam só em sucesso (`security-guidance`, enriquecedores de pesquisa, caches de leitura).
- **Cessão cooperativa automática:** Se um plugin habilitado carregado *depois* do `hermes-atlas-evolution` também transforma resultados não-`ok` (`"error"` ou `"any"`) naquela ferramenta, `with_lesson` retorna `None` em `transform_tool_result` e entrega a dica aditivamente no próximo `pre_llm_call`.

## 2. Análise Estática AST por Desfecho e Predicados Regex (`environment.py`, `radar.py`)

A varredura estática lê até `4 MB` dos arquivos `.py` de cada plugin via `ast` (sem jamais importar ou executar código):

| Camada de Análise | O que a `0.14.2` Compreende | Resultado |
|---|---|---|
| **Desembrulho de wrappers** | `measured("transform_tool_result", plugin.with_lesson)` e `self.<helper>(tool_name)` | Escopo exato em vez de `unclear` |
| **Disjunção de desfechos** | `status not in OK_SET`, `payload.get("success") is not True`, `"error" in parsed` vs. guardas só de erro | Só `ok` + só `error` = **zero conflito** |
| **Predicados regex multi-helper** | Constantes `frozenset`/`set` + regexes `re.compile` de permissão/veto (`VERBOS_LEITURA`, `VETO_EFEITO`) | Caches de leitura vs. alertas de escrita (`write_file`/`patch`) = **zero conflito** |
| **Preservação `+local` e `--ref`** | Versões patchadas SemVer `+local` (`0.8.0+atlas.1`) e pinos `--ref` alinhados | Patches locais preservados; zero loops |

![Aba Ambiente na v0.14.2 com doctor por perfil e detecção real de sobreposição](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-environment-pt.png)
