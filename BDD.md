## Escenarios BDD (Given–When–Then)

| Test (JUnit) | Escenario BDD |
|---------------|----------------|
| `shouldReturnInvalidWhenPersonIsNull` | **Given** la persona es `null`; **When** intento registrarla; **Then** el resultado es `INVALID` |
| `shouldRejectWhenIdIsZero` | **Given** una persona viva de 25 años con `id = 0`; **When** intento registrarla; **Then** el resultado es `INVALID` |
| `shouldRejectDeadPerson` | **Given** una persona no viva; **When** intento registrarla; **Then** el resultado es `DEAD` |
| `deadRuleTakesPrecedenceOverUnderage` | **Given** una persona no viva de 15 años; **When** intento registrarla; **Then** el resultado es `DEAD` (no `UNDERAGE`), porque R3 se evalúa antes que R5 |
| `shouldRejectWhenAgeIsNegative` | **Given** una persona viva con edad -1; **When** intento registrarla; **Then** el resultado es `INVALID_AGE` |
| `shouldRejectUnderageAt17` | **Given** una persona viva de 17 años con id válido; **When** intento registrarla; **Then** el resultado es `UNDERAGE` |
| `shouldAcceptAdultAt18` | **Given** una persona viva de 18 años con id válido; **When** intento registrarla; **Then** el resultado es `VALID` |
| `shouldRejectDuplicatedId` | **Given** un id ya registrado previamente; **When** intento registrar otra persona con el mismo id; **Then** el resultado es `DUPLICATED` |

Esta tabla mantiene trazabilidad entre las reglas de negocio del dominio (R1–R7) y los
tests técnicos que las verifican, expresando cada caso en lenguaje cercano al negocio.