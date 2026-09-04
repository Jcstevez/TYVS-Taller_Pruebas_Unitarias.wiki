## Clases de Equivalencia y Valores Límite

| Caso | Entrada | Resultado esperado | Test que lo cubre |
|------|---------|---------------------|--------------------|
| Persona nula | `null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| id = 0 (borde) | `id=0, edad=25, viva` | `INVALID` | `shouldRejectWhenIdIsZero` |
| id negativo | `id=-5, edad=25, viva` | `INVALID` | `shouldRejectWhenIdIsNegative` |
| Persona muerta | `edad=40, viva=false` | `DEAD` | `shouldRejectDeadPerson` |
| Muerta y menor (precedencia R3 sobre R5) | `edad=15, viva=false` | `DEAD` | `deadRuleTakesPrecedenceOverUnderage` |
| Edad -1 (borde inferior) | `edad=-1, viva` | `INVALID_AGE` | `shouldRejectWhenAgeIsNegative` |
| Edad 121 (borde superior) | `edad=121, viva` | `INVALID_AGE` | `shouldRejectWhenAgeIsOver120` |
| Edad 120 (borde válido) | `edad=120, viva` | `VALID` | `shouldAcceptMaxAge120` |
| Edad 17 (borde clase menor) | `edad=17, viva` | `UNDERAGE` | `shouldRejectUnderageAt17` |
| Edad 18 (borde clase adulta) | `edad=18, viva` | `VALID` | `shouldAcceptAdultAt18` |
| id duplicado | mismo `id` dos veces | `VALID` luego `DUPLICATED` | `shouldRejectDuplicatedId` |
| Camino feliz | `edad=30, id único, viva` | `VALID` | `shouldRegisterValidPerson` |

## Justificación de los bordes

Cada regla numérica (edad, id) se probó en el último valor que aún pertenece a la clase
válida y en el primero que ya no (por ejemplo 18 vs. 17, 120 vs. 121), porque ahí es
donde los errores de `<` vs. `<=` suelen esconderse. Complementamos estos ejemplos
puntuales con las propiedades de jqwik (ver página de Resultados), que generalizan estos
mismos bordes a todo el rango de entradas.