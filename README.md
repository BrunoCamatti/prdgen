# PrdGen

Skill para **Claude Code** e **Codex** que transforma uma ideia ou problema em um **Product Requirements Document (PRD)** técnico, testável e focado em MVP.

## O que a skill faz

1. Inspeciona o projeto e consulta arquivos relevantes, como `CLAUDE.md` e `AGENTS.md`, para evitar perguntas redundantes.
2. Faz de 5 a 7 perguntas curtas, uma por vez, com opções quando fizer sentido.
3. Salva o PRD em `docs/prd-[nome-da-feature].md`, com critérios de aceitação no formato Dado / Quando / Então, sem alterar código de produção. Sem um projeto aberto, mostra o PRD no chat.

## Instalação no projeto

1. Abra o [`prdgen/SKILL.md` no GitHub](https://github.com/BrunoCamatti/prdgen/blob/9f122c18aa77c88ae1a226f88cd390a213c8dc08/prdgen/SKILL.md) e baixe o arquivo bruto (`Raw`), mantendo o nome `SKILL.md`. O link aponta para a revisão do [PR #1](https://github.com/BrunoCamatti/prdgen/pull/1), então funciona mesmo antes do merge.
2. Na raiz do projeto em que quer usar a skill, crie as pastas abaixo e salve o arquivo no caminho da sua ferramenta:

| Ferramenta | Caminho no projeto |
| --- | --- |
| Claude Code | `.claude/skills/prdgen/SKILL.md` |
| Codex | `.agents/skills/prdgen/SKILL.md` |

## Como usar

Abra uma nova sessão na pasta do projeto. No Claude Code, use `/prdgen`; no Codex, selecione `$prdgen`. Exemplo de pedido: “Crie um PRD para adicionar um filtro por status ao quadro de tarefas.”
