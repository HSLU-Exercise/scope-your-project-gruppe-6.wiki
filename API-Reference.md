# API Reference

**Zweck:** Diese Seite dokumentiert die verfügbaren API-Endpunkte des Projekts *scope-your-project-gruppe-6*.  
Sie enthält Beschreibungen zu Routen, Parametern, Rückgaben und Beispielanfragen.

---

## Basis-URL

https://api.scope-your-project-gruppe-6.example.com/

---

## Endpunkte

### GET `/status`
- **Beschreibung:** Prüft, ob der Service läuft.  
- **Antwort:**
```json
{
  "status": "ok",
  "uptime": "12345s"
}

{
  "username": "string",
  "password": "string"
}

{
  "token": "abcdef123456",
  "expires_in": 3600
}

{
  "id": 1,
  "name": "Max Mustermann",
  "email": "max@example.com"
}



