# Cronograma Semanal — AI Product Engineer (Semanas 1 a 4)

> **Cadência sugerida pelo Plano de Carreira:** **1 hora por dia** (`20 min` de estudo + `40 min` de prática aplicada).  
> Caso concilie com trabalho, pós e o MVP do app de vidraceiros, sinta-se livre para estender qualquer semana para **2 a 3 semanas por tópico** para consolidar sem dispersão.

---

## Visão Geral

| Semana | Foco Principal | Tópicos Cobertos | Entregável Principal |
| :--- | :--- | :--- | :--- |
| **Semana 1** | Fundamentos de LLMs, Engenharia de Prompt & Structured Outputs | Tópico 1 | API com respostas validadas via Pydantic/Zod |
| **Semana 2** | Automação em Python, SQL & Pipelines RAG | Tópico 2 | Pipeline RAG com busca híbrida |
| **Semana 3** | Tool Calling, CrewAI & Protocolo MCP | Tópico 3 | Sistema Multiagente com Tool Calling e MCP |
| **Semana 4** | Frontend (Lovable), Streaming, Guardrails & Evals | Tópicos 4 e 5 | Aplicação web com Guardrails e Evals |

---

## Semana 1: Fundamentos de LLMs, Engenharia de Prompt & Saídas Estruturadas

- **Dias 1 a 2:** Conceitos de LLMs, arquiteturas, janelas de contexto e hiperparâmetros de geração (temperatura, tokens, custo).
- **Dias 3 a 4:** Engenharia de Prompt (Few-Shot, system prompts e delimitação de regras).
- **Dias 5 a 7:** Chamadas de API (OpenAI/Gemini) com saídas estruturadas em JSON (Pydantic/Zod).

**Entregável Principal:** API com respostas validadas via Pydantic/Zod.  
**Aplicação prática (Laboratório):** receber descrição de serviço (texto/áudio) e devolver um orçamento estruturado (peças, medidas, tipo de vidro, valor).

### Materiais e Referências
- **Formação Principal (Bootcamp Bradesco / DIO):**
  - Módulo: *Potencializando Sua Jornada com Inteligência Artificial*
  - Módulo: *Instruindo Agentes: Engenharia de Prompt e Modelos de Linguagem*
- **Conteúdos do Ecossistema (Drive & E-mails):**
  - *Guia Prático de Engenharia de Prompts e Cicatrizes de Código* (Documento do Drive)
  - Artigo Técnico: *ChatGPT - Combinando inteligência real e dados empresariais via API* (Newsletter Ada Tech)
  - Artigo Técnico: *As quatro engenharias de IA: do prompt básico à engenharia de contexto* (Newsletter DIO)
  - Trilha DIO PRO: *Fundamentos de Modelos de Linguagem de Grande Escala*

---

## Semana 2: Automação, SQL e Tratamento de Dados para Agentes (RAG)

- **Dias 8 a 9:** Automação em Python (estruturas de controle, manipulação de JSON/CSV e tratamento de exceções).
- **Dias 10 a 12:** Consultas SQL e modelagem relacional para suporte a agentes.
- **Dias 13 a 14:** Embeddings, busca vetorial e chunking para pipelines RAG.

**Entregável Principal:** Pipeline RAG com busca híbrida.  
**Aplicação prática (Laboratório):**
- **WebMedical:** assistente de suporte consultando manuais do sistema.
- **App de vidraceiros:** respostas baseadas em tabelas de preço e normas técnicas de vidro.

### Materiais e Referências
- **Formação Principal (Bootcamp Bradesco / DIO):**
  - Módulo: *Dados para o Agente: SQL e Copiloto*
  - Módulo: *Python: A Linguagem em que o Agente é Escrito*
  - Módulo: *Do Script ao Processo: Estruturas e Automação em Python*
- **Conteúdos do Ecossistema (Drive & E-mails):**
  - *Guia de Persistência Vetorial e Consulta Contextual com libSQL/SQLite* (Documento do Drive)
  - Projeto Prático: *Detecção de Anomalias em Transações com Python* (Bootcamp Bradesco / DIO)
  - Artigo Técnico: *Tratamento de dados não estruturados para treinamento e suporte a LLMs* (Newsletter de Engenharia)

---

## Semana 3: Orquestração de Agentes de IA, Tool Calling, CrewAI & Protocolo MCP

- **Dias 15 a 16:** Tool Calling para integração dos modelos com APIs externas.
- **Dias 17 a 19:** Orquestração com CrewAI (agentes especialistas, tarefas e memória).
- **Dias 20 a 21:** Protocolo MCP (Model Context Protocol) e padrão Harness para sistemas autônomos.

**Entregável Principal:** Sistema Multiagente com Tool Calling e MCP.  
**Aplicação prática (Laboratório):** conectar o agente às funções reais do sistema (`buscar cliente`, `consultar preço`, `agendar visita`) — ex.: assistente respondendo *"quais orçamentos estão parados há mais de 7 dias?"* direto no banco.

### Materiais e Referências
- **Formação Principal (Bootcamp Bradesco / DIO):**
  - Módulo: *Criando Agentes de IA com CrewAI*
- **Conteúdos do Ecossistema (Drive & E-mails):**
  - Projeto Prático: *Agente Financeiro e Operacional com MCP e CrewAI* (Bootcamp Bradesco / Drive)
  - Artigo Técnico: *Centralidade do Harness - Orquestração sistêmica e hierárquica de múltiplos agentes autônomos* (Newsletter iFood News)
  - Artigo Técnico: *Agentes Autônomos de IA e Persistência de Memória de Longo Prazo* (Newsletter Deploy na Sexta)
  - Live & Artigo: *Como sair do prompt isolado e montar um time multiagentes* (Newsletter DIO)

---

## Semana 4: Construção de Produto (Lovable), UX, Governança, Guardrails & Evals

- **Dias 22 a 23:** Interface frontend em Lovable conectada aos fluxos de IA.
- **Dias 24 a 25:** Implementação de Streaming (SSE) para UX de baixa latência.
- **Dias 26 a 27:** Camada de segurança (Guardrails, filtro de injeções de prompt e Triage Router).
- **Dias 28 a 30:** Avaliações contínuas (Evals), controle de tokens, logs de chamadas e finalização do projeto no ciclo AI-DLC.

**Entregável Principal:** Aplicação web com Guardrails e Evals.  
**Aplicação prática (Laboratório):**
- Garantir multi-tenant, controle de custo por usuário e cuidados de LGPD.
- Impedir que o app gere orçamento com valor errado ou sofra manipulação via *prompt injection*, mantendo revisão crítica sobre código gerado por IA.

### Materiais e Referências
- **Formação Principal (Bootcamp Bradesco / DIO):**
  - Módulo: *Do Agente ao Produto: Construindo com Lovable*
  - Módulo: *Projeto Final: O Futuro do Banco Está Fora do Banco*
- **Conteúdos do Ecossistema (Drive & E-mails):**
  - *Arquitetura de Produto: Motor Completo com Streaming SSE, Guardrails e Triage Router* (Documento do Drive)
  - Artigo Técnico: *AI-DLC, Spec-Driven Development vs. Vibe Coding e Governança Corporativa* (Newsletter Techbra)
  - Artigo Técnico: *Engenharia de IA e Governança - Como inovar sem comprometer a qualidade do software* (Newsletter IA Insights)
  - Artigo Técnico: *Desenvolvimento Orientado a Avaliações (Evals) e Ambientes Isolados para Agentes* (Newsletter SIS Innov)

---

## Checklist Final de Portfólio

- [ ] **API de Saídas Estruturadas:** Microserviço em Python/FastAPI validado via Pydantic.
- [ ] **Agente Operacional Integrado:** Sistema multiagente em CrewAI integrado via MCP.
- [ ] **Interface de Produto:** Frontend web em Lovable com Streaming SSE.
- [ ] **Governança & Qualidade:** Guardrails de segurança, proteção contra injeção de prompt, logs e suíte de Evals.
