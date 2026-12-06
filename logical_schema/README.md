# Logical Schema

4 décembre 2026 · Jonas

## Diagram

Métamodèle : ecosystem et software en 3 parties. Le diagramme original est un widget du doc. Cette version Mermaid reprend ses blocs et ses cardinalités.

```mermaid
flowchart TB
  subgraph ECO[Ecosystem]
    ER[ecosystem_responsability]
  end
  subgraph SW[Software]
    subgraph FON[Fonctionnel]
      MA[Mandat]
      FE[feature]
    end
    subgraph UX[Design - User Experience]
      PA[Parcours]
      ET[Étape]
    end
    subgraph UI[Design - User Interface]
      IF[Interface]
      UC[UI Component]
    end
    subgraph ES[Engineering - Software]
      SA[Software Architecture]
      SC[Software Component]
      TE[technology]
      AR[architecture]
    end
    subgraph ED[Engineering - Data]
      UP[UML Package]
      CL[Classe]
      AT[Attribut]
      RE[Relation]
    end
  end
  ER -->|1:1| MA
  MA -->|N:1 attribué à| S[Software]
  FE -->|N:1| MA
  PA <-->|N:N implémente| FE
  PA -->|1:N| ET
  ET -->|N:1| IF
  IF <-->|N:N| UC
  SA -->|1:1| S
  SA -->|1:N| SC
  SC -->|1:1| TE
  SC -->|1:1| AR
  UP -->|1:N| CL
  CL -->|1:N| AT
  RE -->|N:M| CL
```

## Éléments

### Partie ecosystem

- [Ecosystem](ecosystem/README.md) — classe
  - [ecosystem_responsability](ecosystem/ecosystem_responsability.md) — classe

### Partie software

- [Software](software/README.md) — classe
  - [Fonctionnel](software/fonctionnel/README.md) — uml_package
    - [Mandat](software/fonctionnel/mandat.md) — classe
    - [feature](software/fonctionnel/feature.md) — classe
  - [Design](software/design/README.md) — uml_package
    - [Design - User Experience](software/design/design-user-experience/README.md) — uml_package
      - [Parcours](software/design/design-user-experience/parcours/README.md) — classe
        - [Étape](software/design/design-user-experience/parcours/etape.md) — classe
    - [Design - User Interface](software/design/design-user-interface/README.md) — uml_package
      - [Interface](software/design/design-user-interface/interface/README.md) — classe
        - [UI Component](software/design/design-user-interface/interface/ui-component.md) — classe
  - [Engineering - Software](software/engineering-software/README.md) — uml_package
    - [Software Architecture](software/engineering-software/software-architecture.md) — classe
    - [Software Component](software/engineering-software/software-component/README.md) — classe
      - [technology](software/engineering-software/software-component/technology.md) — classe
      - [architecture](software/engineering-software/software-component/architecture.md) — classe
  - [Engineering - Data](software/engineering-data/README.md) — uml_package
    - [Classe](software/engineering-data/classe.md) — classe
    - [Attribut](software/engineering-data/attribut.md) — classe
    - [Relation](software/engineering-data/relation.md) — classe
    - [UML Package](software/engineering-data/uml-package.md) — classe

## Questions ouvertes

Voir [Questions ouvertes](../questions-ouvertes.md).
