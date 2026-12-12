# Bradesco — Agentes de IA do Zero à Prática (`AI Product Engineer`)

Repositório de estudos, anotações e entregas práticas voltado à capacitação como **AI Product Engineer**, unindo o **Bootcamp Bradesco: Agentes de IA do Zero à Prática (DIO)** ao **Plano de Carreira (1h/dia)** com foco em aplicação real de produto.

---

## 🎯 Objetivo

Capacitar-se como **AI Product Engineer** para conceber, desenvolver e escalar produtos baseados em IA Generativa, com domínio prático em:
- LLMs via API com **saídas estruturadas** (JSON validado via Pydantic/Zod)
- **RAG** (embeddings, chunking e busca vetorial/híbrida)
- Automação e dados com **Python e SQL**
- Orquestração de agentes autônomos (**Tool Calling, CrewAI e protocolo MCP**)
- Interfaces de produto com **Lovable** e **Streaming SSE**
- Governança técnica (**Guardrails, Evals, logs, proteção contra prompt injection e ciclo AI-DLC**)

---

## 🧭 Direcionamento Estratégico (Plano de Carreira)

- **Diagnóstico:** unir base técnica (código + integrações), IA e vivência real de vendas/atendimento ao cliente. O principal risco a evitar é a **dispersão** (trabalho, pós, bootcamp, app próprio e várias ferramentas ao mesmo tempo).
- **Foco principal:** **Engenharia de IA aplicada a produto** usando projetos reais como laboratório:
  - **App dos vidraceiros (Micro-SaaS / Portfólio):** validar um MVP enxuto (cadastro de cliente, orçamento e acompanhamento) com 5 a 10 usuários reais e transformar cada tópico estudado em funcionalidade (ex.: orçamento estruturado por texto/áudio, busca em tabelas de preço e normas técnicas).
  - **Trabalho (WebMedical):** identificar automações e assistentes de suporte (ex.: busca em documentação/manuais e resumo de registros).
- **Ritmo recomendado:** **1 hora por dia** (`20 min` estudando + `40 min` aplicando no projeto/app/trabalho).

---

## 📚 Tópicos da Jornada

### Tópicos Iniciais da Formação (Bootcamp)
1. Engenharia de Prompt e Modelos de Linguagem (LLMs)
2. Automação e Dados com Python e SQL
3. Agentes de IA, Orquestração (CrewAI), Tool Calling e MCP
4. Construção de Aplicações de Produto e Interfaces (Lovable & Streaming)
5. Governança de IA, Guardrails, Avaliações (Evals) e Ciclo AI-DLC

### Os 5 Tópicos Prioritários (Aplicação em Produto)
1. **LLMs via API com saída estruturada:** chamadas diretas via código, JSON validado, system prompts, temperatura e custo por token *(ex.: orçamento estruturado no app de vidraceiros)*.
2. **Tool calling e agentes simples:** função/ferramenta acionada pela IA (`buscar cliente`, `consultar preço`, `agendar visita`) e integração via **MCP** *(ex.: assistente no app respondendo "quais orçamentos estão parados há mais de 7 dias?" consultando o banco)*.
3. **RAG (busca em documentos com IA):** embeddings, banco vetorial (ex.: `pgvector` ou `libSQL/SQLite`) e chunking *(ex.: manuais na WebMedical e normas/tabelas no app)*.
4. **Fundamentos de SaaS:** login, isolamento multi-tenant, assinaturas via **Google Play Billing**, controle de custo de IA por usuário e **LGPD**.
5. **Avaliação, segurança e qualidade (Evals & Guardrails):** testar se a IA responde certo (evals), registrar logs das chamadas, proteger contra *prompt injection* e **revisar com olhar crítico o código gerado por IA** *(ex.: evitar orçamento com valor errado que gera cancelamento)*.

---

## 🗓️ Visão Geral do Cronograma

| Semana | Foco Principal | Tópicos Cobertos | Entregável Principal |
| :--- | :--- | :--- | :--- |
| **Semana 1** | Fundamentos de LLMs, Engenharia de Prompt & Structured Outputs | Tópico 1 | API com respostas validadas via Pydantic/Zod |
| **Semana 2** | Automação em Python, SQL & Pipelines RAG | Tópico 2 | Pipeline RAG com busca híbrida |
| **Semana 3** | Tool Calling, CrewAI & Protocolo MCP | Tópico 3 | Sistema Multiagente com Tool Calling e MCP |
| **Semana 4** | Frontend (Lovable), Streaming, Guardrails & Evals | Tópicos 4 e 5 | Aplicação web com Guardrails e Evals |

👉 Veja os detalhes diários, materiais e referências em [`cronograma.md`](./cronograma.md).

---

## ✅ Checklist do Projeto Final de Portfólio

- [ ] **API de Saídas Estruturadas:** Microserviço em Python/FastAPI validado via Pydantic.
- [ ] **Agente Operacional Integrado:** Sistema multiagente em CrewAI integrado via MCP.
- [ ] **Interface de Produto:** Frontend web em Lovable com Streaming SSE.
- [ ] **Governança & Qualidade:** Guardrails de segurança, proteção contra injeção de prompt, logs e suíte de Evals.

---

## 📂 Estrutura da Pasta

```text
bradesco-agentes-de-ia-do-zero-a-pratica/
├── README.md              # Visão geral, objetivo e direcionamento estratégico
├── cronograma.md          # Roteiro detalhado das semanas 1 a 4 e referências
├── recursos.md            # Catálogo de módulos, docs do Drive e artigos por semana
└── anotacoes/
    └── semana-01.md       # Modelo de diário de bordo semanal (duplicar para próximas semanas)
```
