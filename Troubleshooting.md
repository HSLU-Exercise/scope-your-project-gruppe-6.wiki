# 🛠 Troubleshooting

**Zweck:** Diese Seite hilft bei der Behebung häufiger Probleme im Projekt *scope-your-project-gruppe-6*.  
Sie enthält bekannte Fehler, deren Ursachen und mögliche Lösungen — insbesondere beim Setup, Deployment und der API-Nutzung.

---

## ⚙️ Häufige Probleme

### ⚠️ Fehler 1: *"Command not found"*
- **Ursache:** Abhängigkeiten (Python/Node) nicht installiert.  
- **Lösung:**
```bash
pip install -r requirements.txt
# oder
npm install
```

---

### 🔒 Fehler 2: *"Permission denied"*
- **Ursache:** Keine Berechtigung auf bestimmte Dateien oder Verzeichnisse.  
- **Lösung:**
```bash
# Setup-Skript ausführbar machen
chmod +x setup.sh
# Alternativ mit Administratorrechten starten
sudo ./setup.sh
```

---

### 🔑 Fehler 3: *"Invalid API key"*
- **Ursache:** Die `.env` Datei ist nicht korrekt konfiguriert oder fehlt.  
- **Lösung:**
```env
# Beispiel für eine gültige .env Datei
API_KEY=123456789abcdef
SECRET_KEY=geheimespasswort
DB_URL=postgres://user:pass@localhost:5432/dbname
```

---

### 🌐 Fehler 4: *"Connection refused"*
- **Ursache:** Der Server läuft nicht oder lauscht nicht am richtigen Port.  
- **Lösung:**
```bash
# Server starten (Python)
make start
# Server starten (Node.js)
npm run start
# Server-Logs prüfen
tail -f logs/server.log
```

---

### 💬 Tipp zum Debugging
Falls ein Fehler weiterhin besteht:
1. Prüfe die Logdateien (`logs/` oder `console output`).
2. Stelle sicher, dass die `.env`-Datei vorhanden und korrekt ist.
3. Überprüfe, ob der richtige Port in der Konfiguration gesetzt ist.
4. Falls nichts hilft: Server neustarten oder Projekt neu klonen.

---
