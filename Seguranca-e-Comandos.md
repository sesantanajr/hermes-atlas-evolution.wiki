# Segurança, Privacidade e Referência de Comandos

O **Atlas Evolution** foi desenhado sob regras rígidas de segurança para operar dentro do Hermes Agent sem ampliar superfície de ataque, sem tocar em credenciais e sem permitir que o próprio agente aprove mudanças ou derrube o servidor.

---

## 1. Garantias de Segurança e Privacidade

- **Zero rede própria e zero telemetria:** o plugin não faz conexões HTTP/TCP próprias e nunca se auto-atualiza. Código novo só entra pelos comandos do próprio Hermes (`plugins install` / `plugins update`).
- **Zero contato com arquivos de credenciais:** `.env`, `*.env` e `auth.json` nunca são abertos, lidos ou sequer medidos com `stat`/`lstat`.
- **Zero texto de conversa guardado:** nenhum prompt, mensagem ou argumento de ferramenta entra no `evolution.sqlite3` (permissão `0600` dentro de pasta `0700`). Para o refletor, guarda-se apenas 1 trecho mascarado (`<= 300` caracteres) de falhas dos turnos do dono por até 14 dias.
- **Fronteira estrita de quem decide:** somente o operador (no próprio terminal interativo fora da árvore de processos do agente, ou autenticado por login verificado no dashboard com cabeçalho `X-Atlas-Evolution: 1`) pode aprovar lições, aplicar propostas ou ampliar configurações. O `settings.json` gravável por ferramentas de arquivo só pode restringir; opções que ampliam confiança (`mode`, `tool_hints`, `agent_tools`, `owner_sender_ids`, `owner_platforms`, `runtime_guard: false`, `reflector_daily_limit > 6`) só valem a partir do `config.yaml` do Hermes.
- **Subprocessos limpos:** todo comando filho iniciado pelo plugin remove desvios de aprovação (`HERMES_YOLO_MODE`, `HERMES_YOLO`, `HERMES_ACP_AUTO_APPROVE`, etc.).

---

## 2. Proteção do Hermes (`runtime_guard` em `pre_tool_call`)

Ligada por padrão (exceto sob `plugins.isolation: host`, onde fica desligada para que uma queda do host nunca bloqueie todas as ferramentas), inspeciona comandos de terminal até 8 níveis de aninhamento (`bash -c`, `eval`, `$(...)`, `systemd-run`, `watch`, `busybox`, here-docs, `python -c`) em menos de `0,7 s` e barra três classes de acidentes:

1. **`gateway_stop`:** comandos do agente que parariam, reiniciariam ou matariam o `hermes-gateway` (`systemctl`, `pkill`, `kill`, `hermes gateway restart|stop`).
2. **`runtime_removal`:** remoção, truncamento ou troca de permissão do interpretador Python em execução, do código do Hermes, da raiz `.hermes` ou da pasta do perfil.
3. **`plugin_settings`:** tentativas do agente de desligar/remover o `hermes-atlas-evolution` ou alterar `config.yaml` / `plugins.entries.hermes-atlas-evolution`.

---

## 3. Referência Rápida de Comandos

Use `hermes -p <perfil> evolution <comando>` (`--lang pt|en`, `--format md|json`):

| Comando | Descrição |
|---|---|
| *(nenhum)* / `menu` | Abre o menu interativo de 15 telas no terminal (em pipes/shells de agente, exibe `status`). |
| `status` | Resumo completo: atenção imediata, Índice de Evolução (`0–100`), o que fazer primeiro, custo dos ganchos em ms, saúde e perfis. |
| `report [--days N]` | Resumo comparativo dos últimos `N` dias (padrão `7`), com plugins do perfil separados dos integrados do Hermes. |
| `learn` | Executa uma rodada de aprendizado agora. |
| `lessons list \| review \| approve <id> \| retire <id> \| add \| export \| import` | Gerencia lições e compartilha pacotes entre perfis. |
| `proposals list \| approve <id> \| reject <id>` | Lista e aplica propostas (com `-p <perfil>` automático em perfis nomeados). |
| `decisions list \| undo <id>` | Histórico completo de decisões manuais e automáticas, com reversão passo a passo. |
| `fleet [show \| check \| report \| schedule]` | Visão consolidada de todos os perfis, deriva pós-atualização, memória do gateway e agendamento diário. |
| `fleet auto [status \| on \| off]` | Liga ou desliga o Modo Auto em toda a frota de uma vez, preservando os valores anteriores. |
| `environment [show \| scan \| catalog]` | Varredura de plugins, conflitos reais, builds locais, skills sem uso/duplicadas e catálogo do Hermes. |
| `care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Checagens e reparos seguros do Hermes e da unidade do gateway. |
| `update [--all \| --profiles a,b] [--install-missing] [--list] [--yes]` | Atualiza o plugin nos perfis escolhidos usando os comandos oficiais do Hermes. |
| `system [check \| plan \| upgrade \| repair \| report]` | Atualização segura Debian/Ubuntu (`apt`) iniciada pelo operador como root. |
| `schedule-digest [--deliver <canal>]` | Agenda o resumo semanal sem agente (com minutos escalonados em perfis nomeados). |
| `owner`, `usage`, `skills`, `experiments` | Remetentes do dono, uso/custo de modelos, churn de skills e veredictos antes/depois. |
