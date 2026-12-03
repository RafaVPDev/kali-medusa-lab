# Auditoria de autenticação com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio de cibersegurança da DIO, com foco em senhas fracas, autenticação em diferentes serviços e monitoramento de eventos de segurança.

**Data do laboratório:** 01/12/2026.

> **Escopo ético:** todos os testes foram realizados em máquinas virtuais próprias, em uma rede Host-only, com aplicações intencionalmente vulneráveis e credenciais de laboratório. Este material tem finalidade educacional. Não reproduza testes em sistemas de terceiros sem autorização expressa.

## Sumário

- [Objetivos](#objetivos)
- [Ambiente do laboratório](#ambiente-do-laboratório)
- [Reconhecimento](#reconhecimento)
- [Cenário 1 — FTP](#cenário-1--ftp)
- [Cenário 2 — DVWA](#cenário-2--dvwa)
- [Cenário 3 — SMB](#cenário-3--smb)
- [Monitoramento do Samba](#monitoramento-do-samba)
- [Medidas de mitigação](#medidas-de-mitigação)
- [Resultados e limitações](#resultados-e-limitações)
- [Organização do repositório](#organização-do-repositório)
- [Referências](#referências)

## Objetivos

- Entender a diferença entre força bruta, ataques de dicionário e password spraying.
- Utilizar o Medusa em um ambiente controlado e interpretar seus resultados.
- Comparar mecanismos de proteção de uma aplicação web vulnerável.
- Investigar registros de autenticação em FTP e SMB.
- Identificar riscos e propor medidas de prevenção e detecção.

## Ambiente do laboratório

| Componente | Configuração |
|---|---|
| Virtualização | Oracle VirtualBox |
| Estação de auditoria | Kali Linux — `192.168.56.102` |
| Servidor de laboratório | Metasploitable 2 — `192.168.56.101` |
| Rede | Host-only |
| Aplicação web | DVWA 1.0.7 (versão exibida na interface) |
| Ferramentas | Nmap 7.99, Medusa 2.3, cliente FTP, smbclient, Firefox |

```mermaid
flowchart LR
    K["Kali Linux<br/>192.168.56.102"] <-->|Rede Host-only| M["Metasploitable 2<br/>192.168.56.101"]
    M --- F["FTP — 21/TCP"]
    M --- W["DVWA — HTTP 80/TCP"]
    M --- S["Samba — 139 e 445/TCP"]
```

A comunicação foi validada com ICMP. O teste registrado apresentou quatro respostas e nenhuma perda de pacotes. O ambiente foi mantido isolado da internet durante os exercícios.

**Evidências:** [IP do servidor](images/01-metasploitable-ip.png), [conectividade](images/02-kali-teste-conectividade.png), [versões das ferramentas](images/04-versoes-ferramentas.png).

## Reconhecimento

O Nmap foi utilizado para identificar serviços e versões na VM de laboratório. Entre os serviços encontrados, os três selecionados para o desafio foram:

| Porta TCP | Serviço | Identificação |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139 e 445 | SMB/NetBIOS | Samba smbd (posteriormente identificado como 3.0.20-Debian) |

Comandos de verificação utilizados no Kali:

```bash
ip a
ping -c 4 192.168.56.101
nmap -sV -oN resultados/nmap.txt 192.168.56.101
```

O inventário completo está em [resultados/nmap.txt](resultados/nmap.txt). A presença de uma porta aberta ou de uma versão antiga, isoladamente, não comprova uma vulnerabilidade explorável.

![Reconhecimento com Nmap](images/03-nmap-reconhecimento.png)

## Cenário 1 — FTP

### Metodologia

O cenário avaliou a resistência da autenticação FTP a senhas previsíveis. Primeiro, foi realizada uma validação manual com credenciais de laboratório. Em seguida, foi criada uma pequena wordlist contendo seis entradas e utilizado o módulo FTP do Medusa para testar a conta prevista no exercício.

Tecnicamente, a utilização de uma lista finita de senhas caracteriza um **ataque de dicionário**, uma modalidade de tentativa de adivinhação de credenciais, e não uma busca exaustiva por todas as combinações possíveis.

### Resultado

- O teste manual registrou uma falha de login e uma autenticação bem-sucedida.
- O Medusa identificou a credencial padrão da conta de laboratório na sexta entrada da lista.
- O relatório registrou `ACCOUNT FOUND` e `[SUCCESS]`.
- A execução registrada iniciou às 16:28:53 e terminou às 16:29:10, conforme o relógio do Kali.
- O servidor apresentou eventos de falha de autenticação do vsftpd em `/var/log/auth.log`.

![Resultado do teste FTP](images/09-medusa-ftp-resultado.png)

**Registros adicionais:** [módulos do Medusa](images/05-medusa-modulos.png), [módulo FTP](images/06-medusa-modulo-ftp.png), [teste manual](images/07-ftp-autenticacao-manual.png), [logs iniciais](images/08-ftp-logs-autenticacao.png), [relatório no terminal](images/10-medusa-ftp-relatorio.png), [logs do servidor](images/11-medusa-ftp-logs-servidor.png).

**Arquivos:** [wordlist de laboratório](wordlists/senhas.txt) e [relatório FTP](resultados/ftp-medusa.txt). O relatório preserva a execução original e seu resultado.

A análise dos eventos do FTP no servidor utilizou:

```bash
sudo grep vsftpd /var/log/auth.log | tail -n 20
```

### Aprendizado

Uma senha padrão ou facilmente previsível compromete a segurança mesmo quando o serviço exige autenticação. Além disso, o FTP convencional não oferece criptografia de transporte por padrão.

## Cenário 2 — DVWA

### Metodologia

Foi utilizado o módulo **Brute Force** da aplicação Damn Vulnerable Web Application. A validação manual diferenciou a mensagem de rejeição da mensagem de acesso bem-sucedido. Depois, foram analisados os níveis Low, Medium e High e realizada uma validação automatizada com o módulo web-form do Medusa no nível Low.

![Validação manual bem-sucedida](images/15-dvwa-login-sucesso.png)

**Evidências:** [página de login](images/12-dvwa-pagina-login.png), [formulário Low](images/13-dvwa-brute-force-low.png), [senha rejeitada](images/14-dvwa-login-falha.png).

### Comparação dos níveis de segurança

A análise refere-se especificamente à versão antiga do DVWA instalada no laboratório, não necessariamente às versões atuais.

| Nível | Comportamento observado no código |
|---|---|
| [Low](images/18-dvwa-codigo-fonte-low.png) | Entradas utilizadas sem a sanitização presente nos níveis superiores; sem atraso explícito para falhas. |
| [Medium](images/17-dvwa-codigo-fonte-medium.png) | Escape de entradas com `mysql_real_escape_string`; sem atraso explícito para falhas. |
| [High](images/16-dvwa-codigo-fonte-high.png) | Tratamento adicional com `stripslashes`, escape de entradas e atraso de três segundos em caso de falha (`sleep(3)`). |

Os três trechos analisados utilizam MD5 para as senhas e consultas SQL construídas por concatenação. Essas práticas não são recomendadas para aplicações modernas.

O tratamento de entradas e a proteção contra tentativas repetidas de autenticação resolvem problemas diferentes. Um atraso fixo, por si só, não substitui limitação de tentativas, monitoramento ou autenticação multifator.

### Comparação do tempo de resposta

Os tempos da requisição principal foram observados na aba Network das ferramentas de desenvolvimento do Firefox.

| Nível | Duração observada |
|---|---:|
| Low | 261 ms |
| High | 3.166 ms |
| Diferença | 2.905 ms (aproximadamente 2,9 s) |

- [Captura do nível Low](images/20-dvwa-brute-force-low-tempo.png)
- [Captura do nível High](images/21-dvwa-brute-force-high-tempo.png)

Os resultados são compatíveis com o atraso explícito de três segundos encontrado no código High. Entretanto, são observações individuais, não médias de uma série de medições. As entradas exibidas nas duas requisições também não são idênticas; portanto, a comparação é ilustrativa, não um benchmark controlado.

### Validação com Medusa

Após consultar as opções do módulo web-form, foram realizados dois testes individuais no formulário Low, um com senha incorreta e outro com a credencial correta do ambiente.

Durante a configuração, houve respostas HTTP 400 (Bad Request). O problema foi resolvido corrigindo a formatação da requisição e do cabeçalho HTTP. Esse erro não deveria ser interpretado como uma falha de credencial, pois a requisição ainda não estava sendo processada normalmente.

| Teste | Resultado observado |
|---|---|
| Senha incorreta | Sem indicação de `ACCOUNT FOUND` |
| Senha correta | `ACCOUNT FOUND` e `[SUCCESS]` |

![Validação do Medusa no DVWA](images/22-medusa-dvwa-validacao-autenticacao.png)

**Evidência adicional:** [opções do módulo web-form](images/19-medusa-modulo-web-form.png).

### Aprendizado

Uma resposta HTTP 200 não significa necessariamente que o usuário foi autenticado. É necessário interpretar a resposta da aplicação e confrontar o resultado da ferramenta com os testes manuais. O exercício também demonstrou a necessidade de proteger o tratamento de credenciais e sessões: transmitir senhas em parâmetros de URL pode expô-las em históricos e registros.

## Cenário 3 — SMB

### Reconhecimento e inventário de contas

As portas 139 e 445 foram confirmadas como abertas. O serviço foi posteriormente identificado pelo cliente SMB como **Samba 3.0.20-Debian**, no grupo de trabalho `WORKGROUP`. Também foi observada a utilização de SMB1 para a listagem do grupo de trabalho.

O inventário de usuários foi realizado localmente na VM servidora, por meio do banco de contas Samba e dos usuários do Linux. Não foi realizada enumeração remota de usuários.

Para evitar interferência nas contas originais do sistema, foram criadas três contas fictícias: `lab01`, `lab02` e `lab03`. Elas foram cadastradas no Samba e uma autenticação legítima foi validada antes da demonstração.

**Evidências:** [reconhecimento SMB](images/23-smb-reconhecimento.png), [inventário Samba](images/24-smb-enumeracao-usuarios.png), [contas locais](images/25-smb-identificacao-contas.png), [contas de laboratório](images/26-smb-contas-de-laboratorio.png), [validação de autenticação](images/27-smb-validacao-autenticacao.png).

### Password spraying

Enquanto um ataque de dicionário convencional pode concentrar várias senhas em uma única conta, o password spraying distribui a mesma senha candidata entre várias contas. Isso torna relevante monitorar padrões de falha que envolvem usuários diferentes, não apenas o número de erros por usuário.

Neste laboratório, foi realizada uma demonstração manual com o cliente `smbclient`, limitada às três contas fictícias, sem automatização pelo Medusa.

| Conta | Resultado observado |
|---|---|
| `lab01` | Autenticação aceita e compartilhamentos listados |
| `lab02` | `NT_STATUS_LOGON_FAILURE` |
| `lab03` | `NT_STATUS_LOGON_FAILURE` |

![Demonstração manual no SMB](images/28-smb-password-spraying.png)

O cenário foi planejado com a mesma senha nas três tentativas. Como o cliente não exibe as senhas digitadas, a captura documenta os resultados das autenticações, não o conteúdo da senha utilizada. O teste não demonstra acesso ao conteúdo dos compartilhamentos nem comprometimento de contas reais.

## Monitoramento do Samba

Além da demonstração de autenticação, foi investigada a capacidade do servidor de registrar os eventos.

### Antes da alteração

A configuração inicial apresentava `log level = 0` e os arquivos específicos do cliente estavam vazios, mesmo após as tentativas anteriores.

![Configuração inicial de logs](images/29-smb-configuracao-logs-antes.png)

### Melhoria temporária

Foi realizado um backup do arquivo `/etc/samba/smb.conf` e ajustado o nível de detalhamento, mantendo as demais opções:

```ini
[global]
    log level = 3
```

Comandos administrativos utilizados:

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf
sudo testparm -sv | grep 'log level'
sudo /etc/init.d/samba restart
sudo netstat -tlnp | grep smbd
```

O serviço foi reiniciado e as portas 139 e 445 permaneceram em escuta. A captura arquivada comprova a alteração de nível; a reinicialização foi acompanhada durante o exercício.

![Configuração após a alteração](images/30-smb-configuracao-logs-depois.png)

### Validação do monitoramento

Após uma nova autenticação legítima da conta `lab01`, foram consultados os registros do servidor:

```bash
sudo ls -lh /var/log/samba/
sudo tail -n 50 /var/log/samba/log.kali
sudo grep -Ei 'auth|lab01|NT_STATUS' /var/log/samba/log.kali
```

O arquivo passou a registrar conexões, horário, IP de origem e atividades do cliente. Também foi encontrado o evento:

```text
sam authentication for user [lab01] succeeded
```

![Atividade de conexão SMB](images/31-smb-validacao-monitoramento.png)

![Registro de autenticação bem-sucedida](images/32-smb-log-autenticacao-sucesso.png)

A alteração melhorou a visibilidade do servidor. Entretanto, **não foi validada a gravação de falhas de autenticação após a mudança de nível**. As duas falhas do cenário SMB foram observadas no cliente antes da alteração.

O nível 3 foi empregado para diagnóstico no laboratório. Em produção, o nível de auditoria deve ser adequado ao volume, à privacidade dos dados e à política de retenção. O aumento do nível de log é uma medida de detecção e não impede, por si só, tentativas de autenticação.

## Medidas de mitigação

| Risco | Medida recomendada |
|---|---|
| Senhas padrão, fracas ou reutilizadas | Substituir credenciais padrão; exigir senhas únicas, longas e não comprometidas; utilizar gerenciador de senhas. |
| Tentativas repetidas de autenticação | Aplicar limitação de tentativas por conta e origem, atrasos progressivos e bloqueios temporários cuidadosamente definidos para evitar indisponibilidade. |
| Password spraying | Correlacionar falhas distribuídas por várias contas, origens e intervalos; adotar MFA onde suportado e políticas de senhas adequadas. |
| FTP sem criptografia | Migrar para SFTP ou FTPS, conforme necessidade e compatibilidade. |
| Serviços SMB legados | Atualizar o Samba, desabilitar SMB1, limitar acesso de rede às portas necessárias e revisar permissões dos compartilhamentos. |
| Credenciais web em URLs | Enviar credenciais no corpo de requisições POST sobre HTTPS; evitar registrar senhas, tokens e cookies. |
| Armazenamento de senhas com MD5 | Adotar algoritmos próprios para armazenamento de senhas, como Argon2id, com salt e parâmetros adequados. |
| SQL construído por concatenação | Utilizar consultas parametrizadas. |
| Visibilidade insuficiente | Centralizar logs, sincronizar relógios, configurar alertas e proteger os registros contra acesso indevido e alteração. |

As medidas acima são recomendações. A alteração efetivamente implementada nesta prática foi o aumento temporário do detalhamento dos logs do Samba; o atraso do DVWA High era uma proteção já existente no código analisado.

## Resultados e limitações

| Cenário | Ferramenta | Resultado |
|---|---|---|
| FTP | Medusa e cliente FTP | Credencial previsível identificada em uma lista de seis entradas; falhas observadas no servidor. |
| DVWA | Firefox e Medusa | Rejeição e aceitação diferenciadas; atraso de aproximadamente três segundos observado no High. |
| SMB | smbclient | Uma autenticação aceita e duas rejeitadas entre as três contas fictícias. |
| Monitoramento SMB | Logs do Samba | Registro de conexão e de autenticação bem-sucedida após aumento do nível de log. |

Os três cenários propostos foram abordados. O SMB foi adaptado para demonstração manual e inventário local, conforme a flexibilidade do enunciado. O projeto não pretende comprovar a eficácia de todas as medidas de mitigação propostas nem realizar uma auditoria completa das máquinas.

A experiência permitiu praticar virtualização, redes, análise de serviços, autenticação, diagnóstico de requisições HTTP e investigação de logs. Também demonstrou que a prevenção de ataques depende da combinação de controles de acesso, gestão de credenciais e capacidade de monitoramento.

## Organização do repositório

```text
kali-medusa-lab/
├── images/                  # 32 capturas de tela
├── resultados/
│   ├── ftp-medusa.txt       # Relatório do teste FTP
│   └── nmap.txt             # Inventário de serviços
├── wordlists/
│   └── senhas.txt           # Lista fictícia com seis entradas
└── README.md
```

As capturas são numeradas para acompanhar as etapas do laboratório. A numeração não precisa ser contínua.

## Referências

- [DIO — Digital Innovation One](https://www.dio.me/)
- [Kali Linux](https://www.kali.org/)
- [Medusa — documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — documentação](https://nmap.org/book/)
- [DVWA — repositório oficial](https://github.com/digininja/DVWA)
- [Samba — documentação](https://www.samba.org/samba/docs/)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

Projeto educacional desenvolvido em ambiente controlado como parte do desafio da DIO.
