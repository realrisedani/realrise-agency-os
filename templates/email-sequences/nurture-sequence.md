# Nurture-Sequenz für inaktive Leads (3 E-Mails)

**Trigger:** Lead hat seit 14+ Tagen keine E-Mail geöffnet oder Community nicht besucht
**Versandplan:** Tag 0, 3, 7
**Ziel:** Reaktivierung und erneutes Engagement

---

## E-Mail 1 — Reaktivierung (Tag 0)

**Betreff:** Alles okay bei dir, [Vorname]?

---

Hey [Vorname],

ich habe eine Weile nichts von dir gehört — und das ist der einzige Grund, warum ich schreibe.

Keine Verkaufs-E-Mail. Keine Checkliste. Nur eine ehrliche Frage:

**Was hat dich aufgehalten?**

Ich frage das, weil ich weiß, dass "zu beschäftigt" oder "hab's vergessen" oft bedeutet: Es ist noch nicht klar, wo genau der Einstieg ist.

Falls das der Fall ist — schreib mir einfach zurück. Ein Satz reicht:
*"Daniel, ich stecke bei [X] fest."*

Ich antworte persönlich und helfe dir weiter.

Kein Druck. Ich bin hier.

Daniel

---

## E-Mail 2 — Konkreter Mehrwert (Tag 3)

**Betreff:** Das ist der einfachste KI-Start, den ich kenne

---

Hey [Vorname],

ich möchte dir heute etwas geben, das du sofort nutzen kannst — ohne Community, ohne Setup, ohne Vorkenntnisse.

**Der einfachste KI-Start:**

Öffne ChatGPT (kostenlos, keine App nötig) und kopiere diesen Prompt:

---
*"Du bist mein persönlicher Assistent. Ich [beschreibe deine Situation/Beruf/Ziel]. Mein größtes Problem gerade ist [Problem]. Gib mir 3 konkrete Schritte, die ich diese Woche angehen kann."*

---

Das war's. Kein Setup, keine Technik, keine Vorbereitung.

Ich habe diesen Prompt hunderten von Leuten gegeben. Die meisten sagen danach: "Okay, jetzt verstehe ich, wofür das gut ist."

Probier's aus und schreib mir, was dabei rausgekommen ist.

Daniel

P.S. Falls du magst, teile das Ergebnis in der Community — andere Mitglieder kommentieren gerne.

---

## E-Mail 3 — Letzte Chance + Abmelde-Option (Tag 7)

**Betreff:** Soll ich dich aus der Liste löschen?

---

Hey [Vorname],

direkte Frage: Soll ich dich von dieser Liste abmelden?

Ich frage das nicht als Drohung — ich frage ehrlich.

Wenn KI-Automatisierung gerade nicht das ist, womit du dich beschäftigen willst, dann ist es okay. Ich schicke keine E-Mails an Leute, die das nicht wollen.

Wenn du aber doch dabei bleiben und endlich anfangen willst — jetzt ist ein guter Zeitpunkt:

**Was du heute tun kannst:**
→ [Link zur Community] — schreibe einen einzigen Post: "Ich bin dabei. Mein Ziel ist [X]."

Das ist der erste Schritt. Alles andere ergibt sich.

Falls du keine weiteren E-Mails möchtest:
→ [Abmelde-Link] — kein Problem, kein Groll.

Danke für die Zeit,
Daniel

---

**Technische Einstellungen in GHL:**
- Trigger: "Last Email Open > 14 Days" oder "Community Visit = 0 in last 14 days"
- Tag nach Sequenz: `nurture-abgeschlossen`
- Bei Öffnung/Klick in E-Mail 1 oder 2: Sequenz stoppen, zurück in aktive Pflege
- Bei Abmeldung: Tag `abgemeldet` setzen, aus zukünftigen Sequenzen ausschließen
