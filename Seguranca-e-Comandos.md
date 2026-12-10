# Segurança, Proteção Reforçada e Referência da CLI

[English](Security-and-Commands) · [Español](Seguridad-y-Comandos) · **Português (Brasil)** · [Início da Wiki](Home)

## 1. Fronteiras de Segurança e Privacidade (`0.14.3`)

- **Zero texto de conversa armazenado:** Prompts, mensagens, argumentos de ferramentas e linhas brutas de log nunca entram no SQLite. Apenas contadores, identificadores filtrados de 32 caracteres, programas CLI de recuperação causal (`recovery_daily`), hashes de sessão, lições, decisões e trechos redigidos do refletor (`<= 300` caracteres, 14d) ficam em `<perfil>/evolution/` (`0700` / `0600`).
- **Zero credenciais tocadas:** Nunca lê, consulta nem faz backup de `.env`, `*.env` ou `auth.json`. Abre `state.db` exclusivamente via URI `?mode=ro` (Regra HX015 do Hermes). Processos filhos limpam `HERMES_YOLO_MODE`, `HERMES_YOLO` e `HERMES_ACP_AUTO_APPROVE`.
- **Varredura de ameaças ao restaurar memória (`0.14.3`):** `memory_care.restore` consulta `_scan_memory_content` do Hermes 1.0 (`unsafe_content`) antes de restaurar entradas antigas.
- **Decisões exclusivas do operador e fronteira do `config.yaml`:** Aprovações/desfazer/configurações conferem árvore `/proc`, cgroups e variáveis de sessão, recusando qualquer shell do agente. Dashboards sem login ficam estritamente somente leitura. Chaves que ampliam confiança valem **somente** no `config.yaml`, nunca em `<perfil>/evolution/settings.json`.
- **Proteção do Hermes Reforçada (`guard.py`, `0.14.3`):** Inspeciona até `8` níveis aninhados em `< 0,7 s`, extraindo substituições de comando aninhadas balanceadas, permitindo sondas benignas `kill -0`, bloqueando `kill` letal e remoções em caminhos protegidos via interpretadores inline (`python -c`, `node -e`, `ruby -e`, `perl -e`), e bloqueando subcomandos mutáveis `hermes evolution` invocados pelo agente.

![Aba Configurações na v0.14.3 mostrando Modo, fleet_managed e overlay_pins](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-settings-pt.png)

## 2. Guia Rápido de Comandos

`hermes -p <perfil> evolution <comando> [--lang pt|en] [--format md|json]`

| Comando | Resumo |
|---|---|
| `evolution` / `evolution menu` | Menu interativo de 15 telas (`status` em pipes ou shell do agente) |
| `evolution status` | Itens de atenção, Índice de Evolução em 5 partes (`0–100`), latência `p50`/`p95` e saúde |
| `evolution fleet [show \| check \| auto \| report \| schedule]` | Tabela multiperfil, Modo Auto global, relatório 24h e cron diário |
| `evolution report [--days 7]` | Resumo semanal comparado ao período anterior |
| `evolution learn` | Rodada imediata de aprendizado |
| `evolution lessons [list \| review \| approve \| retire \| add \| export \| import]` | Gerencia e compartilha lições (`%/chamada` ou `/dia`) |
| `evolution proposals [list \| approve <id> \| reject <id>]` | Revisa e aplica propostas reversíveis |
| `evolution decisions [list \| undo <id>]` | Trilha de auditoria e desfazer em um passo |
| `evolution environment [show \| scan \| catalog]` | Auditoria multiperfil de plugins/skills e varredura AST zero-conflito de 51 hooks |
| `evolution care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Checagens de saúde do Hermes e reparo da unidade do gateway |
| `evolution update [--all \| --list \| --install-missing]` | Atualiza o plugin nos perfis via comandos oficiais do Hermes |
| `evolution system [check \| plan \| upgrade \| repair \| report]` | Planejamento, atualização e reparo `apt` em Debian/Ubuntu (como root) |
| `evolution owner` · `skills` · `experiments` · `usage` · `schedule-digest` | Seus chats, skills instáveis, vereditos, custo e cron semanal |
