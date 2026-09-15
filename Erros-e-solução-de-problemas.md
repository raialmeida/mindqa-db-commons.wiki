# Erros e solução de problemas

Falhas de conexão, SQL, autenticação e fechamento chegam como a `SQLException`
original do driver, incluindo mensagem, SQLState, código do fornecedor e exceções
suprimidas. Em testes JUnit, declare `throws SQLException` para deixar o framework
reportar o diagnóstico completo.

`IllegalArgumentException` indica argumentos inválidos. `IllegalStateException`
indica configuração ausente, inválida ou uma conexão nomeada desconhecida.
