# Minha IA Expert

**Use different LLMs as one team, over one memory you control.**

Minha IA Expert is a local-first desktop platform for running AI agents powered by different providers (Claude Code, Codex, Gemini/Antigravity and others) while sharing the same permitted context and memory across all of them.

Today, each coding agent keeps its own isolated context. Switching models means losing decisions, project knowledge and history. Minha IA Expert treats memory as user-owned infrastructure: agents are created per subject, each with its own scope and permissions, and every permitted agent reads from the same ai-memory layer instead of starting from zero.

## Status: version 1.1.1

Version 1.1.1 was closed and validated on December 21, 2026. It is still in closed testing before the public launch. The Windows installer needs no administrator rights. The guided first use, in simple Portuguese, asks questions and builds the initial structure with the user. Everything can be reconfigured later by the master user.

## The core idea

- **One shared ai-memory, many LLMs.** This is the essential part of the product. Agents are organized by subject, and different LLMs work over the same context and the same permitted memory.
- **Personal and work scopes do not cross-read.** Each agent has an explicit scope. Personal memory stays personal, work memory stays at work, and read access comes before write access, which needs user approval.
- **A manual seeded in the initial memory.** The product manual is seeded into the initial memory, so the first LLM can answer how to use the product, how it works, who built it and why, citing the source.
- **The user is the master.** A deterministic authorization policy decides what agents may ask each other, what needs a button click, and what is forbidden. A read-only panel is not enough, so the policy is editable on screen with effect preview, history and undo. Fixed safety locks are declared as fixed.
- **Real terminals, real agents.** Each agent runs in its own real CLI terminal, with its own credentials and scope. No credential is copied between agents.

## Memory search

Local hybrid search combines markdown files, SQLite FTS5 and local embeddings with the packaged multilingual-e5-small model. It searches by meaning and by word, and scope filters run before ranking, so an agent only ranks memory it is allowed to see. Earlier notes said there was no vector store or embedding layer. That is no longer true.

On retrieval quality, the honest claim is narrow: recall@1 of 85% and recall@5 of 87% came from a synthetic evaluation of the measured lexical search. That is a measured result for that evaluation, not a general promise, and no new recall number is claimed for the hybrid search yet.

## Memory tools follow the scope

The memory tools announced to an agent describe only what that agent may use. A personal agent announces only its own memory, authorized shared personal memory and the manual. A work agent announces only the bases in its own scope.

Effective access was proven, not assumed: a personal canary was found where it should be found, synthetic work bait was absent where it should not appear, turning access off revoked it, and the record kept no content and no credential.

## Codex with memory

Codex connected with memory opens without a daemon so it receives the MCP credential for the right scope, and the Memory screen shows what is pending and what is in effect.

## Safe defaults

A fresh install starts with zero scheduled tasks and no automatic trigger before the user interacts with the product. A new version notice never downloads or installs anything on its own.

## What is built

- Agent orchestration with groups, per-agent command, model and scope
- Shared ai-memory with typed memory (fact, procedure, decision), frontmatter validity, episodic capture pending user approval, offline consolidation suggestions and a per-agent opening briefing
- Local hybrid search over markdown, SQLite FTS5 and packaged local embeddings, with scope, type, validity and confidence filters before ranking
- Durable message queue (SQLite) with claim, lease and idempotency, fan-in, typed handoffs and a single "waiting for you" list for approvals
- Multi-agent bridge: an orchestrator can spawn child agents by role across providers, with worktree isolation and containment
- Security hardening: sandboxed Electron renderer, named preload functions, IPC sender and format validation, navigation and permission denial by default, and secret scanning of the packaged product with positive controls
- Credential vault using Windows DPAPI, per-agent credentials and redaction in logs
- Windows installer without administrator rights, guided first use in simple Portuguese, and an update notice that never downloads or installs by itself

## Architecture

```text
User (master)
  |
  v
Minha IA Expert (Electron, local)
  |-- Authorization policy (deterministic, editable, audited)
  |-- Durable queue + handoffs (SQLite)
  |-- ai-memory (markdown + SQLite FTS5 + local embeddings) -- MCP --> agents
  |-- Credential vault (Windows DPAPI)
  |
  +-- Agent: Claude Code (own terminal, own credentials, own scope)
  +-- Agent: Codex (own terminal, own credentials, own scope)
  +-- Agent: Gemini / Antigravity (own terminal, own credentials, own scope)
  +-- Child agents spawned by role, contained, in their own worktree
```

Design decisions worth noting:

- **Code decides, models execute.** Authorization, routing limits and memory scope are deterministic code, never a prompt asking a model to behave.
- **Memory stays local and inspectable.** Markdown remains the readable source, with SQLite FTS5 and local embeddings as the search layer over it.

## Validation of version 1.1.1

Version 1.1.1 was validated on the final file, not only on a development build. The checks covered the client, a clean machine, an upgrade over an existing install, the Codex connection in the installed product, memory by scope, the official logo, a readable first use in light and dark themes, and a brand sweep with positive controls. Check counts from that validation: client 22, clean machine 47, upgrade 15, Codex connection in the installed product 48. The closed-test installer hash is not published here.

## Honest limits

- Windows, Node.js and your own account with each provider are requirements. The product does not include any AI subscription.
- The installer is not digitally signed yet, so Windows SmartScreen may warn on first run.
- DPAPI under the same Windows user is defense in depth, not strong isolation between agents. That boundary is stated, not hidden.
- Consumption visible per provider and cost per accepted result are the direction of the next step, not a finished feature. No token saving is promised without measurement.

## Maintainer

Felipe de Oliveira, data and software engineer in Curitiba, Brazil, working with Python, Apache Airflow, SQL and AI tooling. Minha IA Expert is built and used daily by its maintainer.

---

# Minha IA Expert (Português)

**Use diferentes LLMs como um time só, sobre uma memória que você controla.**

O Minha IA Expert é uma plataforma local para rodar agentes de IA de provedores diferentes (Claude Code, Codex, Gemini/Antigravity e outros) compartilhando o mesmo contexto permitido e a mesma memória entre todos eles.

Hoje cada agente de código guarda seu próprio contexto isolado. Trocar de modelo significa perder decisões, conhecimento do projeto e histórico. O Minha IA Expert trata a memória como infraestrutura do usuário: os agentes são criados por assunto, cada um com seu escopo e suas permissões, e todo agente permitido lê da mesma camada ai-memory em vez de começar do zero.

## Status: versão 1.1.1

A versão 1.1.1 foi fechada e homologada em 21 de dezembro de 2026. Ela ainda está em teste fechado, antes do lançamento público. O instalador Windows não pede administrador. O primeiro uso guiado, em português simples, pergunta e monta a estrutura inicial junto com o usuário. Tudo pode ser reconfigurado depois pelo usuário master.

## A ideia central

- **Uma ai-memory compartilhada, várias LLMs.** Esse é o essencial do produto. Os agentes são organizados por assunto, e LLMs diferentes trabalham sobre o mesmo contexto e a mesma memória permitida.
- **Escopo pessoal e trabalho sem leitura cruzada.** Cada agente tem um escopo explícito. Memória pessoal fica no pessoal, memória de trabalho fica no trabalho, e a leitura vem antes da escrita, que pede aprovação do usuário.
- **Manual semeado na memória inicial.** O manual do produto é semeado na memória inicial, para a primeira LLM responder como usar, como funciona, quem fez e por quê, citando a fonte.
- **O usuário é o master.** Uma política de autorização determinística decide o que os agentes podem pedir um ao outro, o que precisa de clique e o que é proibido. Painel só de leitura não basta, então a política é editável na tela, com prévia de efeito, histórico e desfazer. As travas de segurança fixas são declaradas como fixas.
- **Terminais reais, agentes reais.** Cada agente roda no seu próprio terminal CLI real, com suas credenciais e seu escopo. Nenhuma credencial é copiada entre agentes.

## Busca na memória

A busca híbrida local combina arquivos markdown, SQLite FTS5 e embeddings locais com o modelo multilingual-e5-small empacotado. Ela busca por significado e por palavra, e os filtros de escopo rodam antes do ranking, então um agente só ranqueia a memória que ele pode ver. Notas antigas diziam que não havia banco vetorial nem camada de embeddings. Isso não é mais verdade.

Sobre qualidade de recuperação, a afirmação honesta é estreita: recall@1 de 85% e recall@5 de 87% vieram de uma avaliação sintética da busca lexical medida. É um resultado medido naquela avaliação, não uma promessa geral, e ainda não há número novo de recall afirmado para a busca híbrida.

## Ferramentas de memória seguem o escopo

As ferramentas de memória anunciadas para um agente descrevem só o que aquele agente pode usar. Um agente pessoal anuncia só a memória própria, a memória pessoal compartilhada autorizada e o manual. Um agente de trabalho anuncia só as bases do escopo dele.

O acesso efetivo foi provado, não presumido: um canário pessoal foi encontrado onde devia ser encontrado, uma isca sintética de trabalho estava ausente onde não devia aparecer, desligar o acesso revogou o acesso, e o registro não guardou conteúdo nem credencial.

## Codex com memória

O Codex ligado com memória usa uma abertura sem daemon para receber a credencial MCP do escopo certo, e a tela Memória mostra o que está pendente e o que está valendo.

## Padrões seguros

O produto instalado nasce com zero tarefas agendadas e sem disparo automático antes da interação do usuário. O aviso de versão nova nunca baixa nem instala nada sozinho.

## O que está construído

- Orquestração de agentes com grupos, comando, modelo e escopo por agente
- Ai-memory compartilhada com memória tipada (fato, procedimento, decisão), validade no frontmatter, captura episódica aguardando aprovação do usuário, sugestões de consolidação offline e briefing de abertura por agente
- Busca híbrida local sobre markdown, SQLite FTS5 e embeddings locais empacotados, com filtros de escopo, tipo, validade e confiança antes do ranking
- Fila de mensagens durável (SQLite) com claim, lease e idempotência, fan-in, handoffs tipados e uma lista única de "esperando você" para aprovações
- Ponte multiagente: um orquestrador pode criar agentes filhos por papel entre provedores, com isolamento por worktree e contenção
- Endurecimento de segurança: renderer Electron em sandbox, funções preload nomeadas, validação de remetente e formato no IPC, navegação e permissão negadas por padrão e varredura de segredos no produto empacotado com controles positivos
- Cofre de credenciais com DPAPI do Windows, credenciais por agente e redação em logs
- Instalador Windows sem administrador, primeiro uso guiado em português simples e aviso de atualização que nunca baixa nem instala sozinho

## Arquitetura

```text
Usuário (master)
  |
  v
Minha IA Expert (Electron, local)
  |-- Política de autorização (determinística, editável, auditada)
  |-- Fila durável + handoffs (SQLite)
  |-- ai-memory (markdown + SQLite FTS5 + embeddings locais) -- MCP --> agentes
  |-- Cofre de credenciais (DPAPI do Windows)
  |
  +-- Agente: Claude Code (terminal próprio, credenciais próprias, escopo próprio)
  +-- Agente: Codex (terminal próprio, credenciais próprias, escopo próprio)
  +-- Agente: Gemini / Antigravity (terminal próprio, credenciais próprias, escopo próprio)
  +-- Agentes filhos criados por papel, contidos, em worktree própria
```

Decisões de projeto que valem nota:

- **Código decide, modelo executa.** Autorização, limites de roteamento e escopo de memória são código determinístico, nunca um prompt pedindo para o modelo se comportar.
- **A memória fica local e inspecionável.** O markdown continua sendo a fonte legível, com SQLite FTS5 e embeddings locais como camada de busca sobre ele.

## Homologação da versão 1.1.1

A versão 1.1.1 foi homologada no arquivo final, não só em build de desenvolvimento. As verificações cobriram o cliente, máquina limpa, atualização por cima de uma instalação existente, a ligação do Codex no produto instalado, memória por escopo, a logo oficial, o primeiro uso legível nos temas claro e escuro e a varredura de marcas com controles positivos. Contagens dessa homologação: cliente 22, máquina limpa 47, atualização 15, ligação Codex no instalado 48. O hash do instalador de teste fechado não é publicado aqui.

## Limites honestos

- Windows, Node.js e conta própria em cada provedor são requisitos. O produto não inclui assinatura de IA.
- O instalador ainda não tem assinatura digital, então o SmartScreen do Windows pode avisar na primeira execução.
- DPAPI no mesmo usuário do Windows é defesa em profundidade, não isolamento forte entre agentes. Esse limite é declarado, não escondido.
- Consumo visível por provedor e custo por resultado aceito são a direção da próxima etapa, não um recurso pronto. Nenhuma economia de tokens é prometida sem medição.

## Mantenedor

Felipe de Oliveira, engenheiro de dados e software em Curitiba, Brazil, trabalhando com Python, Apache Airflow, SQL e ferramentas de IA. O Minha IA Expert é construído e usado todo dia pelo seu mantenedor.
