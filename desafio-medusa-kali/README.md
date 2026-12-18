# Auditoria de Credenciais SMB com Medusa, Kali Linux e Metasploitable 2

## Sobre o projeto

Este projeto foi desenvolvido como parte do desafio prático da DIO, com o objetivo de estudar técnicas de auditoria de credenciais e compreender os riscos associados ao uso de senhas fracas em serviços de rede.

O laboratório utiliza o Kali Linux como máquina de auditoria e o Metasploitable 2 como sistema-alvo intencionalmente vulnerável.

## Objetivo

Simular uma auditoria controlada de autenticação no protocolo SMB, utilizando o Medusa e validando os resultados com o smbclient.

## Ambiente

- VirtualBox
- Kali Linux
- Metasploitable 2
- Rede interna isolada
- Medusa
- Nmap
- smbclient

## Conceitos estudados

- Brute Force
- Password Spraying
- Credential Stuffing
- Wordlists
- Protocolo SMB
- Autenticação multifator (MFA)

## Etapas do laboratório

1. Preparação das máquinas virtuais.
2. Configuração da rede interna.
3. Identificação do serviço SMB.
4. Criação de listas artificiais de usuários e senhas.
5. Auditoria controlada com Medusa.
6. Validação com smbclient.
7. Análise dos resultados e recomendações de segurança.

## Evidências

As capturas de tela da execução serão armazenadas na pasta `evidencias/`.

## Resultados

[Preencher após a execução dos testes.]

## Conclusão

[Preencher após a conclusão do laboratório, considerando os resultados observados e os conhecimentos adquiridos.]

## Segurança e autorização

Todos os testes foram planejados para ocorrer exclusivamente em ambiente virtual próprio e isolado. Nenhum sistema de terceiros foi incluído no escopo.

## Referências

- DIO — Criando um ataque de Brute Force de senhas com Medusa e Kali Linux.
- Rapid7 — Metasploitable 2.
- Documentação do Nmap.
- Documentação do Medusa.
- Documentação do Samba.