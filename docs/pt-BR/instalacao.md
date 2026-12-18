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

**Antivírus.** Na 0.5.0, o VirusTotal dá 0/69 detecções para o `Wardstone.exe` e 0/64 para o binário Linux e para os ZIPs. Os relatórios estão na página de download. As versões 0.4, que embutiam o Node.js, receberam um falso positivo do Gridinsoft; o executável nativo da 0.5.0 não. Um resultado limpo no antivírus não substitui a verificação com `verify` acima.

## 2. Iniciar o servidor

1. Pare o ArcaneMP. Extraia o executável verificado na pasta que contém o `server.json`.
2. No Windows, coloque `Wardstone.exe` ao lado de `ArcaneMPServer.exe` e dê dois cliques no Wardstone. No Linux, coloque `wardstone` ao lado de `ArcaneMPServer`, rode `chmod +x wardstone` e depois `./wardstone`.
3. Mantenha a janela do Wardstone aberta. Ele cria a pasta privada `data/miojo-wardstone/`, instala ou repara `resources/miojo-wardstone/` e inicia o ArcaneMP como processo filho. Ctrl+C para o jogo antes de fechar o painel.

Se você abrir o Wardstone na pasta errada, a janela mostra o caminho e a mensagem “ArcaneMPServer.exe não encontrado. Coloque o Wardstone na pasta do servidor. Pressione Enter para sair.” Pressione Enter, mova o arquivo e tente de novo.

## 3. Criar a primeira conta

1. Procure a **URL e o código de configuração** no quadro grande da janela do Wardstone. O código vale por 60 minutos e só pode ser usado uma vez. Enquanto não houver contas, o painel substitui os códigos vencidos. O código atual também fica em `data/miojo-wardstone/setup-code.txt`.
2. Abra a URL indicada. Para acesso remoto, aguarde um certificado confiável. Se o acesso for só local, abra `https://127.0.0.1:40130` no próprio servidor e confira o endereço antes de aceitar o certificado local.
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

- **Nenhum IP público detectado.** Com a configuração padrão, o Wardstone avisa que o acesso é apenas local e atende em `127.0.0.1` por HTTPS. Se usar NAT ou se a detecção escolher o endereço errado, informe o IP público em `https.publicIp` e deixe `https.domain` vazio.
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

Enquanto aguarda o certificado ou se a emissão falhar, o Wardstone usa um certificado provisório autoassinado, sem HSTS. A conexão é criptografada, mas o navegador não consegue confirmar a identidade do servidor. Com uma conta de grau 3, confira o certificado na **Visão geral** e leia `data/miojo-wardstone/panel.log`. Verifique o DNS, o encaminhamento e se outro programa ocupa a porta 80. O painel tenta de novo sozinho e aplica o novo certificado sem reiniciar.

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
