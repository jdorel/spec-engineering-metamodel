# Software

**Type : Classe**

Un software est l'élément racine de la partie software. Les uml_packages ci-dessous rangent ses classes.

## Relations

| Relation | Classe cible | Cardinalité |
|---|---|---|
| A | [Mandat](fonctionnel/mandat.md) | 1:N (1 software → N mandats) |
| A | [Software Architecture](engineering-software/software-architecture.md) | 1:1 |

Un software est lié à un ecosystem seulement par ses [Mandat](fonctionnel/mandat.md). Il n'y a pas de relation directe.

## uml_packages

- [Fonctionnel](fonctionnel/README.md)
- [Design](design/README.md)
  - [Design - User Experience](design/design-user-experience/README.md)
  - [Design - User Interface](design/design-user-interface/README.md)
- [Engineering - Software](engineering-software/README.md)
- [Engineering - Data](engineering-data/README.md)
