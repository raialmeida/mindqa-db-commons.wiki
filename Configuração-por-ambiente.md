# Configuração por ambiente

Use `database.properties`, `database-qa.properties` ou qualquer arquivo selecionado
explicitamente com `-Ddb.config` ou `DB_CONFIG`. Também é possível usar somente
variáveis de ambiente. Variáveis prevalecem sobre valores do arquivo.

As conexões usam os prefixos `POSTGRESQL_`, `SQLSERVER_`, `MYSQL_` e `ORACLE_`.
Para vários destinos, use `DB_CONNECTIONS_<NOME>_*` e selecione com
`DatabaseService.connection("nome")`.

Seleção de arquivo: `-Ddb.config`/`DB_CONFIG`, depois `-Ddb.env`/`DB_ENV` e,
sem seletor, `database.properties` no classpath.
