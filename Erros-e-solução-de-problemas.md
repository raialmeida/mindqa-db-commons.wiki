# Erros e solução de problemas

Falhas de conexão, SQL, autenticação e fechamento lançam `DatabaseException`. Sua
mensagem é a mesma do driver, e a `SQLException` original permanece disponível em
`getCause()` e `getSQLException()`, incluindo SQLState, código do fornecedor e
exceções suprimidas.

`IllegalArgumentException` indica argumentos inválidos. `IllegalStateException`
indica configuração ausente, inválida ou uma conexão nomeada desconhecida.

## Pool de conexões e cache

O pool e o cache são opcionais e permanecem desativados por padrão. A ausência
dessas propriedades não é um erro: cada operação abre e fecha sua conexão física
e a configuração é relida normalmente.

```properties
DB_CONFIG_CACHE_ENABLED=true
DB_POOL_ENABLED=true
DB_POOL_MAX_SIZE=5
DB_POOL_CONNECTION_TIMEOUT_MS=30000
```

Função de cada variável:

| Variável | Função |
| --- | --- |
| `DB_CONFIG_CACHE_ENABLED` | Reutiliza a configuração carregada, evitando reler o arquivo `.properties` a cada operação. |
| `DB_POOL_ENABLED` | Habilita a reutilização de conexões físicas por meio do pool. |
| `DB_POOL_MAX_SIZE` | Define o número máximo de conexões físicas mantidas no pool. |
| `DB_POOL_CONNECTION_TIMEOUT_MS` | Define quanto tempo, em milissegundos, uma operação espera por uma conexão disponível. |

`DB_CONFIG_CACHE_ENABLED` é global. As propriedades `DB_POOL_*` pertencem à
configuração simples `DB_*`. Para uma conexão nomeada, use
`DB_CONNECTIONS_<NOME>_POOL_*`; para uma conexão por tipo, use por exemplo
`POSTGRESQL_POOL_*` ou `POSTGRESQL_PRINCIPAL_POOL_*`. Mesmo que uma conexão
nomeada seja escolhida por `DB_DEFAULT_CONNECTION`, ela não herda `DB_POOL_*`.
Cada destino configurado mantém seu próprio pool.

Para uma conexão nomeada, aplique o prefixo dela. Por exemplo:

```properties
DB_CONNECTIONS_PRINCIPAL_POOL_ENABLED=true
DB_CONNECTIONS_PRINCIPAL_POOL_MAX_SIZE=5
DB_CONNECTIONS_PRINCIPAL_POOL_CONNECTION_TIMEOUT_MS=30000
```

| Situação | Causa provável | Solução |
| --- | --- | --- |
| `DatabaseException` cuja causa é `SQLTransientConnectionException` | Todas as conexões do pool estão ocupadas além de `POOL_CONNECTION_TIMEOUT_MS`. | Aumente `POOL_MAX_SIZE`, aumente o tempo de espera ou reduza o paralelismo dos testes. |
| Conexões ficam abertas depois de uma query | Com pool ativo, `close()` devolve a conexão ao pool para reutilização. | É esperado. Chame `DatabaseService.closePools()` ao encerrar a suíte se quiser liberá-las antes do fim da JVM. |
| Alteração no `.properties` não é percebida | `DB_CONFIG_CACHE_ENABLED=true` mantém o snapshot da configuração. | Execute `DatabaseService.clearConfigurationCache()` antes da próxima operação. |
| Pool não é usado em uma conexão nomeada | As chaves foram configuradas apenas como `DB_POOL_*`. | Configure `DB_CONNECTIONS_<NOME>_POOL_*` para a conexão desejada. |
| `IllegalArgumentException` para opções do pool | Valor inválido: booleano diferente de `true`/`false`, tamanho menor que `1` ou espera menor que `1000`. | Corrija `POOL_ENABLED`, `POOL_MAX_SIZE` ou `POOL_CONNECTION_TIMEOUT_MS`. |

Ao usar pool, prefira encerrar os recursos uma vez ao término de toda a suíte:

```java
import io.mindqa.database.DatabaseService;
import org.junit.jupiter.api.AfterAll;

@AfterAll
static void finalizarBanco() {
    DatabaseService.closePools();
    DatabaseService.clearConfigurationCache();
}
```

Não chame `closePools()` em `@AfterEach` se a intenção for reutilizar conexões
entre testes. Em testes paralelos, faça o fechamento somente após todas as classes
que usam a biblioteca terminarem.

O pool restaura estados JDBC usuais, como `autoCommit`, mas não desfaz comandos SQL
que alteram a sessão, como `SET`, `USE` ou a criação de tabelas temporárias. Se um
teste depender de uma sessão inteiramente nova a cada operação, mantenha
`DB_POOL_ENABLED=false` nessa conexão. Para uma conexão nomeada, use a propriedade
correspondente, como `DB_CONNECTIONS_PRINCIPAL_POOL_ENABLED=false`.
