# Minha IA Expert

Orquestrador local de agentes de IA, construído do zero e evoluído para produto instalável no Windows.

Cada agente trabalha isolado, com permissões e conhecimento próprios, e nenhuma alteração acontece sem aprovação explícita. Conteúdo externo passa por leitor em quarentena, memória tipada com validade e busca medida sobre a base de conhecimento. Mais de 40 etapas de evolução, com testes automatizados e verificações de segurança.

Este repositório é a apresentação pública do produto. O código é distribuído como instalador e não fica aberto aqui.

## O problema
Quem usa agente de IA para tudo acaba misturando contexto, credencial e permissão num lugar só. O agente que lê um e-mail externo é o mesmo que pode alterar arquivo, e ninguém sabe depois de onde veio cada pedido. O Minha IA Expert separa isso: um agente por assunto, cada um no seu terminal real, com escopo, permissões e base de conhecimento próprios, sem misturar trabalho e pessoal.

## Como funciona
- Um agente por assunto, cada um no seu terminal, com suas ferramentas e seu conhecimento.
- Autorização antes de alterar: política determinística decide o que roda sozinho e o que precisa de aprovação explícita.
- Etiquetas de proveniência: cada pedido carrega de onde veio e com que confiança.
- Leitor em quarentena: conteúdo externo é lido por agente isolado que devolve só fatos estruturados.
- Memória tipada com validade e busca medida sobre base markdown.
- Credenciais em cofre do Windows, fila durável, medição de custo e aviso de versão nova sem atualização silenciosa.

## Decisões de arquitetura
- Local primeiro: roda na máquina do usuário, dados não saem do computador.
- Sem banco vetorial por moda: markdown e busca de texto completo com avaliação medida.
- Governança antes de autonomia: o agente propõe, o humano aprova o que altera.
- Produto de verdade: instalador próprio, primeiro uso guiado e desinstalação que pergunta se apaga os dados.

## Stack
Electron · Node.js · SQLite · Claude Code · MCP · DPAPI
