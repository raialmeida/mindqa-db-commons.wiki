# RestAssured e validação no banco

Depois de enviar um POST, capture o ID retornado e consulte o banco:

```java
String id = given().contentType(ContentType.JSON).body(payload)
        .when().post("/clientes")
        .then().statusCode(201).extract().path("id");

List<Map<String, Object>> rows = DatabaseService.select(
        "SELECT nome, email FROM clientes WHERE id = ?", id);
assertEquals(1, rows.size());
assertEquals(email, rows.get(0).get("email"));
```
