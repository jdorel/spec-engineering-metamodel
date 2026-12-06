# Conceptual Schema

## Diagram

Vue en couches : 5 couches, du pourquoi à la construction. Le diagramme original est un widget du doc. Cette version Mermaid est une approximation de sa structure.

```mermaid
flowchart TB
  subgraph ECO[Ecosystem]
    ER([ecosystem_responsability])
  end
  subgraph SW[Software]
    F[Feature]
    subgraph M[ ]
      UI[User Interface]
      UX[User Experience]
      CS[Conceptual schema]
    end
    subgraph B[ ]
      SE[Software engineering]
      LS[Logical schema engineering]
    end
  end
  ER --- F
  F --> M
  UX --> UI
  UX --> CS
  M --> B
```

## Concepts

- [User Interface](user-interface.md)
- [User Experience](user-experience.md)
- [Conceptual schema](conceptual-schema.md)
- [Software engineering](software-engineering.md)
- [Logical schema engineering](logical-schema-engineering.md)
- [Ecosystem (concept)](ecosystem-concept.md)
- [Software (concept)](software-concept.md)
- [ecosystem_responsability (concept)](ecosystem_responsability-concept.md)
- [Feature (concept)](feature-concept.md)
