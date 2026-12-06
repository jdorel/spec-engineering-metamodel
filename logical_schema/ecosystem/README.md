# Ecosystem

**Type : Classe**

Un ecosystem est un ensemble de softwares.

## Relations

| Relation | Classe cible | Cardinalité |
|---|---|---|
| Contient | [ecosystem_responsability](ecosystem_responsability.md) | 1:N (1 ecosystem → N responsabilités) |

Un software est lié à un ecosystem seulement par un [Mandat](../software/fonctionnel/mandat.md) sur une responsabilité de cet ecosystem. Il n'y a pas de relation directe.
