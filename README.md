# Laboratorio de Testes de Autenticacao com Kali Linux e Medusa

Projeto pratico feito para o desafio do Bootcamp Santander Ciberseguranca do Zero a Pratica (DIO).

Todos os testes registrados aqui foram feitos em ambiente local e isolado, usando duas maquinas virtuais no VirtualBox ligadas em rede interna (Host-Only), apenas para fins de estudo.

## Escopo do que foi feito

O desafio sugeria tres cenarios: FTP, formulario web (DVWA) e SMB. Por conta do tempo e para focar nos testes que consegui validar de ponta a ponta no laboratorio, eu executei na pratica o **Cenario 1 (FTP)** e o **Cenario 3 (SMB)**, com prints e validacao de acesso em ambos. O **Cenario 2 (DVWA)** eu nao cheguei a rodar na pratica, mas deixei abaixo um resumo do que entendi estudando o funcionamento dele.

## Ambiente montado

Montei duas VMs no Oracle VirtualBox na mesma rede exclusiva de hospedeiro (Host-Only), com DHCP habilitado no VirtualBox para isolar o Metasploitable 2 da internet:

- **Kali Linux** (`192.168.56.102`): maquina usada para os testes e auditoria.
- **Metasploitable 2** (`192.168.56.101`): maquina alvo intencionalmente vulneravel.

Durante a configuracao do Metasploitable 2 tive um problema inicial de boot porque o disco virtual criado pelo assistente estava vazio e com configuracao padrao incompativel; corrigi anexando o arquivo `Metasploitable.vmdk` na controladora IDE, desativando EFI e ajustando a versao para Ubuntu 32-bit. Depois disso, as duas VMs subiram normalmente na faixa `192.168.56.0/24`.

## Estrutura do repositorio

```text
dio-bruteforce-medusa-kali/
├── README.md
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── images/
    ├── 01-conectividade-ping.jpg
    ├── 02-mapeamento-nmap.jpg
    ├── 03-ftp-medusa.png
    ├── 04-ftp-validacao.png
    ├── 05-smb-enum-usuarios.jpg
    ├── 06-smb-enum-shares.jpg
    ├── 07-smb-medusa.png
    └── 08-smb-validacao.jpg
```

## Etapa 0 - Conectividade e mapeamento de servicos

Antes de qualquer teste, confirmei se o Kali estava alcancando o Metasploitable 2 na rede Host-Only e quais portas estavam abertas no alvo.

### Teste de conectividade (ping)

![Teste de ping entre Kali e Metasploitable 2](images/01-conectividade-ping.jpg)

No primeiro print, rodei um `ping` com 3 pacotes do Kali (`192.168.56.102`) para o Metasploitable 2 (`192.168.56.101`). Os 3 pacotes retornaram com `0% packet loss` e latencia media de 6.1 ms, confirmando que as duas VMs estavam se comunicando na rede interna.

### Mapeamento de portas e versoes (Nmap)

![Resultado do Nmap mostrando servicos abertos](images/02-mapeamento-nmap.jpg)

No segundo print, o `nmap` com deteccao de versao nas portas 21, 80, 139 e 445 terminou em 11.85 segundos e confirmou todos os servicos ativos no alvo:

- `21/tcp`: FTP rodando `vsftpd 2.3.4`
- `80/tcp`: HTTP rodando `Apache httpd 2.2.8`
- `139/tcp` e `445/tcp`: SMB rodando `Samba smbd 3.X - 4.X` no grupo `WORKGROUP`

## Cenario 1 - FTP (executado na pratica)

Para o teste de FTP usei as listas simples `wordlists/users.txt` (4 usuarios) e `wordlists/pass.txt` (4 senhas) com o modulo `ftp` do Medusa v2.3 apontando para `192.168.56.101`.

### Execucao do teste no servico FTP

![Teste de credenciais no servico FTP com Medusa](images/03-ftp-medusa.png)

O print mostra todas as 16 combinacoes sendo testadas entre `02:51:32` e `02:51:45` (cerca de 13 segundos no total). O servico nao bloqueou o IP nem colocou atraso nas tentativas, e logo nas primeiras checagens apareceu a linha `ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]`.

### Validacao do acesso FTP

![Validacao manual de login no servidor FTP](images/04-ftp-validacao.png)

Para confirmar que a credencial realmente dava acesso, conectei manualmente com o cliente `ftp` do Linux em `192.168.56.101`. O servidor respondeu `220 (vsFTPd 2.3.4)`, aceitei o login com `msfadmin` e o retorno foi `230 Login successful.`, liberando o prompt `ftp>` no sistema remoto.

## Cenario 2 - Formulario Web / DVWA (estudo conceitual)

Nao cheguei a executar o cenario do DVWA na pratica, mas acompanhei o conceito durante o curso e entendi os principais pontos de como esse tipo de teste funciona:

- Diferente do FTP e do SMB, o login do DVWA (`/dvwa/login.php`) acontece em um formulario HTML sobre HTTP, enviando campos como `username`, `password` e o botao `Login`.
- Para automatizar testes nesse tipo de pagina, a ferramenta precisa saber qual e a rota do formulario, os nomes exatos dos campos enviados e qual texto na resposta indica que o login falhou (por exemplo, `Login failed`), para diferenciar uma tentativa invalida de um acesso valido.
- Tambem percebi olhando a documentacao do proprio Medusa no Kali (`medusa -M http -q` e `medusa -M web-form -q`) que o modulo `http` trata autenticacao padrao do protocolo HTTP (como Basic/Digest), enquanto formularios HTML em paginas web usam o modulo `web-form`.
- No DVWA, o nivel de seguranca configurado na aplicacao (como Low, Medium ou High) muda diretamente o comportamento da protecao, podendo introduzir atrasos, tokens anti-CSRF e validacoes extras contra tentativas automatizadas.

## Cenario 3 - SMB com enumeracao de usuarios (executado na pratica)

No cenario de SMB comecei pela fase de enumeracao no `192.168.56.101` usando `enum4linux`, antes de testar credenciais com o modulo `smbnt` do Medusa.

### Enumeracao de usuarios via SMB

![Enumeracao anonima de usuarios com enum4linux](images/05-smb-enum-usuarios.jpg)

Esse print mostra que o Samba do Metasploitable 2 permite listar usuarios do sistema sem exigir senha (sessao anonima). Varias contas e seus RIDs ficaram expostos, entre elas `user`, `root`, `postgres`, `msfadmin`, `service`, `ftp`, `tomcat55`, `mysql` e `www-data`.

### Enumeracao de compartilhamentos e detalhes do Samba

![Enumeracao de compartilhamentos SMB com enum4linux](images/06-smb-enum-shares.jpg)

Na continuacao da saida do `enum4linux`, apareceram os compartilhamentos `print$`, `tmp` (com o comentario `oh noes!`), `opt`, `IPC$` e `ADMIN$`, alem da versao `Samba 3.0.20-Debian` e da reconexao usando SMB1 no workgroup `WORKGROUP`. O compartilhamento `//192.168.56.101/tmp` apareceu com `Mapping: OK` e `Listing: OK`, mostrando acesso aberto sem autenticacao.

### Teste de credenciais no servico SMB

![Execucao do modulo smbnt do Medusa no alvo SMB](images/07-smb-medusa.png)

A partir dos usuarios encontrados na enumeracao, montei `wordlists/smb_users.txt` (`user`, `msfadmin` e `service`) e `wordlists/senhas_spray.txt` (`password`, `123456`, `Welcome123` e `msfadmin`) e rodei o modulo `smbnt` do Medusa contra `192.168.56.101`. Em menos de 1 segundo (`03:17:03`), o resultado retornou `ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`.

### Validacao do acesso SMB

![Validacao autenticada dos compartilhamentos com smbclient](images/08-smb-validacao.jpg)

Para validar o acesso encontrado, usei `smbclient` listando os compartilhamentos com o usuario `msfadmin`. Na primeira tentativa deu `NT_STATUS_LOGON_FAILURE` por erro de digitacao na senha; na segunda, o login funcionou e listou os compartilhamentos incluindo o `msfadmin` (`Home Directories`), que nao aparecia antes na listagem anonima.

## O que aprendi e medidas de mitigacao

Vendo os testes rodando na pratica, ficou bem claro como credenciais fracas combinadas com servicos antigos e sem limite de tentativas facilitam o acesso indevido. Algumas medidas basicas que evitariam os problemas observados aqui:

- **Politica de senhas e contas padrao:** trocar imediatamente credenciais padrao de sistema (como `msfadmin`/`msfadmin`) e exigir senhas longas e nao previsiveis.
- **Limite de tentativas e bloqueio temporario:** usar ferramentas como Fail2Ban, rate limiting ou bloqueio temporario apos falhas seguidas de login (tanto em FTP/SMB quanto em formularios web), alem de monitorar tentativas distribuidas em varios usuarios (password spraying).
- **Autenticacao em dois fatores (MFA):** reduz o impacto mesmo quando uma senha e descoberta.
- **Substituir FTP por SFTP ou FTPS:** o FTP padrao na porta 21 trafega usuario e senha em texto claro; o ideal e desativar FTP comum e usar SFTP (sobre SSH) ou FTPS.
- **Hardening de SMB:** desabilitar sessoes anonimas/null sessions para impedir enumeracao de usuarios e compartilhamentos, desativar SMBv1 em favor de SMBv3 com assinatura habilitada, atualizar o Samba e restringir as portas 139 e 445 apenas a rede interna necessaria.
- **Protecao de formularios web:** aplicar atraso progressivo ou CAPTCHA apos falhas, tokens anti-CSRF e mensagens de erro genericas.
- **Logs e monitoramento:** acompanhar logs de autenticacao para detectar picos de falha em curto intervalo de tempo.
