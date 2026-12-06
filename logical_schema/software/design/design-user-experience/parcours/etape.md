# Étape

**Type : Classe** · uml_package : [Design - User Experience](../README.md)

Une étape est une action de l'utilisateur dans un parcours.

## Relations

| Relation | Classe cible | Cardinalité |
|---|---|---|
| Appartient à | [Parcours](README.md) | N:1 (N étapes → 1 parcours) |
| A | [Interface](../../design-user-interface/interface/README.md) | N:1 (N étapes → 1 interface) |

## Attributs

- **Informations affichées** : ce que l'utilisateur voit pendant l'étape.
- **Interactions possibles** : ce que l'utilisateur peut faire pendant l'étape.
