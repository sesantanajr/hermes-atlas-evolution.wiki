# Ciclo de Evolução e Índice

[English](Evolution-Loop-and-Index) · [Español](Ciclo-de-Evolucion-e-Indice) · **Português (Brasil)** · [Início da Wiki](Home)

Como o Atlas Evolution transforma falhas repetidas em lições estatisticamente medidas e calcula uma nota diária transparente de `0–100` por perfil.

## 1. Arquitetura em Malha Fechada

```mermaid
flowchart LR
    A["Hooks do Hermes + Histórico 14d"] --> B["22 Classes de Falha (Sem Texto Privado)"]
    B --> C["14 Padrões Fixos"]
    B -.-> D["Refletor (<= 6/dia, Redigido)"]
    C --> E["Manual de Lições (Ativas / Candidatas)"]
    D -.->|"Quarentena"| E
    E --> F["Prompt de Sistema e Dicas Cooperativas"]
    B --> G["Medição Poisson e Índice de Evolução"]
    G --> H["Propostas Reversíveis e Aposentadoria Auto"]
```

1. **Classificação segura:** Chamadas com falha viram `(ferramenta, classe_de_falha, detalhe_filtrado)`. Texto de conversa, prompts e argumentos brutos nunca são gravados.
2. **Padrões Fixos e Refletor em Quarentena:** Uma assinatura repetida `>= 3` vezes em `>= 2` sessões ou dias ativa uma lição de padrão fixo (após 2 ocorrências nos seus próprios turnos em `lessons: auto`). Falhas sem padrão ganham rascunho JSON do refletor (`<= 300` caracteres redigidos) que permanece em **quarentena** até sua aprovação.
3. **Medição real (`lesson_measure`):** Medida desde o instante em que o agente lê a lição pela primeira vez:
   - **Eficaz (`ajuda`):** Linha de base prevê `>= 3,0` falhas após exposição e as falhas caem com Poisson unilateral `p < 0,10`.
   - **Crédito provisório (`0.14.2`):** Lições ativas lidas há `>= 3` dias que reduzem a taxa de falha em `>= 50%` somam peso `0,5` enquanto acumulam amostra completa.
   - **Aposentada (`auto`):** Lições sem redução após `>= 30` chamadas ou cuja ferramenta fica 30 dias sem uso são aposentadas sozinhas.

![Aba Lições na v0.14.2 com busca instantânea e reduções medidas de falhas](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-lessons-pt.png)

## 2. O Índice de Evolução (`0–100`)

| Componente | Peso | O que mede | Amostra mín. (7d) |
|---|---:|---|---|
| `tools` | `30%` | Chamadas de ferramentas sem falha | `40` chamadas |
| `turns` | `25%` | Turnos concluídos e sem lentidão | `20` turnos |
| `feedback` | `15%` | Correções suas vs. sinais positivos | `20` turnos seus |
| `lessons` | `15%` | Lições eficazes (`1,0`) + provisórias 3d (`0,5`) | `1` lição |
| `health` | `15%` | Gateway, SQLite WAL, contexto, plugins | Leitura ativa |

## 3. Modos e Propostas

- **Assistido** *(padrão)*: Remove entradas idênticas entre `MEMORY.md` e `USER.md` (com backup); todo o resto vira proposta.
- **Auto** *(você liga)*: Também trava skills reescritas em excesso, aposenta lições ineficazes, move pastas `.install-*` quebradas para a lixeira (30d), repara o Python do serviço do gateway quando morto, roda `hermes pm gc` semanal quando seguro e instala o plugin pelo catálogo em perfis ativos.
- **Manual**: Apenas mede e propõe.

![Aba Propostas na v0.14.2 com filtro instantâneo e etiquetas de risco](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-proposals-pt.png)
