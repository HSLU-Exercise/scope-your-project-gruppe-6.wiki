# API Reference

> 📘 **Hinweis:** Diese Seite dokumentiert die verfügbaren API-Endpunkte des Projekts *scope-your-project-gruppe-6*.  
> Sie beschreibt Routen, Parameter, Rückgaben und Beispielanfragen.

---

## 🌐 Basis-URL

> ⚠️ **Achtung:** Diese URL ist eine **Beispiel-/Testdomain** und **nicht öffentlich erreichbar**.

```
https://api.scope-your-project-gruppe-6.local/
```

---

## ⚙️ Endpunkte

### **GET** `/status`
Überprüft den aktuellen Status des Backends.

- **Beschreibung:** Liefert eine einfache Betriebsanzeige.
- **Beispiel (cURL):**
```bash
curl -s https://api.scope-your-project-gruppe-6.local/status
```
- **Antwort (Beispiel):**
```json
{
  "status": "ok",
  "uptime": "12345s"
}
```

---

### **POST** `/login`
Authentifiziert einen Benutzer und erzeugt ein temporäres Token.

- **Beschreibung:** Nimmt Benutzername & Passwort entgegen.
- **Beispiel (cURL):**
```bash
curl -s -X POST https://api.scope-your-project-gruppe-6.local/login \
  -H "Content-Type: application/json" \
  -d '{"username":"string","password":"string"}'
```
- **Request-Body (JSON):**
```json
{
  "username": "string",
  "password": "string"
}
```
- **Antwort (Beispiel):**
```json
{
  "token": "abcdef123456",
  "expires_in": 3600
}
```

---

### **GET** `/user`
Gibt Basisinformationen über den aktuell authentifizierten Benutzer zurück.

- **Beschreibung:** Nur mit gültigem Token abrufbar.
- **Header:**  
```
Authorization: Bearer <token>
```
- **Beispiel (cURL):**
```bash
curl -s https://api.scope-your-project-gruppe-6.local/user \
  -H "Authorization: Bearer <token>"
```
- **Antwort (Beispiel):**
```json
{
  "id": 1,
  "name": "Max Mustermann",
  "email": "max@gruppe6.local"
}
```

---

## 🧩 Hinweise zur Nutzung

- Alle Endpunkte verwenden **JSON** (`application/json`).
- Authentifizierte Routen benötigen:
```
Authorization: Bearer <token>
```
- Fehler werden als JSON zurückgegeben, z. B.:
```json
{
  "error": "Unauthorized",
  "message": "Token missing or invalid"
}
```

---

## 📊 Statuscodes (Übersicht)

| Code | Bedeutung             | Typische Ursache                    |
|-----:|-----------------------|-------------------------------------|
| 200  | OK                    | Anfrage erfolgreich                 |
| 400  | Bad Request           | Ungültige Parameter/Body            |
| 401  | Unauthorized          | Token fehlt/ungültig                |
| 403  | Forbidden             | Berechtigung fehlt                  |
| 404  | Not Found             | Ressource nicht vorhanden           |
| 429  | Too Many Requests     | Rate-Limit erreicht                 |
| 500  | Internal Server Error | Unerwarteter Serverfehler           |

---

## 🔁 API-Fluss (Übersicht)

Das folgende Diagramm zeigt den Ablauf einer API-Interaktion — von der Authentifizierung bis zum Datenaustausch.  
Farben entsprechen den Systemkomponenten des Projekts (*Frontend/UI, Backend/API, Datenbank*).

<br>

```mermaid
flowchart LR
  %% --- Knoten ---
  C[🧠 Client]
  A[🟩 Backend / API]
  D[(🟧 Datenbank)]

  %% --- Fluss ---
  C -- "POST /login (Credentials)" --> A
  A -- "Benutzer prüfen" --> D
  D -- "Auth OK" --> A
  A -- "Token zurück" --> C
  C -- "GET /user (mit Token)" --> A
  A -- "Benutzerdaten abfragen" --> D
  D -- "Daten liefern" --> A
  A -- "JSON Response" --> C

  %% --- Farben (GitHub-kompatibel) ---
  classDef client fill:#60a5fa,stroke:#1e3a8a,color:#ffffff,stroke-width:2px;
  classDef backend fill:#10b981,stroke:#065f46,color:#ffffff,stroke-width:2px;
  classDef db fill:#f59e0b,stroke:#7c2d12,color:#ffffff,stroke-width:2px;

  class C client;
  class A backend;
  class D db;
```

<br>

🧩 *Diese Visualisierung zeigt den typischen Ablauf einer Authentifizierungssequenz im Projektkontext.*

---

<sub>🧠 *Diese API-Referenz dient zu Demonstrationszwecken im Rahmen des Moduls «Scope Your Project» (HSLU).  
Alle gezeigten Domains, Daten und Tokens sind fiktiv und nur für Tests/Dokumentation gedacht.*</sub>
