# Architecture

**Zweck:** Übersicht über die Architektur und Konfiguration des Projekts *scope-your-project-gruppe-6*.  
Diese Seite beschreibt die Systemkomponenten, deren Zusammenspiel und wie die Umgebung eingerichtet wird.  

## Systemübersicht
- **Backend:** API / Server-Logik (z. B. in Python oder Node.js, je nach Projekt)
- **Frontend:** Benutzeroberfläche (falls vorhanden)
- **Datenbank:** Speicherung von Daten (z. B. SQLite, PostgreSQL, MongoDB)
- **CI/CD:** Automatisierte Tests und Deployment via GitHub Actions

## Konfiguration
- **ENV Variablen:**  
  - `DB_URL` → Datenbankverbindung  
  - `API_KEY` → Zugang zu externen Diensten  
  - `SECRET_KEY` → Sicherheitsschlüssel  

  > Hinterlege diese Variablen lokal in einer `.env` Datei oder im GitHub-Repository unter *Settings → Secrets*.  

## Beispiel Architekturdiagramm
*(Optional: Hier könnte ein Bild eingefügt werden)*  

```mermaid
graph TD
  A[Frontend] --> B[Backend/API]
  B --> C[Datenbank]
  B --> D[Externe Services]