# Deploy-Workflow (Netlify)

**Ziel:** Funnel-Seite zuverlässig auf Netlify deployen — ohne Fehler.

---

## Die goldene Regel: FLAT-Struktur

Netlify erwartet, dass `index.html` direkt im ZIP-Root liegt — NICHT in einem Unterordner.

**Richtig:**
```
funnel.zip
├── index.html        ← direkt im ZIP
├── _redirects        ← direkt im ZIP
└── style.css         ← direkt im ZIP (falls vorhanden)
```

**Falsch (404-Fehler!):**
```
funnel.zip
└── mein-funnel/      ← Unterordner → Netlify findet index.html nicht
    ├── index.html
    └── _redirects
```

---

## Schritt-für-Schritt Deploy

### 1. Dateien prüfen

```bash
# In den Projektordner navigieren
cd ~/Desktop/funnel-projekte/mein-funnel

# Dateien auflisten
ls -la

# Ausgabe sollte sein (kein Unterordner!):
# index.html
# _redirects
# style.css (optional)
```

### 2. ZIP erstellen

```bash
# RICHTIG — mit -j Flag (kein Pfad im ZIP)
zip -j funnel.zip index.html _redirects

# Falls style.css vorhanden:
zip -j funnel.zip index.html _redirects style.css

# ZIP-Inhalt prüfen
unzip -l funnel.zip
# Ausgabe: index.html, _redirects — KEIN Pfad davor
```

### 3. Netlify öffnen

1. **netlify.com** aufrufen
2. Mit E-Mail einloggen
3. Dashboard sehen → alle bisherigen Sites

### 4. Site deployen

**Für neue Site:**
1. Klick auf **"Add new site"**
2. Klick auf **"Deploy manually"**
3. Die Seite zeigt einen gestrichelten Upload-Bereich
4. **ZIP-Datei in diesen Bereich ziehen** (Drag & Drop vom Finder/Explorer)
5. Warten: blauer Ladebalken erscheint
6. Erfolgsmeldung: neue URL erscheint (z.B. `cheerful-lion-123.netlify.app`)

**Für Update einer bestehenden Site:**
1. Bestehende Site im Dashboard anklicken
2. **"Deploys"** Tab öffnen
3. Den Drag&Drop-Bereich unten auf der Seite finden
4. ZIP draufziehen → Update startet automatisch
5. Nach ~10 Sek ist die Site aktualisiert

### 5. URL testen

Sofort nach dem Deploy im Browser testen:

```
# Hauptseite
https://deine-site.netlify.app

# Test: _redirects funktionieren?
https://deine-site.netlify.app/regina
# → Sollte weiterleiten zu: https://ki.realrise-agency.com?source=regina
```

**Auf dem Handy testen:** URL per WhatsApp an sich selbst senden und auf dem iPhone aufrufen.

---

## Custom Domain einrichten (einmalig)

Für `ki.realrise-agency.com` statt `random-name.netlify.app`:

1. Netlify → Site → **"Domain settings"**
2. **"Add custom domain"** → `ki.realrise-agency.com` eingeben
3. Netlify zeigt DNS-Einträge (CNAME oder A-Record)
4. Bei Domain-Anbieter (z.B. Namecheap) die DNS-Einträge eintragen
5. Warten: bis zu 24h für DNS-Propagation
6. HTTPS wird automatisch aktiviert (Let's Encrypt)

---

## Häufige Fehler und Lösungen

| Fehler | Ursache | Lösung |
|--------|---------|--------|
| 404 auf Hauptseite | Unterordner im ZIP | ZIP mit `zip -j` neu erstellen |
| _redirects funktioniert nicht | Datei falsch benannt | Genau `_redirects` (kein .txt!) |
| Alte Version angezeigt | Browser-Cache | Strg+Shift+R / Cmd+Shift+R |
| Upload schlägt fehl | ZIP zu groß (>10MB) | Bilder komprimieren, externe CDN nutzen |
| "Browse"-Dialog falsch | Falscher Datei-Typ erwartet | Immer Drag&Drop statt Browse |

---

## Quick-Reference

```bash
# Standard ZIP-Befehl (immer dieser):
zip -j funnel.zip index.html _redirects

# ZIP prüfen:
unzip -l funnel.zip

# Lokaler Test vor Deploy:
open index.html
```

---

**Zeit für Deploy:** ca. 2–3 Minuten (ZIP erstellen + Upload + Testen)
