# Frota, Saúde e Deriva Pós-Atualização

Em servidores reais onde um único `hermes-gateway` multiplexado atende dez ou mais perfis, inspecionar cada perfil separadamente é inviável. O **Atlas Evolution** reúne a saúde de toda a frota numa única leitura.

---

## 1. Todos os Perfis numa Visão Só (`fleet`)

```bash
hermes -p default evolution fleet           # lê os dados consolidados de todos os perfis
hermes -p default evolution fleet check     # atualiza deriva, memória do gateway e avisos dos logs agora
hermes -p default evolution fleet report    # resumo das últimas 24 h em todos os perfis
hermes -p default evolution fleet schedule  # agenda o relatório diário como cron do Hermes sem agente
```

Na CLI, na tela 15 do menu ou na aba **Frota** do dashboard, a tabela mostra para cada perfil:
- versão carregada em disco e em memória no gateway;
- modo atual (`Auto`, `Assistido`, `Manual` — ou `config não lida` quando executado sem PyYAML fora do Hermes);
- há quanto tempo rodou a última rodada de aprendizado (e se está atrasada);
- lições ativas e aguardando decisão, falhas, turnos e turnos lentos nos últimos 7 dias, e ações automáticas.

> **Perfil líder (em negrito):** um único perfil (por padrão o `default` quando ativo) executa as leituras globais da máquina uma vez para toda a frota, evitando trabalho duplicado. Para isolar um perfil das ações automáticas do líder, defina `fleet_managed: false` nele.

---

## 2. Escalonamento Automático de Tarefas e Rodadas

- **Em memória no gateway:** uma trava compartilhada por processo (`hermes_atlas_evolution_process_shared`) garante **uma única rodada de aprendizado por vez** no interpretador inteiro, com prioridade menor de CPU (`nice +10` no Linux) e atraso inicial espalhado (`0–5 min`).
- **Nos resumos semanais (`schedule-digest`):** na `0.14.2`, perfis nomeados recebem minutos determinísticos espalhados (`01`–`55`) no cron semanal (`default` permanece em `0 8 * * 1`), evitando picos simultâneos de CPU às segundas-feiras `08:00:00`.

---

## 3. O que uma Atualização do Hermes Deixou para Trás (`drift.py`)

Sem jamais tocar no código do Hermes, o perfil líder lê:
1. **Recibos de atualização (`logs/update_receipts/`):** versões anteriores e atuais, status final, plugins desabilitados durante o update e stashes criados.
2. **Deriva de origem de plugins (`pm_*-plugin-check-*.json` — novo na `0.14.2`):** detecta `drift_plugin_provenance` quando a pasta de um plugin perdeu o `.git` ou diverge do metadado de instalação (fazendo `hermes plugins update` ignorá-lo), gravando apenas identificadores seguros e limpando o alerta assim que reparado no disco.
3. **Sobreposições em memória e pinos de geradores (`overlay_pins`):** avisa quando um módulo do Hermes foi carregado de fora da instalação e ficou mais antigo que o código atual, ou quando o `sha256` fixado num script gerador (`EXPECTED = '...'`) deixou de bater após um update (editável também na aba **Configurações** do painel).
4. **Checkout e stashes do Hermes:** mudanças locais não aplicadas em `git stash` e versão do `_config_version`.

---

## 4. Memória do Gateway, Avisos dos Logs e Saúde do Servidor

- **Memória do gateway:** compara o RSS e a memória anônima do processo com o orçamento do cache de agentes e os limites `MemoryHigh`/`MemoryMax` do cgroup systemd.
- **Avisos explicados (`agent.log`):** traduz em linguagem simples avisos recorrentes do Hermes (travas do event loop, `capability_check decision=deny`, conexões recusadas de navegador, corrida conhecida `#94736` no fechamento de sessão).
- **`hermes doctor` diário offline:** processo filho curto e isolado (`-I`), com teto de 120 s e exigência de `>= 600 MB` livres na máquina e no cgroup do gateway.
- **Reparo de gateway e atualizações Linux (`apt`):** repara caminhos de Python órfãos em unidades systemd de usuário (somente quando nenhum gateway está vivo, com diário de até 40 reparos para `undo-gateway`) e conduz atualizações seguras Debian/Ubuntu (`evolution system plan | upgrade | repair`) com backup prévio `0700` de `/etc`.
