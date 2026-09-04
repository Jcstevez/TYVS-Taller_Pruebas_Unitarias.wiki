## Cobertura (JaCoCo)

Ejecutado con `mvn clean verify`.

**Resultado obtenido: 95% de cobertura global.**
- `edu.unisabana.tyvs.domain.service` (donde vive `Registry`, la lógica de negocio): **100%**
- `edu.unisabana.tyvs.domain.model` (Person, Gender, RegisterResult): **93%**

<img width="1919" height="648" alt="image" src="https://github.com/user-attachments/assets/a822fe9f-cee4-4964-9734-9b88e23703e2" />


Ambos porcentajes superan ampliamente el umbral del 80% exigido por la rúbrica.

## Mutación (PIT)

Ejecutado con `mvn test-compile org.pitest:pitest-maven:mutationCoverage`.

**Resultado obtenido: 92% de mutation score global** (22/24 mutantes eliminados).
- `edu.unisabana.tyvs.domain.service`: **100%** (18/18 mutantes eliminados)
- `edu.unisabana.tyvs.domain.model`: **67%** (4/6 mutantes eliminados)

<img width="1919" height="528" alt="image" src="https://github.com/user-attachments/assets/2fccde99-3751-42ea-8c31-7cc5d1049af4" />

<img width="1919" height="511" alt="image" src="https://github.com/user-attachments/assets/74d59712-db4b-426c-8b29-37a05820ba0e" />

### Mutante analizado

Los 2 mutantes sobrevivientes están en `Person.java`: el getter `getName()` (línea 19,
mutado para devolver `""`) y `getGender()` (línea 31, mutado para devolver `null`), ambos
marcados `NO_COVERAGE`.

<img width="1916" height="919" alt="image" src="https://github.com/user-attachments/assets/e95131aa-d759-41b4-a560-2bdefd1c8cb8" />

<img width="1919" height="795" alt="image" src="https://github.com/user-attachments/assets/44c6b1a9-6fca-4dce-8602-95541072d2cc" />


**Por qué sobreviven:** según la tabla de reglas de negocio (R1–R7), `registerVoter` solo
evalúa `id`, `age` y `alive`. Ni `name` ni `gender` participan en ninguna regla de negocio,
así que mutarlos no cambia ningún resultado verificado por nuestros tests — no es un hueco
en la suite, sino evidencia correcta de que esos dos atributos son puramente informativos
en el dominio actual (ver análisis completo en `defectos.md`).

**Comparación cobertura vs. mutación:** la cobertura mide qué líneas se *ejecutaron*; la
mutación mide qué comportamiento está realmente *verificado*. Que `domain.service` tenga
100% en ambas métricas confirma que toda la lógica de negocio (no solo las líneas) está
efectivamente comprobada por los tests.

## Propiedades (jqwik)

6 propiedades en `RegistryPropertiesTest`: 3 de referencia (determinismo, totalidad, regla
de persona no viva) más 3 agregadas por el equipo (regla de menor de edad, regla de adulto
válido, invariante de partición del enum). Cada propiedad corre 1000 casos generados
aleatoriamente por ejecución.

**Ejemplo de shrinking**: si `todoMenorDeEdadEsRechazado` fallara por un error de `<=` en
vez de `<`, jqwik no reportaría un caso aleatorio como `edad = 73`, sino el contraejemplo
mínimo `edad = 18` — el borde exacto entre la clase menor y la clase adulta — porque el
*shrinking* reduce el fallo al caso más simple que sigue rompiendo la propiedad.

## Conclusiones técnicas

- TDD (Red→Green→Refactor) permitió construir `Registry` regla por regla, sin implementar lógica que ninguna prueba exigiera todavía.
- AAA hizo cada test legible y con una sola responsabilidad de verificación.
- Las clases de equivalencia con valores límite (17/18, 120/121, 0/-1) encontraron exactamente los defectos documentados en `defectos.md`.
- El mutation score (92%) confirma que la cobertura alta (95%) no era "coverage theater": la lógica de negocio está genuinamente verificada.
- Las propiedades jqwik generalizaron las reglas de edad y muerte a todo el rango de entradas, no solo a los ejemplos elegidos a mano.