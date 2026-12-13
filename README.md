# 🔐 Projeto de Auditoria de Segurança — Kali Linux, Medusa e DVWA

**Bootcamp:** Santander — Cibersegurança do Zero à Prática  
**Plataforma:** DIO  
**Projeto:** Simulando um Ataque Brute Force de Senhas com Medusa e Kali Linux  
**Repositório:** dio-bruteforce-medusa-kali  
**Status:** Em desenvolvimento — laboratório e documentação técnica.

---

## 📌 1. Apresentação do projeto

Este projeto faz parte do Bootcamp Santander — Cibersegurança do Zero à Prática, oferecido pela DIO.

O objetivo é desenvolver conhecimentos práticos em segurança da informação, Linux, redes de computadores, máquinas virtuais, análise de vulnerabilidades e auditoria de autenticação.

Durante o desenvolvimento, estou preparando um laboratório controlado utilizando Kali Linux, Metasploitable 2, DVWA e ferramentas de segurança, com destaque para a ferramenta Medusa.

Além de estudar as ferramentas, este repositório registra minha experiência real de aprendizagem, incluindo dificuldades técnicas, erros de configuração, soluções encontradas e conhecimentos adquiridos durante a montagem do ambiente.

A proposta não é apenas executar comandos, mas compreender o funcionamento dos sistemas, identificar riscos e aprender como proteger ambientes contra tentativas indevidas de acesso.

## 🎯 2. Objetivos

- Compreender os fundamentos da cibersegurança.
- Aprender a utilizar o Kali Linux.
- Conhecer a ferramenta Medusa e sua aplicação em auditorias autorizadas.
- Entender como funcionam ataques de força bruta e password spraying.
- Preparar máquinas virtuais para um laboratório de segurança.
- Configurar a comunicação entre diferentes máquinas virtuais.
- Conhecer o funcionamento do DVWA.
- Estudar serviços como FTP, Web e SMB.
- Identificar riscos relacionados a senhas fracas e falhas de autenticação.
- Aprender a documentar procedimentos técnicos.
- Desenvolver autonomia para investigar e resolver problemas.

## 🖥️ 3. Ambiente de laboratório

O ambiente de estudos foi planejado com máquinas virtuais no VirtualBox.

### Ferramentas e sistemas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema utilizado para os estudos e auditorias de segurança |
| Metasploitable 2 | Máquina virtual vulnerável para práticas controladas |
| DVWA | Aplicação web vulnerável para estudos de segurança |
| VirtualBox | Virtualização e gerenciamento das máquinas |
| Medusa | Ferramenta estudada para auditoria de autenticação |
| Nmap | Ferramenta de reconhecimento e análise de serviços |
| GitHub | Documentação e armazenamento do projeto |

### Configuração de rede no VirtualBox

Uma das etapas mais trabalhosas foi compreender como as máquinas virtuais deveriam se comunicar.

Foi necessário trabalhar com dois adaptadores de rede no Kali Linux:

**Adaptador 1 — Acesso à internet**

Utilizado para permitir que o Kali Linux tivesse acesso à internet, facilitando atualizações, downloads e instalação de ferramentas.

**Adaptador 2 — Comunicação do laboratório**

Utilizado para permitir a comunicação entre o Kali Linux e a máquina Metasploitable 2 dentro de uma rede privada de laboratório.

Essa separação foi importante para compreender que uma máquina virtual pode utilizar interfaces de rede diferentes para finalidades distintas.

Também foi necessário entender que a configuração da rede deve ser compatível entre as máquinas virtuais para que elas consigam se comunicar.

O laboratório deve permanecer isolado de redes e sistemas de terceiros, sem realizar testes sem autorização.

## 🧰 4. Etapas de preparação do laboratório

### 4.1. Preparação do Kali Linux

O Kali Linux foi utilizado como ambiente principal para estudar ferramentas de segurança e realizar a preparação do laboratório.

Durante essa etapa, foram trabalhados conceitos de:

- Sistema operacional Linux.
- Terminal e linha de comando.
- Instalação e preparação de ferramentas.
- Organização de arquivos e diretórios.
- Configuração de rede.
- Comunicação entre máquinas virtuais.

### 4.2. Preparação do DVWA

Uma das dificuldades encontradas foi a preparação do DVWA.

Foi necessário baixar e preparar o pacote utilizando o terminal, em vez de simplesmente abrir uma aplicação já pronta.

Esse processo exigiu mais atenção para compreender a utilização do terminal, a localização dos arquivos e as etapas necessárias para preparar a aplicação.

Essa experiência mostrou a importância de entender os procedimentos de instalação no Linux, principalmente quando se trabalha com aplicações destinadas a laboratórios de segurança.

O DVWA será utilizado como ambiente de estudos para compreender vulnerabilidades em aplicações web e mecanismos de autenticação.

### 4.3. Preparação do Metasploitable 2

O Metasploitable 2 faz parte do ambiente de laboratório proposto para estudar serviços vulneráveis.

A comunicação entre essa máquina e o Kali Linux exigiu atenção especial à configuração dos adaptadores de rede no VirtualBox.

O principal aprendizado foi compreender que não basta instalar as duas máquinas virtuais: também é necessário configurar corretamente a rede para que exista comunicação entre elas.

## ⚙️ 5. Dificuldades encontradas e aprendizados

Esta seção registra dificuldades reais enfrentadas durante a preparação do projeto.

### Dificuldade 1 — Configuração da rede no VirtualBox

Uma das maiores dificuldades foi configurar corretamente a rede das máquinas virtuais.

Inicialmente, foi necessário entender por que o Kali Linux precisava de acesso à internet e, ao mesmo tempo, precisava se comunicar com o Metasploitable 2.

A solução de configuração estudada foi utilizar dois adaptadores:

- Um adaptador destinado ao acesso à internet.
- Outro adaptador destinado à comunicação entre as máquinas do laboratório.

**O que aprendi:**

- Uma máquina virtual pode possuir mais de um adaptador de rede.
- Cada adaptador pode ter uma finalidade diferente.
- A comunicação entre máquinas virtuais depende da configuração correta da rede.
- É importante compreender a diferença entre acesso à internet e comunicação em uma rede privada.

Essa dificuldade foi importante para desenvolver uma compreensão mais prática dos fundamentos de redes de computadores.

### Dificuldade 2 — Download e preparação do DVWA pelo terminal

Outra dificuldade foi baixar e preparar o DVWA utilizando o terminal do Kali Linux.

Foi necessário compreender melhor a utilização da linha de comando e o processo de preparação de uma aplicação web para o laboratório.

**O que aprendi:**

- Como o terminal é utilizado para executar tarefas administrativas.
- A importância de compreender a localização dos arquivos.
- Que a instalação de uma aplicação pode exigir etapas diferentes de um simples download.
- A necessidade de conferir se os arquivos e componentes foram preparados corretamente.

Essa etapa reforçou meus estudos sobre Linux e administração de ambientes.

### Dificuldade 3 — Formatação do README no GitHub

Durante a criação da documentação, encontrei dificuldades com a formatação do texto no GitHub.

No início, não estava claro que o Markdown utiliza quebras de linha e espaçamentos específicos para organizar títulos, parágrafos, listas e blocos de código.

Também tive dificuldade para entender que era necessário pressionar Enter para criar as quebras de linha e separar corretamente os parágrafos.

**O que aprendi:**

- O README utiliza a linguagem de marcação Markdown.
- O símbolo `#` é utilizado para criar títulos.
- Listas podem ser organizadas utilizando hífens.
- O espaçamento entre parágrafos influencia a apresentação do documento.
- Blocos de código precisam de formatação própria.
- O GitHub apresenta uma visualização do documento formatado.

Essa etapa mostrou que documentar um projeto técnico também exige aprendizado e organização.

### Dificuldade 4 — Quebra de linha e execução de comandos no terminal Kali Linux

Durante a execução dos comandos apresentados na videoaula, encontrei uma dificuldade relacionada à formatação e à continuidade dos comandos no terminal do Kali Linux.

Em determinado momento, precisei executar um comando dividido em várias linhas. Inicialmente, não compreendi que a barra invertida (`\`), colocada no final da linha, tinha a função de indicar que o comando continuaria na linha seguinte.

Também percebi que não bastava copiar o código apresentado na videoaula e pressionar Enter em qualquer posição. Era necessário respeitar a estrutura do comando, colocando a barra invertida no final da linha, sem deixar espaços depois dela, e então pressionar Enter para continuar a escrita na linha seguinte.

A videoaula demonstrava o comando, mas não explicava detalhadamente essa particularidade da quebra de linha no terminal. Por isso, precisei investigar e compreender como essa sintaxe funcionava.

**Exemplo de comando dividido em linhas:**

```bash
comando \
--opcao1 valor1 \
--opcao2 valor2 \
--opcao3 valor3
```

Nesse exemplo:

- A barra invertida (`\`) no final da linha indica a continuação do comando.
- O Enter permite iniciar a próxima linha sem executar o comando ainda.
- A próxima parte do comando é escrita na linha seguinte.
- A última linha não precisa terminar com barra invertida.
- Não deve existir espaço depois da barra invertida, pois ela precisa ser o último caractere da linha.

**O que aprendi:**

- A barra invertida pode ser utilizada para indicar continuação de linha no shell Bash.
- É necessário compreender a sintaxe dos comandos, e não apenas copiá-los.
- A posição dos caracteres pode interferir diretamente na execução.
- A formatação de comandos longos facilita a leitura e a organização.
- Um comando pode ocupar várias linhas e continuar sendo interpretado como uma única instrução pelo terminal.

Essa dificuldade foi importante para meu aprendizado em Linux, pois me ajudou a compreender melhor a interpretação dos comandos pelo shell e a importância de conhecer a sintaxe antes de executar instruções no terminal.

## 🔎 6. Auditorias de segurança estudadas

O desafio propõe cenários de auditoria em serviços FTP, aplicações Web e SMB.

As atividades abaixo representam os cenários de estudo e documentação do projeto. Os resultados práticos serão registrados conforme cada teste for realizado e validado no laboratório autorizado.

### 6.1. Auditoria de autenticação FTP

**Objetivo:** compreender como funciona a autenticação em serviços FTP e estudar os riscos relacionados a senhas fracas.

**Ferramentas relacionadas:**

- Kali Linux.
- Medusa.
- Ambiente de laboratório com serviço FTP.

**Pontos estudados:**

- Funcionamento do serviço FTP.
- Processo de autenticação.
- Riscos de senhas previsíveis.
- Tentativas repetidas de autenticação.
- Importância de monitorar acessos.

**Medidas de proteção:**

- Utilizar senhas fortes.
- Desabilitar acessos desnecessários.
- Restringir o acesso ao serviço.
- Monitorar tentativas de autenticação.
- Preferir protocolos seguros quando aplicável.

**Status:** cenário previsto para documentação e validação prática.

### 6.2. Auditoria de aplicação Web com DVWA

**Objetivo:** estudar vulnerabilidades em aplicações web e compreender os riscos de mecanismos de autenticação inadequadamente protegidos.

**Ferramentas relacionadas:**

- Kali Linux.
- DVWA.
- Medusa, conforme compatibilidade do cenário.
- Navegador web.

**Pontos estudados:**

- Preparação de uma aplicação vulnerável.
- Funcionamento de formulários de autenticação.
- Riscos de tentativas repetidas de login.
- Importância de controles de segurança na aplicação.

**Medidas de proteção:**

- Implementar limitação de tentativas.
- Utilizar autenticação multifator.
- Monitorar tentativas suspeitas.
- Utilizar senhas fortes.
- Aplicar mecanismos de proteção contra automação indevida.

**Status:** ambiente em preparação e cenário previsto para documentação.

### 6.3. Auditoria de autenticação SMB

**Objetivo:** compreender o funcionamento da autenticação SMB e os riscos relacionados à enumeração de usuários e tentativas de autenticação.

**Ferramentas relacionadas:**

- Kali Linux.
- Medusa.
- Nmap.
- Metasploitable 2, conforme disponibilidade dos serviços no laboratório.

**Pontos estudados:**

- Conceitos de compartilhamento de arquivos em rede.
- Funcionamento do serviço SMB.
- Identificação de serviços disponíveis.
- Riscos de credenciais fracas.
- Importância do controle de acesso.

**Medidas de proteção:**

- Restringir o acesso ao serviço SMB.
- Desabilitar protocolos antigos quando possível.
- Utilizar senhas fortes.
- Monitorar eventos de autenticação.
- Manter sistemas atualizados.

**Status:** cenário previsto para documentação e validação prática.

## 🛡️ 7. Visão defensiva: como proteger os sistemas

O estudo de auditoria de autenticação também permite compreender como proteger os sistemas contra tentativas indevidas de acesso.

Entre as medidas de segurança estudadas estão:

1. Utilizar senhas fortes e exclusivas.
2. Implementar autenticação multifator.
3. Limitar a quantidade de tentativas de login.
4. Monitorar eventos e registros de autenticação.
5. Identificar padrões de acesso suspeitos.
6. Restringir serviços desnecessários.
7. Manter sistemas e aplicações atualizados.
8. Utilizar redes segmentadas e ambientes isolados.
9. Aplicar políticas de controle de acesso.
10. Realizar auditorias somente com autorização.

## 📚 8. Conhecimentos desenvolvidos

Durante a preparação deste projeto, estou desenvolvendo conhecimentos nas seguintes áreas:

**Linux:** utilização do terminal, manipulação de arquivos e preparação de aplicações.

**Redes:** configuração de adaptadores virtuais, comunicação entre máquinas e isolamento de laboratório.

**Virtualização:** utilização do VirtualBox para preparar ambientes de estudo.

**Cibersegurança:** compreensão de vulnerabilidades, riscos de autenticação e medidas de proteção.

**Auditoria:** estudo de ferramentas e cenários de avaliação de segurança.

**Documentação técnica:** organização de procedimentos, dificuldades, aprendizados e evidências.

**GitHub:** criação de repositório, README, arquivos e organização do portfólio.

## 📸 9. Evidências do projeto

As evidências serão organizadas na pasta `images`, conforme forem registradas.

Exemplos de evidências que poderão ser adicionadas:

- Configuração dos adaptadores de rede no VirtualBox.
- Kali Linux em execução.
- Metasploitable 2 em execução.
- Preparação do DVWA.
- Verificações de conectividade entre as máquinas.
- Resultados de reconhecimento de serviços.
- Registros dos testes autorizados.
- Evidências das medidas de proteção.

As capturas de tela deverão preservar informações sensíveis e não apresentar credenciais reais.

## ⚠️ 10. Limites e autorização

Todas as atividades práticas deste projeto devem ser realizadas exclusivamente em máquinas virtuais próprias ou ambientes com autorização expressa.

O objetivo é educacional e defensivo.

Não serão realizados testes de força bruta, enumeração ou exploração contra sistemas, redes, contas ou serviços de terceiros.

Os resultados serão documentados de acordo com o que for efetivamente observado no laboratório.

## 🚀 11. Próximas etapas

- [ ] Finalizar a configuração do laboratório no VirtualBox.
- [ ] Verificar a comunicação entre Kali Linux e Metasploitable 2.
- [ ] Finalizar a preparação do DVWA.
- [ ] Registrar as configurações de rede.
- [ ] Estudar e validar os serviços disponíveis no laboratório.
- [ ] Documentar o cenário FTP.
- [ ] Documentar o cenário Web com DVWA.
- [ ] Documentar o cenário SMB.
- [ ] Registrar os resultados e as evidências.
- [ ] Completar as recomendações de mitigação.
- [ ] Atualizar este README com a evolução do projeto.

## 👨‍💻 12. Considerações finais

Este projeto representa uma etapa importante da minha formação em cibersegurança.

Durante sua construção, percebi que aprender segurança da informação vai muito além de conhecer ferramentas ou copiar comandos.

Foi necessário investigar problemas, compreender configurações, interpretar erros, aprender a utilizar o terminal, configurar redes virtuais e descobrir como organizar corretamente a documentação técnica.

As dificuldades encontradas fizeram parte do aprendizado e ajudaram a desenvolver meu raciocínio técnico e minha autonomia.

Continuarei atualizando este repositório conforme avançar nas atividades do Bootcamp Santander — Cibersegurança do Zero à Prática.

**Aprender, testar, compreender, documentar e proteger.**

---

**Projeto educacional — DIO | Bootcamp Santander — Cibersegurança do Zero à Prática**
