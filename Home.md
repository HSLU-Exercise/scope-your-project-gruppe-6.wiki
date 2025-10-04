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

## Überblick (Systemarchitektur)

Das folgende Diagramm zeigt die grundlegende **Systemarchitektur** unseres Projekts.  
Es veranschaulicht, wie die Hauptkomponenten – **Frontend/UI**, **API/Backend**, **Datenbank** und **externe Services** – miteinander interagieren.

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart LR
    %% ------- Styles (Dark-Mode optimiert) -------
    classDef frontend fill:#3B82F6,stroke:#1E3A8A,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef backend  fill:#10B981,stroke:#065F46,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef db       fill:#F59E0B,stroke:#7C2D12,stroke-width:2px,color:#111827,font-weight:bold;  %% dunkle Schrift für bessere Lesbarkeit auf Orange
    classDef external fill:#EF4444,stroke:#7F1D1D,stroke-width:2px,color:#ffffff,font-weight:bold;

    %% ------- Nodes -------
    A[💻 Frontend / UI]:::frontend
    B[⚙️ API / Backend]:::backend
    C[(🗄️ Datenbank)]:::db
    D[🌐 Externe Services]:::external

    %% ------- Connections -------
    A -->|HTTP / REST| B
    B -->|SQL / ORM| C
    B -->|API Calls| D

