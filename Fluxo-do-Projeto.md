# Fluxo de ramos

| Ramo | Função |
|---|---|
| `main` | Versão final, recebe só de `release_candidate` |
| `release_candidate` | Versão em preparação, onde se testa, recebe de `development` |
| `development` | Integração do trabalho de todos, recebe dos ramos `feature/<tema>` |
| `feature/<tema>` | Trabalho de uma pessoa, apagado depois do *merge* |

## Ramos de funcionalidade

| Ramo | Responsável |
|---|---|
| `feature/base-tecnica`, `feature/login`, `feature/multas`, `feature/reservas` | Gabriel |
| `feature/livros`, `feature/historico-livro` | David |
| `feature/socios`, `feature/historico-socio` | Daniel |
| `feature/emprestimos`, `feature/renovacoes` | Francisco |

## Como trabalhamos

```bash
git switch development
git pull origin development
git switch -c feature/<tema>
# commits pequenos, com a referencia dos issues na mensagem
git push -u origin feature/<tema>
# fazer o pull request para development
```

## Regras

- Ninguém faz *push* direto para `main` nem para `development`.
- Todo o trabalho entra por *pull request*, revisto por um colega.
- Mensagens de *commit* em português, com a referência ao *issue*, por exemplo `Adiciona registo de livros (refs #4)`.
- Depois do *merge*, apaga-se o ramo `feature`.
- As mensagens de erro da aplicação começam com maiúscula.

## Revisores

| Autor | Revisor |
|---|---|
| Gabriel | David |
| David | Daniel |
| Daniel | Francisco |
| Francisco | Gabriel |

## Versão final

1. Quando todos os ramos `feature` estão integrados, abre-se um *pull request* de `development` para `release_candidate` e testa-se a aplicação.
2. Depois abre-se um *pull request* de `release_candidate` para `main`, que fecha os *issues* concluídos.