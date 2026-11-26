# 🔐 Auditoria de Autenticação com Kali Linux e Medusa

Projeto prático de Segurança da Informação desenvolvido durante o Bootcamp Santander, na plataforma DIO, com foco em auditoria de autenticação, simulação controlada de ataques de força bruta e análise de medidas de proteção.

## 📌 Sobre o projeto

Este projeto apresenta a implementação de um laboratório controlado de cibersegurança para estudar reconhecimento de serviços e auditoria de autenticação utilizando Kali Linux, Metasploitable 2, Nmap e Medusa.

A atividade foi desenvolvida com foco na compreensão de serviços de rede, utilização de wordlists, análise de mecanismos de autenticação e identificação de credenciais fracas em um ambiente virtual próprio.

Foram realizados testes nos serviços FTP e SMB, além de uma análise da autenticação HTTP por meio da aplicação DVWA.

## 🎯 Objetivos

- Preparar um laboratório virtual controlado.
- Identificar serviços de rede utilizando Nmap.
- Compreender o funcionamento do Medusa.
- Criar e utilizar uma wordlist com 101 senhas.
- Realizar auditoria de autenticação FTP.
- Analisar a autenticação HTTP utilizando DVWA.
- Realizar auditoria de autenticação SMB.
- Identificar credenciais fracas e avaliar privilégios de acesso.
- Documentar resultados e propor recomendações de segurança.

## 🖥️ Ambiente utilizado

| Componente | Tecnologia |
|---|---|
| Máquina de auditoria | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Virtualização | QEMU/KVM |
| Reconhecimento | Nmap 7.93 |
| Auditoria de autenticação | Medusa 2.2 |
| Aplicação web | DVWA |
| Serviços testados | FTP, HTTP e SMB |
| Wordlist | 101 senhas não vazias |

## 🌐 Configuração do laboratório

A máquina Metasploitable 2 foi executada em ambiente virtual utilizando QEMU/KVM.

O acesso aos serviços foi realizado por encaminhamento de portas para o endereço local da máquina de auditoria.

| Porta local | Porta na máquina-alvo | Serviço |
|---|---|---|
| 2121 | 21 | FTP |
| 8080 | 80 | HTTP |
| 1445 | 445 | SMB |
| 1139 | 139 | NetBIOS |

Os encaminhamentos foram vinculados ao endereço `127.0.0.1`, mantendo os testes restritos ao ambiente local configurado.

## 🔎 Etapas executadas

### 1. Preparação do ambiente

- Inicialização da máquina Metasploitable 2.
- Configuração do ambiente virtual com QEMU/KVM.
- Preparação do acesso aos serviços por encaminhamento de portas.
- Instalação e verificação do Medusa.

### 2. Reconhecimento com Nmap

Foi realizado o reconhecimento das portas encaminhadas:

```bash
nmap -Pn -sT -sV -p 2121,8080,1445,1139 127.0.0.1
```

Serviços identificados:

| Porta | Serviço identificado |
|---|---|
| 1139/tcp | NetBIOS / Samba |
| 1445/tcp | SMB / Samba |
| 2121/tcp | FTP - vsftpd 2.3.4 |
| 8080/tcp | HTTP - Apache 2.2.8 |

### 3. Preparação da wordlist

Foi criada uma wordlist personalizada para os testes de auditoria de autenticação.

Arquivo utilizado:

`wordlists/senhas-ftp.txt`

A lista contém 101 senhas não vazias, incluindo combinações comuns e a credencial padrão da máquina de laboratório.

A mesma wordlist foi utilizada nos testes FTP e SMB.

### 4. Auditoria de autenticação FTP com Medusa

Primeiramente, foi realizado um teste manual de autenticação FTP no ambiente controlado.

Em seguida, foi utilizado o Medusa para testar a wordlist contra a conta de laboratório.

**Resultado:** identificação de credencial válida.

```text
ACCOUNT FOUND: [ftp] Host: 127.0.0.1
User: msfadmin
Password: msfadmin
[SUCCESS]
```

O resultado demonstra o risco associado ao uso de credenciais padrão ou previsíveis em serviços de rede.

### 5. Análise HTTP / DVWA

Foi realizada a identificação do serviço HTTP e o acesso à aplicação Damn Vulnerable Web Application (DVWA), disponibilizada no ambiente Metasploitable 2.

A funcionalidade Brute Force foi utilizada para estudar o comportamento da autenticação.

Testes realizados:

- Acesso à aplicação DVWA.
- Configuração do nível de segurança Low.
- Análise da requisição HTTP e dos parâmetros de autenticação.
- Verificação de respostas para credenciais incorretas.
- Validação manual de autenticação utilizando `curl`.
- Testes com o módulo `web-form` do Medusa.

**Resultado:** a autenticação foi validada manualmente, mas a automação pelo Medusa não foi concluída.

Durante o processamento de uma resposta de autenticação bem-sucedida, o módulo `web-form` apresentou falha de segmentação (`Segmentation fault`).

Essa limitação foi documentada sem considerar a etapa HTTP como uma auditoria automatizada concluída.

### 6. Auditoria de autenticação SMB com Medusa

Foram identificados os serviços Samba/SMB durante o reconhecimento inicial.

Os testes de enumeração com scripts do Nmap confirmaram que as portas estavam abertas, mas não retornaram informações adicionais sobre o sistema operacional ou os protocolos SMB.

Posteriormente, foi verificado o módulo `smbnt` do Medusa e realizado um teste controlado com credenciais conhecidas do laboratório.

Comando utilizado:

```bash
medusa -h 127.0.0.1 -n 1445 \
-u msfadmin \
-p msfadmin \
-M smbnt \
-m GROUP:LOCAL \
-m PASS:PASSWORD \
-t 1 -f -v 6
```

**Resultado:** autenticação válida com acesso administrativo ao compartilhamento `ADMIN$`.

```text
ACCOUNT FOUND: [smbnt] Host: 127.0.0.1
User: msfadmin
Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

Em seguida, foi realizada a auditoria utilizando a wordlist completa de 101 senhas.

**Resultado:** a credencial `msfadmin` foi identificada automaticamente pelo Medusa.

O resultado confirmou que a conta possuía acesso administrativo ao compartilhamento `ADMIN$`.

## 📊 Resultados

| Atividade | Status |
|---|---|
| Preparação do laboratório | ✅ Concluída |
| Reconhecimento com Nmap | ✅ Concluído |
| Criação da wordlist | ✅ Concluída |
| Teste manual FTP | ✅ Concluído |
| Auditoria FTP com Medusa | ✅ Concluída |
| Identificação e acesso à DVWA | ✅ Concluídos |
| Automação HTTP com Medusa | ⚠️ Limitação técnica |
| Identificação dos serviços SMB | ✅ Concluída |
| Enumeração detalhada SMB | ⚠️ Parcial |
| Auditoria SMB com Medusa | ✅ Concluída |
| Identificação de credencial com acesso administrativo | ✅ Concluída |
| Documentação dos resultados | ✅ Concluída |

## 🛡️ Recomendações de segurança

- Remover ou alterar credenciais padrão.
- Utilizar senhas fortes, exclusivas e não previsíveis.
- Restringir o acesso a serviços desnecessários.
- Implementar mecanismos de limitação de tentativas de autenticação.
- Monitorar logs de autenticação e acessos suspeitos.
- Revisar permissões de compartilhamentos administrativos.
- Desabilitar protocolos SMB obsoletos quando aplicável.
- Priorizar protocolos seguros para transferência de arquivos.
- Manter sistemas operacionais e serviços atualizados.
- Implementar autenticação multifator quando disponível.

## 📁 Estrutura do projeto

```text
medusa-brute-force-lab/
├── README.md
├── docs/
│   └── resultados.md
├── evidence/
│   ├── 02-nmap.png
│   ├── 02-nmap.txt
│   ├── 03-wordlist.txt
│   ├── 05-medusa-ftp.png
│   ├── 05-medusa-ftp.txt
│   ├── 06-dvwa.png
│   └── 07-medusa-smb.txt
├── scripts/
└── wordlists/
    └── senhas-ftp.txt
```

## ⚠️ Aviso legal

Projeto desenvolvido exclusivamente para fins educacionais, em ambiente virtual próprio e controlado.

As técnicas demonstradas não devem ser utilizadas contra sistemas de terceiros sem autorização explícita.

## 👨‍💻 Autor

Projeto desenvolvido como parte dos estudos práticos de Segurança da Informação, com foco em fundamentos de Red Team, reconhecimento de serviços, auditoria de autenticação e documentação técnica.
