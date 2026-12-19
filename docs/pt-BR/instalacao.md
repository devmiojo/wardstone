# Como instalar o Wardstone

[English](../en/setup.md) · Português (Brasil) · [Español](../es/instalacion.md)

Comece com um servidor ArcaneMP funcionando no Windows x64 ou Linux x64. O Wardstone é um único executável nativo (cerca de 9 MB no Windows, 7 MB no Linux) com a interface web e a ponte embutidas. Desde a 0.5.0 não é preciso Node.js. No Linux, precisa de glibc 2.28 ou mais nova. Use a mesma conta comum do sistema que roda o jogo.

## 1. Conferir o download

1. Baixe o ZIP oficial `miojo-wardstone-<version>-win-x64.zip` ou `miojo-wardstone-<version>-linux-x64.zip` em <https://miojo.dev.br/wardstone/>.
2. Abra o terminal na pasta de uma **cópia do Wardstone cuja origem você já verificou por outro meio**. Troque `<zip>` pelo caminho completo do download, entre aspas se houver espaços.

   | Sistema | Comando |
   |---|---|
   | Windows (Prompt de Comando) | `Wardstone.exe verify <zip>` |
   | Linux | `./wardstone verify <zip>` |

3. Confira se aparece `OK` e se o código de saída é 0. O Wardstone verifica a assinatura Ed25519 de `SHA256SUMS.sig` e os hashes SHA-256 de `SHA256SUMS`. O ZIP também traz o executável, o README, estes guias, o `VERSION` e a licença com os avisos de terceiros. Se a verificação falhar, pare. O executável do próprio ZIP não consegue provar que o download é autêntico.

O SmartScreen pode exibir um aviso porque o EXE não tem assinatura Authenticode. Só depois de verificar o download oficial, escolha **Mais informações → Executar assim mesmo** se o Windows oferecer essa opção. Mantenha o SmartScreen ativado.

**Antivírus.** Toda versão passa pelo VirusTotal (0.6.0: 0/68 no `Wardstone.exe`, 0/64 no binário Linux, 0/66 e 0/67 nos ZIPs). Os relatórios estão na página de download. As versões 0.4, que embutiam o Node.js, receberam um falso positivo do Gridinsoft; o executável nativo da 0.5.0 não. Um resultado limpo no antivírus não substitui a verificação com `verify` acima.

## 2. Iniciar o servidor

1. Pare o ArcaneMP. Extraia o executável verificado na pasta que contém o `server.json`.
2. No Windows, coloque `Wardstone.exe` ao lado de `ArcaneMPServer.exe` e dê dois cliques no Wardstone. No Linux, coloque `wardstone` ao lado de `ArcaneMPServer`, rode `chmod +x wardstone` e depois `./wardstone`.
3. Mantenha a janela do Wardstone aberta. Ele cria a pasta privada `data/miojo-wardstone/`, instala ou repara `resources/miojo-wardstone/` e inicia o ArcaneMP como processo filho. Ctrl+C para o jogo antes de fechar o painel.

Se você abrir o Wardstone numa pasta que não é um servidor ArcaneMP nem está vazia, ele não mexe nela: a janela mostra o caminho e o primeiro item que não pertence a ela, e o painel abre na página **Instalar**, no passo 1, **Pasta do servidor**, para escolher a pasta certa (veja abaixo).

### Começando de uma pasta vazia (ainda sem ArcaneMP)

Desde a 0.6.0 o Wardstone instala o ArcaneMP para você.

1. Coloque o `Wardstone.exe` (ou `wardstone`) verificado numa pasta vazia, por exemplo `C:\ArcaneMP` ou `/opt/arcanemp` de um usuário comum. A pasta também pode ter o resto do ZIP do Wardstone (`README.md`, `LICENSE`, `docs/`, `VERSION`, `SHA256SUMS*`) e uma estrutura do ArcaneMP que você já preparou (`server.json`, `resources/`, `data/`, `logs/`). O Wardstone nunca enche uma pasta que não reconhece: se houver outra coisa nela, ele pede a pasta do servidor no passo 1.
2. Dê dois cliques (Linux: `chmod +x wardstone` e `./wardstone`). A janela avisa que está em **modo de instalação** e de onde o ArcaneMP vai vir; o jogo não é iniciado.
3. Crie a conta grau 3 com o código de primeiro acesso (seção 3 abaixo). O painel abre **Instalar ArcaneMP**, em três passos; cada um aparece quando o anterior está concluído.
4. **Passo 1, Pasta do servidor.** Por padrão é a pasta do próprio Wardstone. O Wardstone também procura o `ArcaneMPServer.exe` (Linux `ArcaneMPServer`) na pasta dele e em até três níveis de subpastas (por exemplo o ZIP oficial extraído como `ArcaneMP-1.18.2/server/`) e lista o que encontrar, com o primeiro já selecionado; dá para digitar outro caminho completo. Uma pasta com servidor ArcaneMP é adotada como está (sem instalação; o servidor inicia como sempre), uma pasta vazia ou nova (criada na hora) recebe a instalação, e uma pasta com qualquer outra coisa é recusada com o nome do primeiro item que não pertence a ela. Só caminhos locais completos: nada de pasta de rede (`\\servidor\compartilhamento`), caminhos `\\?\` ou de dispositivo, URLs ou links (symlinks, junções). Escolher a pasta grava `server.path` no `data/miojo-wardstone/config.json` e **o Wardstone reinicia sozinho** para usá-la: a página recarrega quando ele volta, e você entra de novo. Os dados do próprio Wardstone (`data/miojo-wardstone/`) continuam ao lado do `Wardstone.exe`.
5. **Passo 2, Token do servidor (obrigatório).** Abra <https://mafiahub.dev/dashboard/servers/new>, aceite os termos de hospedagem do mod, preencha nome do servidor, região, idioma, logo, links (Discord, site), IP público e porta, copie a chave gerada, cole no campo e clique em **Salvar token**. Nome, região, idioma, logo e Discord ficam no painel da MafiaHub, não no `server.json`. O token vai para o `server.json` (`server-token`; se ainda não existir, é criado um `server.json` mínimo) e nunca mais é mostrado: a página só diz que está definido, com **Trocar token**. Ele coloca o servidor na lista pública e dá aos pacotes de resources uma chave própria. Sem ele a instalação é recusada.
6. **Passo 3, Instalar.** Confira a **versão encontrada** e a **origem**. O Wardstone baixa a versão mais recente do ArcaneMP direto da API oficial (`api.mafiahub.dev`, canal stable) no momento da instalação. O Wardstone não hospeda, não inclui e não redistribui o ArcaneMP. Só os três arquivos de servidor da sua plataforma são baixados; o cliente do jogo nunca é baixado nem guardado.
7. Preencha as configurações básicas. Elas vão para o `server.json` antes do primeiro boot, com todas as chaves que o jogo exige (`host`, `port`, `map`, `maxplayers`, `server-token`, `password`, `mod.curseforge.mods`): porta do jogo (padrão 27015, UDP e TCP), máximo de jogadores (1–128, o padrão do jogo é 32), senha (opcional, até 64 caracteres ASCII), mods exigidos do CurseForge (IDs de projeto, opcional).
8. Libere as portas mostradas na página (o Wardstone nunca abre o firewall sozinho e não deve rodar como administrador): UDP e TCP da porta do jogo, TCP 27017 só se algum resource servir a API do launcher, TCP 40130 para o painel e TCP 80 para o certificado. A página dá os comandos `netsh advfirewall` presos ao `ArcaneMPServer.exe` e ao `Wardstone.exe` (Windows) ou os comandos `ufw` (Linux).
9. Clique em **Instalar**. O Wardstone baixa numa pasta de preparo dentro de `data/miojo-wardstone/`, grava o `server.json` (mantendo o token) e coloca os arquivos, com o `ArcaneMPServer.exe` por último. Se algo falhar, o que foi colocado é removido, o `server.json` volta ao que era e a pasta de preparo é apagada.
10. Clique em **Iniciar servidor**. Daí em diante o Wardstone funciona como na seção 2, e as versões novas do ArcaneMP chegam por **Atualizações**.

No Linux o servidor ArcaneMP exige glibc 2.38 ou mais nova (Ubuntu 24.04, Debian 13 ou mais novo); a página avisa quando a máquina tem menos.

### Trocar a pasta do servidor

Em **Configuração**, **Pasta do servidor** (grau 3 com `server.update` e `config.edit`, só com o Wardstone iniciado por conta própria, não pelo resource) mostra a pasta atual e, com o servidor do jogo parado, o mesmo seletor do passo 1. O Wardstone grava a escolha e reinicia sozinho; depois disso tudo usa a pasta nova (`server.json`, `resources/miojo-wardstone`, `.database`, HMP Foundations, atualizações, logs, leitura de disco). Escolher de novo a pasta do próprio Wardstone limpa o `server.path`. O Wardstone reiniciado roda em segundo plano, como depois de uma atualização do Wardstone. As configurações do banco que o Wardstone roda (`data/miojo-wardstone/database.json`) são do Wardstone, não da pasta: ao alternar entre dois servidores que têm cada um o seu `.database`, confira o banco depois da troca.

### HMP Foundations e o banco de dados

O HMP Foundations é o pacote oficial de resources `hmp-*` (contas, personagens, inventário, admin e mais) e precisa de um banco MySQL/MariaDB. Na página Instalar, a caixa **Instalar também HMP Foundations + banco de dados** vem marcada e roda logo depois do ArcaneMP. Num servidor já instalado sem nenhum resource `hmp-*`, a Visão geral mostra um link e a página **Instalar** oferece **Instalar HMP Foundations + banco de dados** (grau 3 com `server.update` e `config.edit`, servidor parado, uma operação por vez).

- **De onde vem.** O Wardstone baixa a versão mais recente do HMP Foundations direto da página oficial dele no GitHub (<https://github.com/arcane-mp/foundations/releases>) na hora da instalação, e só uma cujo `COMPATIBILITY.md` suporte o ArcaneMP instalado (mesma linha principal e não mais antigo que a versão de host citada; senão ele tenta versões anteriores). No Windows o banco é o MariaDB: o ZIP sem instalador (winx64) da série LTS estável mais nova, baixado na hora da instalação do site oficial da MariaDB Foundation (<https://downloads.mariadb.org/rest-api/mariadb/>) e conferido com o SHA-256 que esse site publica antes de qualquer extração (o arquivo pode vir de um espelho escolhido pela MariaDB Foundation). O Wardstone não hospeda, não inclui nem redistribui o HMP Foundations nem o MariaDB.
- **O que ele faz.** Etapas mostradas na página: baixar o HMP Foundations, baixar o MariaDB, inicializar o banco, criar o banco e o usuário, gravar a configuração. Só os `resources/hmp-*` listados no pacote vão para `resources/`; os exemplos de `examples/config/data` que faltarem vão para `data/` (os que já existem ficam); o `data/hmp-mysql.json` é gravado com a senha gerada e fica legível só pela conta que roda o Wardstone. Gamemodes (`hmp-gamemodes-*.zip`) não são instalados. Servidor que já tem um resource `hmp-*`, um `data/hmp-mysql.json` ou uma pasta `.database` é recusado. Se algo falhar, o que esta execução criou é removido (resources, arquivos de configuração, a pasta `.database`, variáveis); dados de um banco que já existia nunca são tocados.
- **Onde fica o banco (Windows).** `<servidor>\.database\mariadb` (programas), `<servidor>\.database\data` (dados) e `<servidor>\.database\my.ini`. Ele escuta só em `127.0.0.1`, na porta 3307 ou na próxima livre. Banco `hogwartsmp`, usuário `hogwartsmp` (em `localhost` e `127.0.0.1`). O Wardstone o liga antes do jogo e espera ele responder, desliga com `mariadb-admin shutdown` depois que o jogo para e ao fechar o painel, e reaproveita o que ainda estiver rodando depois de o painel ter sido fechado à força. A Visão geral mostra se ele está rodando.
- **Senhas.** A senha do root é aleatória, fica criptografada em `data/miojo-wardstone/database.json` (com a `master.key`) e nunca é mostrada. A senha do usuário do jogo fica em `data/hmp-mysql.json`, que o jogo lê. As senhas chegam aos programas do MariaDB por um arquivo de opções privado ou pela entrada padrão, nunca pela linha de comando.
- **Primeiro admin.** O Wardstone guarda um `HMP_ADMIN_BOOTSTRAP_SECRET` aleatório como variável secreta do servidor (**Configuração › Ambiente**), além dos padrões seguros do pacote `HMP_ADMIN_REQUIRE_VERIFIED=true` e `HMP_ADMIN_UNSAFE_ASSERTED_BANS=false` quando ainda não existem. A página mostra o segredo uma vez: no jogo, digite `/admin` e cole-o no campo mascarado; ele dá admin só para aquela sessão. Dê grupos de admin de verdade à staff e depois remova a variável.
- **Backup.** Com o servidor parado, copie a pasta `.database` inteira. Com ele rodando: `.database\mariadb\bin\mariadb-dump.exe --host=127.0.0.1 --port=3307 --user=hogwartsmp --password --single-transaction --result-file=hogwartsmp-backup.sql hogwartsmp` (a senha está em `data/hmp-mysql.json`; use a porta mostrada na Visão geral). Guarde também os `data/hmp-*.json`. O Wardstone não faz backup do banco sozinho.
- **Desligar.** Pare o servidor: o banco para junto. Para deixar de usar o banco gerenciado, feche o Wardstone, apague `data/miojo-wardstone/database.json` e aponte o `data/hmp-mysql.json` para outro MySQL/MariaDB; depois de um backup, a pasta `.database` pode sair.
- **Linux.** O Wardstone não baixa banco. Depois de colocar os resources e gravar o `data/hmp-mysql.json` (porta 3306), ele mostra os programas MariaDB/MySQL que encontrou e os comandos a rodar (`apt install mariadb-server` e o SQL que cria o banco e o usuário com a senha gerada). Rode-os e clique em **Pronto, continuar**; o Wardstone então testa o usuário com o cliente `mariadb`/`mysql` do sistema, quando houver. O serviço do sistema liga e desliga o banco.
- **Versões novas do HMP Foundations** não são instaladas sozinhas: aqui só se faz a primeira instalação.

## 3. Criar a primeira conta

1. Procure a **URL e o código de configuração** no quadro grande da janela do Wardstone. O código vale por 60 minutos e só pode ser usado uma vez. Enquanto não houver contas, o painel substitui os códigos vencidos. O código atual também fica em `data/miojo-wardstone/setup-code.txt`.
   Ao dar dois cliques no executável, o Wardstone abre o navegador com o código já preenchido (`MIOJO_WARDSTONE_OPEN_BROWSER=0` desliga isso). Num PC sem IP público a URL é `http://127.0.0.1:40130`, sem aviso de certificado.
2. Abra a URL indicada. Para acesso remoto, aguarde um certificado confiável: o provisório, que faz o navegador avisar, só dura os primeiros minutos enquanto o Let's Encrypt emite o definitivo (mais, se a porta 80 estiver bloqueada).
3. Digite o código e crie a conta de grau 3. Escolha uma senha de 12 a 128 caracteres, com pelo menos seis caracteres diferentes e sem o nome de usuário. Por padrão, você precisa adicionar o Wardstone a um app autenticador e informar os seis dígitos gerados pelo app.

O código de configuração nunca vai para `logs/hogwarts-mp.log` nem para `panel.log`. Restrinja o acesso ao terminal e a qualquer gravação da saída, inclusive os logs do serviço.

## 4. Configurar o HTTPS e o firewall

| Porta TCP | Quem precisa de acesso |
|---|---|
| `40130` | A equipe, pelo navegador com HTTPS. Se possível, restrinja o acesso aos IPs da equipe. |
| `80` | Toda a internet, para emissão e renovação automáticas. Nessa porta o Wardstone só responde ao desafio HTTP-01 do Let's Encrypt e redireciona as demais requisições normais para HTTPS. |
| `40131` | A ponte local em `127.0.0.1`. Nunca encaminhe essa porta. |

Confira o firewall da máquina, o painel da hospedagem e o roteador. Se usar NAT, encaminhe a porta TCP 80 pública e a porta do painel para o servidor. Só altere `https.httpPort` se a porta externa 80 apontar para outra porta local. No Linux, rode `sudo setcap cap_net_bind_service=+ep ./wardstone` na pasta do servidor para que o Wardstone possa usar a porta 80 com uma conta comum. A permissão fica no próprio arquivo `wardstone` (nunca no `node`, que a 0.5.0 não usa), então aplique de novo a cada atualização ou troca do arquivo.

Edite `data/miojo-wardstone/config.json` e reinicie o Wardstone. Por padrão, o executável detecta um IP público e solicita um certificado para ele, com validade de cerca de seis dias e renovação automática. Ajuste a configuração conforme a sua rede.

- **Nenhum IP público detectado.** Com a configuração padrão, o Wardstone avisa que o acesso é apenas local e atende por HTTP simples em `http://127.0.0.1:40130`, acessível só da própria máquina; os navegadores tratam `127.0.0.1` como seguro, então não há aviso de certificado. Para acesso remoto atrás de NAT (com as portas encaminhadas) ou se a detecção escolher o endereço errado, informe o IP público em `https.publicIp`, deixe `https.domain` vazio e reinicie: o Wardstone então pede um certificado ao Let's Encrypt.
- **Domínio.** Aponte o registro DNS para o servidor. Em `https.domain`, informe só o nome do host. Ele tem prioridade sobre o IP. O campo opcional `https.email` define o contato para o Let's Encrypt.

O exemplo usa um domínio e agenda um reinício diário às 06:00, no horário local. Substitua o domínio e o e-mail, ajuste os campos correspondentes no seu arquivo e preserve os demais. Com `allowedIps` vazio, qualquer IP pode acessar o painel.

```json
{
  "port": 40130,
  "https": {
    "mode": "auto",
    "domain": "panel.example.com",
    "publicIp": "",
    "email": "admin@example.com"
  },
  "security": { "require2faMinGrade": 3, "allowedIps": [] },
  "schedule": { "restartTimes": ["06:00"], "warnMinutes": [15, 5, 1] }
}
```

### Se o navegador exibir um aviso

Só com HTTPS (IP público ou domínio): enquanto aguarda o certificado ou se a emissão falhar, o Wardstone usa um certificado provisório autoassinado, sem HSTS. Normalmente isso dura só os primeiros minutos; continua enquanto a porta 80 estiver bloqueada. A conexão é criptografada, mas o navegador não consegue confirmar a identidade do servidor. Com uma conta de grau 3, confira o certificado na **Visão geral** e leia `data/miojo-wardstone/panel.log`. Verifique o DNS, o encaminhamento e se outro programa ocupa a porta 80. O painel tenta de novo sozinho e aplica o novo certificado sem reiniciar.

O Let's Encrypt restringe pedidos repetidos para o mesmo IP ou nome. O Wardstone reutiliza o certificado salvo enquanto ele for válido. Para testes, configure `https.acmeDirectory` com `https://acme-staging-v02.api.letsencrypt.org/directory`. Os navegadores não confiam nos certificados de teste. Para voltar à produção, restaure `https://acme-v02.api.letsencrypt.org/directory` e reinicie. Se precisar recomeçar do zero, pare o Wardstone, faça uma cópia dos dados privados e apague **somente** `data/miojo-wardstone/https/` antes de reiniciar. Isso descarta a conta ACME e os certificados salvos.

### Certificado próprio ou proxy reverso

- **Arquivos PEM.** Em `tls.cert` e `tls.key`, informe os caminhos da cadeia de certificados e da chave privada. Use caminhos absolutos ou relativos à pasta do arquivo de configuração. Isso seleciona o modo `"manual"` de `https.mode`. O painel recarrega os arquivos quando mudam.
- **Proxy reverso HTTPS local.** Esvazie os dois caminhos TLS. Defina `bind` como `"127.0.0.1"`, `https.mode` como `"off"` e `trustProxy` como `true`. Encaminhe para `http://127.0.0.1:40130`, preserve o `Host` original e envie `https` em `X-Forwarded-Proto` e o IP do cliente em `X-Forwarded-For`. O painel recusa iniciar com HTTP puro em endereço público.

**Só ative `trustProxy` se nenhum outro usuário puder executar programas na máquina.** Qualquer programa local poderá informar um IP falso e contornar `security.allowedIps` ou os bloqueios por IP.

## Outras formas de iniciar

Com a ponte instalada, você pode abrir o ArcaneMP diretamente. O resource inicia o Wardstone em segundo plano ou se reconecta ao painel aberto. No Windows, o painel controla a janela do servidor. No Linux, começa em observação. **Assumir controle** reinicia o jogo e desconecta os jogadores. Veja [modos de controle e segurança](como-funciona.md).

Para iniciar sem intervenção, use uma conta comum dedicada. Se rodar como Administrador, SYSTEM ou root, o painel registra um aviso e alerta as contas de grau 3.

- **Agendador de Tarefas do Windows.** Crie uma tarefa para a inicialização do sistema. Informe o caminho completo de `Wardstone.exe` e a pasta do servidor em **Iniciar em**. Deixe desmarcada a execução com privilégios mais altos.
- **Serviço do Windows (NSSM).** `nssm install Wardstone "C:\caminho\do\servidor\Wardstone.exe"`, depois `nssm set Wardstone AppDirectory "C:\caminho\do\servidor"` e `nssm set Wardstone ObjectName .\<conta> <senha>` para a conta comum. Aponte o NSSM para o próprio `Wardstone.exe`, nunca para o `node.exe` (a 0.5.0 não tem Node). Deixe `AppStopMethodConsole` acima de `server.stopTimeoutSeconds` para o jogo parar de forma limpa. A atualização automática troca o arquivo no mesmo lugar, e o serviço continua funcionando.
- **systemd no Linux.** Em `User=`, informe a conta do servidor, em `WorkingDirectory=`, a pasta dele, e em `ExecStart=`, o caminho absoluto de `wardstone`. Use `Restart=on-failure` e `TimeoutStopSec=` maior que `server.stopTimeoutSeconds` (30 segundos por padrão). Para usar a porta 80, `AmbientCapabilities=CAP_NET_BIND_SERVICE` é uma alternativa ao `setcap`.

## Jogadores e moderação

O histórico de jogadores, os banimentos e o inventário (veja o [guia de uso](guia-de-uso.md#jogadores)) dependem da ponte 0.3.0 ou mais nova. Ao atualizar o Wardstone, ele instala a ponte nova; reinicie o servidor do jogo (ou use `ensure miojo-wardstone`) para carregá-la. Os padrões ficam na seção `players` de `config.json`, lida ao iniciar o painel:

```json
"players": {
  "retentionDays": 90,
  "limits": { "maxItemAmount": 1000, "maxMoney": 100000, "confirmAbove": 1000 },
  "bans": { "matchReportedIds": true }
}
```

Informe na política de privacidade do servidor o que o painel guarda e por quanto tempo (`retentionDays`).

## Atualização e backup

1. Verifique o novo ZIP, avise os jogadores e pare o jogo e o Wardstone. Consulte os [comandos e as opções de recuperação](guia-de-uso.md).
2. Guarde uma cópia privada de toda a pasta `data/miojo-wardstone/`. Restaure `accounts.json` e `master.key` juntos para preservar o 2FA.
3. Substitua o executável, reaplique o `setcap` se necessário e inicie o Wardstone. Ele restaura arquivos ausentes ou alterados da ponte a partir da cópia embutida.

### Vindo da 0.4.x e voltando para ela

A 0.5.0 lê e grava os mesmos arquivos de dados da 0.4.x: contas, 2FA, navegadores lembrados, webhooks e variáveis criptografados, histórico de jogadores, banimentos e certificados passam sem mudança. Todos entram de novo (como em qualquer reinício).

- **Atualização automática.** Com `updates.panelMode` em `notify` ou `auto`, a 0.4.x instala a 0.5.0 sozinha quando o feed de atualização a anunciar. Você também pode trocar o executável à mão (veja acima). O executável anterior fica como `Wardstone.old.exe` (`wardstone.old` no Linux) até o segundo início bem-sucedido do novo, ou por 7 dias.
- **Voltar para a 0.4.x.** Pare o Wardstone (`Wardstone.exe stop`), apague `Wardstone.exe`, renomeie `Wardstone.old.exe` para `Wardstone.exe` e inicie. Sem o `.old`, extraia o `Wardstone.exe` do ZIP oficial da 0.4.x (verifique antes). No Linux, reaplique o `setcap`. A pasta de dados não precisa de nada, com uma exceção: se você acrescentou `stats.view` em `permissions` no `config.json` (o arquivo padrão não traz essa linha), remova-a antes, porque a 0.4.x recusa permissões desconhecidas. A seção `stats` e a pasta `stats/` são ignoradas pela 0.4.x.
- **Rodar a partir do código-fonte** (`node dist/painel.js`, `start.cmd`/`start.sh`, serviço apontando para o `node.exe`) acaba na 0.5.0: use o executável da release. Mova a antiga pasta `data/` do código-fonte para `data/miojo-wardstone/` ao lado do executável (ou aponte `MIOJO_WARDSTONE_DATA` para ela), aponte o serviço para `Wardstone.exe`/`wardstone` e passe o `setcap` do `node` para o `wardstone`. Quem desenvolve compila com `cargo build --release` em `rust/` (veja `rust/README.md`); o código antigo do servidor em Node, em `panel/src/server`, está congelado.
