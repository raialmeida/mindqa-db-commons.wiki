# Configuração por ambiente

O arquivo padrão da biblioteca é `database.properties`, localizado na raiz do
classpath (normalmente `src/test/resources/database.properties` no projeto de
automação). Quando nenhum seletor é informado, esse arquivo é carregado
automaticamente, sem necessidade de `-D`.

Também é possível usar `database-qa.properties`, `database-hml.properties` ou
qualquer outro arquivo selecionado explicitamente com `-Ddb.config` ou `DB_CONFIG`.
Outra opção é utilizar somente variáveis de ambiente. Variáveis de ambiente
prevalecem sobre os valores do arquivo carregado.

As conexões usam os prefixos `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` e `ORACLE_`.
Para vários destinos, use `DB_CONNECTIONS_<NOME>_*` e selecione com
`DatabaseService.connection("nome")`.

A ordem de seleção é:

1. `-Ddb.config` ou `DB_CONFIG` para um arquivo específico;
2. `-Ddb.env` ou `DB_ENV` para selecionar `database-<ambiente>.properties`;
3. `database.properties` no classpath, usado como padrão quando nenhum seletor
   foi informado;
4. somente variáveis de ambiente, caso o arquivo padrão não exista.

Exemplos:

```bash
# Carrega automaticamente src/test/resources/database.properties
mvn test

# Seleciona um ambiente pelo nome
mvn test -Ddb.env=qa

# Seleciona um arquivo específico
mvn test -Ddb.config=configuracao/hml.properties
```
