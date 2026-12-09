# Ticket Bot Rank V2

Bot de Discord de atendimento por tickets, com painel configurável, transcrição, avaliação e ranking de tickets assumidos pela staff.

## Funcionalidades

- **Painel de ticket personalizável** (`/ticket`): título, descrição, rodapé e banner definidos por botões antes de enviar o painel com o botão "Abrir ticket".
- **Abertura de ticket** com formulário de motivo; o canal é criado na categoria configurada.
- **Painel do membro**: chamar a staff, criar e apagar uma call de voz do ticket, sair do ticket.
- **Painel da staff**: chamar o usuário, adicionar ou remover usuários do ticket.
- **Assumir ticket**: registra quem assumiu e soma ao ranking (`json/assumidos.json`).
- **Finalização**: gera transcrição HTML (discord-html-transcripts), envia ao canal de logs, salva o registro em `json/logs.json` e manda DM ao usuário com botão de avaliação (1 a 5 estrelas + comentário), publicada no canal de avaliações.
- **Gerenciamento** (`/gerenciar`): altera cargo da staff, canal de logs, categoria, canal de avaliações, texto e thumbnail do painel.
- **Ranking** de atendimentos e histórico pessoal de tickets com paginação.
- Botão para limpar mensagens do bot na DM e filtro anti-link (só age se a chave `antilink_<guildId>` estiver `true` no quick.db; não há comando para ativá-la).

## Tecnologias

- Node.js (CommonJS) e [discord.js](https://discord.js.org/) v14
- quick.db (better-sqlite3)
- discord-html-transcripts
- discord-logs, cat-loggr

## Requisitos

- Node.js 18 ou superior (o projeto não fixa versão)
- Bot com os intents **Server Members** e **Message Content** ativados

## Instalação

```bash
npm install
```

## Configuração

`config.json` (raiz):

| Chave | Uso |
| --- | --- |
| `token` | Token do bot |

`json/config.ticket.json` (também editável pelo `/gerenciar`):

| Chave | Uso |
| --- | --- |
| `config_principais.cargo_staff` | Cargo da staff |
| `config_principais.channel_logs` | Canal de logs/transcrições |
| `config_principais.channel_avaliation` | Canal de avaliações |
| `config_principais.category_ticket` | Categoria onde os tickets são criados |
| `config_dentro.texto` | Texto da mensagem dentro do ticket (`{user}`, `{motivo}`) |
| `config_dentro.thumbnail` | Thumbnail da mensagem do ticket |

> O comando `/rank` busca membros em um ID de servidor fixo no código (`Comandos/admin/assumidos.js`); ajuste para o seu servidor.

## Registro de comandos

Automático: no evento `ready`, o handler (`handler/index.js`) registra os comandos de `Comandos/` em cada servidor e globalmente.

## Como executar

Não há script `start`; rode o arquivo principal:

```bash
node index.js
```

## Comandos

| Comando | Descrição | Permissão |
| --- | --- | --- |
| `/ticket` | Monta e envia o painel de ticket | Gerenciar Mensagens |
| `/gerenciar` | Gerencia as configurações do ticket | Gerenciar Mensagens |
| `/rank` | Ranking de tickets assumidos pela staff | Administrador |
| `/deletar_rank` | Apaga o ranking de tickets atendidos | Administrador |
| `/mylogs` | Mostra seus registros de tickets | Todos |
| `/limpardm` | Limpa as mensagens do bot na sua DM | Todos |
| `/ping` | Mostra o ping do bot | Todos |

## Hospedagem

Inclui `squarecloud.config` para deploy na [Square Cloud](https://squarecloud.app/) (arquivo principal `index.js`, 400 MB de memória).
