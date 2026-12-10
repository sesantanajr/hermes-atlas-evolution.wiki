# Frota, Saúde e Deriva Pós-Atualização

[English](Fleet-Health-and-Drift) · [Español](Flota-Salud-y-Deriva) · **Português (Brasil)** · [Início da Wiki](Home)

Cuide de todos os perfis de uma instalação **Hermes Agent (`0.23.1` – `1.0.0+`)** numa única tela — sem chamar o agente nem gastar tokens.

## 1. Visão Unificada da Frota e Drenagem Educada (`hermes evolution fleet`)

![Aba Frota do painel na v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-fleet-pt.png)

- **Todos os perfis numa tabela:** Versão do plugin, modo (`Auto`, `Assistido`, `Manual`, `config não lida`, `desligado`), idade da última rodada, lições ativas/pendentes, falhas em 7d, turnos em 7d (e lentos) e ações automáticas em 7d.
- **Modo Auto global num comando:** `hermes -p default evolution fleet auto on` ativa o Modo Auto em todos os perfis via `hermes config set`, guardando os valores anteriores para `fleet auto off` (respeitando `fleet_managed: false`).
- **Drenagem educada (`polite drain`, `0.14.3`):** Pausa automaticamente rodadas em segundo plano enquanto o `hermes update` está drenando ou atualizando (`gateway_state: "draining"` / `.updating`).
- **Memória do gateway vs. orçamento de cache:** Compara RSS/Anon, `MemoryHigh`/`MemoryMax` do systemd e limites cgroup v2 contra o orçamento `agent_cache`.

![Saída no terminal de hermes evolution fleet na v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/terminal-fleet-pt.png)

## 2. Cuidado com Deriva Pós-Atualização (`drift.py`)

Após cada `hermes update` (e a cada 6 horas), o perfil principal confere:
1. **Sobreposições (`overlays`) desatualizadas:** Módulos carregados de fora da árvore do Hermes (`runtime-overlays.json`) cujo arquivo original mudou.
2. **Pinos SHA-256 (`overlay_pins`):** Lê (sem executar) seus scripts de overlay (`EXPECTED = "<sha256>"`) e avisa quando o arquivo do Hermes mudou.
3. **Stashes git e plugins desligados:** Edições locais deixadas em stashes e plugins desativados na atualização.
4. **Vínculo `.git` de plugins (`drift_plugin_provenance`):** Alerta sobre plugins cuja pasta perdeu o `.git` nos recibos `plugin-check`.

## 3. Doctor 1.0 Offline Diário, OverlayFS e `apt` no Linux

![Aba Saúde na v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-health-pt.png)

- **`hermes doctor` 1.0 Offline (`0.14.3`):** Reconhece as novas checagens do Hermes 1.0 (`custom_providers`, `retired_session_reset`, `dashboard_sign_in`), isola chaves de ferramentas em `tool_keys`, pula checagens de máquina nos perfis secundários, adota o `system_check` mais fresco do líder e confere `/proc/<pid>/fd` em contêineres OverlayFS.
- **Reparo da unidade do gateway:** `hermes -p default evolution care fix-gateway` corrige `status=203/EXEC` quando o Hermes troca seu Python embutido, mantendo cópia `.bak` para `care undo-gateway`.
- **Atualizações Debian/Ubuntu seguras:** `evolution system check | plan | upgrade | repair | report` (como root) roda numa unidade systemd isolada com backup de `/etc` e pós-checagem de serviços.
