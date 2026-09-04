## Patrón AAA (Arrange – Act – Assert)

Todas las pruebas del proyecto (`RegistryTest`) siguen la misma estructura de tres bloques
comentados:

- **Arrange**: se construye la `Person` y, cuando aplica, se registra una primera persona
  para forzar el escenario de duplicado.
- **Act**: una única llamada a `registry.registerVoter(...)`.
- **Assert**: una única aserción `assertEquals` contra el `RegisterResult` esperado.

Mantener un solo Act y un solo Assert por prueba evita que un test verifique dos
comportamientos distintos a la vez, lo que dificultaría saber cuál regla se rompió si
la prueba falla.

## Ejemplo completo

```java
@Test
@DisplayName("Registrar dos veces el mismo id devuelve DUPLICATED la segunda vez")
void shouldRejectDuplicatedId() {
    // Arrange
    Person primera = new Person("Andres", 20, 25, Gender.MALE, true);
    Person segunda = new Person("Andres Impostor", 20, 40, Gender.MALE, true);
    registry.registerVoter(primera); // primer registro: queda VALID

    // Act
    RegisterResult result = registry.registerVoter(segunda);

    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
}
```

## Pautas usadas en el equipo

- Un solo `Act` por test (una sola llamada a `registerVoter`).
- Nombres de test autoexplicativos: `should<Resultado>When<Condicion>`.
- `@BeforeEach` centraliza la creación de un `Registry` limpio para cada test, evitando que el estado (los ids ya registrados) se filtre entre pruebas.