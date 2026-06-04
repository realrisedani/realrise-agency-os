# SOP: ManyChat-Setup für Instagram-Automation

**Ziel:** Keyword "KI" in Instagram-Kommentaren erkennen → automatisch Funnel-Link per DM senden.

---

## Voraussetzungen
- ManyChat-Account (Pro-Plan für Instagram DM-Automation)
- Instagram-Profil verbunden mit ManyChat
- Funnel-URL bereit: `https://ki.realrise-agency.com?source=daniel`

---

## Schritt 1 — Instagram-Kanal verbinden

Falls noch nicht verbunden:
1. ManyChat → Settings → Channels → Instagram
2. "Connect" klicken → mit Instagram/Facebook einloggen
3. Richtigen Account auswählen: `@daniel.realrise`
4. Berechtigungen bestätigen (Nachrichten lesen + senden)

---

## Schritt 2 — Haupt-Keyword-Flow erstellen

1. ManyChat → **"Automation"** → **"Keywords"**
2. **"+ New Keyword Rule"** klicken

**Einstellungen:**
```
Keyword: KI
Match type: Contains (enthält "KI" irgendwo im Kommentar)
Channel: Instagram Comments
```

**Warum "Contains" statt "Exact Match"?**
Leute schreiben oft "ki", "Ki", "KI!", "KI 🤖" — "Contains" fängt alle Varianten.

3. **"+ Add Trigger"** → "Comment contains keyword" → "KI" eingeben

---

## Schritt 3 — DM-Antwort erstellen

Im selben Flow → **"+ Add Action"** → **"Send DM"**

**DM-Text (Vorlage):**

```
Hey [VORNAME]! 👋

Danke für dein Interesse! Hier ist dein kostenloser Zugang:

👉 https://ki.realrise-agency.com?source=daniel

Dort erfährst du, wie ich mit KI-Automationen Stunden spare und welche Tools ich täglich nutze.

Bei Fragen — einfach hier antworten! 🚀

— Daniel
```

**Personalisierung aktivieren:**
- `[VORNAME]` → ManyChat Variable: `{{first name}}`
- Ergibt: "Hey Max!" statt "Hey [VORNAME]!"

---

## Schritt 4 — Kommentar-Antwort hinzufügen (optional aber empfohlen)

Zusätzlich zum DM auch öffentlich auf den Kommentar antworten:

**"+ Add Action"** → **"Reply to Comment"**

```
Habe dir gerade die Details per DM geschickt! 📩
```

Warum? Andere sehen die Antwort und kommentieren ebenfalls "KI" → mehr Leads.

---

## Schritt 5 — Story-Mention-Automation (Bonus)

Für wenn jemand den Account in einer Story markiert:

1. ManyChat → Automation → **"Story Mention"**
2. Neue Regel erstellen
3. DM-Text:

```
Hey [VORNAME]! Danke, dass du mich in deiner Story markiert hast! 🙌

Falls du mehr über KI-Automationen erfahren willst:
👉 https://ki.realrise-agency.com?source=story

— Daniel
```

---

## Schritt 6 — Affiliate-Tracking (verschiedene Source-Parameter)

Für verschiedene Affiliates verschiedene Flows erstellen:

| Affiliate | DM-Link |
|-----------|---------|
| Daniel (Standard) | `?source=daniel` |
| Regina | `?source=regina` |
| Affiliate 3 | `?source=<name>` |

**Option A:** Separate Flows pro Affiliate (jeder Affiliate bewirbt seinen eigenen Post)
**Option B:** Ein Flow, der standardmäßig `?source=daniel` verwendet — einfacher zu verwalten

---

## Schritt 7 — Flow testen

**Vor jedem Reel-Upload testen:**
1. Mit einem zweiten Instagram-Account (oder Freund bitten) den Kommentar "KI" unter einem Post schreiben
2. Innerhalb von 30 Sekunden sollte eine DM ankommen
3. Link in der DM öffnen — korrekte Funnel-Seite?
4. GHL prüfen: Neuer Lead mit `source=daniel` erfasst?

---

## Schritt 8 — Flow aktivieren und überwachen

1. Flow auf **"Active"** (grüner Toggle) stellen
2. ManyChat Dashboard → **"Live Chat"** — manuelle Eingriffe möglich
3. Nach jedem Reel: ManyChat Analytics prüfen
   - Wie viele Kommentare wurden erkannt?
   - Wie viele DMs gesendet?
   - Öffnungsrate der DMs?

---

## Häufige Probleme

| Problem | Ursache | Lösung |
|---------|---------|--------|
| DM wird nicht gesendet | Instagram 24h-Messaging-Fenster | User muss zuerst aktiv gewesen sein — normal bei Erstnutzern |
| Keyword wird nicht erkannt | Groß-/Kleinschreibung | "Contains" statt "Exact Match" verwenden |
| Flow deaktiviert | Zu viele DMs in kurzer Zeit | Instagram-Limit beachten: max. 1000 DMs/Tag |
| Alter Lead bekommt DM erneut | Kein Duplicate-Check | "Send once per user" aktivieren |

---

## Einstellungen "Send once per user"

Wichtig, damit Leute nicht mehrfach die gleiche DM bekommen:
1. Flow → Settings → **"Send to existing subscribers"**: Nur einmal senden

---

## Checkliste nach jedem Reel

- [ ] Flow auf "Active"
- [ ] Funnel-URL korrekt und aktuell
- [ ] Test-Kommentar funktioniert
- [ ] GHL trackt neue Leads
- [ ] Analytics nach 24h gecheckt

---

**Verantwortlich:** @daniel.realrise
**ManyChat Plan:** Pro (erforderlich für Instagram-DMs)
