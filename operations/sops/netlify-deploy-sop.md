# SOP: Netlify Deploy

**Die verbindliche Anleitung für jeden Funnel-Deploy.**

---

## Die wichtigste Regel: FLAT-Struktur

```
funnel.zip
├── index.html    ← HIER, nicht in einem Unterordner
├── _redirects    ← HIER, nicht in einem Unterordner
└── style.css     ← HIER (falls vorhanden)
```

Ein Unterordner im ZIP → 404-Fehler auf Netlify. Immer.

---

## ZIP erstellen

### Terminal (Mac)

```bash
# Zum Projektordner navigieren
cd ~/Desktop/funnel-projekte/mein-funnel

# Sicherstellen: Nur Dateien im Ordner, keine Unterordner
ls -la

# ZIP mit flat-Struktur erstellen
zip -j funnel.zip index.html _redirects

# Mit CSS/JS:
zip -j funnel.zip index.html style.css script.js _redirects

# Prüfen ob ZIP korrekt ist:
unzip -l funnel.zip
# Ausgabe OHNE Pfad:   index.html
#                       _redirects
```

### Finder (Mac) — Alternative

1. Alle Dateien (index.html, _redirects) im Finder markieren
2. Rechtsklick → "Komprimieren"
3. Ergebnis: `Archiv.zip` — enthält NUR die Dateien (keine Unterordner)
4. Umbenennen zu `funnel.zip`

---

## _redirects-Datei

Format:
```
/kurzpfad  https://ziel-url.com  302
```

Beispiele:
```
/regina    https://ki.realrise-agency.com?source=regina    302
/youtube   https://ki.realrise-agency.com?source=youtube   302
/bio       https://ki.realrise-agency.com?source=bio       302
```

**Regeln:**
- Dateiname: exakt `_redirects` (kein .txt, kein .md)
- Kein Header, kein Kommentar — nur die Regeln
- Drei Spalten: Quelle, Ziel, HTTP-Code (302 = temporär)
- 302 statt 301, damit Netlify Tracking nicht cached

---

## Netlify Deploy (Schritt-für-Schritt)

### Neue Site deployen

1. **netlify.com** öffnen → Einloggen
2. **"Add new site"** Button (oben rechts)
3. **"Deploy manually"** auswählen
4. Großer gestrichelter Bereich erscheint
5. `funnel.zip` in diesen Bereich **ziehen** (nicht klicken!)
6. Ladebalken erscheint — warten
7. Erfolg: URL erscheint (`xyz.netlify.app`)
8. URL sofort testen

### Bestehende Site aktualisieren

1. Netlify Dashboard → gewünschte Site anklicken
2. **"Deploys"** Tab oben anklicken
3. Ganz unten auf der Seite: Drag&Drop-Bereich suchen
4. Neue `funnel.zip` draufziehen
5. Deploy startet automatisch
6. Nach ~10 Sekunden: "Published" Status
7. URL testen (ggf. Browser-Cache leeren: Cmd+Shift+R)

---

## URL testen — Checkliste

Nach jedem Deploy:

- [ ] Hauptseite öffnet: `https://deine-site.netlify.app`
- [ ] Kein 404-Fehler
- [ ] Alle Texte korrekt (Tippfehler?)
- [ ] CTA-Button klickt durch zur richtigen URL
- [ ] Mobile-Test: URL auf Handy öffnen (WhatsApp an sich selbst)
- [ ] _redirects test: `https://deine-site.netlify.app/regina` → leitet weiter?
- [ ] HTTPS aktiv (Schloss-Symbol im Browser)

---

## Custom Domain verbinden

Einmalig nach erstem Deploy:

1. Site → **"Domain settings"**
2. **"Add a domain"** → `ki.realrise-agency.com` eingeben
3. Netlify zeigt: `CNAME ki → <random>.netlify.app`
4. Bei Domain-Anbieter DNS-Eintrag anlegen:
   - Typ: CNAME
   - Name: ki
   - Wert: `<random>.netlify.app`
5. Warten (15 Min – 24h für DNS-Propagation)
6. Netlify aktiviert HTTPS automatisch

**Testen:** `https://ki.realrise-agency.com` muss dann die gleiche Seite zeigen.

---

## Netlify-Limits (kostenloser Plan)

| Limit | Wert |
|-------|------|
| Bandwidth | 100 GB/Monat |
| Sites | 500 |
| Deploys/Monat | 300 |
| ZIP-Dateigröße | 10 MB |
| Build-Minuten | 300/Monat |

Für reine HTML-Seiten reicht der kostenlose Plan problemlos.

---

## Häufige Fehler

**404 auf index.html:**
→ Unterordner im ZIP. Neu erstellen mit `zip -j`.

**_redirects funktioniert nicht:**
→ Datei heißt `_redirects.txt` statt `_redirects`. Umbenennen.

**Alte Version trotz neuem Deploy:**
→ Browser-Cache. Cmd+Shift+R (Mac) oder Strg+Shift+R (Windows).

**Upload schlägt fehl:**
→ ZIP zu groß (>10MB) oder Browser-Problem. ZIP prüfen, ggf. anderen Browser.

**"Page not found" bei Custom Domain:**
→ DNS noch nicht propagiert. Bis zu 24h warten. Mit `nslookup ki.realrise-agency.com` prüfen.

---

**Zeitaufwand:** 2–3 Minuten pro Deploy
**Kosten:** Kostenlos (Netlify Free Plan)
