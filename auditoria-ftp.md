# Auditoria de Segurança — Serviço FTP

## 1. Objetivo

Esta atividade faz parte do projeto prático do Bootcamp Santander — Cibersegurança do Zero à Prática, da DIO.

O objetivo é estudar a segurança do serviço FTP, compreender seu processo de autenticação e identificar os riscos relacionados à utilização de senhas fracas.

A atividade utiliza como referência um laboratório controlado com Kali Linux e Metasploitable 2.

## 2. Ambiente utilizado

- Sistema de auditoria: Kali Linux.
- Máquina de laboratório: Metasploitable 2.
- Virtualização: Oracle VirtualBox.
- Ferramenta de auditoria estudada: Medusa.
- Ferramenta de reconhecimento: Nmap.

Os testes devem ocorrer exclusivamente em máquinas virtuais próprias e autorizadas.

## 3. Fundamentos estudados

FTP significa File Transfer Protocol e é um protocolo utilizado para transferência de arquivos entre computadores.

Durante os estudos, o foco é compreender:

- Como funciona um serviço FTP.
- Como ocorre a autenticação de usuários.
- Quais são os riscos de senhas fracas.
- Como tentativas repetidas de autenticação podem comprometer uma conta.
- Como identificar e reduzir esses riscos.

## 4. Preparação do laboratório

A preparação do ambiente exigiu configurar as máquinas virtuais no VirtualBox.

Uma dificuldade importante foi compreender a necessidade de dois adaptadores de rede no Kali Linux:

- Primeiro adaptador: acesso à internet.
- Segundo adaptador: comunicação com a rede privada do laboratório.

Essa configuração permitiu estudar a separação entre o acesso externo e a comunicação entre as máquinas virtuais.

## 5. Ferramentas estudadas

### Kali Linux

Sistema utilizado como ambiente principal para os estudos de segurança.

### Nmap

Ferramenta utilizada para reconhecimento de rede e identificação de serviços disponíveis no laboratório.

### Medusa

Ferramenta utilizada em auditorias autorizadas para avaliar a resistência dos mecanismos de autenticação a tentativas automatizadas de acesso.

## 6. Procedimento da auditoria

A atividade proposta consiste em:

1. Preparar o ambiente virtual.
2. Verificar a comunicação entre as máquinas.
3. Identificar se existe um serviço FTP disponível no ambiente autorizado.
4. Compreender o funcionamento da autenticação.
5. Estudar os riscos de utilização de credenciais fracas.
6. Registrar os resultados observados.
7. Identificar medidas de proteção.

**Importante:** os resultados da auditoria serão preenchidos somente após a execução e validação dos testes no laboratório.

## 7. Resultados observados

**Status:** atividade em desenvolvimento.

- Serviço FTP identificado: ainda não registrado.
- Comunicação entre as máquinas: resultado a registrar.
- Testes de autenticação: pendentes de validação.
- Evidências: serão adicionadas após a execução.

## 8. Dificuldades encontradas

Durante a preparação do projeto, uma das principais dificuldades foi configurar corretamente a comunicação entre as máquinas virtuais.

Foi necessário compreender a função dos dois adaptadores de rede no Kali Linux, separando o acesso à internet da comunicação privada com o Metasploitable 2.

Essa etapa ajudou a compreender melhor os conceitos de interfaces de rede, virtualização e comunicação entre sistemas.

Também foi necessário desenvolver familiaridade com o terminal Linux e com a utilização das ferramentas de segurança.

## 9. Recomendações de segurança

- Utilizar senhas fortes e exclusivas.
- Evitar credenciais padrão.
- Restringir o acesso ao serviço FTP.
- Monitorar tentativas de autenticação.
- Desabilitar serviços desnecessários.
- Preferir protocolos seguros de transferência de arquivos, como SFTP, quando aplicável.
- Manter os sistemas atualizados.

## 10. Conclusão

Esta atividade permite compreender como serviços de transferência de arquivos podem apresentar riscos quando não possuem controles adequados de autenticação e acesso.

O estudo também contribui para desenvolver conhecimentos em Linux, redes, reconhecimento de serviços e auditoria de segurança.

O objetivo é aprender a identificar riscos e compreender como preveni-los, sempre em ambientes controlados e autorizados.

---

**Projeto educacional:** Bootcamp Santander — Cibersegurança do Zero à Prática | DIO.
