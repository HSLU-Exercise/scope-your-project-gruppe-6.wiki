
---

## ⚙️ **📄 Architecture (finale Version)**

```markdown
# Architecture

**Zweck:** Übersicht über die Architektur und Konfiguration des Projekts *scope-your-project-gruppe-6*.  
Diese Seite beschreibt die Systemkomponenten, deren Zusammenspiel und wie die Umgebung eingerichtet wird.

---

## Systemarchitektur
- **Backend:** API / Server-Logik (z. B. in Python oder Node.js, je nach Projekt)  
- **Frontend:** Benutzeroberfläche (falls vorhanden)  
- **Datenbank:** Speicherung von Daten (z. B. SQLite, PostgreSQL, MongoDB)  
- **CI/CD:** Automatisierte Tests und Deployment via GitHub Actions  

---

## Konfiguration

Nachfolgend sind alle relevanten **Umgebungsvariablen (ENV)** aufgeführt:

| Variable | Beschreibung |
|-----------|--------------|
| `DB_URL` | Datenbankverbindung |
| `API_KEY` | Zugang zu externen Diensten |
| `SECRET_KEY` | Sicherheitsschlüssel |

> Hinterlege diese Variablen lokal in einer `.env`-Datei oder im GitHub-Repository unter *Settings → Secrets*.

---

## Architekturdiagramm

Das folgende Diagramm zeigt die Kernkomponenten und deren Interaktionen im System:

```mermaid
flowchart TD
    classDef frontend fill:#3B82F6,stroke:#1E3A8A,stroke-width:2px;
    classDef backend fill:#10B981,stroke:#065F46,stroke-width:2px;
    classDef db fill:#F59E0B,stroke:#7C2D12,stroke-width:2px;
    classDef external fill:#EF4444,stroke:#7F1D1D,stroke-width:2px;

    A[💻 Frontend / UI]:::frontend
    B[⚙️ Backend / API]:::backend
    C[(🗄️ Datenbank)]:::db
    D[🌐 Externe Services]:::external

    A -->|HTTP / REST| B
    B -->|SQL / ORM| C
    B -->|API Calls| D
