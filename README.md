# PrdGen

Skill para **Claude Code** e **Codex** que transforma uma ideia ou problema em um **Product Requirements Document (PRD)** técnico, testável e focado em MVP — pronto para ser entregue a engenheiros ou à etapa de planejamento técnico (como `superpowers:writing-plans`).

## O que a skill faz

1. **Inspeciona o repositório** (estrutura, `CLAUDE.md`/`AGENTS.md` e arquivos relevantes) para evitar perguntas redundantes.
2. **Conduz uma entrevista rápida** de **5 a 7 perguntas** com opções de múltipla escolha (`1A, 2C, 3B...`) para fechar lacunas de escopo, regras de negócio, dados, segurança e métricas.
3. **Gera um PRD estruturado** em `docs/prd-[nome-da-feature].md` sem alterar código de produção.

## Instalação

### Claude Code
Clone ou copie o arquivo `SKILL.md` para a pasta de skills do projeto (ou global):

```bash
mkdir -p .claude/skills/prdgen
curl -o .claude/skills/prdgen/SKILL.md [https://raw.githubusercontent.com/](https://raw.githubusercontent.com/)<seu-usuario>/PrdGen/main/SKILL.md# PrdGen

Skill para **Claude Code** e **Codex** que transforma uma ideia ou problema em um **Product Requirements Document (PRD)** técnico, testável e focado em MVP — pronto para ser entregue a engenheiros ou à etapa de planejamento técnico (como `superpowers:writing-plans`).

## O que a skill faz

1. **Inspeciona o repositório** (estrutura, `CLAUDE.md`/`AGENTS.md` e arquivos relevantes) para evitar perguntas redundantes.
2. **Conduz uma entrevista rápida** de **5 a 7 perguntas** com opções de múltipla escolha (`1A, 2C, 3B...`) para fechar lacunas de escopo, regras de negócio, dados, segurança e métricas.
3. **Gera um PRD estruturado** em `docs/prd-[nome-da-feature].md` sem alterar código de produção.

## Instalação

### Claude Code
Clone ou copie o arquivo `SKILL.md` para a pasta de skills do projeto (ou global):

```bash
mkdir -p .claude/skills/prdgen
curl -o .claude/skills/prdgen/SKILL.md [https://raw.githubusercontent.com/](https://raw.githubusercontent.com/)<seu-usuario>/PrdGen/main/SKILL.md
