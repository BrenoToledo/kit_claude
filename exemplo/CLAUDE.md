# CLAUDE.md

Instruções principais do projeto carregadas automaticamente em toda sessão do Claude Code.
Mantenha este arquivo enxuto e objetivo (< 200 linhas). Regras longas ou específicas vão em `.claude/rules/` e fluxos sob demanda em `.claude/skills/`.

## Visão Geral
- **Projeto:** <!-- Nome e resumo em 1-2 frases -->
- **Stack:** <!-- Ex.: TypeScript, Next.js, PostgreSQL, Vitest -->

## Comandos Principais
- **Instalar dependências:** `<!-- ex.: npm install -->`
- **Desenvolvimento:** `<!-- ex.: npm run dev -->`
- **Build:** `<!-- ex.: npm run build -->`
- **Testes:** `<!-- ex.: npm test -->`
- **Lint / Formatação:** `<!-- ex.: npm run lint -->`

## Estrutura do Repositório
- `src/` — código-fonte principal
- `tests/` — testes automatizados
- `docs/` — documentação de referência
- `.claude/` — configurações, regras, skills e subagentes do Claude

## Subagentes Disponíveis (`.claude/agents/`)
Delegue tarefas especializadas ao subagente adequado:
- `po-docs` — requisitos, histórias de usuário, critérios de aceite, ADRs e documentação.
- `api-agent` — design de contratos de API (REST/GraphQL), schemas OpenAPI, status HTTP e integrações.
- `backend-agent` — regras de negócio, banco de dados, migrations, serviços e segurança no servidor.
- `frontend-agent` — componentes, UI/UX, estado, responsividade, acessibilidade e consumo de APIs.
- `qa-tester` — plano de testes, testes unitários/integração/E2E, casos de borda e validação de aceite.
- `code-reviewer` — revisão final de qualidade, segurança e aderência aos padrões.

## Convenções Essenciais
- Prefira mudanças pequenas, legíveis e bem testadas.
- Antes de alterar um módulo, leia os arquivos relacionados para seguir os padrões já usados no projeto.
- Sempre valide com build/testes/lint relevantes antes de concluir uma tarefa.

## Restrições
- Nunca leia, edite ou exponha segredos (`.env`, chaves de API, credenciais).
- Nunca execute comandos destrutivos (`rm -rf`, `git push --force`, `git reset --hard`) sem confirmação explícita.
