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

## Ciclo completo

O exemplo usa a conexão padrão e valores parametrizados. Adapte a tabela aos
campos da sua aplicação:

```java
import io.mindqa.database.DatabaseService;

import java.util.List;
import java.util.Map;
import java.util.UUID;

String id = UUID.randomUUID().toString();
String email = "qa-" + id + "@example.com";

int inseridos = DatabaseService.execute(
        "INSERT INTO clientes (id, nome, email) VALUES (?, ?, ?)",
        id, "Cliente QA", email);

List<Map<String, Object>> clientes = DatabaseService.select(
        "SELECT id, nome, email FROM clientes WHERE id = ?", id);

int atualizados = DatabaseService.execute(
        "UPDATE clientes SET nome = ? WHERE id = ?", "Cliente atualizado", id);
int removidos = DatabaseService.execute("DELETE FROM clientes WHERE id = ?", id);
```

`select` retorna uma lista vazia quando não encontra linhas. Use os nomes ou aliases
das colunas para acessar os valores do mapa. Confira [[Métodos da biblioteca]] para os
demais métodos e o tratamento de erros.
