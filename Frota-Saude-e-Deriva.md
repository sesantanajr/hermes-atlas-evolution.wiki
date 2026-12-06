# Frota, Saúde e Deriva Pós-Atualização

[English](Fleet-Health-and-Drift) · [Español](Flota-Salud-y-Deriva) · **Português (Brasil)** · [Início da Wiki](Home)

Cuide de todos os perfis de uma instalação Hermes numa única tela — sem chamar o agente nem gastar tokens.

## 1. Visão Unificada da Frota (`hermes evolution fleet`)

![Aba Frota do painel na v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-fleet-pt.png)

- **Todos os perfis numa tabela:** Versão do plugin, modo (`Auto`, `Assistido`, `Manual`, `config não lida`, `desligado`), idade da última rodada, lições ativas/esperando, falhas 7d, turnos 7d (e lentos) e ações automáticas 7d.
- **Modo Auto global num comando:** `hermes -p default evolution fleet auto on` ativa o Modo Auto em todos os perfis via `hermes config set`, guardando os valores anteriores para o `fleet auto off` (respeitando `fleet_managed: false`).
- **Memória do gateway vs. orçamento do cache:** Compara RSS/Anon, `MemoryHigh`/`MemoryMax` do systemd e limites do cgroup v2 com o orçamento `agent_cache` do Hermes, sugerindo ajustes exatos quando picos despejam conversas.

![Saída no terminal de hermes evolution fleet na v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/terminal-fleet-pt.png)

## 2. Cuidado com Deriva Pós-Atualização (`drift.py`)

Após cada `hermes update` (e a cada 6 horas), o perfil líder verifica:
1. **Sobreposições (`overlays`) desatualizadas:** Módulos carregados fora da árvore do Hermes (`runtime-overlays.json`) cujo arquivo original mudou.
2. **Pinos SHA-256 de geradores (`overlay_pins`):** Lê (nunca executa) scripts geradores (`EXPECTED = "<sha256>"`) e alerta quando o arquivo do Hermes mudou.
3. **Stashes estacionados e plugins desligados:** Alterações locais guardadas em stash e plugins desativados na atualização.
4. **Deriva de origem de plugin (`drift_plugin_provenance`, `0.14.2`):** Alerta plugins cuja pasta perdeu o `.git` nos recibos `plugin-check`, evitando que o `plugins update` os pule em silêncio.

## 3. Doctor Diário Offline, Reparo do Gateway e `apt` no Linux

![Aba Saúde na v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-health-pt.png)

- **`hermes doctor` offline:** Roda 1×/dia por perfil em uso num processo isolado de `120 s` (sem rede/SSH/containers, pausado abaixo de `600 MB` de RAM livre).
- **Reparo da unidade do gateway:** `hermes -p default evolution care fix-gateway` corrige `status=203/EXEC` quando o Hermes substitui seu Python interno, mantendo cópia `.bak` para `care undo-gateway`.
- **Atualizações Debian/Ubuntu seguras:** `evolution system check | plan | upgrade | repair | report` roda como root em unidade systemd própria com backup de `/etc` e conferência pós-atualização.
