# Relatório Técnico — Ataque de Brute Force com Medusa e Kali Linux

## 1. Identificação do projeto

**Projeto:** Desafio Medusa e Kali Linux  
**Curso:** Santander Bootcamp — Cibersegurança  
**Plataforma:** Digital Innovation One (DIO)  
**Ferramenta principal:** Medusa  
**Ambiente:** Kali Linux e Metasploitable 2  
**Autora:** Lara  
**Data de execução:** [preencher]

---

## 2. Introdução

Este projeto tem como objetivo demonstrar, em um ambiente de laboratório controlado, como funciona uma auditoria de autenticação utilizando a ferramenta Medusa, disponível no Kali Linux.

O exercício aborda o conceito de ataques de força bruta, a utilização de listas de usuários e senhas e a validação de credenciais em um serviço SMB.

A atividade possui finalidade exclusivamente educacional, sendo realizada em máquinas virtuais próprias e isoladas de redes externas.

## 3. Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer a ferramenta Medusa e sua aplicação em auditorias de segurança.
- Preparar um ambiente com Kali Linux e Metasploitable 2.
- Identificar serviços SMB disponíveis na máquina de laboratório.
- Criar listas controladas de usuários e senhas para os testes.
- Verificar os resultados da auditoria.
- Compreender os riscos de senhas fracas e a importância de medidas de proteção.

## 4. Fundamentação teórica

### 4.1 Brute Force

O ataque de força bruta consiste em testar diferentes combinações de credenciais até encontrar uma combinação válida. Esse tipo de ataque pode explorar senhas curtas, previsíveis ou reutilizadas.

### 4.2 Password Spraying

Consiste em testar uma senha comum em várias contas, em vez de testar muitas senhas em uma única conta. Essa abordagem pode tentar evitar mecanismos de bloqueio por excesso de tentativas em uma conta específica.

### 4.3 Credential Stuffing

Consiste na utilização de combinações de usuários e senhas obtidas em vazamentos anteriores para tentar acessar outros serviços.

### 4.4 SMB

O Server Message Block (SMB) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

### 4.5 Medusa

O Medusa é uma ferramenta de auditoria de autenticação que permite testar credenciais em diferentes serviços de rede. Seu funcionamento pode utilizar múltiplas conexões paralelas.

### 4.6 smbclient

O smbclient é uma ferramenta de linha de comando utilizada para acessar e interagir com compartilhamentos SMB.

## 5. Ambiente de laboratório

O ambiente foi planejado com as seguintes máquinas virtuais:

| Máquina | Sistema | Finalidade |
|---|---|---|
| Atacante de laboratório | Kali Linux | Executar as ferramentas de auditoria |
| Alvo de laboratório | Metasploitable 2 | Disponibilizar serviços vulneráveis para testes |

**Configuração de rede:** Rede interna do VirtualBox, compartilhada somente entre as máquinas do laboratório.

**Endereço IP do Kali Linux:** [preencher]  
**Endereço IP do Metasploitable 2:** [preencher]

> O Metasploitable 2 é intencionalmente vulnerável. Por isso, deve permanecer isolado, sem adaptador em modo Bridge e sem exposição à internet.

## 6. Metodologia e execução

### 6.1 Preparação do ambiente

As máquinas virtuais foram preparadas no VirtualBox, com o objetivo de estabelecer uma comunicação restrita entre Kali Linux e Metasploitable 2.

**Evidência:** `evidencias/01-ambiente-virtual.png`

**Evidência da rede:** `evidencias/02-configuracao-rede.png`

### 6.2 Identificação do endereço IP

No Kali Linux, foi utilizado o comando:

```bash
ip addr
```

No Metasploitable 2, foi utilizado:

```bash
ifconfig
```

**IP identificado no Kali:** [preencher]  
**IP identificado no Metasploitable 2:** [preencher]

### 6.3 Verificação do serviço SMB

Foi realizada uma verificação do serviço SMB no endereço IP da máquina de laboratório.

Exemplo de comando:

```bash
nmap -sV -p 139,445 IP_DO_METASPLOITABLE
```

**Resultado observado:** [preencher com o resultado real]

**Evidência:** `evidencias/03-identificacao-smb.png`

### 6.4 Criação das listas de usuários e senhas

Foram preparadas listas de usuários e senhas para simular uma auditoria de autenticação.

Os arquivos utilizados foram:

- `usuarios.txt`
- `senhas.txt`

As listas foram elaboradas exclusivamente para o ambiente controlado.

**Usuários de teste utilizados:** [preencher]  
**Senhas de teste utilizadas:** [preencher sem expor credenciais reais]

**Evidência:** `evidencias/04-wordlists.png`

### 6.5 Execução da auditoria com Medusa

A ferramenta Medusa foi utilizada para realizar testes controlados de autenticação no serviço SMB da máquina Metasploitable 2.

Comando utilizado:

```bash
medusa -h IP_DO_METASPLOITABLE -U usuarios.txt -P senhas.txt -M smbnt
```

O endereço de destino deve corresponder exclusivamente ao IP da máquina Metasploitable 2 do laboratório.

**Resultado observado:** [descrever o resultado real apresentado pelo Medusa]

**Quantidade de tentativas observadas:** [preencher, se disponível]  
**Credenciais válidas identificadas:** [preencher ou informar que nenhuma foi identificada]

**Evidência:** `evidencias/05-medusa.png`

### 6.6 Validação com smbclient

Após a auditoria, foi utilizado o smbclient para verificar o acesso SMB com uma credencial de teste autorizada.

Exemplo:

```bash
smbclient -L //IP_DO_METASPLOITABLE -U USUARIO
```

**Resultado observado:** [preencher com o resultado real]

**Evidência:** `evidencias/06-smbclient.png`

## 7. Resultados e análise

Nesta seção serão registrados os resultados obtidos durante a execução prática.

| Etapa | Resultado |
|---|---|
| Preparação das máquinas virtuais | [preencher] |
| Comunicação entre as máquinas | [preencher] |
| Identificação do serviço SMB | [preencher] |
| Criação das listas | [preencher] |
| Execução do Medusa | [preencher] |
| Validação com smbclient | [preencher] |

A análise deve considerar se foram identificadas credenciais válidas, se o serviço SMB estava acessível e quais condições poderiam facilitar uma tentativa de acesso não autorizado.

Não se deve considerar uma tentativa como bem-sucedida sem confirmação por meio dos resultados da ferramenta e da validação do acesso.

## 8. Riscos identificados

O uso de senhas fracas ou previsíveis pode facilitar ataques de força bruta e comprometer a confidencialidade e a integridade dos dados.

Entre os principais riscos estão:

- Acesso não autorizado a recursos compartilhados.
- Exposição de arquivos e informações internas.
- Comprometimento de contas com senhas previsíveis.
- Reutilização de credenciais entre diferentes serviços.
- Exploração de serviços desatualizados ou mal configurados.

## 9. Medidas de prevenção

Para reduzir os riscos relacionados a ataques de autenticação, recomenda-se:

1. Utilizar senhas longas, fortes e exclusivas.
2. Implementar autenticação multifator (MFA).
3. Aplicar políticas de bloqueio ou limitação de tentativas de autenticação.
4. Monitorar logs de acesso e tentativas malsucedidas.
5. Restringir o acesso aos serviços SMB.
6. Manter sistemas e serviços atualizados.
7. Desabilitar contas e serviços desnecessários.
8. Evitar reutilizar senhas em diferentes sistemas.

## 10. Conclusão

A atividade permite compreender, na prática, como ferramentas de auditoria de autenticação podem ser utilizadas para identificar riscos relacionados ao uso de senhas fracas.

O uso combinado de Kali Linux, Medusa, Nmap e smbclient possibilita observar diferentes etapas de uma avaliação de segurança, desde a identificação de serviços até a verificação de autenticação.

O laboratório também reforça a importância de manter serviços protegidos, utilizar credenciais robustas e implementar mecanismos adicionais de autenticação.

Os resultados definitivos desta atividade devem ser preenchidos com base nos testes efetivamente realizados e nas evidências coletadas.

## 11. Evidências

As capturas de tela da execução prática devem ser armazenadas na pasta `evidencias/`.

| Arquivo | Evidência esperada |
|---|---|
| `01-ambiente-virtual.png` | Máquinas virtuais no VirtualBox |
| `02-configuracao-rede.png` | Configuração da rede interna |
| `03-identificacao-smb.png` | Verificação das portas SMB |
| `04-wordlists.png` | Listas de usuários e senhas |
| `05-medusa.png` | Execução do Medusa |
| `06-smbclient.png` | Validação com smbclient |

## 12. Referências

- DIO — Digital Innovation One. Conteúdo educacional do desafio de Cibersegurança.
- Kali Linux — https://www.kali.org/
- Medusa — https://github.com/jmk-foofus/medusa
- Nmap — https://nmap.org/
- Samba — https://www.samba.org/
- VirtualBox — https://www.virtualbox.org/
