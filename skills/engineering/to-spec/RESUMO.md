# Resumo: to-spec

**O que faz:** transforma a conversa atual e o entendimento do código em uma especificação (Problem Statement, Solution, User Stories, Implementation Decisions, Testing Decisions, Out of Scope, Further Notes) e a publica no issue tracker do projeto. Prioriza sintetizar o que já foi decidido, e só pergunta, em um lote único, sobre lacunas que não consegue preencher. Publica em markdown local (`.scratch/<feature-slug>/SPEC.md`) por padrão, ou no tracker configurado, com o rótulo `ready-for-agent`. Quando a feature mexe em mais de um repositório git, propõe a separação no mesmo lote de perguntas e grava uma spec por projeto, com o mesmo slug, o contrato completo em todas e um aviso de multiprojeto no topo.

**Quando usar:** quando a conversa já amadureceu uma funcionalidade e você quer transformá-la em uma especificação para construir depois.

**Como invocar:** `/to-spec`. É uma skill que o agente também pode chamar sozinho (sem `disable-model-invocation`).

**Arquivos:** `SKILL.md` (original em inglês), `TRADUCAO.pt-BR.md` (tradução) e este `RESUMO.md`.

<!-- aligned-with: sha256:43ac07844188693d5308cbbd399e6471c955e829b6ae7dab15aa9dc53c017bb2 -->
