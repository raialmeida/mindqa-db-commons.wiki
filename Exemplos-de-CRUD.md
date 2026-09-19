# Exemplos de CRUD

`DatabaseService.select(sql, params)` retorna `List<Map<String, Object>>`.

`DatabaseService.execute(sql, params)` executa `INSERT`, `UPDATE` ou `DELETE` e
retorna a quantidade de linhas afetadas. Para outro banco no mesmo servidor,
selecione a conexão e a base antes da operação:

```java
DatabaseService.connection("postgresql")
        .database("qa_clientes")
        .select("SELECT * FROM clientes WHERE id = ?", id);

DatabaseService.connection("postgresql")
        .database("qa_clientes")
        .execute("DELETE FROM clientes WHERE id = ?", id);
```

Todos os métodos que executam JDBC declaram `throws SQLException`. A exceção
original do driver é propagada sem ser substituída pela biblioteca.

Use sempre placeholders `?` para valores e passe os parâmetros separadamente.
