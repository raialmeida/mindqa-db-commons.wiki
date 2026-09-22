# Validação no banco

Embora o exemplo use RestAssured, a biblioteca é independente de framework e pode
ser usada em qualquer automação de testes Java. Ela funciona com JUnit, TestNG,
Cucumber, Selenium, Playwright para Java ou uma suíte própria, desde que o projeto
tenha acesso ao banco configurado. A API pode validar dados antes ou depois de uma
ação realizada por qualquer ferramenta.

## RestAssured

Depois de enviar um POST, capture o ID retornado e consulte o banco:

```java
import io.mindqa.database.DatabaseService;
import io.restassured.http.ContentType;

import java.util.List;
import java.util.Map;

import static io.restassured.RestAssured.given;
import static org.junit.jupiter.api.Assertions.assertEquals;

String id = given().contentType(ContentType.JSON).body(payload)
        .when().post("/clientes")
        .then().statusCode(201).extract().path("id");

List<Map<String, Object>> rows = DatabaseService.select(
        "SELECT nome, email FROM clientes WHERE id = ?", id);
assertEquals(1, rows.size());
assertEquals(email, rows.get(0).get("email"));
```

## Outros contextos de automação

Em um teste JUnit ou TestNG, use os mesmos métodos diretamente:

```java
import io.mindqa.database.DatabaseService;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;

@Test
void deveValidarCadastroPersistido() {
    List<Map<String, Object>> rows = DatabaseService.select(
            "SELECT status FROM pedidos WHERE id = ?", pedidoId);

    assertEquals(1, rows.size());
    assertEquals("PROCESSADO", rows.get(0).get("status"));
}
```

Em um step do Cucumber, a consulta pode validar o efeito de uma ação executada no
step anterior:

```java
import io.cucumber.java.pt.Então;
import io.mindqa.database.DatabaseService;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;

@Então("o pedido deve estar processado no banco")
public void pedidoDeveEstarProcessado() {
    List<Map<String, Object>> rows = DatabaseService.select(
            "SELECT status FROM pedidos WHERE id = ?", pedidoId);
    assertEquals("PROCESSADO", rows.get(0).get("status"));
}
```

Em uma automação de interface com Selenium ou outra ferramenta, execute a consulta
depois de submeter o formulário e valide os dados persistidos:

```java
import io.mindqa.database.DatabaseService;
import org.openqa.selenium.By;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;

driver.findElement(By.id("salvar")).click();

List<Map<String, Object>> rows = DatabaseService.select(
        "SELECT email FROM clientes WHERE id = ?", clienteId);
assertEquals(emailEsperado, rows.get(0).get("email"));
```

O fluxo pode ser adaptado para testes de API, interface, integração, contrato ou
end-to-end. 

RestAssured, Selenium, Cucumber e o framework de asserção continuam
sendo dependências do projeto de automação; `mindqa-db-commons` fornece somente a
configuração e a execução JDBC.
