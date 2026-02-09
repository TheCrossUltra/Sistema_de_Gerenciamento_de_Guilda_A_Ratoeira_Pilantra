# Documento de Requisitos
## Sistema de Gestão de Guildas - A Ratoeira Pilantra
### 1. Visão Geral

O Sistema de Gestão de Guildas é uma aplicação web destinada ao gerenciamento de guildas em um ambiente inspirado em jogos online, permitindo o controle de membros, missões, rankings e recompensas.

O sistema tem como objetivo organizar as atividades internas da guilda, garantindo controle, rastreabilidade e padronização das informações, utilizando boas práticas de engenharia de software.

### 2. Objetivo do Sistema

Fornecer uma plataforma centralizada para:

gerenciar guildas e seus membros;

cadastrar e acompanhar missões;

controlar rankings e recompensas;

apoiar a tomada de decisão do líder da guilda.

### 3. Stakeholders

**Administrador do Sistema**: responsável pela configuração geral.

**Líder da Guilda**: gerencia membros, missões e recompensas.

**Membro da Guilda**: participa das missões e consulta informações.

**Sistema**: responsável por aplicar regras de negócio e garantir a integridade dos dados.

### 4. Requisitos Funcionais (RF)

RF01 – Permitir o cadastro de guildas.

RF02 – Permitir o cadastro e gerenciamento de membros da guilda.

RF03 – Permitir a criação, edição e exclusão de missões.

RF04 - Limitar o total de participantes das missões 

RF05 – Permitir que membros participem de missões disponíveis.

RF06 – Controlar o status das missões (disponível, em andamento, concluída).

RF07 – Gerenciar recompensas associadas às missões.

RF08 – Manter um ranking dos membros baseado no desempenho.

RF09 – Permitir consulta às informações da guilda e histórico de missões.

### 5. Requisitos Não Funcionais (RNF)

RNF01 – O sistema deve ser acessível via navegador web.

RNF02 – O sistema deve adotar arquitetura cliente-servidor.

RNF03 – A comunicação entre cliente e servidor deve ocorrer via API REST utilizando JSON.

RNF04 – O sistema deve possuir autenticação e controle de acesso por perfil de usuário.

RNF05 – Os dados devem ser persistidos em banco de dados relacional.

RNF06 – O sistema deve ser desenvolvido utilizando boas práticas de codificação e organização em camadas.

### 6. Regras de Negócio (RN)

RN01 – Apenas o líder da guilda pode aprovar novos membros.

RN02 – Um membro só pode participar de missões disponíveis.

RN03 – Uma missão só pode ser marcada como concluída após validação do líder.

RN04 – Recompensas são liberadas apenas após a conclusão da missão.

RN05 – O ranking dos membros deve ser atualizado automaticamente conforme o desempenho.

### 7. Premissas e Restrições

O sistema será desenvolvido inicialmente como aplicação web.

A autenticação será baseada em perfis de usuário.

O projeto visa fins educacionais e de demonstração técnica.

### 8. Considerações Finais

Este documento serve como base para as etapas de modelagem, desenvolvimento, testes e manutenção do sistema, podendo ser ajustado conforme a evolução do projeto.