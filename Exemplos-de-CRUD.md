# Exemplos de CRUD

`DatabaseService.select(sql, params)` retorna `List<Map<String, Object>>`.

`executeUpdate(sql, params)` executa `INSERT`, `UPDATE` ou `DELETE` e retorna a
quantidade de linhas afetadas. Para outro banco no mesmo servidor, use os métodos
`selectInDb(dbName, sql, params)` e `executeUpdateInDb(dbName, sql, params)`.

Todos os métodos que executam JDBC declaram `throws SQLException`. A exceção
original do driver é propagada sem ser substituída pela biblioteca.

Use sempre placeholders `?` para valores e passe os parâmetros separadamente.
