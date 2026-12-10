# Primeiros Passos

[English](Getting-Started) · [Español](Primeros-Pasos) · **Português (Brasil)** · [Início da Wiki](Home)

Instale ou atualize o **Atlas Evolution `0.14.3`** num perfil ou em toda a sua frota **Hermes Agent (`0.23.1` – `1.0.0+`)** em menos de cinco minutos.

## 1. Requisitos

- **Hermes Agent `>= 0.23.1`** (totalmente otimizado até a **`1.0.0+` "The Olympus Release"**, pronto para o gateway multiplex de processo único).
- `git` (usado pelo instalador oficial de plugins do Hermes).
- Zero dependências Python externas (apenas biblioteca padrão do Python `3.11–3.14`, incluindo `yaml_lite` avulso).

## 2. Instalar ou Atualizar para a `0.14.3`

```bash
# Um perfil — pelo catálogo oficial do Hermes (pino revisado)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution

# Ou direto do GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable

# Todos os perfis de uma vez — via install.sh ou evolution update
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --yes --install-missing
# Ou quando já instalado no perfil default:
hermes -p default evolution update --all --yes
```

A instalação entra em vigor a quente sem reiniciar o gateway e pré-aquece os metadados AST em segundo plano. Dois minutos após carregar (ou na hora com `hermes -p default evolution learn`), a primeira rodada lê até **14 dias** do `state.db` local via URI `?mode=ro` para já começar com notas e lições reais.

## 3. Explore o Menu de Terminal e o Painel Web

![Menu interativo de 15 telas no terminal na v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/terminal-menu-pt.png)

```bash
hermes -p default evolution                # menu interativo de 15 telas no terminal
hermes -p default evolution fleet          # todos os perfis, memória do gateway e deriva
hermes -p default evolution fleet auto on  # Modo Auto em todos os perfis (desfazer: fleet auto off)
hermes -p default evolution owner          # marque seus IDs do Telegram / Discord / API
```

![Visão Geral do painel na v0.14.3 com composição das 5 partes do Índice de Evolução](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-overview-pt.png)

Próximos passos: [Ciclo de Evolução e Índice](Ciclo-de-Evolucao-e-Indice) · [Compatibilidade Zero-Conflito](Compatibilidade-Zero-Conflito)
