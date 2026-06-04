# Funnel-Build-Workflow

**Ziel:** Von einem Reel-Hook zu einer fertigen, deployte Funnel-Page in unter 30 Minuten.

---

## Voraussetzungen
- Claude Code installiert (`claude` im Terminal aufrufbar)
- Netlify-Account eingeloggt (netlify.com)
- Projektordner vorhanden oder neu anlegen

---

## Schritt 1 — Hook aus dem Reel ableiten (5 Min)

Der Hook des Reels wird zum Headline der Funnel-Page.

**Beispiel:**
- Reel-Hook: "So spare ich 10 Stunden pro Woche mit KI"
- Funnel-Headline: "Entdecke, wie du 10+ Stunden pro Woche mit KI automatisierst"

Notiere:
- Hauptversprechen (Headline)
- Problem, das gelöst wird (Subheadline)
- Was der Besucher bekommt (Lead-Magnet oder Community-Zugang)
- Call-to-Action Text (z.B. "Jetzt kostenlos beitreten")

---

## Schritt 2 — Claude Code starten und /funnel ausführen

```bash
# Terminal öffnen
cd ~/Desktop/funnel-projekte

# Claude Code starten
claude

# Im Claude Code Interface:
/funnel
```

Claude fragt nach:
1. Headline / Hook
2. Subheadline / Problem
3. Bullet Points (3–5 Vorteile)
4. CTA-Text und Ziel-URL (z.B. GHL-Community-Link)
5. Farbschema (Standard: Dunkelblau + Gold)

---

## Schritt 3 — HTML prüfen und anpassen

Claude generiert eine `index.html` Datei. Öffnen und prüfen:

```bash
# Datei im Browser öffnen
open index.html
```

**Checkliste:**
- [ ] Headline klar und überzeugend?
- [ ] Mobile-Ansicht korrekt? (Browser → F12 → Mobile-Modus)
- [ ] CTA-Button sichtbar und funktioniert (Link korrekt)?
- [ ] Ladezeit schnell? (keine schweren Bilder)
- [ ] Kein Tipp- oder Grammatikfehler?

Falls Änderungen nötig: im Claude Code Interface Anweisung geben:
```
Ändere die Headline zu: "..."
Mache den CTA-Button größer.
```

---

## Schritt 4 — _redirects-Datei aktualisieren (optional)

Falls Kurz-URLs gewünscht (z.B. `/regina` → Affiliate-Funnel):

```
# _redirects Datei erstellen oder öffnen
# Zeile hinzufügen:
/regina  https://ki.realrise-agency.com?source=regina  302
```

Die `_redirects` Datei muss im selben Ordner wie `index.html` liegen.

---

## Schritt 5 — ZIP erstellen (WICHTIG: Flat-Struktur!)

**Regel: Keine Unterordner im ZIP!**

```bash
# In den Funnel-Ordner navigieren
cd ~/Desktop/funnel-projekte/mein-funnel

# Prüfen welche Dateien vorhanden sind
ls -la
# Erwartet: index.html, _redirects (optional: style.css, script.js)

# ZIP erstellen — NUR Dateien, kein Ordner
zip -j funnel.zip index.html _redirects
# -j = "junk paths" (keine Ordnerstruktur im ZIP)

# FALSCHER Weg (funktioniert NICHT auf Netlify):
# zip -r funnel.zip ./  ← erzeugt Unterordner im ZIP
```

---

## Schritt 6 — Auf Netlify deployen

1. **netlify.com** im Browser öffnen
2. Einloggen → Dashboard
3. **"Add new site" → "Deploy manually"**
4. Den **gestrichelten Drag&Drop-Bereich** sehen
5. **ZIP-Datei direkt draufziehen** (NICHT auf "Browse" klicken!)
   - "Browse" öffnet manchmal den falschen Dialog
   - Drag&Drop funktioniert zuverlässiger
6. Warten bis Upload abgeschlossen (5–15 Sekunden)
7. Netlify vergibt automatisch eine URL: `random-name.netlify.app`

---

## Schritt 7 — URL testen

```
# Öffne die Netlify-URL im Browser
# Checkliste:
```

- [ ] Seite lädt ohne Fehler (kein 404)
- [ ] Alle Texte korrekt dargestellt
- [ ] CTA-Button klickbar und leitet auf richtige URL weiter
- [ ] Mobile-Ansicht korrekt (auf dem Handy testen!)
- [ ] `_redirects` Weiterleitung funktioniert (falls vorhanden)

---

## Schritt 8 — URL verteilen

**Für eigenen Content:**
```
https://ki.realrise-agency.com
```
(Custom Domain in Netlify eingerichtet)

**Für Affiliates:**
```
https://ki.realrise-agency.com?source=<affiliatename>
```

**In ManyChat eintragen:**
- ManyChat → Flow öffnen → DM-Text anpassen → neue URL einfügen

**In Instagram-Bio:**
- Instagram → Profil bearbeiten → Website: URL eintragen

---

## Zeitplan (Richtwert)

| Schritt | Zeit |
|---------|------|
| Hook ableiten | 5 Min |
| /funnel ausführen | 5 Min |
| HTML prüfen + anpassen | 10 Min |
| ZIP + Deploy | 5 Min |
| URL testen | 5 Min |
| **Gesamt** | **~30 Min** |

---

**Tipp:** Erstelle eine Vorlage-HTML, die du bei jedem neuen Funnel als Basis nutzt — das spart Zeit beim Styling.
