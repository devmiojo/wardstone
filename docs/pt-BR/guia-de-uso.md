# Como usar o Wardstone

[English](../en/usage.md) · Português (Brasil) · [Español](../es/guia-de-uso.md)

Em **Idioma**, escolha o idioma do painel: English, Português (Brasil), Español, Deutsch, Nederlands, Français, Italiano, Magyar, Polski, ไทย, Türkçe, Norsk. Consulte a [instalação](instalacao.md) para o primeiro acesso e [como funciona](como-funciona.md) para os modos de controle e a segurança.

## Graus e permissões

O campo `permissions` de `data/miojo-wardstone/config.json` define o grau mínimo de cada ação. Todos têm acesso à **Visão geral** e a **Minha conta**. Cada grau inclui as permissões do anterior.

| Grau | Acesso padrão |
|---|---|
| 1 | Ver jogadores (com os IDs informados pelo cliente) e a ficha deles, resources, o desempenho dos resources, as estatísticas (sem nomes de jogadores) e enviar mensagem a um jogador |
| 2 | Advertir e expulsar, fazer anúncios, ler logs, ver o histórico de jogadores (e os nomes no ranking das estatísticas), escrever notas, banir e desbanir, gerenciar a whitelist e ver inventário e Galeões |
| 3 | Usar o console, controlar o servidor e os resources, ver IPs, dar e tirar itens e Galeões, consultar a auditoria, gerenciar as notificações e administrar graus inferiores. **Atenção:** `config.view`, `config.edit`, `resources.upload` e `panel.update` são do grau 3 e, na prática, permitem executar código na máquina (veja Configuração e Atualização do Wardstone) |

## Visão geral

Confira primeiro o modo de controle e o estado do servidor. **Sem resposta** indica que o processo está ativo, mas o log, a saída do console e a ponte ficaram sem atividade por `server.unresponsiveSeconds` (90 segundos por padrão).

- Confira jogadores online, CPU em percentual de um núcleo, memória, atraso dos scripts, resources em execução, erros e avisos desde a inicialização.
- Escolha 6 horas, 24 horas ou 7 dias nos gráficos de jogadores, memória, CPU e atraso. **Ver tabela** mostra as amostras. Por padrão, o painel grava uma por minuto e guarda 14 dias de histórico (`samples.intervalSeconds` e `samples.days`).
- Confira o próximo reinício, a recuperação automática e as quedas recentes. A ponte informa a hora e o clima do mundo. Ler os erros recentes exige `logs.view`. O grau 3 vê a situação do HTTPS e os avisos de privilégios elevados.

Os botões exigem `server.control`. No modo de observação do Linux, **Assumir controle** desconecta os jogadores e reinicia o jogo como processo filho do Wardstone.

| Botão | O que faz |
|---|---|
| **Iniciar** | Inicia o servidor |
| **Reiniciar agora** | Envia `quit` e inicia o servidor de novo. Os jogadores são desconectados sem aviso |
| **Agendar reinício** | Reinicia daqui a 1 a 1440 minutos. Dá para informar um motivo. Os jogadores recebem avisos antes (veja abaixo) |
| **Cancelar reinício agendado** | Cancela a próxima ocorrência. A agenda diária continua no horário seguinte. |
| **Parar** | Envia `quit` e mantém o painel aberto. Após `server.stopTimeoutSeconds` (padrão de 30 segundos), o Wardstone pode encerrar um processo travado. |
| **Cancelar religamento automático** | Cancela a recuperação pendente após uma queda. |
| **Forçar parada** | Encerra o processo na hora. Pode haver perda de progresso ainda não salvo. |

### Reinícios agendados e avisos

1. Para reinícios diários, use horários como `["06:00", "18:00"]` em `schedule.restartTimes`. Vale a hora local da máquina do painel. Reinicie o Wardstone para aplicar.
2. Para um reinício avulso, use **Agendar reinício**. Um novo pedido substitui o anterior. Reiniciar o painel apaga o pedido avulso e restaura a agenda diária.
3. A ponte envia avisos (notificação na tela quando o servidor tem o `hmp-ui`, senão no chat; veja [Avisos na tela](#jogadores)) nos intervalos de `schedule.warnMinutes` (padrão de 15, 5 e 1 minuto). Em `schedule.message`, `{minutes}` representa o tempo restante. O motivo opcional aparece entre parênteses. Se vários avisos estiverem atrasados, só um é enviado.

Um agendamento não liga um servidor parado. O painel precisa ter controle do servidor para executar a agenda. Sem a ponte, o reinício ocorre sem avisar os jogadores. Confira o resultado na auditoria e no log do painel.

## Instalar ArcaneMP (modo de instalação)

Só aparece quando o Wardstone gerenciado foi aberto numa pasta vazia (veja Instalação, “Começando de uma pasta vazia”). Ver exige `server.update`; instalar exige grau 3 com `server.update` e `config.edit`. Uma instalação por vez; a página recusa quando o `ArcaneMPServer.exe` já existe (use Atualizações); uma pasta com outros arquivos é recusada com o nome do item encontrado, e você escolhe outra no passo 1.

- O Wardstone baixa a versão mais recente do ArcaneMP direto da API oficial (`api.mafiahub.dev`, canal stable) no momento da instalação. O Wardstone não hospeda, não inclui e não redistribui o ArcaneMP. A página mostra a versão encontrada e o endereço de origem antes do clique em **Instalar**; se sair uma versão mais nova nesse meio-tempo, a instalação é recusada e você verifica de novo.
- O Wardstone valida as configurações antes de gravar qualquer coisa: porta 1–65535 como número (sem as portas do próprio painel), máximo de jogadores 1–128, senha até 64 caracteres ASCII sem espaços nas pontas, mods como IDs numéricos de projeto do CurseForge. O token é só de escrita: nunca aparece na auditoria, no log nem em resposta da API (só se está definido).
- A auditoria registra `install.check`, `install.install`, `install.download`, `install.copy`, `install.success` ou `install.failed`, com a versão, a porta, o limite de jogadores, a quantidade de mods e se senha e token foram definidos.
- Depois da instalação, **Iniciar servidor** sai do modo de instalação. A linha de comando não tem `install`: use a página.

## HMP Foundations + banco de dados

Aparece enquanto o servidor não tem nenhum resource `hmp-*`, durante a instalação e até o segredo de admin (mostrado uma vez) ser guardado (veja Instalação, “HMP Foundations e o banco de dados”); a Visão geral leva até ela e mostra o banco gerenciado (rodando ou parado, versão, porta). Instalar exige grau 3 com `server.update` e `config.edit`, o servidor parado e a versão do ArcaneMP conhecida (depois de uma instalação manual, ligue o servidor uma vez). A página diz de onde vêm o HMP Foundations (as releases dele no GitHub) e o MariaDB (a MariaDB Foundation), mostra as etapas enquanto roda e, no fim, o segredo de admin uma vez (só para grau 3 com `config.edit`). No Linux ela mostra os comandos a rodar e **Pronto, continuar**. A auditoria registra `foundations.foundations`, `foundations.mariadb`, `foundations.database`, `foundations.user`, `foundations.config`, `foundations.success` ou `foundations.failed`, `foundations.dismiss`, nunca uma senha nem o segredo.

## Atualizações

Exige `server.update` (grau 3). Só funciona quando o Wardstone controla o jogo como processo filho (executável `ArcaneMPServer` padrão); em modo anexado ou de observação ele recusa.

- O Wardstone procura uma versão nova do ArcaneMP a cada `updates.checkHours` horas (padrão 6, 0 desliga). **Verificar agora** verifica na hora. Um aviso aparece quando há versão nova.
- **Atualizar** baixa só os arquivos do servidor da sua plataforma, para o servidor com calma, guarda o runtime atual, o `server.json` e o `data/` em `data/miojo-wardstone/versions/<versão>-<hora>/`, copia os arquivos novos e sobe o servidor. Se ele não confirmar a inicialização no prazo, ou a cópia falhar, a versão guardada volta e sobe de novo. O Wardstone, `resources/` e `data/miojo-wardstone` nunca são tocados.
- `updates.mode`: `manual`, `next-restart` (no próximo reinício agendado) ou `when-empty` (sem jogadores em duas leituras com 1 minuto de intervalo; servidor parado atualiza na hora; após `schedule.waitEmptyMaxHours` aplica mesmo assim). Uma atualização automática que falhou não repete a mesma versão.
- **Trocar para** uma versão guardada (a que sai também é guardada). `server.json` e `data/` só voltam se você marcar a opção. Ficam guardadas `updates.keepVersions` versões (2 a 10, padrão 5).
- A API de versões (`updates.apiBase`) só usa HTTPS; o endereço assinado do download nunca vai para o log.

## Ajustes de reinício

Exige `server.control`. **Reinícios** edita `schedule.restartTimes` (com dias da semana, se quiser), os avisos, **Pular se iniciou há menos de** horas, **Esperar o servidor esvaziar** com o limite (1 a 12 horas, padrão 2) e o limite de quedas em sequência (`server.crashLoop`: 5 quedas em 15 minutos param o reinício automático; o motivo aparece na Visão geral e **Iniciar** limpa). As mudanças valem na hora e são gravadas no `config.json` e na auditoria. Enquanto espera esvaziar, a Visão geral oferece **Aplicar agora** e **Parar de esperar**. O reinício é pulado se o servidor iniciou dentro das horas configuradas.

## Diagnóstico

Exige `diagnostics.view` (grau 3). Mostra a versão do Wardstone, o sistema, o tempo ligado, o disco livre, o estado das tarefas de fundo, as portas do jogo e do painel (livres com o servidor parado, respondendo com ele rodando), se o `server-token` está preenchido (nunca o valor), a conexão da bridge, conflitos de porta e comandos de firewall para Windows, `ufw` e `firewalld`. **Copiar para o suporte** não contém caminhos, usuários, IPs, tokens nem segredos.

## Notificações

Exige `notifications.manage` (grau 3). Tudo fica em `data/miojo-wardstone/notifications.json`; as mudanças são auditadas (nunca com o endereço de um webhook). Nada é enviado enquanto você não adicionar um webhook.

**Webhooks da equipe.** Cole o endereço de um webhook do Discord (`https://discord.com/api/webhooks/<id>/<token>`, também as formas `ptb.`, `canary.` e `discordapp.com`; qualquer outro endereço é recusado), escolha um nome, o idioma das mensagens (os mesmos 12 idiomas do painel) e os eventos: queda do servidor, quedas em sequência, reinício (com o motivo: agenda diária, avulso, servidor esvaziou, prazo de espera ou manual), servidor parou, servidor no ar, atualização do ArcaneMP disponível, aplicada, com falha ou revertida, recorde de jogadores (no máximo 1 mensagem a cada 30 minutos), alerta disparado, alerta voltou ao normal e login bloqueado após falhas. **Testar** envia uma mensagem de exemplo. Até 10 webhooks. O endereço é guardado criptografado (AES-256-GCM com `master.key`) e depois só aparece mascarado (host e últimos 4 caracteres); deixe o campo vazio ao editar para mantê-lo. A mensagem traz o evento, o nome do servidor (**Nome do servidor nas mensagens**, vazio = "ArcaneMP") e alguns detalhes. Nunca traz configurações, chaves, IPs de jogadores nem saída do console. O botão **Abrir no painel** só aparece se `https.domain` ou `https.publicIp` estiver definido no `config.json`. Os envios esperam numa fila, respeitam os limites do Discord (`retry_after`) e tentam de novo com esperas crescentes; um webhook que falha nunca afeta o servidor do jogo nem o painel, e o último resultado aparece ao lado dele.

**Regras de alerta.** Cada regra tem um liga/desliga, um limite, os minutos que a condição precisa durar e o intervalo mínimo em minutos entre dois avisos da mesma regra (padrão 30). A regra dispara uma vez e avisa que "voltou ao normal" depois que a condição some por 1 minuto. As regras usam as amostras que o Wardstone já coleta (a cada `samples.intervalSeconds`) e o estado delas fica só na memória.

| Regra | Padrão | Observações |
|---|---|---|
| CPU do servidor acima de X % de um núcleo | 90 % por 5 min | processo do servidor do jogo |
| Memória do servidor acima de X GB | 8 GB por 5 min | |
| Tempo de script por tick acima de X ms | 30 ms por 3 min | precisa do [desempenho dos resources](#desempenho-dos-resources); a mensagem cita o resource, e vários resources acima do limite saem numa só mensagem com os 3 piores |
| Memória da máquina em uso acima de X % | 90 % por 5 min | no Linux conta `MemAvailable` |
| Espaço livre em disco abaixo de X GB | 5 GB por 1 min | cita só o disco (`C:` ou `/`), nunca uma pasta |

**Mensagem pública de status.** Escolha um webhook *diferente*, o texto de como entrar (até 300 caracteres), o endereço que os jogadores usam, até 3 botões de link (só `https://`) e se mostra o número de jogadores. O Wardstone publica uma mensagem e a **edita** quando o servidor sobe, cai ou muda o número de jogadores (no máximo 1 vez por minuto e pelo menos a cada 5 minutos). Mostra **Offline** quando o painel é desligado normalmente; se o painel for encerrado à força, a mensagem fica no último estado. Só mostra o que você escolheu, nunca o endereço do painel. **Postar de novo embaixo** apaga a mensagem e publica outra; **Remover mensagem de status** apaga e esquece o webhook. Se alguém apagar a mensagem no Discord, uma nova é publicada.

## Desempenho dos resources

Exige `performance.view` (grau 1). Mostra quanto tempo de script cada resource gasta por tick do jogo, com uma tabela da última leitura e gráficos dos resources mais pesados (1 ou 6 horas; o histórico fica na memória por 6 horas).

Os dados vêm do comando de console `resmon` do próprio servidor, **se o servidor tiver esse comando**. O Wardstone não presume isso: uma vez a cada início do servidor ele envia `help` em silêncio e procura `resmon` na resposta; só então envia `resmon` cerca de 1 vez por minuto e lê a tabela (é preciso uma coluna de resource e uma de ms por tick; memória e ticks lentos são usados se existirem; outras colunas são ignoradas). As respostas ficam fora da aba Console e do `server-console.log`; qualquer outra linha que o servidor tenha escrito nesse meio tempo é devolvida. A função fica **indisponível**, com o motivo, quando: o servidor foi iniciado fora do Wardstone (modo anexado ou de observação: o painel não lê o console dele), o servidor não tem o comando `resmon`, a resposta de `help` ou `resmon` não é reconhecida (3 tentativas falhas a desligam até o próximo início do servidor) ou o servidor está parado. Digitar na aba Console pausa uma leitura por instantes, e uma leitura espera enquanto você digita.

## Estatísticas

**Só no Wardstone 0.5 em diante** (o painel 0.4 não tem esta aba). Exige `stats.view` (grau 1); o ranking de tempo jogado, que mostra nomes de jogadores, também exige `players.history` (grau 2). `stats.view` não vem no `permissions` padrão: acrescente-o só para mudar o grau e remova-o antes de voltar para a 0.4.x. Escolha 7 dias, 30 dias, 90 dias ou 1 ano. A página mostra:

- **recorde online**: o maior número de jogadores já registrado nas amostras, com data e hora;
- **jogadores únicos** hoje, nos últimos 7 dias e nos últimos 30 dias;
- **sessão média** (sessões que começaram no período e já terminaram) e **retenção D1/D7/D30**: dos jogadores vistos pela primeira vez num dia, quantos voltaram a jogar 1, 7 e 30 dias depois (o grupo só conta quando esse dia já terminou);
- **semana atual × anterior**: os últimos 7 dias (com hoje até agora) contra os 7 dias anteriores: jogadores únicos, pico, tempo jogado, sessões e jogadores novos;
- **jogadores por dia da semana e hora**: um mapa de calor da média ou do pico de jogadores, na hora local do painel;
- **jogadores novos × recorrentes** por dia, e gráficos de únicos, pico, tempo jogado e novos por dia;
- **ranking de tempo jogado**: os 10 jogadores com mais tempo no período.

De onde vêm os números: a contagem de jogadores vem das amostras dos gráficos (`samples/`, uma a cada `samples.intervalSeconds`); sessões, únicos e retenção vêm do histórico de jogadores (`players.json`). Cada dia que termina vira uma linha em `data/miojo-wardstone/stats/daily.jsonl` **só com totais**: pico, média e máximo por hora, únicos, novos, sessões e minutos jogados. Esse arquivo nunca guarda nome, IP, ID de conta ou outro identificador, então as estatísticas duram além de `samples.days` e `players.retentionDays` sem manter dados pessoais. Ele guarda `stats.days` dias (padrão 365, de 1 a 3650; para mudar, acrescente `"stats": { "days": 365 }` ao `config.json`). Na primeira vez que a 0.5 inicia, os dias que as amostras e o histórico ainda têm são preenchidos de uma vez. Os últimos 32 dias são recontados a cada hora; uma recontagem nunca diminui um dia já gravado. O ranking usa só jogadores ainda dentro de `players.retentionDays`: quem foi apagado pela retenção, ou só continua guardado por causa de um ban ou da whitelist, não aparece.

O dia segue a hora local do painel, inclusive no horário de verão (um dia pode ter 23 ou 25 horas). Um jogador apagado pela retenção que volta conta como novo de novo. Para ter a D30, mantenha `players.retentionDays` em 31 ou mais.

## Jogadores

Precisa da ponte. Mostra cada jogador com ID de rede, nome, ping e tempo online, e a contagem "N online de M". Busque por nome, identificador ou `#id`. Clique no nome para abrir a **ficha do jogador**.

| Ação | Grau mínimo (padrão) | Observações |
|---|---|---|
| Mensagem | 1 (`players.message`) | Mensagem para um jogador (até 300 caracteres), na tela ou no chat |
| Advertir | 2 (`players.kick`) | Aviso em vermelho com o motivo (obrigatório), registrado na ficha, na tela ou no chat. Com a ponte 0.2.0 vira uma mensagem comum |
| Expulsar | 2 (`players.kick`) | Desconecta o jogador. Você pode digitar o motivo que o jogador vê. Ele pode entrar de novo. Fica registrado na ficha |
| Anúncio | 2 | Mensagem para todos (até 300 caracteres), na tela ou no chat |
| IP | 3 (`players.ip`) | As demais contas não veem o IP, nem na lista nem nos IPs já usados da ficha |

**Avisos na tela.** Com a ponte 0.4.0 e o resource `hmp-ui` (HMP Foundations) rodando, a mensagem a um jogador (título "Mensagem da equipe"), a advertência ("Advertência"), o anúncio ("Anúncio") e os avisos de reinício, agendados ou manuais ("Reinício do servidor"), aparecem como notificação na tela de cada jogador conectado. Sem o `hmp-ui`, ou se ele recusar a notificação, o texto vai para o chat como antes. A chave `players.inGameNotices` de `config.json` (lida ao iniciar o painel) escolhe o modo: `"auto"` (padrão: tela quando possível, senão chat), `"chat"` (só chat) ou `"both"` (tela e chat). Um valor inválido volta para `"auto"` com um aviso no log. A chave não vem no arquivo gerado; acrescente-a em `players` se quiser mudar. Ponte anterior à 0.4.0 sempre usa o chat.

Só o `accountId` do ArcaneMP é comprovado pelo jogo. Os IDs de Steam, Discord, Epic e de hardware são **informados pelo cliente** e não comprovam identidade; a ficha os marca assim.

### Ficha do jogador

Nome, `accountId`, IDs informados pelo cliente, ping e IP (se online), personagem ativo (com o Foundations), primeiro e último acesso, tempo total, sessões, nomes e IPs já usados, entradas recusadas, punições, banimentos e notas. O histórico, as punições e as notas exigem `players.history` e `players.notes` (grau 2).

**Discord.** Com um ID de Discord, a ficha mostra o link do perfil e a data de criação da conta (calculada a partir do ID). Para ver também o nome e o avatar, cadastre um token de bot do Discord em **Moderação → Consulta ao Discord e limites** (grau 3, `config.edit`). O token fica criptografado em `players.json`, nunca é mostrado de novo nem vai para a auditoria. As consultas ficam em cache por 24 horas e saem no máximo uma por segundo.

**Ponte antiga.** Se o resource `miojo-wardstone` for anterior à 0.3.0, a lista e a ficha avisam **atualize o resource**. Lista, mensagem e expulsão continuam funcionando; o histórico passa a ser guardado pelo nome. O Wardstone instala a ponte nova ao iniciar; ela entra em uso quando o servidor do jogo reiniciar (ou com `ensure miojo-wardstone`).

### Histórico e moderação

A página **Moderação** (grau 2, `players.history`) busca jogadores por nome atual ou antigo, `accountId`, ID do Discord ou da Steam, inclusive offline, e lista os banimentos e a whitelist.

O histórico vem do diário da ponte (entradas, saídas e entradas recusadas) e da lista de jogadores lida a cada 2 segundos. A ponte guarda até 2000 eventos na memória: se o painel ficar parado e o resource reiniciar nesse intervalo, as sessões desse período se perdem.

**Notas** (grau 2, `players.notes`): até 1000 caracteres, 100 por jogador, visíveis só para a equipe e registradas na auditoria.

**Banimentos** (grau 2, `players.ban`):

- O motivo é obrigatório (até 300 caracteres). Escolha a duração em horas (1 a 87600) ou permanente. Desbanir também pede motivo.
- O painel envia a lista à ponte, que guarda uma cópia em `data/miojo-wardstone/bridge-moderation.json` e recusa a entrada no `playerConnecting`, **mesmo com o painel desligado**. Quem já está online é desconectado na hora. A página mostra se a ponte já recebeu a lista atual.
- Correspondência: o `accountId` sempre vale. Os IDs de Steam e Discord valem se `players.bans.matchReportedIds` for `true` (padrão); como são informados pelo cliente, use `false` para banir só pelo `accountId`. Os IDs de hardware e Epic só valem em banimentos sem nenhum dos outros. O IP nunca é usado.
- Com a ponte 0.2.0 não há lista na ponte: banir só desconecta o jogador agora, e ele pode voltar até a ponte ser atualizada.
- **Por que não o `hmp-admin`:** a API de banimento dele exige um administrador dentro do jogo como autor, e o painel não é um jogador. Os banimentos do `hmp-admin` continuam valendo à parte; os do Wardstone não aparecem no `/admin` do jogo, nem o contrário.

**Whitelist** (grau 2, `players.ban`): ligue ou desligue em **Moderação**. Adicione um jogador do histórico ou um `accountId`, ID da Steam ou do Discord. Com ela ligada, quem não está na lista é recusado ao entrar, e quem está online fora dela é desconectado.

### Inventário e Galeões

| Ação | Grau mínimo (padrão) |
|---|---|
| Ver inventário, bolsa e banco | 2 (`players.inventory.view`) |
| Dar e tirar itens | 3 (`players.inventory.edit`) |
| Dar e tirar Galeões (bolsa ou banco) | 3 (`players.money`) |

A ponte detecta o que está rodando no servidor:

| Modo | Quando | O que dá para fazer |
|---|---|---|
| Foundations | `hmp-core` e `hmp-inventory` rodando | Itens persistentes do `hmp-inventory`, por personagem, também offline (só os itens próprios do pack: itens do jogo e Galeões da bolsa exigem o personagem online). Com o `hmp-banking`: saldo, extrato, crédito e débito na conta pessoal do personagem (criada se não existir) |
| Nativo | sem `hmp-inventory` | Inventário do próprio ArcaneMP, **só com o jogador online**. Ele pertence à conexão e é apagado quando o jogador sai; o painel avisa. Para guardar itens, instale o HMP Foundations |
| Indisponível | `hmp-inventory` sem `hmp-core` | Nada: o modo nativo nunca mexe num inventário que o `hmp-inventory` controla |

- O nome do item é conferido pela ponte (catálogo do `hmp-inventory` ou do jogo); o campo sugere itens enquanto você digita.
- O motivo é obrigatório. Os limites por operação são `players.limits.maxItemAmount` (padrão 1000) e `players.limits.maxMoney` (padrão 100000); acima de `players.limits.confirmAbove` (padrão 1000) o painel pede confirmação.
- Cada operação leva uma referência única `wardstone:<uuid>`. Reenviar a mesma operação (por exemplo, depois de uma falha de rede) não aplica duas vezes.
- Tudo vai para a auditoria. Em **Notificações**, os eventos `ban`, `unban`, `money` e `item` avisam a equipe no Discord com o nome do jogador, quem agiu e o motivo (nunca IP ou IDs).

### Limitações

- Os IDs de Steam, Discord, Epic e hardware vêm do cliente e podem ser falsificados.
- Sem o `hmp-ui` a advertência é uma mensagem de chat: o ArcaneMP não tem aviso em tela pelo servidor.
- Inventário offline só no modo Foundations e só para itens do `hmp-inventory`.
- Não há teleporte, cura nem congelamento pelo painel.

### Retenção (privacidade)

`players.retentionDays` (padrão 90, de 1 a 3650) define por quanto tempo o histórico fica guardado. Jogadores não vistos nesse prazo são apagados, a não ser que tenham banimento ativo ou estejam na whitelist; nos demais, sessões e IPs mais antigos saem. Banimentos encerrados há mais tempo também. A limpeza roda ao iniciar o painel e continuamente enquanto ele roda. Informe na política de privacidade do servidor que o painel guarda nome, IDs, IPs e horários de acesso, e por quanto tempo (LGPD no Brasil, GDPR na Europa). As estatísticas guardam só totais diários em `stats/daily.jsonl` (sem nomes, IPs ou IDs) por `stats.days` dias (padrão 365), então `retentionDays` não se aplica a elas.

## Resources

Busque por nome ou marque **Com problema**. Cada item mostra versão, dependências e dependentes. Pelo log desde a inicialização, o painel indica se o resource está rodando, parado, falhou ao iniciar, caiu em execução ou não foi carregado. Abra os detalhes para consultar os logs relacionados. O último erro exige `logs.view`.

1. Para achar pastas novas, use **Procurar novos (refresh)**. As ações exigem `resources.control` e um servidor em execução sob controle do painel.
2. Confira quais dependentes também vão reiniciar. Depois de editar `package.json`, use `ensure`. O `restart` não relê o manifesto. Você também pode usar `stop` e `start` em um resource.
3. Aguarde até 25 segundos pela confirmação. As ações ficam na auditoria. Só contas com `console` veem a saída do comando.

## Gerenciar resources

Além de `ensure`/`restart`/`stop`/`start`, o grau 3 pode **desligar um resource** e enviar um novo.

- **Desligar** (`resources.control`) move `resources/<nome>` para `resources-disabled/<nome>`, ao lado de `resources/`; **Ligar** move de volta. O painel avisa quais resources dependem dele. O `miojo-wardstone` (a ponte) não pode ser desligado. Quando o Wardstone controla o jogo e ele está rodando, desligar envia antes `stop <nome>`, e ligar só move a pasta: use o botão **Carregar** (`ensure`) quando quiser. Caso contrário, a mudança vale no próximo reinício. Os resources desligados aparecem listados na página.
- **Enviar um zip** (`resources.upload`, até 50 MB, 200 MB descompactado, 5000 arquivos). O zip deve ter uma pasta (ou `package.json` na raiz) cujo `package.json` tenha um `name` de até 64 caracteres `[a-z0-9_-]` igual ao da pasta. Caminhos absolutos, `..`, barras invertidas, links, dispositivos, nomes de stream (`:`), nomes reservados do Windows e nomes repetidos são recusados, e o CRC e os tamanhos são conferidos. Nada é carregado sozinho. Trocar um resource existente exige confirmação explícita e guarda a pasta antiga em `data/miojo-wardstone/resource-backups/` (as 5 últimas). O `miojo-wardstone` não pode ser substituído. O tempo limite de requisição do Wardstone é de 60 segundos, então um envio de 50 MB precisa de cerca de 7 Mbit/s.

Um resource é código que roda no servidor do jogo: conceda `resources.upload` só a quem tem a sua confiança para acessar a máquina.

## Configuração

Exige `config.view` para ver e `config.edit` para alterar (ambas do grau 3). **As duas podem executar código nesta máquina** (um resource, um arquivo de dados ou uma variável de ambiente mudam o que o servidor do jogo executa): mantenha-as no grau 3.

- **Pasta do servidor** (Wardstone iniciado por conta própria, grau 3 com `server.update` e `config.edit`): onde fica o servidor ArcaneMP. Com o servidor do jogo parado, escolha um servidor encontrado ao lado do Wardstone ou digite um caminho local completo; uma pasta vazia ou nova vai para a página Instalar. O Wardstone reinicia sozinho para usá-la ([guia de instalação](instalacao.md#trocar-a-pasta-do-servidor)).
- O **server.json** é editado como JSON e validado antes de gravar: `port` deve ser um número de 1 a 65535 (texto é recusado), `maxplayers` de 1 a 128, e uma `password` com mais de 64 caracteres ASCII gera um aviso. O `"server-token"` **nunca** é exibido: a página só diz se ele está definido, e **Definir token** / **Remover token** são ações separadas, só de escrita (um token digitado no texto é recusado). A gravação é atômica e as 5 últimas versões ficam em `data/miojo-wardstone/config-backups/`. **As mudanças valem no próximo reinício do servidor.**
- **data/*.json** na raiz do servidor: um nível de pasta, nomes `[a-z0-9_.-]+.json`, até 1 MB, sem links. O `data/miojo-wardstone` do próprio painel e qualquer coisa fora de `data/` não abrem. Arquivos com `mysql` no nome e valores em chaves que combinam com `password`, `secret`, `token` ou `key` aparecem mascarados; salvar sem mexer na máscara mantém o valor original.
- **Variáveis do servidor**: nome, valor e a marca opcional de *segredo*, repassadas ao servidor do jogo na próxima vez que o Wardstone o iniciar. Valores secretos ficam criptografados na pasta de dados e nunca são exibidos de novo (só substituídos ou removidos). Os nomes seguem `[A-Z_][A-Z0-9_]{0,63}`; `MIOJO_WARDSTONE_*`, `NODE_*`, `LD_*`, `DYLD_*`, `PATH`, `SYSTEMROOT` e semelhantes são recusados.

A auditoria registra qual arquivo ou variável mudou, nunca o conteúdo.

## Atualização do Wardstone

Exige `panel.update` (grau 3). O Wardstone consulta um feed a cada `updates.checkHours` horas (0 = nunca; **Verificar agora** sempre funciona) e mostra um aviso quando há versão mais nova. Se o feed não estiver publicado ou acessível, aparece só "feed indisponível".

- `updates.panelFeed` (padrão `https://miojo.dev.br/wardstone/latest.json`; só HTTPS, HTTP simples apenas nesta máquina, para testes) responde `{"version","zip":{"win-x64","linux-x64"},"urgent","notes"}`. O feed não é confiável: só o zip é, porque o `SHA256SUMS` dele leva uma assinatura Ed25519 conferida com a chave embutida no Wardstone (a mesma checagem do `Wardstone.exe verify`) e o arquivo `VERSION` assinado precisa ser a versão anunciada e mais nova que a em execução. Regressões e a mesma versão são recusadas.
- `updates.panelMode`: `off`, `notify` (padrão: avisa e espera o botão) ou `auto` (aplica sozinho com o servidor do jogo parado, ou no próximo reinício agendado).
- A aplicação acontece **só com o servidor do jogo parado, ou no reinício agendado** (`auto`). Etapas: baixar, verificar, gravar o novo executável ao lado do atual, renomear o atual para `Wardstone.old.exe` (`wardstone.old` no Linux), colocar o novo no lugar, iniciá-lo separado do processo atual com os mesmos argumentos e pasta, encerrar o processo antigo (o servidor do jogo é parado de forma limpa antes). O novo processo espera o antigo terminar e mantém parado um servidor que você tinha parado de propósito. Ele guarda o `.old` para um retorno até o seu segundo início bem-sucedido, ou por 7 dias, e depois o apaga. Todos saem da sessão. No Windows, um Wardstone aberto numa janela de console (dois cliques) reabre numa janela nova; iniciado sem janela (serviço, tarefa agendada) ele roda separado e sem janela: use `Wardstone.exe stop` para pará-lo.
- Uma falha antes da troca não altera nada. Para voltar (o novo Wardstone não inicia, ou você prefere a versão anterior), pare o Wardstone, apague `Wardstone.exe`, renomeie `Wardstone.old.exe` de volta para `Wardstone.exe` e inicie-o. A 0.4.x e a 0.5.x usam os mesmos arquivos de dados (a única exceção, `stats.view` em `permissions`, está descrita no [guia de instalação](instalacao.md)).
- Só o executável oficial iniciado por ele mesmo (não pelo resource) consegue se atualizar. Uma compilação a partir do código-fonte mostra "atualize manualmente".
- CLI: `Wardstone.exe self-update --check` só consulta; `Wardstone.exe self-update` troca os arquivos com o Wardstone parado.

## Logs

Exige `logs.view` (grau 2). Mostra o arquivo de log do servidor (`server.logFile`). Um log muito grande é lido em partes de até 4 MB a cada 500 ms, então o estado dos resources pode levar alguns segundos para aparecer depois que você abre o painel. Linhas com mais de 16 KB são cortadas.

- Filtre por texto, resource, categoria e nível (trace, debug, info, warning, error, critical).
- **Ao vivo** acompanha as linhas novas conforme chegam. **Carregar mais antigas** volta no arquivo.
- Se a aba estiver vazia, confira se `server.logFile` aponta para o arquivo certo.

## Console

Com `console`, você envia comandos do jogo ao processo filho ou à janela conectada no Windows. No modo de observação, só pode ler a saída.

1. Digite um comando, por exemplo `status`, `ensure meu-resource` ou `refresh`.
2. Clique em **Executar**. O painel mostra a resposta do servidor quando a saída silencia (até cerca de 2,5 segundos).

- As palavras `quit`, `exit`, `stop` e `shutdown` são recusadas. Para parar ou reiniciar, use os botões da Visão geral.
- Use até 500 caracteres por comando. Cada conta tem 30 requisições por minuto, compartilhadas entre comandos de console, ações de resources e controle do servidor.
- Os comandos ficam na auditoria com o nome da sua conta. Nunca cole segredos.

## Auditoria

Exige `audit.view` (grau 3). Uma tabela de eventos do `data/miojo-wardstone/audit.jsonl`, do mais novo para o mais antigo, com data, conta, ação, alvo, detalhe e resultado. Filtre por conta, ação ou alvo.

Consulte a configuração inicial, logins, bloqueios, saídas, comandos, quedas, reinícios, ações de resources, mensagens a jogadores, expulsões, anúncios e alterações de contas. Mudanças pela CLI aparecem como `cli:<usuário do sistema>`. A auditoria registra o texto dos comandos e das mensagens.

## Contas

Exige `accounts.manage` (grau 3). Lista as contas com grau, status, 2FA, se a senha é temporária e último login.

| Ação | Resultado |
|---|---|
| **Nova conta** | Escolha o usuário, o nome de exibição e o grau. Envie a senha temporária por canal privado. Ela aparece uma vez, vence em 48 horas e precisa ser trocada no primeiro acesso. |
| **Grau** | Muda o grau. As sessões da conta acabam |
| **Nova senha** | Gera uma nova senha temporária (48 horas) e encerra as sessões da conta |
| **Zerar 2FA** | Remove o 2FA da conta. A pessoa pode configurar de novo |
| **Desativar / Ativar** | Uma conta desativada não entra e suas sessões acabam |
| **Remover** | Apaga a conta. A auditoria mantém as ações passadas dela |

O usuário deve ter de 3 a 32 caracteres. Comece com letra minúscula ou número e use `a-z`, `0-9`, `.`, `_` ou `-`. Você pode criar ou promover contas até o seu grau. Só pode administrar contas **abaixo** do seu grau. Quando alguém atingir seu grau, use a CLI local para novas alterações. Para a sua conta, use **Minha conta**.

## Minha conta

Toda conta tem esta página. Ela mostra seu grau, suas permissões e a conexão (HTTPS ou não).

- **Trocar senha.** Pede a senha atual. Encerra as suas outras sessões.
- **2FA.** Veja abaixo.
- **Sair.**

## Verificação em duas etapas (2FA)

O app autenticador é obrigatório a partir de `security.require2faMinGrade` (padrão 3) ou para todos com `security.require2fa` ativado.

1. Siga as instruções ao entrar ou abra **Minha conta → Configurar 2FA**.
2. Cadastre a chave exibida no app autenticador como uma conta baseada em tempo. No celular, o link abre o app.
3. Informe os seis dígitos e clique em **Ativar**. Isso encerra suas outras sessões. Se o painel recusar o código, ajuste o relógio do celular e tente o próximo.

Quando o uso é opcional, **Desligar 2FA** exige a senha atual. Se perder o celular, alguém de grau superior com acesso às contas pode usar **Contas → Zerar 2FA**. Se você for de grau 3 ou ninguém puder ajudar, rode `Wardstone.exe account 2fa-reset <user>` na máquina do servidor, entre e configure o app de novo.

## Linha de comando (CLI)

Abra o Prompt de Comando na pasta do servidor, ao lado do executável. No PowerShell, use `.\Wardstone.exe`. No Linux, troque `Wardstone.exe` por `./wardstone`. Use a mesma conta do sistema e a mesma pasta de dados do painel. Os comandos de conta funcionam com o painel aberto. Substitua os campos entre sinais de menor e maior pelos seus valores. O nome entre colchetes é opcional.

| Comando | Efeito |
|---|---|
| `Wardstone.exe account create <user> <grade 1-3> [name]` | Cria a conta e mostra a senha temporária de 48 horas |
| `Wardstone.exe account list` | Lista graus, situação, 2FA e último login |
| `Wardstone.exe account password <user>` | Gera outra senha temporária e encerra as sessões |
| `Wardstone.exe account 2fa-reset <user>` | Remove o 2FA para a pessoa configurar de novo |
| `Wardstone.exe account grade <user> <grade>` | Define grau 1, 2 ou 3 |
| `Wardstone.exe account disable <user>` | Bloqueia o login e encerra as sessões |
| `Wardstone.exe account enable <user>` | Devolve o acesso |
| `Wardstone.exe account remove <user>` | Apaga a conta |
| `Wardstone.exe account help` | Mostra a ajuda |
| `Wardstone.exe stop` | Encerra este painel e o processo filho. Um jogo iniciado por fora continua rodando. |
| `Wardstone.exe verify <zip or folder>` | Confere a assinatura e os hashes da versão. Use o ZIP ou uma pasta só com os arquivos extraídos. |
| `Wardstone.exe self-update [--check]` | Procura uma atualização do Wardstone (`--check`) ou a aplica, com o painel parado |
| `Wardstone.exe --version` | Mostra a versão |

Por exemplo, `Wardstone.exe account create maria 2 Maria Silva` cria uma conta de grau 2. No Linux, `./wardstone account list` mostra o resultado.

## Solução de problemas

Os arquivos do painel citados abaixo ficam em `data/miojo-wardstone/`.

| Problema | O que conferir |
|---|---|
| Perdi a senha ou o código inicial | Rode `Wardstone.exe account password <user>`. Se ainda não houver conta, consulte o código atual em `setup-code.txt`. |
| Login recusado | Aguarde o prazo de `login.lockMinutes` (padrão de 15 minutos). Um navegador conhecido ainda pode tentar entrar durante o bloqueio da conta. O bloqueio por IP continua valendo. Redefinir a senha invalida o reconhecimento do navegador. |
| A sessão acabou | Veja `session.idleMinutes` e `session.maxHours`. A atualização em segundo plano não conta como atividade. Reiniciar o painel encerra todas as sessões. |
| `accounts_busy` | Outra atualização está usando o arquivo de contas. Aguarde alguns segundos e tente de novo. |
| `cannot listen` ou aviso de certificado | Confira se a porta `40130` está livre. Para o HTTPS, confira a porta TCP 80, o endereço e o [guia de instalação](instalacao.md). |
| `Unknown host` ou `Request origin not recognised` | Confira `allowedHosts` e o host, a porta e o protocolo originais repassados pelo proxy. |
| `cannot start: config` | Corrija o campo indicado em `panel.log`. Confira o JSON, o IP de `bind`, os dois caminhos TLS, `https`, `security` e os graus inteiros de 1 a 3 em `permissions`. Reinicie o painel após editar. |
| Falha ao tornar a pasta privada | Use uma pasta em NTFS ou ext4 que pertença à conta do serviço. Confira as permissões. |
| O jogo não inicia | Confira o executável ao lado do Wardstone, depois `panel.log` e `server-console.log`. Após `server.autoRestartMaxPerHour` tentativas, use **Iniciar**. |
| Jogadores indisponíveis | Confira se o jogo e o `miojo-wardstone` estão rodando. Veja o log do jogo e confira se os dois lados usam a mesma `bridge.port` (padrão 40131). Reinicie ambos se mudar a porta. |
| Console travado no Windows | Pressione Esc na janela do jogo para sair da seleção de texto. |
| Gráficos vazios ou reinício ausente | Aguarde as primeiras amostras. Reiniciar o painel apaga os agendamentos avulsos. |
