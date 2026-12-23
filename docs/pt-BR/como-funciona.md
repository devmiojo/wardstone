# Como o Wardstone funciona

[English](../en/how-it-works.md) · Português (Brasil) · [Español](../es/como-funciona.md)

O Wardstone roda na mesma máquina do servidor [ArcaneMP](https://docs.arcane.mp). A equipe acessa o painel pelo navegador via HTTPS, normalmente na porta `40130`. Os jogadores não precisam de conta no painel nem de download adicional. Veja a [instalação](instalacao.md) e o [guia de uso](guia-de-uso.md).

## Quem inicia o jogo?

**Abra o Wardstone primeiro** para ter controle total. O executável usa a própria pasta, o executável do ArcaneMP correspondente ao sistema e a inicialização automática. Essas escolhas prevalecem sobre `server.path`, `server.executable` e `server.autoStart`. O painel respeita `server.args` e as opções de reinício. Antes de abrir o jogo, confere os arquivos instalados da ponte com as cópias embutidas.

| Modo na Visão geral | Como funciona |
|---|---|
| Processo filho | O Wardstone inicia o ArcaneMP, lê a saída e envia comandos pela entrada padrão. Fechar o painel com Ctrl+C ou `Wardstone.exe stop` também para o processo filho. |
| Conectado à janela (Windows) | Se você abrir o ArcaneMP, o Wardstone digita os comandos na janela do servidor. A aba Console acompanha o log. O reinício abre outra janela com o mesmo executável, argumentos e pasta. Use **Parar** ou digite `quit`. Fechar a janela pode contar como queda. |
| Observação (Linux) | Se você abrir o ArcaneMP, pode acompanhar jogadores, logs e gráficos, enviar mensagens e expulsar jogadores. Para usar comandos, controlar resources, parar ou reiniciar, clique em **Assumir controle**. O painel tenta avisar os jogadores, envia SIGTERM e, se o prazo acabar, SIGKILL. Depois inicia o jogo como processo filho, com os mesmos argumentos e pasta. Os jogadores são desconectados. |

Para abrir o ArcaneMP diretamente, a ponte `resources/miojo-wardstone/` já deve estar instalada. Ela inicia o Wardstone em segundo plano ou se reconecta ao painel aberto. Até a criação da primeira conta, o quadro de acesso se repete a cada cinco minutos. Sem terminal interativo, a ponte mostra o caminho do arquivo privado e mantém o código fora do log do jogo. Proteja o `panel-output.log`, que recebe a saída do painel em segundo plano.

Se você parar o Wardstone, o jogo iniciado por fora continua rodando. Se parar o jogo, o painel continua disponível. Após uma queda, `server.autoRestart` faz por padrão até três tentativas por hora, com espera de cinco segundos. No Linux, a recuperação após uma queda em modo de observação inicia um processo filho.

## De onde vêm os dados

- **Resources e logs.** O painel lê o `package.json` de cada resource e acompanha `logs/hogwarts-mp.log` (`server.logFile`) para identificar mudanças de estado e erros. Os comandos de controle passam pelo console do jogo.
- **Desempenho dos resources.** Só se o servidor tiver o comando `resmon`, lido do console dele (veja o [guia de uso](guia-de-uso.md#desempenho-dos-resources)).
- **Jogadores e mundo.** A ponte roda só no servidor. Ela fornece a lista de jogadores, o chat, as expulsões, a hora, o clima e o atraso dos scripts. Desde a 0.3.0 ela também mantém um diário de entradas e saídas, aplica banimentos e a whitelist no `playerConnecting` e, se o HMP Foundations estiver rodando, consulta personagens, inventário e banco. Sem a ponte, esses recursos e os avisos de reinício ficam indisponíveis. O painel ainda consegue medir memória e CPU do processo.
- **Conexões locais.** Por padrão, a ponte escuta em `127.0.0.1:40131`. O processo filho recebe a chave por variável de ambiente. O servidor iniciado diretamente usa `bridge.key` da pasta privada. Cada requisição tem assinatura HMAC-SHA256 e só é aceita uma vez em 30 segundos. A resposta traz uma prova assinada. A chave compartilhada nunca trafega por HTTP. A porta local de controle do painel usa as mesmas verificações.

## Dados privados

Cada servidor precisa de portas próprias e de sua pasta `data/miojo-wardstone/`. Para mudar o local, use `MIOJO_WARDSTONE_DATA`. A cada inicialização, o Wardstone aplica o modo `0700` no Linux ou restringe a lista de controle de acesso (ACL) no Windows ao usuário atual, Administradores e SYSTEM. Se não conseguir tornar a pasta privada, o painel não inicia.

| Arquivo ou pasta | Conteúdo |
|---|---|
| `config.json` | Configuração lida ao iniciar |
| `setup-code.txt` | Código de uso único para a primeira conta, válido por 60 minutos |
| `accounts.json`, `master.key` | Contas e chave que protege os segredos de 2FA e as chaves privadas de HTTPS |
| `bridge.key`, `panel.lock` | Chave compartilhada de assinatura e informações do painel em execução |
| `https/` | Conta ACME, certificados e chaves criptografadas |
| `notifications.json` | Webhooks da equipe e de status (endereços criptografados), regras de alerta, id da mensagem de status |
| `players.json` | Histórico de jogadores (nomes, IDs, IPs, sessões), notas, banimentos, whitelist e o token do bot do Discord (criptografado), apagados conforme `players.retentionDays` |
| `bridge-moderation.json` | Cópia dos banimentos e da whitelist que a ponte usa mesmo com o painel desligado |
| `audit.jsonl`, `samples/` | Histórico de ações e amostras dos gráficos |
| `stats/` | `daily.jsonl`: uma linha de totais por dia para a página Estatísticas (sem nomes, IPs ou IDs), guardada por `stats.days` dias |
| `environment.json`, `config-backups/`, `resource-backups/`, `versions/` | Variáveis do servidor (valores secretos criptografados), as últimas cópias dos arquivos editados em Configuração, resources substituídos e as versões guardadas pelas atualizações do ArcaneMP |
| `panel.log`, `server-console.log` | Diagnóstico do painel e registro do console do jogo |

## Quem pode entrar?

- **Senhas.** O painel guarda hashes scrypt com um valor aleatório por senha. Use de 12 a 128 caracteres, pelo menos seis diferentes, sem incluir o usuário mesmo com outra combinação de maiúsculas e minúsculas. Senhas temporárias vencem em 48 horas.
- **2FA.** O app autenticador é obrigatório a partir de `security.require2faMinGrade` (padrão 3). Use `0` para desativar a regra por grau. Com `security.require2fa: true`, todos precisam de 2FA. O painel criptografa os segredos com AES-256-GCM.
- **Tentativas de acesso.** Por padrão, cinco falhas em 15 minutos geram um bloqueio de 15 minutos. A contagem é independente por IP e por usuário (`login.attempts`, `login.windowMinutes`, `login.lockMinutes`).
- **Navegador conhecido.** Após um login completo, um cookie assinado deixa esse navegador tentar entrar na mesma conta durante um bloqueio por usuário. O bloqueio por IP, a senha e o 2FA continuam valendo. Redefinir a senha invalida o cookie.
- **Sessões.** Por padrão, a sessão termina após 30 minutos sem uso ou 12 horas no total. Atualizações ao vivo não contam como atividade. Reiniciar o painel desconecta todos os usuários.
- **Regras de acesso.** `security.allowedIps` aceita IPv4, IPv6 e faixas CIDR. Uma lista vazia aceita qualquer IP. `allowedHosts` restringe os nomes de host aceitos. Para alterações, a origem do navegador deve corresponder ao host. `permissions` define o grau mínimo por ação. Só quem tem grau superior e `accounts.manage` pode administrar uma conta existente. Entre graus iguais, use a [CLI local](guia-de-uso.md).

## Tokens de API e automação

Em **Minha conta → Tokens de API**, escolha um nome, as permissões mínimas e uma validade opcional. A criação exige `tokens.manage` (grau 3 por padrão). Cada conta pode ter até 20 tokens. Deixar os IPs em branco libera apenas `127.0.0.1` e `::1`. Para uso remoto, indique IPs ou faixas CIDR e use HTTPS. As regras globais de IP e Host continuam valendo.

Copie o token na criação e guarde-o em um arquivo privado. Com a permissão `console`, use `Wardstone.exe console "ensure test-res" --token-file token.txt` na máquina do painel ou defina `MIOJO_WARDSTONE_TOKEN` e omita a opção de arquivo. Nunca passe o segredo como argumento. No Linux, use `./wardstone`. Scripts também podem enviar o JSON `{"command":"ensure test-res"}` por `POST /api/console` com `Authorization: Bearer <token>`.

O token funciona sem sessão de navegador nem 2FA e fica limitado às permissões atuais de quem o criou. O painel guarda só o hash do segredo em `tokens.json`. Revogue seus tokens na mesma tela. O grau 3 pode revogar os de qualquer conta.

## O que sai desta máquina

O Wardstone faz só estas conexões de saída, todas por HTTPS e só quando o recurso está em uso:

- **Webhooks do Discord** (`discord.com`, `ptb.`/`canary.` e `discordapp.com`), só depois que você adicionar um em **Notificações**: as mensagens de eventos para a equipe e a mensagem pública de status. Elas levam o evento, o nome do servidor que você escolheu, contagens de jogadores e alguns detalhes como a versão, o nome de um resource ou a letra de um disco (`C:` ou `/`). Nunca levam o `config.json`, chaves, sessões nem endereços de webhook, IPs ou identificadores de jogadores, chat ou saída do console. Os eventos de moderação levam o nome do jogador, quem agiu e o motivo. Os botões de link vêm só do que você digitou. O endereço do webhook fica guardado criptografado e só é enviado ao Discord.
- **API do Discord** (`discord.com/api/v10/users/<id>` e `cdn.discordapp.com`), só se você cadastrar um token de bot em **Moderação**: ao abrir a ficha de um jogador com ID do Discord, para mostrar o nome e o avatar. Leva só esse ID e o token.
- **API de releases da MafiaHub** e o armazenamento dos downloads, para verificar e aplicar atualizações do ArcaneMP e para a primeira instalação numa pasta vazia (só os arquivos de servidor).
- **GitHub** (`api.github.com`, `github.com` e os hosts de download `release-assets.githubusercontent.com` / `objects.githubusercontent.com`), só quando você instala o HMP Foundations: a lista de releases e o ZIP do pacote.
- **MariaDB Foundation** (`downloads.mariadb.org` e o espelho https para onde ela redireciona o download), só quando você instala o HMP Foundations no Windows: a lista de versões e o ZIP do MariaDB, conferido com o SHA-256 que a API publica.
- **Feed de atualização do Wardstone** (`updates.panelFeed`, `miojo.dev.br` por padrão) e o endereço de download que ele anuncia, para verificar e baixar um novo Wardstone. Desligue com `updates.panelMode: "off"`.
- **Let's Encrypt**, para o certificado (`https.mode: "auto"`).

Ler o desempenho dos resources envia os comandos `help` e `resmon` ao console do servidor do jogo (canal local, nada sai da máquina) e só quando o próprio Wardstone iniciou esse servidor.

## Integridade e escopo

O aviso **Versão não oficial / modificada** (“Unofficial / modified build”) aparece se a assinatura da release embutida no executável estiver ausente ou não corresponder ao arquivo. A assinatura cobre o executável inteiro, inclusive a interface web e a ponte, então uma compilação feita por você não a tem. O console e a auditoria também registram o aviso. Essa verificação de segurança nunca bloqueia o uso e não funciona como DRM. Um verificador alterado poderia ocultar o aviso. Verifique o ZIP com uma cópia que você já verificou por outro meio antes de informar credenciais.

O Wardstone gerencia um servidor por vez. Fora a primeira instalação do ArcaneMP, do HMP Foundations e do banco dele (e ligar e desligar esse banco), ele não atualiza mods, edita arquivos do jogo (além do `server.json`, dos `data/*.json`, das variáveis do servidor e das pastas de resources nas páginas de configuração), administra o banco de dados nem bane jogadores.

## Licença

© 2026 miojo.dev.br. Todos os direitos reservados. A [licença](../../LICENSE) autoriza o uso gratuito em servidores próprios, inclusive comerciais. Mantenha visíveis e intactos os avisos de direitos autorais e **Wardstone by miojo.dev.br**. Só compartilhe versões oficiais completas e inalteradas, gratuitamente e com um link para [miojo.dev.br](https://miojo.dev.br/). São proibidas a modificação, a troca de marca, a revenda e qualquer outra redistribuição.

O Wardstone é independente, sem vínculo nem endosso do ArcaneMP, da MafiaHub, de Hogwarts Legacy ou da Warner Bros. (WB).
