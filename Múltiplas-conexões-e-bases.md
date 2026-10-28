# Múltiplas conexões e bases

É possível manter PostgreSQL, SQL Server, MySQL e Oracle no mesmo arquivo de
configuração e consultar todos no mesmo teste. Cada conexão possui seu próprio
tipo, servidor, credencial e base.

Ao configurar dois ou mais prefixos, como `POSTGRESQL_*` e `SQLSERVER_*`, defina
`DB_DEFAULT_CONNECTION` se alguma operação usar a conexão padrão e não houver
configuração simples `DB_*`. Esse seletor não
é necessário quando todas as operações usam `DatabaseService.connection("nome")`.

Antes de executar os exemplos, configure as conexões conforme a página
[[Configuração por ambiente]]. Este documento mostra somente como selecionar os
destinos pelos métodos da biblioteca; não repete credenciais nem propriedades de conexão.

## Quatro conexões diferentes no mesmo teste

Neste cenário, cada nome seleciona um servidor diferente:

```java
import io.mindqa.database.DatabaseService;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;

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

Use `database(nome)` quando o servidor e as credenciais forem os mesmos, mas a
base de destino mudar:

```java
import io.mindqa.database.DatabaseClient;
import io.mindqa.database.DatabaseService;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;

String id = "cliente-1";
String sql = "SELECT email FROM clientes WHERE id = ?";

DatabaseClient postgres = DatabaseService.connection("postgresql");

List<Map<String, Object>> clientes = postgres.database("qa_clientes")
        .select(sql, id);
List<Map<String, Object>> auditoria = postgres.database("qa_auditoria")
        .select(sql, id);

assertEquals(1, clientes.size());
assertEquals(1, auditoria.size());
assertEquals("cliente@example.com", clientes.get(0).get("email"));
assertEquals("cliente@example.com", auditoria.get(0).get("email"));

int atualizados = postgres.database("qa_clientes").execute(
        "UPDATE clientes SET email = ? WHERE id = ?",
        "cliente-atualizado@example.com", id);
assertEquals(1, atualizados);

List<Map<String, Object>> clienteAtualizado = postgres.database("qa_clientes")
        .select("SELECT email FROM clientes WHERE id = ?", id);
assertEquals(1, clienteAtualizado.size());
assertEquals("cliente-atualizado@example.com", clienteAtualizado.get(0).get("email"));
```

No Oracle, o nome informado em `database()` representa o `service name` da conexão Easy Connect e não altera
o schema. No PostgreSQL e no MySQL, representa o nome do database usado na URL JDBC.
No SQL Server, representa o database informado na propriedade `databaseName`.

## Conexões e bases diferentes combinadas

O mesmo teste pode trocar conexão e base em cada chamada:

```java
import io.mindqa.database.DatabaseService;

import java.util.List;
import java.util.Map;

String id = "cliente-1";
String sql = "SELECT email FROM clientes WHERE id = ?";

List<Map<String, Object>> principal = DatabaseService.connection("postgresql")
        .database("qa_clientes").select(sql, id);
List<Map<String, Object>> replica = DatabaseService.connection("sqlserver")
        .database("qa_replica").select(sql, id);
List<Map<String, Object>> loja = DatabaseService.connection("mysql")
        .database("qa_loja").select(sql, id);
List<Map<String, Object>> erp = DatabaseService.connection("oracle")
        .database("FREEPDB1").select(sql, id);
```

Essa abordagem permite validar replicação, consistência entre sistemas e integrações
com ERP no mesmo fluxo de automação. Os registros e as tabelas precisam existir em
cada destino, e o SQL deve respeitar o banco selecionado.

## Métodos disponíveis

Use os métodos estáticos quando quiser trabalhar com a conexão padrão. Com várias
conexões nomeadas e sem configuração simples, defina `DB_DEFAULT_CONNECTION`:

```java
import io.mindqa.database.DatabaseService;

String id = "cliente-1";
String nome = "Cliente atualizado";
String sql = "SELECT email FROM clientes WHERE id = ?";
String sqlUpdate = "UPDATE clientes SET nome = ? WHERE id = ?";

DatabaseService.select(sql, id);
DatabaseService.execute(sqlUpdate, nome, id);
DatabaseService.database("qa_auditoria").select(sql, id);
DatabaseService.database("qa_auditoria").execute(sqlUpdate, nome, id);
```

`DatabaseService.database(nome)` troca somente a base da conexão padrão.

Use `connection("nome")` quando o teste precisar escolher explicitamente um
destino. Reutilizando as variáveis do bloco anterior, o `DatabaseClient`
retornado oferece os mesmos métodos:

```java
import io.mindqa.database.DatabaseClient;
import io.mindqa.database.DatabaseService;

DatabaseClient banco = DatabaseService.connection("mysql");
banco.select(sql, id);
banco.execute(sqlUpdate, nome, id);
banco.database("qa_loja").select(sql, id);
banco.database("qa_loja").execute(sqlUpdate, nome, id);
```

`select` retorna uma lista de mapas, uma entrada por linha. `execute` retorna
a quantidade de linhas afetadas; valide esse valor para confirmar que o registro
esperado foi alterado ou removido. Falhas JDBC lançam `DatabaseException` e
preservam a `SQLException` original como causa.

## Conexões nomeadas

Conexões nomeadas usam identificadores definidos pelo projeto, como por exemplo `principal`,
`replica` ou `financeiro`, em vez do nome do motor. Isso permite configurar mais
de uma conexão do mesmo tipo e selecionar cada destino pelo papel que ele exerce
na automação.

O exemplo abaixo configura dois servidores PostgreSQL usando formatos diferentes.
Na conexão `principal`, o prefixo genérico `DB_CONNECTIONS_<NOME>_` exige `TYPE`
para definir o driver. Na conexão `replica`, o prefixo
`POSTGRESQL_<NOME>_` já identifica o motor e dispensa essa propriedade:

```properties
DB_DEFAULT_CONNECTION=principal

DB_CONNECTIONS_PRINCIPAL_TYPE=postgres
DB_CONNECTIONS_PRINCIPAL_HOST=principal.qa.interno
DB_CONNECTIONS_PRINCIPAL_PORT=5432
DB_CONNECTIONS_PRINCIPAL_USER=qa_user
DB_CONNECTIONS_PRINCIPAL_PASS=senha
DB_CONNECTIONS_PRINCIPAL_NAME=qa_database

POSTGRESQL_REPLICA_HOST=replica.qa.interno
POSTGRESQL_REPLICA_PORT=5432
POSTGRESQL_REPLICA_USER=qa_user
POSTGRESQL_REPLICA_PASS=senha
POSTGRESQL_REPLICA_NAME=qa_database
```

Como `principal` foi definida em `DB_DEFAULT_CONNECTION`, os métodos estáticos
usam essa conexão. Para escolher outro destino, passe o nome configurado para
`connection(nome)`:

```java
import io.mindqa.database.DatabaseService;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;

String id = "cliente-1";
String sql = "SELECT email FROM clientes WHERE id = ?";

List<Map<String, Object>> principal = DatabaseService.select(sql, id);
List<Map<String, Object>> replica = DatabaseService.connection("replica")
        .select(sql, id);

assertEquals(1, principal.size());
assertEquals(1, replica.size());
assertEquals(principal.get(0).get("email"), replica.get(0).get("email"));
```

Cada conexão nomeada possui configuração independente e não herda credenciais
da conexão padrão. O nome aceita letras ASCII e números, deve começar com uma
letra e não diferencia maiúsculas de minúsculas durante a seleção. Consulte
[[Referência de configuração]] para outros formatos de prefixo e propriedades.
