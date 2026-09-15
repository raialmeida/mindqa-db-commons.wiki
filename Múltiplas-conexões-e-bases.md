# Múltiplas conexões e bases

É possível manter PostgreSQL, SQL Server, MySQL e Oracle no mesmo arquivo de
configuração e consultar todos no mesmo teste. Cada conexão possui seu próprio
tipo, servidor, credencial e base.

Antes de executar os exemplos, configure as conexões conforme a página
[[Configuração por ambiente]]. Este documento mostra somente como selecionar os
destinos pela API; não repete credenciais nem propriedades de conexão.

## Quatro conexões diferentes no mesmo teste

Neste cenário, cada nome seleciona um servidor diferente:

```java
String id = "cliente-1";
String sql = "SELECT email FROM clientes WHERE id = ?";

List<Map<String, Object>> postgres = DatabaseService.connection("postgresql")
        .select(sql, id);
List<Map<String, Object>> sqlServer = DatabaseService.connection("sqlserver")
        .select(sql, id);
List<Map<String, Object>> mysql = DatabaseService.connection("mysql")
        .select(sql, id);
List<Map<String, Object>> oracle = DatabaseService.connection("oracle")
        .select(sql, id);

assertEquals(1, postgres.size());
assertEquals(1, sqlServer.size());
assertEquals(1, mysql.size());
assertEquals(1, oracle.size());
assertEquals("cliente@example.com", postgres.get(0).get("email"));
assertEquals("cliente@example.com", sqlServer.get(0).get("email"));
assertEquals("cliente@example.com", mysql.get(0).get("email"));
assertEquals("cliente@example.com", oracle.get(0).get("email"));
```

O teste pode comparar os valores retornados pelos quatro destinos. As consultas
são independentes e não existe transação compartilhada entre os servidores.

## Bases diferentes na mesma conexão

Use `selectInDb` ou `executeUpdateInDb` quando o servidor e as credenciais forem os
mesmos, e se a base de destino mudar:

```java
DatabaseClient postgres = DatabaseService.connection("postgresql");

List<Map<String, Object>> clientes = postgres.selectInDb(
        "qa_clientes", sql, id);
List<Map<String, Object>> auditoria = postgres.selectInDb(
        "qa_auditoria", sql, id);

assertEquals(1, clientes.size());
assertEquals(1, auditoria.size());
assertEquals("cliente@example.com", clientes.get(0).get("email"));
assertEquals("cliente@example.com", auditoria.get(0).get("email"));

int atualizados = postgres.executeUpdateInDb(
        "qa_clientes", "UPDATE clientes SET email = ? WHERE id = ?",
        "cliente-atualizado@example.com", id);
assertEquals(1, atualizados);

List<Map<String, Object>> clienteAtualizado = postgres.selectInDb(
        "qa_clientes", "SELECT email FROM clientes WHERE id = ?", id);
assertEquals(1, clienteAtualizado.size());
assertEquals("cliente-atualizado@example.com", clienteAtualizado.get(0).get("email"));
```

No Oracle, `dbName` representa o `service name` da conexão Easy Connect e não altera
o schema. No PostgreSQL e no MySQL, representa o nome do database usado na URL JDBC.
No SQL Server, representa o database informado na propriedade `databaseName`.

## Conexões e bases diferentes combinadas

O mesmo teste pode trocar conexão e base em cada chamada:

```java
List<Map<String, Object>> principal = DatabaseService.connection("postgresql")
        .selectInDb("qa_clientes", sql, id);
List<Map<String, Object>> replica = DatabaseService.connection("sqlserver")
        .selectInDb("qa_replica", sql, id);
List<Map<String, Object>> loja = DatabaseService.connection("mysql")
        .selectInDb("qa_loja", sql, id);
List<Map<String, Object>> erp = DatabaseService.connection("oracle")
        .selectInDb("FREEPDB1", sql, id);
```

Essa abordagem permite validar replicação, consistência entre sistemas e integrações
com ERP no mesmo fluxo de automação. Os registros e as tabelas precisam existir em
cada destino, e o SQL deve respeitar o banco selecionado.

## Métodos disponíveis

Use os métodos estáticos quando quiser trabalhar com a conexão padrão, habilitado na variável `DB_DEFAULT_CONNECTION`:

```java
String sqlUpdate = "UPDATE clientes SET nome = ? WHERE id = ?";

DatabaseService.select(sql, id);
DatabaseService.selectInDb("qa_auditoria", sql, id);
DatabaseService.executeUpdate(sqlUpdate, nome, id);
DatabaseService.executeUpdateInDb("qa_auditoria", sqlUpdate, nome, id);
```

Use `connection("nome")` quando o teste precisar escolher explicitamente um
destino. O `DatabaseClient` retornado oferece os mesmos métodos:

```java
DatabaseClient banco = DatabaseService.connection("mysql");
banco.select(sql, id);
banco.selectInDb("qa_loja", sql, id);
banco.executeUpdate(sqlUpdate, nome, id);
banco.executeUpdateInDb("qa_loja", sqlUpdate, nome, id);
```

`select` retorna uma lista de mapas, uma entrada por linha. `executeUpdate` retorna
a quantidade de linhas afetadas; valide esse valor para confirmar que o registro
esperado foi alterado ou removido. Todos os métodos JDBC propagam a `SQLException`
original do driver.
