# Mandat

**Type : Classe** · uml_package : [Fonctionnel](README.md)

Un mandat donne à un software une responsabilité dans un ecosystem.

## Relations

| Relation | Classe cible | Cardinalité |
|---|---|---|
| Attribué à | [Software](../README.md) | N:1 (N mandats → 1 software) |
| Porte sur | [ecosystem_responsability](../../ecosystem/ecosystem_responsability.md) | 1:1 |
| Reçoit la contribution de | [feature](feature.md) | 1:N (1 mandat → N features) |

## Attributs

- **Explication** : un texte qui explique ce mandat.
