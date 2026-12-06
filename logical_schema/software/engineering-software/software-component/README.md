# Software Component

**Type : Classe** · uml_package : [Engineering - Software](../README.md)

Un software component est une brique technique du software.

## Relations

| Relation | Classe cible | Cardinalité |
|---|---|---|
| A | [technology](technology.md) | 1:1 |
| A | [architecture](architecture.md) | 1:1 |
| Appartient à | [Software Architecture](../software-architecture.md) | N:1 (N software components → 1 software architecture) |

## Attributs

- **Responsabilité** : la responsabilité, le rôle ou l'objectif du composant, c'est-à-dire ce qu'il est chargé de faire.
