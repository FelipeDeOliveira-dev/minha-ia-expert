# Minha IA Expert

**Use different LLMs as one team, over one memory you control.**

Minha IA Expert is a local-first desktop platform for running AI agents powered by different providers — Claude Code, Codex, Gemini/Antigravity and others — while sharing the same permitted context and memory across all of them.

Today, each coding agent keeps its own isolated context. Switching models means losing decisions, project knowledge and history. Minha IA Expert treats memory as user-owned infrastructure: agents are created per subject, each with its own scope and permissions, and every permitted agent reads from the same ai-memory layer instead of starting from zero.

## The core idea

- **One memory, many LLMs.** Context, decisions and knowledge live outside any single model, in a local ai-memory layer (markdown + SQLite FTS5) exposed to agents over MCP.
- **Permission before sharing.** Personal and work scopes never mix. Each agent has an explicit scope; read access comes first, write access only with user approval, and every memory carries provenance (origin, confidence, validity).
- **The user is the master.** A deterministic authorization policy decides what agents may ask each other, what needs a button click, and what is forbidden. The policy is editable in the UI with effect preview, history and undo.
- **Real terminals, real agents.** Each agent runs in its own real CLI terminal, with its own credentials. No credential is copied between agents.

## What is built

- Agent orchestration with groups, per-agent command, model and scope
- Shared ai-memory: typed memory (fact, procedure, decision), frontmatter validity, episodic capture pending user approval, offline consolidation suggestions, per-agent opening briefing
- Measured retrieval: FTS5 with deterministic reranking, scope/type/validity/confidence filters before ranking, recall@1 85% and recall@5 87% on a synthetic eval, zero cross-scope leaks in isolation tests
- Durable message queue (SQLite) with claim/lease/idempotency, fan-in, typed handoffs and a single "waiting for you" list for approvals
- Multi-agent bridge: an orchestrator can spawn child agents by role across providers, with worktree isolation, Windows AppContainer containment and VS Code review of the child's worktree
- Security hardening: sandboxed Electron renderer, named preload functions, IPC sender/format validation, navigation and permission denial by default, secret scanning of the packaged product with positive controls
- Credential vault using Windows DPAPI, per-agent credentials, redaction in logs
- Cost and consumption measurement per agent and provider, cost per successful task, routing signals and golden-task gates
- Windows installer with guided first use, versioned releases with published SHA-256, in-app update notice that never downloads or installs silently

## Architecture

```text
User (master)
  |
  v
Minha IA Expert (Electron, local)
  |-- Authorization policy (deterministic, editable, audited)
  |-- Durable queue + handoffs (SQLite)
  |-- ai-memory (markdown + FTS5, typed, provenance) -- MCP --> agents
  |-- Credential vault (Windows DPAPI)
  |-- Consumption / cost measurement
  |
  +-- Agent: Claude Code (own terminal, own credentials, own scope)
  +-- Agent: Codex (own terminal, own credentials, own scope)
  +-- Agent: Gemini / Antigravity (own terminal, own credentials, own scope)
  +-- Child agents spawned by role, contained, in their own worktree
```

Design decisions worth noting:

- **No vector database yet.** For a local corpus of technical terms, commands and decisions, markdown + FTS5 with measured retrieval is auditable and fast. An ADR records the numbers that would justify a hybrid local embedding layer later.
- **Code decides, models execute.** Authorization, routing limits and memory scope are deterministic code, not prompt instructions a model can talk its way around.
- **Honest limits.** DPAPI in the same Windows user is defense in depth, not strong isolation between agents; the product says so. Tests that depend on real user data are isolated with fixtures so suites stay green on a real machine.

## Status

In daily use by its maintainer to orchestrate work and personal agents, evolved in staged, tested increments with automated suites for policy, security, synchronization, authorization UI and installer, including clean-machine install and in-place upgrade tests preserving user data byte for byte.

The installable Windows product is being prepared for launch under the MIT license. This repository is the public showcase and architecture record; it does not contain user data, credentials or employer code.

## Maintainer

Felipe de Oliveira — data/software engineer in Curitiba, Brazil, working with Python, Apache Airflow and applied AI in production. Built because different LLMs should work as one team over one memory the user controls, instead of several isolated chats.


---

# Minha IA Expert (Português)

**Use diferentes LLMs como um time só, sobre uma memória que você controla.**

O Minha IA Expert é uma plataforma local para rodar agentes de IA de provedores diferentes — Claude Code, Codex, Gemini/Antigravity e outros — compartilhando o mesmo contexto e a mesma memória permitida entre todos eles.

Hoje cada agente de código guarda seu próprio contexto isolado. Trocar de modelo significa perder decisões, conhecimento do projeto e histórico. O Minha IA Expert trata a memória como infraestrutura do usuário: agentes são criados por assunto, cada um com seu escopo e suas permissões, e todo agente permitido lê da mesma camada de ai-memory em vez de começar do zero.

## A ideia central

- **Uma memória, várias LLMs.** Contexto, decisões e conhecimento vivem fora de qualquer modelo específico, numa camada local de ai-memory (markdown + SQLite FTS5) exposta aos agentes via MCP.
- **Permissão antes de compartilhar.** Escopo pessoal e de trabalho nunca se misturam. Cada agente tem escopo explícito; leitura primeiro, escrita só com aprovação do usuário, e toda memória carrega proveniência (origem, confiança e validade).
- **O usuário é o master.** Uma política determinística de autorização decide o que os agentes podem pedir uns aos outros, o que precisa de clique e o que é proibido. A política é editável na tela, com prévia do efeito, histórico e desfazer.
- **Terminais reais, agentes reais.** Cada agente roda no seu terminal CLI de verdade, com credencial própria. Nenhuma credencial é copiada entre agentes.

## O que já está construído

- Orquestração de agentes com grupos, comando, modelo e escopo por agente
- Ai-memory compartilhada: memória tipada (fato, procedimento, decisão), validade por frontmatter, captura episódica pendente de aprovação, sugestões de consolidação offline e briefing de abertura por agente
- Busca medida: FTS5 com reranking determinístico, filtros de escopo, tipo, validade e confiança antes do ranking, recall@1 de 85% e recall@5 de 87% em avaliação sintética, zero vazamento entre escopos nos testes de isolamento
- Fila durável de mensagens (SQLite) com claim, lease e idempotência, fan-in, handoffs tipados e lista única "Esperando você" para aprovações
- Ponte multiagente: o orquestrador dispara agentes filhos por papel entre provedores, com worktree isolado, contenção AppContainer do Windows e revisão do worktree no VS Code
- Segurança: renderer Electron em sandbox, funções nomeadas no preload, validação de remetente e formato nos canais IPC, navegação e permissões negadas por padrão, varredura de segredo do produto empacotado com controles positivos
- Cofre de credenciais com DPAPI do Windows, credencial por agente e redação em logs
- Medição de custo e consumo por agente e provedor, custo por tarefa bem-feita, sinais de roteamento e provas golden
- Instalador Windows com primeiro uso guiado, versões registradas com SHA-256 publicado e aviso de versão nova que nunca baixa nem instala sozinho

## Decisões de arquitetura

- **Sem banco vetorial por enquanto.** Para um acervo local de termos técnicos, comandos e decisões, markdown + FTS5 com busca medida é auditável e rápido. Um ADR registra os números que justificariam uma camada híbrida de embeddings locais depois.
- **Código decide, modelo executa.** Autorização, limites de roteamento e escopo de memória são código determinístico, não instrução em prompt que o modelo consegue contornar conversando.
- **Limites honestos.** DPAPI no mesmo usuário do Windows é defesa em profundidade, não isolamento forte entre agentes; o produto declara isso. Testes que dependem de dado real do usuário são isolados com fixtures para as suítes ficarem verdes numa máquina de verdade.

## Estado

Em uso diário do mantenedor para orquestrar agentes de trabalho e pessoais, evoluído em etapas testadas, com suítes automatizadas de política, segurança, sincronia, tela de autorizações e instalador, incluindo instalação em máquina limpa e atualização por cima preservando os dados do usuário byte a byte.

O produto instalável para Windows está sendo preparado para lançamento sob licença MIT. Este repositório é a vitrine pública e o registro de arquitetura; não contém dado de usuário, credencial nem código de empresa.

## Mantenedor

Felipe de Oliveira — engenheiro de dados e software em Curitiba, Brasil, trabalhando com Python, Apache Airflow e IA aplicada em produção. Construído porque diferentes LLMs deveriam trabalhar como um time só sobre uma memória que o usuário controla, em vez de várias conversas isoladas.
