# 🔐 Simulando um Ataque de Brute Force com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio do **Bootcamp Santander Cibersegurança do Zero à Prática (DIO)**.

> ⚠️ **Aviso Ético e Legal:** Todo o conteúdo deste repositório tem finalidade **estritamente educacional**. Todos os testes serão executados em um ambiente de laboratório local e totalmente isolado (rede *Host-Only* no VirtualBox), utilizando máquinas intencionalmente vulneráveis. Nunca execute testes de invasão sem autorização formal.

---

## 🎯 Objetivos do Projeto

- Configurar um laboratório controlado de segurança ofensiva utilizando **VirtualBox**, **Kali Linux** e **Metasploitable 2 / DVWA**.
- Compreender e simular ataques de força bruta e *password spraying* em serviços comuns (**FTP**, **formulário web** e **SMB**) utilizando **Medusa** e **Nmap**.
- Documentar comandos, wordlists, evidências e resultados de forma estruturada.
- Propor medidas práticas de **mitigação e defesa** para cada cenário testado.

---

## 🏗️ Arquitetura do Laboratório

| Máquina | Função | Rede (VirtualBox) | IP (preencher após setup) |
| --- | --- | --- | --- |
| **Kali Linux** | Máquina atacante / auditoria | Host-Only | `192.168.56.X` *(a definir)* |
| **Metasploitable 2 (com DVWA)** | Alvo intencionalmente vulnerável | Host-Only | `192.168.56.Y` *(a definir)* |

---

## 📁 Estrutura do Repositório

```text
dio-bruteforce-medusa-kali/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── images/
```

- `wordlists/users.txt`: lista enxuta de usuários para testes controlados no laboratório.
- `wordlists/passwords.txt`: lista enxuta de senhas comuns para simulação em laboratório.
- `images/`: pasta reservada para as capturas de tela das execuções (será preenchida após os testes).

---

## 🧪 Cenários Planejados *(em andamento)*

### 0. Reconhecimento e Enumeração Inicial (Nmap)
- **Objetivo:** identificar o IP do alvo na rede *Host-Only* e mapear serviços ativos (`21/FTP`, `80/HTTP`, `139/445 SMB`).
- **Status:** ⬜ Aguardando execução no laboratório.

### 1. Força Bruta em FTP (Porta 21)
- **Ferramenta:** Medusa (`-M ftp`) + `wordlists/users.txt` e `wordlists/passwords.txt`.
- **Status:** ⬜ Aguardando execução no laboratório.

### 2. Automação de Tentativas em Formulário Web (DVWA)
- **Ferramenta:** Medusa (`-M web-form`) contra o formulário de login/brute force do DVWA (nível *Low*).
- **Status:** ⬜ Aguardando execução no laboratório.

### 3. Password Spraying em SMB com Enumeração de Usuários (Portas 139/445)
- **Ferramentas:** enumeração de usuários (`enum4linux` / scripts NSE do Nmap) + Medusa (`-M smbnt`).
- **Status:** ⬜ Aguardando execução no laboratório.

---

## 🛡️ Recomendações Iniciais de Mitigação

*(Seção inicial — será detalhada conforme os resultados dos testes.)*

- **Política de senhas fortes:** evitar senhas padrão, curtas ou previsíveis e exigir complexidade/comprimento adequado.
- **Bloqueio de conta e Rate Limiting:** limitar tentativas consecutivas falhas (ex.: *Fail2Ban*, *account lockout* temporário, CAPTCHA/atraso progressivo em formulários web).
- **Autenticação Multifator (MFA):** impedir que o comprometimento de uma senha isolada conceda acesso.
- **Substituição de protocolos inseguros:** desativar FTP em texto claro e utilizar **SFTP/FTPS**.
- **Hardening de SMB:** desabilitar enumeração anônima de usuários/compartilhamentos, restringir acesso por firewall/VLAN e manter o serviço atualizado.
- **Monitoramento e Logs:** centralizar logs de autenticação e configurar alertas para múltiplas falhas de login em curto intervalo.

---

## 📚 Referências

- [Kali Linux — Site Oficial](https://www.kali.org/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual Oficial](https://nmap.org/book/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
