# scope-your-project-gruppe-6 – Wiki (Übersicht)

Willkommen im Wiki. Hier findest du die **Dokumentation** zu Architektur, Prozessen, API und Betrieb der Gruppenarbeit.

---

## Inhalte

- [Getting Started](./Getting-Started)
- [Architecture](./Architecture)
- [API Reference](./API-Reference)
- [Troubleshooting](./Troubleshooting)
- [Glossary](./Glossary)
- [Contributing](./Contributing)

> Nutze die **Suche** im Wiki (oben), um Seiten schnell zu finden.

---

## Überblick (Mini-Diagramm)

```mermaid
flowchart LR
  A[Frontend / UI] -->|HTTP| B[API / Backend]
  B --> C[(Datenbank)]
  B --> D[Externe Services]
