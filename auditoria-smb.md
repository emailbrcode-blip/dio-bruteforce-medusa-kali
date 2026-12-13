# Auditoria de Segurança — Serviço SMB

## 1. Objetivo

Esta atividade faz parte do Bootcamp Santander — Cibersegurança do Zero à Prática, oferecido pela DIO.

O objetivo é estudar a segurança do serviço SMB (Server Message Block), compreender os mecanismos de autenticação e identificar riscos relacionados à exposição de usuários e ao uso de credenciais fracas.

A atividade utiliza como referência um laboratório controlado com Kali Linux e Metasploitable 2.

## 2. Ambiente utilizado

- Sistema operacional: Kali Linux.
- Máquina de laboratório: Metasploitable 2.
- Virtualização: Oracle VirtualBox.
- Ferramenta de auditoria estudada: Medusa.
- Ferramenta de reconhecimento: Nmap.

Todos os procedimentos devem ser realizados exclusivamente em máquinas próprias ou ambientes com autorização.

## 3. O que é SMB?

SMB significa Server Message Block.

É um protocolo utilizado para compartilhamento de arquivos, pastas, impressoras e outros recursos entre computadores em uma rede.

Por ser um serviço de comunicação e compartilhamento, sua configuração incorreta pode representar riscos à segurança das informações.

Durante esta atividade, o foco é compreender como funciona a autenticação e quais cuidados devem ser adotados para proteger os recursos compartilhados.

## 4. Preparação do laboratório

O ambiente foi planejado utilizando o VirtualBox, com Kali Linux e Metasploitable 2.

Uma das principais dificuldades durante a preparação foi configurar corretamente os adaptadores de rede.

Foi necessário compreender a utilização de dois adaptadores no Kali Linux:

- Adaptador 1: destinado ao acesso à internet.
- Adaptador 2: destinado à comunicação com a rede privada do laboratório.

Essa configuração permitiu estudar a separação entre a conexão externa e a comunicação entre as máquinas virtuais.

## 5. Ferramentas estudadas

### Kali Linux

Sistema operacional utilizado para os estudos de segurança e preparação do laboratório.

### Nmap

Ferramenta de reconhecimento utilizada para identificar serviços disponíveis em ambientes autorizados.

### Medusa

Ferramenta estudada para auditorias controladas de autenticação, permitindo compreender os riscos de tentativas automatizadas de acesso.

### Metasploitable 2

Máquina virtual vulnerável utilizada como ambiente de aprendizagem prática.

## 6. Conceitos de segurança estudados

Durante esta atividade, os principais conceitos abordados são:

- Funcionamento do protocolo SMB.
- Compartilhamento de arquivos em rede.
- Autenticação de usuários.
- Identificação de serviços.
- Enumeração de usuários.
- Password spraying.
- Riscos de credenciais fracas.
- Controle de acesso a recursos compartilhados.

## 7. Procedimento da auditoria

A atividade proposta consiste em:

1. Preparar as máquinas virtuais.
2. Verificar a comunicação entre Kali Linux e Metasploitable 2.
3. Identificar os serviços disponíveis no ambiente autorizado.
4. Verificar se existe um serviço SMB ativo.
5. Estudar os mecanismos de autenticação.
6. Compreender os riscos relacionados à enumeração de usuários.
7. Estudar o conceito de password spraying em ambiente controlado.
8. Registrar os resultados e as evidências.
9. Identificar medidas de proteção.

Qualquer teste de autenticação deve utilizar exclusivamente contas e sistemas de laboratório autorizados.

## 8. Resultados observados

**Status:** atividade em desenvolvimento.

- Comunicação entre as máquinas virtuais: a validar e documentar.
- Serviço SMB identificado: ainda não registrado.
- Enumeração de usuários: pendente de validação.
- Testes de autenticação: pendentes de execução e validação.
- Evidências: serão adicionadas após os testes.

Os resultados serão preenchidos somente depois da execução dos procedimentos no laboratório.

## 9. Dificuldades encontradas

### Configuração dos adaptadores de rede

Foi necessário compreender como utilizar dois adaptadores de rede no Kali Linux, separando o acesso à internet da comunicação privada com o Metasploitable 2.

Essa dificuldade contribuiu para desenvolver conhecimentos sobre redes virtuais e comunicação entre máquinas.

### Utilização do terminal Linux

Durante a preparação do laboratório, também foi necessário aprender a executar comandos no terminal e compreender a sintaxe utilizada pelo Bash.

Uma dificuldade específica foi entender a continuação de comandos em várias linhas utilizando a barra invertida (`\`) no final da linha, seguida imediatamente pelo Enter.

Essa experiência mostrou a importância de compreender os comandos antes de executá-los.

## 10. Recomendações de segurança

- Utilizar senhas fortes e exclusivas.
- Restringir o acesso aos serviços SMB.
- Desabilitar compartilhamentos desnecessários.
- Aplicar permissões adequadas aos usuários.
- Monitorar tentativas de autenticação.
- Evitar a exposição de serviços a redes não confiáveis.
- Desabilitar versões antigas e inseguras do protocolo quando possível.
- Manter os sistemas atualizados.
- Utilizar segmentação de rede para limitar acessos.

## 11. Conclusão

O estudo do serviço SMB permite compreender a importância da proteção dos recursos compartilhados em redes de computadores.

A atividade também contribui para desenvolver conhecimentos sobre autenticação, reconhecimento de serviços, enumeração e segurança de redes.

A preparação do laboratório demonstrou que a configuração correta das máquinas virtuais e da comunicação de rede é fundamental para a realização de auditorias controladas.

O objetivo é desenvolver raciocínio técnico para identificar riscos, interpretar resultados e aplicar medidas de proteção.

---

**Projeto educacional:** Bootcamp Santander — Cibersegurança do Zero à Prática | DIO.
