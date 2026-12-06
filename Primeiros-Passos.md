# Primeiros Passos

[English](Getting-Started) · [Español](Primeros-Pasos) · **Português (Brasil)** · [Início da Wiki](Home)

Configure o **Atlas Evolution `0.14.2`** em um perfil ou em toda a sua instalação multiperfil do Hermes em menos de cinco minutos.

## 1. Pré-requisitos

- **Hermes Agent `>= 0.23.1`** (validado até a `0.23.6`, pronto para gateway multiperfil).
- `git` (usado pelo instalador oficial de plugins do Hermes).
- Zero dependências externas (usa apenas a biblioteca padrão do Python `3.11–3.14`).

## 2. Instalação

```bash
# Um perfil — pelo Catálogo de Plugins do Hermes (versão revisada)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution

# Ou direto do GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable

# Todos os perfis de uma vez — via install.sh (roda só comandos oficiais do Hermes)
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --yes --install-missing
```

Instalar ativa o plugin a quente num gateway em execução sem reiniciar. Dois minutos após carregar (ou na hora com `hermes -p default evolution learn`), a primeira rodada relê até **14 dias** do histórico local (`state.db`, somente leitura) para já iniciar com notas e lições.

## 3. Explore o Menu do Terminal e o Painel Web

![Menu interativo de 15 telas no terminal na v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/terminal-menu-pt.png)

```bash
hermes -p default evolution                # menu interativo de 15 telas no terminal
hermes -p default evolution fleet          # todos os perfis, memória do gateway e deriva pós-atualização
hermes -p default evolution fleet auto on  # Modo Auto em todos os perfis (desfazer: fleet auto off)
hermes -p default evolution owner          # marque seus IDs no Telegram / Discord / API
```

![Visão Geral do painel na v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-overview-pt.png)

Próximos passos: [Ciclo de Evolução e Índice](Ciclo-de-Evolucao-e-Indice) · [Compatibilidade Zero-Conflito](Compatibilidade-Zero-Conflito)
