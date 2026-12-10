# Ciclo de Evolução e Índice

[English](Evolution-Loop-and-Index) · [Español](Ciclo-de-Evolucion-e-Indice) · **Português (Brasil)** · [Início da Wiki](Home)

Como o Atlas Evolution `0.14.3` rastreia recuperações causais no mesmo turno, transforma erros repetidos em lições medidas amigas do cache de prompt e calcula uma nota diária transparente de `0–100` em 5 partes por perfil.

## 1. Arquitetura Causal em Malha Fechada

```mermaid
flowchart LR
    A["Hooks do Hermes + Histórico 14d"] --> B["Assinaturas Limpas e Recuperações Causais"]
    B --> C["14 Padrões Fixos Concisos"]
    B -.-> D["Refletor (<= 6/dia, Prioridade Causal)"]
    C --> E["Manual Determinístico (Ordenado por ID)"]
    D -.->|"Quarentena"| E
    E --> F["Prompt Amigo do Cache e Dicas Cooperativas"]
    B --> G["Avaliação Poisson / Provisória e Índice 5 Partes"]
    G --> H["Propostas Reversíveis e Aposentadoria Auto"]
```

1. **Classificação limpa e causal:** Chamadas com falha viram `(ferramenta, classe, dica_filtrada)` sem nenhum texto de conversa gravado. Saída `1` benigna de `grep`/`rg`/`diff`/`cmp` é ignorada, dicas `command_failed` levam o programa CLI (`git_exit_128`, `rg_exit_2`) e recuperações erro→sucesso no mesmo turno (`recovery_daily`) indicam ao refletor qual comando resolveu a falha.
2. **Manual amigo do cache e Refletor em Quarentena:** As lições top-K são ordenadas por `lesson.id` para proteger `prompt_caching.cache_ttl: auto`. Erros sem padrão fixo recebem rascunho validado em JSON (`<= 300` caracteres redigidos) que fica em **quarentena** até sua aprovação.
3. **Medição real e provisória com unidade explícita (`lesson_measure`):** Medida desde a primeira leitura (`%/chamada` ou `/dia`):
   - **Eficaz (`ajuda`):** Linha de base prevê `>= 3,0` falhas e a queda atinge Poisson unilateral `p < 0,10`.
   - **Medição provisória ao vivo (`0.14.3`):** `evaluate()` grava `rate_before`, `rate_after` e `basis` enquanto `verdict` é `None`; lições lidas há `>= 3` dias com corte `>= 50%` mostram `medindo (...)` e somam peso `0,5` (teto `85`).
   - **Memória, skills e confundimento:** Aponta contradições numéricas (`conflict`), valida restaurações contra ameaças (`unsafe_content`), estratifica skills em turnos com ferramentas (`with_tools`) e marca pacotes `>= 5` mudanças como `confounded`.

![Aba Lições na v0.14.3 com efeitos medidos por chamada](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-lessons-pt.png)

## 2. O Índice de Evolução em 5 Partes (`0–100`)

| Parte | Peso | O que acompanha | Amostra mín. (7d) |
|---|---:|---|---|
| `tools` | `30%` | Chamadas de ferramentas sem erro | `40` chamadas |
| `turns` | `25%` | Turnos interativos concluídos e sem lentidão | `20` turnos |
| `you` | `20%` | Baixas correções e perguntas repetidas | `20` turnos interativos |
| `lessons` | `10%` | Lições eficazes (`1,0`) + provisórias 3d (`0,5`) | `1,0` peso |
| `health` | `15%` | Gateway, SQLite WAL, disco/memória/swap e sistema | Leitura ativa |

## 3. Modos e Propostas

- **Assistido** *(padrão)*: Remove duplicatas idênticas entre `MEMORY.md` e `USER.md` (com backup); todo o resto vira proposta.
- **Auto** *(opcional)*: Também trava skills instáveis do curador, aposenta lições ineficazes, move pastas `.install-*` quebradas para a lixeira (30d), repara o Python morto do serviço do gateway, roda `hermes pm gc` semanal quando seguro e instala o plugin pelo catálogo em perfis ativos.
- **Manual**: Apenas mede e propõe.

![Aba Propostas na v0.14.3 com filtro instantâneo e selos de risco](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-proposals-pt.png)
