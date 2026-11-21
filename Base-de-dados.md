# Base de dados

*SQLite*, ficheiro `libmanager.db`, criado no primeiro arranque. As datas são texto no formato `AAAA-MM-DD`.

| Tabela | Colunas |
|---|---|
| `livros` | `isbn` (chave), `titulo`, `autor`, `genero`, `ano`, `exemplares` |
| `socios` | `numero` (chave), `nome`, `contacto`, `palavra_passe`, `limite_livros` |
| `bibliotecarios` | `numero` (chave), `nome`, `palavra_passe` |
| `emprestimos` | `id` (chave), `isbn`, `socio`, `data_emprestimo`, `data_prevista`, `data_devolucao`, `estado` |
| `pedidos_renovacao` | `id` (chave), `emprestimo`, `data_pedido`, `estado` |
| `reservas` | `id` (chave), `isbn`, `socio`, `data` |
| `multas` | `id` (chave), `emprestimo`, `socio`, `valor`, `paga` |

## Regras

- Exemplares disponíveis = `exemplares` menos os empréstimos ativos.
- Prazo de empréstimo: 14 dias. Multa: 0,10 € por dia de atraso.
- Um sócio com multas por pagar não pode requisitar livros.