# Compatibilidade Zero-Conflito (`0.14.2`)

Em ambientes reais do Hermes Agent — com dezenas de plugins ativos simultaneamente (caches de tokens, sanitizadores de terminal, avaliadores de busca web como Jev, guardiões de segurança como `security-guidance`, roteadores de skills e guardas MCP) — o maior desafio de um plugin de evolução é **melhorar o agente sem jamais interferir, silenciar ou competir com nenhum outro plugin**.

Na versão `0.14.2`, o **Atlas Evolution** introduz uma arquitetura de compatibilidade em duas camadas (**tempo de execução cooperativo** + **análise estática profunda por AST**) que elimina conflitos reais e falsos positivos.

---

## 1. Como funciona o `transform_tool_result` no Hermes

No Hermes Agent (`0.23.1+`), ganchos como `pre_llm_call` são **aditivos** (o Hermes concatena os textos devolvidos por todos os plugins com `\n\n`).  
Já os ganchos de transformação (`transform_tool_result`, `transform_terminal_output`, `transform_llm_output`) seguem a regra **first-wins**:

1. Os plugins habilitados são ordenados por ondas de `requires_plugins` e, dentro de cada onda, em ordem alfabética pelo `name` do manifesto.
2. O Hermes executa os callbacks e mantém **apenas a primeira `str` não nula** devolvida; callbacks que retornam `None` passam a vez adiante sem alterar o resultado.

---

## 2. Coexistência em Tempo de Execução (Zero Perda de Transformações)

Quando `tool_hints: true` está ligado na configuração do Hermes, o callback `with_lesson` do Atlas Evolution segue três garantias estritas:

```mermaid
flowchart TD
    A["Resultado de Ferramenta Chega em transform_tool_result"] --> B{"status é error ou blocked, e JSON != success:true?"}
    B -- "Não (chamada bem-sucedida)" --> C["Retorna None imediatamente (0 interferência em caches, buscadores e avisos de escrita)"]
    B -- "Sim (falha real com lição ativa)" --> D{"Algum plugin carregado DEPOIS do Atlas Evolution transforma erros desta ferramenta?"}
    D -- "Não" --> E["Anexa a lição diretamente ao resultado da ferramenta no mesmo turno"]
    D -- "Sim (ex.: redator/transformador de erros posterior)" --> F["Cede a vez (retorna None) para preservar o outro plugin e entrega a lição via pre_llm_call aditivo"]
```

1. **Plugins carregados antes (`a`..`g`, como `atlas-jev-research` e `atlas-token-cache`):** já rodam antes do Atlas Evolution. Se devolverem uma transformação, o Hermes usa a deles; se devolverem `None` (como sempre ocorre em falhas), o Atlas Evolution entrega a dica.
2. **Plugins de sucesso carregados depois (como `security-guidance`):** o Atlas Evolution atua exclusivamente em `status in ("error", "blocked")` e recusa envelopes JSON com `{"success": true}`, nunca competindo com plugins que inspecionam chamadas bem-sucedidas.
3. **Plugins de erro carregados depois (`i`..`z`):** o `_Plugin` inspeciona de forma somente-leitura (em cache por carimbo do `config.yaml`, custo `0 ms` nas chamadas seguintes) se existe algum plugin posterior na ordem de carga que transforme resultados não-`ok` para aquela ferramenta. Quando existe, `with_lesson` **cede o `transform_tool_result` (`return None`)** para que o outro plugin nunca perca sua transformação e enfileira a lição em memória para entrega **aditiva** no próximo `pre_llm_call` (`before_turn`).

---

## 3. Análise Estática Profunda por AST (`environment.py` e `radar.py`)

Sem nunca importar nem executar código de terceiros, `code_hooks()` analisa a árvore sintática (`ast`) dos plugins habilitados:

### 3.1. Desembrulho de Wrappers e Métodos Auxiliares
- Reconhece registros embrulhados como `ctx.register_hook("transform_tool_result", measured("transform_tool_result", plugin.with_lesson))` (mantendo fábricas opacas sem argumentos como `make()` classificadas de forma conservadora como `unknown`).
- Acompanha chamadas a métodos da própria classe (`self._targets(tool_name)`, `cls._check(tool_name)`) e variáveis locais derivadas do nome da ferramenta (`nome = (ferramenta or "").strip().lower()`).

### 3.2. Desfechos Disjuntos (`outcomes: "ok" | "error"`)
- Identifica quando um callback atua exclusivamente em **sucesso** (`outcomes = "ok"`, como `status not in STATUS_SUCESSO`, `payload.get("success") is not True` ou descarte explícito de `{"error": ...}` como no `security-guidance`) ou exclusivamente em **falha** (`outcomes = "error"`, como `payload.get("status") not in ("error", "blocked")`).
- Quando um plugin é `"ok"` e o outro é `"error"`, seus domínios de execução são matematicamente disjuntos (`{"ok"} ∩ {"error"} = ∅`): nem `environment` nem `radar` abrem alertas falsos de conflito.

### 3.3. Composição de Múltiplos Helpers e Predicados Regex
- Quando um callback delega suas transformações a múltiplos helpers (por exemplo, um deduplicador somente-leitura `dedup.avaliar(...)` combinado com um sanitizador de ruído `sanitizar_resultado_ferramenta(...)` apenas para `terminal` e `execute_code`), o analisador calcula a **união exata** dos domínios de ferramentas, incluindo conjuntos literais (`frozenset`) e predicados `re.compile(...)` de permissão e veto.
- Assim, plugins de economia de tokens que vetam ferramentas de escrita (`write_file`, `patch`, `skill_manage`) nunca são acusados falsamente de silenciar o `security-guidance`, enquanto sobreposições reais (como dois plugins transformando `web_search` com sucesso) continuam reportadas com precisão.

---

## 4. Respeito a Commits Fixados, Builds `+local` e Escopos Hospedados

- **Commits fixados alinhados ao líder (`pinned == self_sha`):** perfis fixados com `--ref <sha>` que já estão exatamente no mesmo commit do perfil principal não geram mais propostas repetidas de reinstalação.
- **Preservação de builds locais (`+atlas.1`, `+local`):** plugins com identificador local SemVer/PEP 440 (`+` na versão, indicando patch próprio sobre um plugin da comunidade) nunca recebem sugestão de sobrescrita pelo catálogo.
- **Isolamento em escopos fixos (`ScopeSwitchRefused`):** quando um processo hospedado do Hermes impede trocar de perfil em `pinned_profile(home)`, `_read_hermes_config` valida `get_config_path()` e lê diretamente o `config.yaml` do perfil alvo, nunca misturando configurações entre perfis.
