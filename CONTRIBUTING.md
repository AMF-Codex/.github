# Como trabalhamos

## Fluxo
1. Abra uma issue.
2. Crie uma branch a partir da `main`.
3. Abra um PR usando o template.
4. O outro sócio revisa.
5. Faça o merge com o CI verde (squash).

Não faça push direto na `main`.

## Branches
`feat/descricao`, `fix/descricao`, `chore/descricao`

## Commits
Seguimos o [Conventional Commits](https://www.conventionalcommits.org/pt-br/):
- `feat: adiciona seção de depoimentos`
- `fix: corrige link do WhatsApp`
- `chore: atualiza dependências`

## Repositórios
`lp-nome-do-cliente`, `app-nome`, `interno-nome`

## Segurança
Segredos ficam nas variáveis de ambiente. Versione apenas o `.env.example`.
