# Ciclo de Evolução e Índice (`0–100`)

O coração do **Atlas Evolution** é transformar falhas reais e repetidas do agente em melhorias concretas, medidas estatisticamente, sem guardar texto de conversas nem desperdiçar tokens.

---

## 1. Da Falha à Lição

1. **Observação barata (`35 ms` de orçamento SQLite WAL):** cada chamada de ferramenta registra apenas contadores diários e, em caso de erro nos turnos do dono, uma assinatura normalizada `(ferramenta, classe, detalhe_seguro)` — lendo apenas a exceção final de tracebacks e o trecho final de saídas longas.
2. **Derivação:** quando a mesma assinatura se repete em dias distintos nos turnos do dono:
   - Se houver modelo determinístico seguro (como `missing_arg`, `not_found`, `json_invalid`, `rate_limited`, `blocked_by_policy`), cria uma lição de uma frase (ativa em `lessons: auto`, ou aguardando aprovação em `suggest`).
   - Se não houver modelo fixo e o **refletor** estiver ligado (máx. 6 chamadas/dia por padrão via tarefa auxiliar `evolution_reflector` do Hermes), envia um trecho mascarado de até 300 caracteres e gera um rascunho em quarentena que **sempre aguarda aprovação humana**.
   - Recusas de aprovação (`approval_refused`) e falhas causadas por outros plugins (`plugin_fault`, `rewritten_command`) **nunca** viram lição.

---

## 2. Medição Estatística (Poisson) e Justiça na `0.14.2`

Uma lição só começa a ser medida **a partir do instante em que o agente realmente a leu** (`lesson_measure`: no prompt de sistema ou via `tool_hints`).

- **Veredicto `effective` formal:** exige que a taxa histórica antes da ativação preveja pelo menos **3,0 falhas esperadas** após a leitura, que a taxa tenha caído pela metade ou mais e que ver tão poucas falhas seja improvável por acaso (**teste de Poisson, `p <= 0,1`**).
- **Veredicto `ineffective`:** a falha continua ocorrendo no mesmo ritmo (3+ vezes em 14 dias) enquanto o agente lê a lição (aposentada automaticamente no Modo Auto).
- **Peso provisório na `0.14.2`:** lições ativas já lidas há **3+ dias** que cortaram a taxa de falha pela metade ou mais (por exemplo, zeraram o erro), mas ainda aguardam acumular `3,0` falhas esperadas de base, contribuem com **peso `0,5`** na subnota `lições` (com teto de `85` até existir pelo menos uma lição formalmente `effective`). Isso impede que um único recurso travado (`ineffective`) zere um manual inteiro que está funcionando na prática.
- **Compartilhamento entre perfis:** no Modo Auto, lições comprovadas (`effective`) num perfil são oferecidas aos outros perfis da mesma instalação (chegando como candidatas para aprovação).

---

## 3. O Índice de Evolução (`0–100`)

Calculado por perfil e por dia a partir de cinco dimensões, sem chamar nenhum modelo:

| Componente | O que mede |
|---|---|
| **Ferramentas (`tools`)** | Taxa de sucesso das chamadas de ferramentas do perfil. |
| **Turnos (`turns`)** | Proporção de turnos concluídos sem falha e dentro do limite de tempo (`slow_turn_seconds`). |
| **Você (`owner`)** | Sinais do dono nos chats e na CLI (correções e perguntas repetidas vs. interações normais/agradecimentos). |
| **Lições (`lessons`)** | Proporção de lições eficazes (incluindo peso provisório `0,5` das lições ativas que já reduziram erros por 3+ dias) sobre lições ineficazes. |
| **Saúde (`health`)** | Saúde operacional do Hermes e do banco de sessões. |

Quando o índice sobe ou cai, `insights.py` explica exatamente **qual componente moveu a nota e por quê** (ex.: `O que o moveu: lições 0 → 56`) e lista até **3 ações prioritárias** ordenadas pelos pontos que podem devolver ao índice, além de alertar picos de falha no mesmo dia (`failure_spike`).

---

## 4. Saúde das Skills e Curador

O plugin acompanha `skills/.usage.json` e o registro do curador automático do Hermes:
- Detecta skills em **churn** (reescritas repetidas pelo curador) ou **flip-flop** (indo e voltando entre versões) e, no Modo Auto, aplica `hermes -p <perfil> curator lock <skill>` (com desfazer via `curator unlock`).
- Mede o desfecho dos turnos por skill carregada (`skill_outcomes`), sinalizando skills cujos turnos falham ou exigem correção muito acima da média do perfil.
