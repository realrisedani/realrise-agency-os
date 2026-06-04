# Affiliate-Setup-Guide

**Ziel:** Neuen Affiliate (z.B. Regina) vollständig einrichten — eigene Funnel-URL, Netlify-Seite und Tracking.

---

## Schritt 1 — Affiliate-Daten sammeln

Folgende Infos vom Affiliate erfragen:
- Vollständiger Name
- Instagram-Handle (z.B. @regina.realrise)
- E-Mail-Adresse
- Gewünschter URL-Slug (z.B. `regina`)

Eintragen in GHL unter: Kontakte → Neue Person → Tag: `affiliate`

---

## Schritt 2 — Funnel-URL mit Source-Parameter erstellen

Die Basis-Funnel-URL lautet:
```
https://ki.realrise-agency.com
```

Affiliate-URL mit Tracking:
```
https://ki.realrise-agency.com?source=regina
```

Diese URL dem Affiliate mitteilen. Er/Sie teilt NUR diese URL in seinen/ihren Inhalten.

GHL trackt automatisch alle Leads, die über `?source=regina` kommen.

---

## Schritt 3 — Netlify-Subdomain oder Redirect einrichten (optional)

Falls der Affiliate eine eigene saubere URL braucht (z.B. `regina.realrise-agency.com`):

### Option A: _redirects-Datei im Haupt-Repo anpassen

Im Funnel-Projektordner die `_redirects` Datei öffnen und folgende Zeile hinzufügen:
```
/regina  https://ki.realrise-agency.com?source=regina  302
```

Dann neu deployen (Netlify ZIP → Drag & Drop). Die URL `ki.realrise-agency.com/regina` leitet automatisch weiter.

### Option B: Eigene Netlify-Seite für den Affiliate

1. Claude Code starten: `claude` im Terminal
2. `/funnel` Command ausführen mit dem Hook des Affiliates
3. HTML-Datei wird generiert
4. ZIP erstellen (nur Dateien, kein Unterordner!)
5. Auf Netlify deployen → eigene URL erhalten
6. In `_redirects` des Haupt-Repos: `/regina` → neue Netlify-URL

---

## Schritt 4 — ManyChat-Tracking einrichten

Im ManyChat-Dashboard:
1. "Flows" öffnen → Haupt-Flow "KI Keyword" auswählen
2. Neue Bedingung hinzufügen: `source = regina`
3. Angepasste DM-Antwort für diesen Affiliate (optional)
4. Oder: Standard-Flow beibehalten — GHL trackt den Source-Parameter

---

## Schritt 5 — Affiliate briefen

Folgendes dem Affiliate mitteilen:

**Deine persönliche Link:**
`https://ki.realrise-agency.com?source=<name>`

**Was du damit machst:**
- Diesen Link in deine Instagram-Bio setzen
- In Reels als Call-to-Action verwenden: "Link in Bio"
- In Stories mit Link-Sticker teilen
- In DMs teilen wenn jemand fragt

**Was du NICHT tust:**
- Den Link nicht verändern (kein Source-Parameter entfernen!)
- Keine eigenen Versprechungen über Einnahmen machen
- Keine Preise nennen — alle Preisinfos kommen über den Funnel

---

## Schritt 6 — Zugang zur Community geben

1. GHL → Community → Mitglieder → Einladen
2. E-Mail-Adresse des Affiliates eingeben
3. Rolle: "Affiliate-Mitglied" (oder Standard-Mitglied)
4. Affiliate erhält automatisch die Welcome-E-Mail-Sequenz

---

## Schritt 7 — Tracking prüfen (nach 48 Stunden)

In GHL überprüfen:
- Wurden bereits Leads mit `source=<affiliate>` erfasst?
- Laufen die E-Mail-Automationen korrekt?
- Gibt es Klicks auf die Affiliate-URL? (UTM-Bericht in GHL)

---

## Checkliste Affiliate-Setup

- [ ] Kontakt in GHL angelegt, Tag `affiliate` gesetzt
- [ ] Affiliate-URL erstellt: `?source=<name>`
- [ ] URL dem Affiliate per DM/E-Mail mitgeteilt
- [ ] `_redirects` aktualisiert (falls Kurz-URL gewünscht)
- [ ] Netlify neu deployed und URL getestet
- [ ] ManyChat-Flow geprüft
- [ ] Community-Zugang gesendet
- [ ] Briefing-Dokument geteilt
- [ ] Tracking nach 48h geprüft

---

**Verantwortlich:** @daniel.realrise
**Zuletzt aktualisiert:** Juni 2026
