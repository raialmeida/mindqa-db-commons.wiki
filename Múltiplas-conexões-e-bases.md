# Múltiplas conexões e bases

Mantenha várias conexões no mesmo arquivo e selecione cada uma pelo nome:

```java
DatabaseClient replica = DatabaseService.connection("replica");
List<Map<String, Object>> dados = replica.selectInDb(
        "qa_replica", "SELECT email FROM clientes WHERE id = ?", id);
```

Cada cliente possui host, credenciais, tipo e base independentes. É possível
consultar bancos diferentes no mesmo teste; a biblioteca não compartilha transações
entre operações.
