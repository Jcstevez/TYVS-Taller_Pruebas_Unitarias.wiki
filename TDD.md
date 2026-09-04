## Historia TDD — 5 ciclos documentados

**Ciclo 1 — camino feliz (guiado por el profesor)**
- 🔴 Rojo: `shouldRegisterValidPerson` falla con `UnsupportedOperationException`.
- 🟢 Verde: `registerVoter` retorna `RegisterResult.VALID` sin condiciones.
- 🔵 Refactor: nada que limpiar todavía.

**Ciclo 2 — persona muerta (guiado por el profesor)**
- 🔴 Rojo: `shouldRejectDeadPerson` no compila (`RegisterResult.DEAD` no existe).
- 🟢 Verde: se agrega la constante `DEAD` y la guarda `if (!p.isAlive()) return DEAD;`.
- 🔵 Refactor: se ordenan las guardas, se agrega validación de `null` y se extrae `new Registry()` a `@BeforeEach`.

**Ciclo 3 — id inválido (R2)**
- 🔴 Rojo: `shouldRejectWhenIdIsZero` espera `INVALID` y obtiene `VALID`.
- 🟢 Verde: se agrega `if (p.getId() <= 0) return INVALID;` **antes** de la guarda de `alive` (para respetar el orden R1→R7).
- 🔵 Refactor: se confirma que `shouldRejectWhenIdIsNegative` también pasa con la misma guarda.

**Ciclo 4 — edad fuera de rango biológico (R4)**
- 🔴 Rojo: `shouldRejectWhenAgeIsNegative` y `shouldRejectWhenAgeIsOver120` esperan `INVALID_AGE` y obtienen `VALID`.
- 🟢 Verde: se agrega `if (p.getAge() < 0 || p.getAge() > 120) return INVALID_AGE;`.
- 🔵 Refactor: se extraen las constantes `MIN_AGE = 0` y `MAX_AGE = 120` en lugar de literales mágicos.

**Ciclo 5 — menor de edad y duplicados (R5, R6)**
- 🔴 Rojo: `shouldRejectUnderageAt17` espera `UNDERAGE`; `shouldRejectDuplicatedId` espera `DUPLICATED` en el segundo registro.
- 🟢 Verde: se agrega `if (p.getAge() < 18) return UNDERAGE;` y un `Set<Integer> registeredIds` de instancia con la guarda de duplicados.
- 🔵 Refactor: se extrae `VOTING_AGE = 18`; se documenta por qué `Registry` es un objeto con estado y por qué eso hace indispensable el `@BeforeEach`.

## Ejemplo de test con AAA

```java
@Test
@DisplayName("Una persona de 17 anios se rechaza con UNDERAGE (borde superior de la clase menor)")
void shouldRejectUnderageAt17() {
    // Arrange
    Person person = new Person("Sofia", 13, 17, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    assertEquals(RegisterResult.UNDERAGE, result);
}
```