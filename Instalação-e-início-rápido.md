# Instalação e início rápido

Adicione a dependência ao projeto de automação:

```xml
<dependency>
    <groupId>io.github.raialmeida</groupId>
    <artifactId>qa-database-utils</artifactId>
    <version>2.0.0</version>
    <scope>test</scope>
</dependency>
```

Crie `src/test/resources/database.properties` no projeto consumidor e defina uma
conexão padrão. A biblioteca abre e fecha uma conexão por operação.

```properties
DB_DEFAULT_CONNECTION=postgresql
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5432
POSTGRESQL_USER=qa_user
POSTGRESQL_PASS=senha
POSTGRESQL_NAME=qa_database
```

```java
@Test
void deveConsultar() throws SQLException {
    List<Map<String, Object>> clientes = DatabaseService.select(
            "SELECT id, nome FROM clientes WHERE id = ?", "cliente-1");
}
```
