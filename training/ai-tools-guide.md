# KI-Tools Guide — Die 6 Kern-Tools von RealRise

**Was jedes Tool kann — und wie wir es konkret einsetzen.**

---

## Tool 1 — ChatGPT (OpenAI)

**Was es ist:**
Der bekannteste KI-Assistent. Texte schreiben, Ideen generieren, Fragen beantworten, Code erstellen — alles in natürlicher Sprache.

**Stärken:**
- Sehr vielseitig
- Kennt fast jedes Thema
- Gut für Brainstorming und schnelle Entwürfe
- GPT-4o (aktuelles Modell) ist stark in Bildern + Text

**Schwächen:**
- Manchmal zu generisch bei kreativen Texten
- Halluziniert manchmal (erfindet Fakten) — immer prüfen
- Kontext-Fenster begrenzt bei längeren Projekten

**Wie wir es bei RealRise nutzen:**
- Reel-Skripte schreiben (Hook-Ideen generieren)
- Caption-Entwürfe erstellen
- Antworten auf häufige Fragen formulieren
- E-Mail-Texte verfassen
- Ideen für neue Inhalte brainstormen

**Kosten:** Kostenloser Plan verfügbar; ChatGPT Plus: $20/Monat

**Einstieg:** chatgpt.com → Account erstellen → sofort loslegen

---

## Tool 2 — Claude (Anthropic)

**Was es ist:**
Ein KI-Assistent von Anthropic — bekannt für besonders präzise, lange und strukturierte Outputs. Ideal für komplexe Aufgaben.

**Stärken:**
- Besser als ChatGPT bei langen Texten und Strukturierung
- Sehr gut für Code und technische Aufgaben
- Versteht Kontext besser bei komplexen Prompts
- Claude Code (CLI) = unser Haupt-Entwicklungstool

**Wie wir es bei RealRise nutzen:**
- Funnel-Pages mit Claude Code bauen (`/funnel` Command)
- Komplexe Prompts für Automationen entwickeln
- Lange Dokumente zusammenfassen oder strukturieren
- Code für Netlify-Seiten schreiben
- Dieses gesamte Agency OS wurde mit Claude gebaut

**Kosten:** Kostenloser Plan; Claude Pro: $20/Monat; Claude Code: separates Tool

**Einstieg:** claude.ai → Account erstellen

---

## Tool 3 — Heygen

**Was es ist:**
KI-Video-Tool, das realistische Avatar-Videos erstellt. Du schreibst ein Skript → ein KI-Avatar spricht es auf Video.

**Stärken:**
- Professionelle Videos ohne Kamera und Mikrofon
- Mehrsprachig — auch Deutsch mit gutem Akzent
- Konsistentes Aussehen (kein "bad hair day")
- Schnell: 5-Minuten-Video in 2–5 Minuten generiert

**Schwächen:**
- Klingt manchmal etwas "maschinell" — eigenes Selfie-Video wirkt authentischer
- Nicht kostenlos (begrenzte Credits im Free Plan)
- Lippen-Sync manchmal minimal verzögert

**Wie wir es bei RealRise nutzen:**
- Reels und Erklärvideos mit dem RealRise-Avatar produzieren
- Mehrere Videos gleichzeitig generieren (Batch-Produktion)
- Videos für Affiliates erstellen mit angepasstem Skript
- Produkt-Demos und Tutorial-Videos ohne Aufwand

**Kosten:** Kostenloser Plan (limitiert); Starter: ~$24/Mo; Creator: ~$48/Mo

**Einstieg:** heygen.com → Account → Avatar-Template wählen → Skript eingeben

---

## Tool 4 — ManyChat

**Was es ist:**
Automation-Tool für Instagram (und Facebook) DMs. Wenn jemand ein Keyword kommentiert, sendet ManyChat automatisch eine DM.

**Stärken:**
- Vollständige Automation: Kommentar → DM → Funnel-Link → Lead in GHL
- Einfaches Flow-Builder-Interface (visuell, kein Code)
- Instagram-offiziell (kein Risiko für Account-Sperrung)
- Analytics: wie viele DMs, Klickraten, Konversionen

**Wie wir es bei RealRise nutzen:**
- Keyword "KI" in Kommentaren → automatische DM mit Funnel-Link
- Story-Mention-Automation → DM an Leute, die uns in Stories markieren
- Tracking mit `?source=`-Parameter für Affiliate-Attribution

**Kosten:** Kostenloser Plan (stark limitiert); Pro: ~$15/Mo (für Instagram-DMs nötig)

**Einstieg:** manychat.com → Mit Instagram verbinden → ersten Flow erstellen

---

## Tool 5 — GoHighLevel (GHL)

**Was es ist:**
All-in-one CRM, E-Mail-Marketing, Community, Funnel-Builder und Automation-Plattform. Das Herzstück des RealRise-Backends.

**Stärken:**
- Alles an einem Ort: Kontakte, E-Mails, Community, Automationen
- White-Label-fähig (eigene Branding-Möglichkeiten)
- Starke Automation: wenn X passiert, dann Y
- Community-Feature für Membership-Modelle

**Wie wir es bei RealRise nutzen:**
- Community hosten (RealRise-Mitglieder Community)
- Leads verwalten (jeder neue Lead kommt mit Source-Tag)
- E-Mail-Sequenzen (Welcome, Nurture, Upsell)
- Pipelines: Wo steht jeder Lead im Prozess?
- Affiliate-Tracking: welcher Source-Parameter hat welchen Lead gebracht?

**Kosten:** ~$97/Monat (Starter) — für Agenturen mit vielen Subaccounts mehr

**Einstieg:** gohighlevel.com (14-Tage-Trial verfügbar)

---

## Tool 6 — Apify

**Was es ist:**
Web-Scraping und Daten-Automatisierungs-Plattform. Wir nutzen es hauptsächlich für Instagram-Recherche.

**Stärken:**
- Scrapet Instagram-Daten ohne Account-Risiko
- Findet trendige Posts in einer Nische
- Analysiert was bei anderen Accounts gut performt
- Automatisierbar und skalierbar

**Wie wir es bei RealRise nutzen:**
- Top-Posts in der KI/Business-Nische analysieren
- Welche Hooks performen gerade besonders gut?
- Wachstums-Trends erkennen (welche Accounts wachsen schnell?)
- Hashtag-Recherche und Konkurrenz-Analyse

**Kosten:** Kostenloser Plan (für kleine Nutzung ausreichend); Pay-per-use

**Einstieg:** apify.com → Account → "Instagram Scraper" Actor suchen

---

## Tool-Stack Übersicht

```
Content erstellen:     ChatGPT / Claude → Heygen (Video)
Content verbreiten:    Instagram → ManyChat (Automation)
Leads verwalten:       GHL (CRM + Community + E-Mails)
Webseiten deployen:    Claude Code → Netlify
Recherche/Analyse:     Apify (Instagram-Daten)
```

**Empfohlene Reihenfolge für Einsteiger:**
1. ChatGPT (sofort kostenlos, größter Quick-Win)
2. ManyChat (wenn Instagram-Kanal vorhanden)
3. GHL (wenn erste Leads da sind)
4. Heygen (für skalierten Video-Content)
5. Apify (für fortgeschrittene Analyse)
