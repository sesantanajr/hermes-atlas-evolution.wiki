# Segurança, Proteção do Hermes e Comandos

[English](Security-and-Commands) · [Español](Seguridad-y-Comandos) · **Português (Brasil)** · [Início da Wiki](Home)

## 1. Fronteiras de Segurança e Privacidade

- **Zero texto de conversa guardado:** Prompts, mensagens, argumentos de ferramentas e linhas brutas de log nunca entram no SQLite. Apenas contadores, identificadores filtrados de até 32 caracteres, hashes de sessão, lições, decisões e trechos redigidos de `<= 300` caracteres do refletor (14d) ficam em `<perfil>/evolution/` (`0700` / `0600`).
- **Zero credenciais tocadas:** Nunca lê, mede ou faz cópia de `.env`, `*.env` ou `auth.json`. Processos filhos removem sempre `HERMES_YOLO_MODE`, `HERMES_YOLO` e `HERMES_ACP_AUTO_APPROVE`.
- **Só você decide:** Aprovações, desfazer e ajustes na CLI conferem ancestralidade em `/proc`, cgroups e variáveis de sessão, recusando qualquer shell de agente. Dashboards sem login permanecem somente leitura e ocultam lições escritas.
- **Fronteira do `config.yaml`:** Opções que ampliam confiança (`mode` != `manual`, `runtime_guard: false`, `tool_hints: true`, `agent_tools: true`, `owner_*`, `reflector_daily_limit > 6`, `overlay_pins`) valem **apenas** no `config.yaml`, nunca no `<perfil>/evolution/settings.json`.
- **Proteção do Hermes (`guard.py`):** Barra comandos de terminal do agente (até `8` níveis aninhados em `< 0,7 s`) que parariam/matariam o gateway, apagariam o Hermes/Python ou desativariam este plugin.

![Aba Configurações na v0.14.2 com Modo, fleet_managed e overlay_pins](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-settings-pt.png)

## 2. Guia Rápido de Comandos

`hermes -p <perfil> evolution <comando> [--lang pt|en] [--format md|json]`

| Comando | Resumo |
|---|---|
| `evolution` / `evolution menu` | Menu interativo de 15 telas no seu terminal (`status` em pipes/shells do agente) |
| `evolution status` | Atenção imediata, Índice de Evolução (`0–100`) e causas, `p50`/`p95` dos ganchos, saúde |
| `evolution fleet [show \| check \| auto \| report \| schedule]` | Tabela multiperfil, Modo Auto global, relatório 24h e cron diário |
| `evolution report [--days 7]` | Resumo semanal comparado ao período anterior |
| `evolution learn` | Rodada imediata de aprendizado |
| `evolution lessons [list \| review \| approve \| retire \| add \| export \| import]` | Gerenciar e compartilhar lições entre perfis |
| `evolution proposals [list \| approve <id> \| reject <id>]` | Revisar e aplicar propostas reversíveis |
| `evolution decisions [list \| undo <id>]` | Histórico auditável e desfazer em um passo |
| `evolution environment [show \| scan \| catalog]` | Auditoria multiperfil de plugins/skills e varredura AST zero-conflito |
| `evolution care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Checagens de saúde do Hermes e reparo do serviço do gateway |
| `evolution update [--all \| --list \| --install-missing]` | Atualiza o plugin nos perfis com os comandos oficiais do Hermes |
| `evolution system [check \| plan \| upgrade \| repair \| report]` | Planejamento, atualização e reparo `apt` em Debian/Ubuntu (como root) |
| `evolution owner` · `skills` · `experiments` · `usage` · `schedule-digest` | Seus chats, rotação de skills, vereditos, custo e cron semanal |
