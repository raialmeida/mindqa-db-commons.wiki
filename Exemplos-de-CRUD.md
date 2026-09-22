# Exemplos de CRUD

`DatabaseService.select(sql, params)` retorna `List<Map<String, Object>>`.

`DatabaseService.execute(sql, params)` executa `INSERT`, `UPDATE` ou `DELETE` e
retorna a quantidade de linhas afetadas. Para usar outra base da conexão padrão:

```java
import io.mindqa.database.DatabaseService;

DatabaseService.database("ServeRestExemplo")
        .select("SELECT Id, Nome, Preco FROM dbo.Produtos WHERE Id = ?", "produto-002");
```

Para outra base de uma conexão nomeada, selecione a conexão e a base:

```java
import io.mindqa.database.DatabaseService;

DatabaseService.connection("postgresql")
        .database("qa_clientes")
        .select("SELECT * FROM clientes WHERE id = ?", id);

DatabaseService.connection("postgresql")
        .database("qa_clientes")
        .execute("DELETE FROM clientes WHERE id = ?", id);
```

Falhas JDBC lançam `DatabaseException`, com a mesma mensagem do driver e a
`SQLException` original disponível em `getCause()` e `getSQLException()`.

Use sempre placeholders `?` para valores e passe os parâmetros separadamente.
