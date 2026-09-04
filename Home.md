## Dominio y alcance

El taller implementa el servicio `Registry` de una registraduría: recibe una `Person`
y decide si queda habilitada para votar (`registerVoter`). El dominio se probó de forma
**aislada**, siguiendo Arquitectura Limpia: `Registry` no conoce base de datos, HTTP ni
ningún framework externo, solo las reglas de negocio R1–R7.

> Nota de arquitectura: esta separación (dominio puro sin dependencias de infraestructura)
> es independiente del estilo arquitectónico que envuelva al sistema en producción —
> monolito, cliente–servidor, N-tiers, SOA, microservicios, etc. Las pruebas unitarias
> de dominio siguen siendo válidas y baratas de mantener sin importar cuál de esos
> estilos se use por fuera.

## Equipo

- Juan Camilo Estévez Otalora
- Sofy Alejandra Prada Murillo

## Reglas de negocio evaluadas (orden R1 → R7)

| # | Regla | Resultado |
|---|-------|-----------|
| R1 | Persona nula | `INVALID` |
| R2 | `id <= 0` | `INVALID` |
| R3 | No está viva | `DEAD` |
| R4 | Edad fuera de `[0,120]` | `INVALID_AGE` |
| R5 | Edad `< 18` | `UNDERAGE` |
| R6 | `id` ya registrado | `DUPLICATED` |
| R7 | Pasa todo lo anterior | `VALID` |

## Páginas de esta Wiki

- [TDD (Red-Green-Refactor)]
- [Patrón AAA]
- [Clases de Equivalencia]
- [BDD]
- [Resultados]