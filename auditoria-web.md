# Auditoria de Segurança — Aplicação Web DVWA

## 1. Objetivo

Esta atividade faz parte do Bootcamp Santander — Cibersegurança do Zero à Prática, oferecido pela DIO.

O objetivo é estudar vulnerabilidades em aplicações Web utilizando o DVWA (Damn Vulnerable Web Application), um ambiente desenvolvido para práticas de segurança em laboratório.

A atividade busca compreender os mecanismos de autenticação, os riscos de tentativas repetidas de acesso e a importância da proteção de aplicações Web.

## 2. Ambiente utilizado

- Sistema operacional: Kali Linux.
- Aplicação vulnerável: DVWA.
- Virtualização: Oracle VirtualBox.
- Ferramenta de auditoria estudada: Medusa.
- Navegador: utilizado para acessar a aplicação no laboratório.

Os testes devem ser realizados exclusivamente em ambiente próprio e autorizado.

## 3. O que é o DVWA?

DVWA significa Damn Vulnerable Web Application.

É uma aplicação Web intencionalmente vulnerável, utilizada para fins educacionais e para estudar diferentes problemas de segurança em aplicações.

Por meio dela, é possível compreender como determinadas falhas podem ocorrer e quais medidas podem ser utilizadas para proteger sistemas Web.

## 4. Preparação do ambiente

Uma das etapas que exigiu mais atenção foi baixar e preparar o pacote do DVWA utilizando o terminal do Kali Linux.

Durante esse processo, foi necessário aprender a utilizar comandos para preparar os arquivos e compreender melhor a organização dos diretórios no Linux.

Essa etapa mostrou que instalar uma aplicação para laboratório pode exigir mais do que simplesmente realizar o download.

Também foi necessário compreender a configuração de rede no VirtualBox, utilizando adaptadores com finalidades diferentes:

- Um adaptador para acesso à internet.
- Outro adaptador para comunicação com a rede privada do laboratório.

## 5. Ferramentas e tecnologias estudadas

### Kali Linux

Sistema operacional utilizado para os estudos e preparação do ambiente.

### DVWA

Aplicação Web utilizada para estudar vulnerabilidades em um ambiente controlado.

### Medusa

Ferramenta estudada para compreender auditorias de autenticação e os riscos de tentativas automatizadas de acesso.

### Navegador Web

Utilizado para acessar a aplicação e observar seu funcionamento.

## 6. Conceitos de segurança estudados

Durante esta atividade, o foco está nos seguintes conceitos:

- Autenticação de usuários.
- Proteção de formulários de login.
- Tentativas repetidas de autenticação.
- Senhas fracas.
- Controle de acesso.
- Vulnerabilidades em aplicações Web.
- Proteção contra automação indevida.

## 7. Procedimento da auditoria

A atividade proposta consiste em:

1. Preparar o DVWA no ambiente de laboratório.
2. Verificar se a aplicação está funcionando.
3. Acessar a aplicação pelo navegador.
4. Compreender seu mecanismo de autenticação.
5. Estudar os riscos de tentativas automatizadas de login.
6. Avaliar os mecanismos de proteção disponíveis no cenário.
7. Registrar os resultados e as evidências.

A utilização da Medusa deverá respeitar as características e a compatibilidade do mecanismo de autenticação estudado.

## 8. Resultados observados

**Status:** atividade em desenvolvimento.

- Download e preparação do pacote DVWA: realizados durante a preparação do laboratório.
- Funcionamento da aplicação: a confirmar com registro de evidência.
- Testes de autenticação: pendentes de validação.
- Evidências: serão adicionadas após a execução e verificação.

## 9. Dificuldades encontradas

### Preparação do DVWA pelo terminal

Foi necessário baixar e preparar o pacote do DVWA utilizando o terminal do Kali Linux.

Essa etapa exigiu maior atenção à execução dos comandos e à organização dos arquivos.

### Configuração de rede no VirtualBox

Também foi necessário compreender como configurar os adaptadores de rede para permitir o acesso à internet e a comunicação privada entre as máquinas virtuais.

### Quebra de linha em comandos Linux

Durante os estudos, encontrei dificuldade para executar comandos apresentados em várias linhas na videoaula.

Aprendi que a barra invertida (`\`), quando colocada no final da linha e imediatamente seguida pelo Enter, indica a continuação do comando na linha seguinte.

Essa descoberta foi importante para entender melhor a sintaxe do Bash e evitar erros ao executar comandos longos.

## 10. Recomendações de segurança

- Utilizar senhas fortes.
- Implementar autenticação multifator.
- Limitar tentativas repetidas de login.
- Monitorar eventos de autenticação.
- Proteger formulários contra automação indevida.
- Utilizar conexões HTTPS.
- Manter aplicações e componentes atualizados.
- Aplicar validação adequada dos dados recebidos.

## 11. Conclusão

O estudo do DVWA permite compreender como vulnerabilidades em aplicações Web podem afetar a segurança de usuários e sistemas.

A preparação do ambiente também contribuiu para desenvolver conhecimentos em Linux, terminal, redes e virtualização.

Esta atividade faz parte do processo de aprendizagem prática em cibersegurança, buscando desenvolver a capacidade de identificar problemas, compreender seus riscos e estudar medidas de prevenção.

---

**Projeto educacional:** Bootcamp Santander — Cibersegurança do Zero à Prática | DIO.
