# Sistema de Gestão das Olimpíadas (SGO)

Este repositório contém a documentação e os diagramas arquiteturais do Sistema de Gestão das Olimpíadas (SGO), desenvolvido para coordenar competições, inscrições, alocação de locais e o quadro de medalhas do evento.

---

## 📖 Histórias de Usuário

As histórias de usuário abaixo foram mapeadas a partir das regras de negócio do sistema e de seus requisitos implícitos:

* **US01 - Cadastros Base:** Como Organizador, eu quero manter os cadastros de Países, Atletas, Locais de Prova e Modalidades, para ter uma base de dados estruturada antes de iniciar as competições.
* **US02 - Cadastro de Competições:** Como Organizador, eu quero cadastrar competições (incluindo modalidade, data, horário e local), para estruturar o calendário do evento.
* **US03 - Inscrição de Atletas:** Como Atleta (ou Comitê), eu quero me inscrever em competições específicas, com o sistema validando que eu só posso representar um único país em cada modalidade, para garantir a lisura da competição.
* **US04 - Alocação de Locais:** Como Organizador, eu quero alocar os locais de prova para as competições, com o sistema bloqueando conflitos de horário (um local por competição por vez), para evitar problemas no cronograma físico do evento.
* **US05 - Controle de Resultados:** Como Organizador, eu quero registrar os resultados após cada prova, definindo o vencedor, o 2º e o 3º lugar, para distribuir as medalhas corretamente.
* **US06 - Relatório de Medalhas:** Como Organizador, eu quero gerar um relatório do quadro de medalhas, mostrando o desempenho de cada país (Ouro, Prata e Bronze), para exibir ao público quem está liderando as Olimpíadas.
* **US07 - Consulta de Calendário:** Como Atleta (ou Comitê), quero visualizar o calendário geral de competições filtrado por data e local, para me programar para assistir ou participar dos eventos.
* **US08 - Listagem de Inscritos:** Como Organizador, quero visualizar a lista completa de atletas inscritos em uma modalidade específica, para preparar a logística, as raias e as credenciais do dia da prova.
* **US09 - Atualização de Resultados:** Como Organizador, quero ter a opção de editar um resultado já registrado (em caso de desclassificação por doping, por exemplo), para garantir que a distribuição de medalhas seja sempre justa e auditável.
* **US10 - Painel Público de Medalhas:** Como Espectador, quero acessar um painel visual (dashboard) com o quadro de medalhas atualizado em tempo real, para acompanhar o desempenho do meu país.

---

## 📐 Diagramas do Sistema

Abaixo estão os diagramas modelados em UML (PlantUML) que detalham a estrutura, comportamento e infraestrutura do SGO. 

*(Os códigos-fonte `.puml` de cada diagrama podem ser encontrados na pasta `codigos/` deste repositório).*

### 1. Diagrama de Caso de Uso
![Diagrama de Caso de Uso](imagens/diagrama-de-caso-de-uso.png)

### 2. Diagrama de Classes
![Diagrama de Classes](imagens/diagrama-de-classes.png)

### 3. Diagrama de Pacotes
![Diagrama de Pacotes](imagens/diagrama-de-pacotes.png)

### 4. Diagrama de Componentes
![Diagrama de Componentes](imagens/diagrama-de-componentes.png)

### 5. Diagrama de Implantação
![Diagrama de Implantação](imagens/diagrama-de-implantação.png)