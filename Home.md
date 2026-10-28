# MindQA DB Commons

Biblioteca Java para executar consultas e operações CRUD em SQL Server, PostgreSQL,
Oracle e MySQL durante automações de testes.

O objetivo da biblioteca é simplificar o acesso a bancos de dados sem exigir
configurações adicionais no código. As conexões podem ser definidas em arquivos de
propriedades separados por ambiente ou por variáveis de ambiente, mantendo os
testes enxutos e fáceis de executar em diferentes contextos.

## Conteúdo

- [[Instalação e início rápido]]
- [[Referência de configuração]]
- [[Métodos da biblioteca]]
- [[Configuração por ambiente]]
- [[Exemplos de CRUD]]
- [[Múltiplas conexões e bases]]
- [[Validação no banco]]
- [[Erros e solução de problemas]]

## Bancos suportados

| Banco | Prefixo de configuração | Porta padrão |
| --- | --- | ---: |
| SQL Server | `SQLSERVER_` | `1433` |
| PostgreSQL | `POSTGRESQL_` | `5432` |
| Oracle | `ORACLE_` | `1521` |
| MySQL | `MYSQL_` | `3306` |

Os drivers JDBC desses bancos já estão incluídos na biblioteca. Consulte a
[[Referência de configuração]] para conhecer as propriedades disponíveis e os
formatos das URLs de conexão.

Para a documentação resumida, consulte o [README do projeto](https://github.com/raialmeida/mindqa-db-commons#readme).
