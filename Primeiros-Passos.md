# Primeiros Passos

O **Atlas Evolution** (`hermes-atlas-evolution`) requer **Hermes Agent `0.23.1` ou superior** (testado até `0.23.6`) e Python `3.11` a `3.14`, usando apenas a biblioteca padrão do Python (sem dependências externas em tempo de execução).

---

## 1. Instalação

### Num único perfil (Catálogo ou GitHub)

```bash
# Pelo catálogo oficial de plugins do Hermes (versão revisada)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution
hermes evolution

# Ou diretamente do repositório GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable
```

Para um perfil nomeado, adicione `-p <perfil>` em qualquer comando:

```bash
hermes -p atlas-ai plugins install sesantanajr/hermes-atlas-evolution --enable
```

### Em todos os perfis de uma vez (`install.sh`)

```bash
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --install-missing --yes
```

O `install.sh` usa apenas os comandos oficiais do Hermes (`plugins update` onde o plugin já existe e `plugins install` onde ainda não há). Na primeira rodada, o plugin lê de forma somente-leitura até **14 dias de histórico** do perfil para não começar do zero.

---

## 2. Modos de Operação

| Modo | O que faz sozinho | O que espera a sua decisão |
|---|---|---|
| **Assistido (`assist`)** *(padrão)* | Remove apenas entradas repetidas palavra por palavra entre `MEMORY.md` e `USER.md` (guardando cópia antes). | Todo o resto vira proposta curta com desfazer. |
| **Auto (`auto`)** *(você liga)* | Aposenta lições ineficazes ou de ferramentas sem uso; oferece lições comprovadas entre perfis; trava skills que o curador reescreve sem parar; move pastas `.install-*` quebradas para a lixeira (30 dias); repara unidade systemd do gateway quando nenhum gateway está vivo; roda `hermes pm gc` semanalmente; instala pelo nome do catálogo em perfis novos em uso (se o líder veio do catálogo). | Desligar/remover/atualizar plugins, arquivar skills e qualquer ação irreversível fora do `pm gc`. |
| **Manual (`manual`)** | Nada. Apenas observa, mede e propõe. | Tudo. |

Para ligar o **Modo Auto em todos os perfis de uma vez** (guardando os valores anteriores para reversão imediata):

```bash
hermes -p default evolution fleet auto on
# Para voltar exatamente ao estado anterior de cada perfil:
hermes -p default evolution fleet auto off
```

---

## 3. Quem é você nos chats (`owner`)

Em canais de chat (Telegram, WhatsApp, Discord, Slack, `api_server`), o plugin só entrega lições escritas por você/refletor e só ativa lições derivadas automaticamente nos turnos que **atendem você**.

```bash
hermes -p <perfil> evolution owner
```

Ou pela aba **Configurações** do painel **Evolution** no dashboard do Hermes (com login).

---

## 4. Abrindo o Menu e o Painel Web

- **Menu interativo no terminal (15 telas):** `hermes -p <perfil> evolution`
- **Visão de todos os perfis:** `hermes -p default evolution fleet`
- **Dashboard Web / Hermes Desktop:** aba **Evolution** na barra lateral (visão geral, lições e propostas com filtro instantâneo, frota, saúde, ambiente, configurações — incluindo `overlay_pins` e `fleet_managed` — e histórico com **Desfazer**).
