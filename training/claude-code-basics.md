# Claude Code Basics

**Was ist Claude Code — und wie nutzt RealRise es täglich.**

---

## Was ist Claude Code?

Claude Code ist ein KI-Assistent direkt im Terminal (Kommandozeile). Statt im Browser zu chatten, arbeitest du mit Claude direkt in deiner Entwicklungsumgebung — Claude kann Dateien lesen, schreiben, Code ausführen und Projekte bauen.

**Kurz:** Claude Code = Claude im Terminal, der wirklich Dinge tut statt nur Texte zu schreiben.

---

## Installation

```bash
# Node.js muss installiert sein (nodejs.org)

# Claude Code global installieren
npm install -g @anthropic-ai/claude-code

# Prüfen ob installiert
claude --version

# Ersten Start (einmalige Anmeldung)
claude
```

Beim ersten Start wirst du nach deinem Anthropic-API-Key gefragt. Den erhältst du unter console.anthropic.com.

---

## Die wichtigsten Befehle

### `claude` — Claude Code starten

```bash
# Im Projektordner starten
cd ~/Desktop/mein-projekt
claude

# Claude Code öffnet sich im Terminal
# Jetzt kannst du mit Claude interagieren
# Claude sieht alle Dateien im aktuellen Ordner
```

### `/help` — Hilfe anzeigen

```
/help
```
Zeigt alle verfügbaren Commands und Optionen.

### `/clear` — Kontext zurücksetzen

```
/clear
```
Löscht den bisherigen Gesprächsverlauf — nützlich bei neuer Aufgabe.

### `/plan` — Planungsmodus

```
/plan Baue mir eine Funnel-Page für [Thema]
```
Claude erstellt erst einen Plan, implementiert noch nichts. Du bestätigst, dann wird gebaut.

---

## Custom Commands bei RealRise

Diese Commands sind für das RealRise-Setup eingerichtet:

### `/funnel` — Funnel-Page bauen

```
/funnel
```
Claude fragt nach:
- Hook/Headline
- Subheadline
- Bullet Points (Vorteile)
- CTA-Text und Ziel-URL
- Farbschema

Dann generiert Claude automatisch eine komplette `index.html` Datei — ready to deploy.

**Wann nutzen:** Wenn ein neuer Funnel gebraucht wird (neues Reel, neuer Affiliate, neue Kampagne).

### `/deploy` — Netlify ZIP erstellen

```
/deploy
```
Claude erstellt automatisch ein korrekt aufgebautes ZIP (flat structure, kein Unterordner) ready für Netlify Drag&Drop.

**Wann nutzen:** Direkt nach dem Funnel-Build oder wenn Änderungen deployed werden sollen.

### `/sync` — Git add + commit + push

```
/sync
```
Führt automatisch aus:
```bash
git add .
git commit -m "[auto-beschreibung]"
git push
```

**Wann nutzen:** Nach jeder Änderung an Projektdateien.

### `/setup-repo` — Git Init + GitHub Repo

```
/setup-repo
```
Führt aus:
```bash
git init
git add .
git commit -m "erster commit"
gh repo create <ordnername> --public --source=. --remote=origin --push
```

**Wann nutzen:** Bei jedem neuen Projekt — einmalig.

### `/review` — Code Review

```
/review
```
Claude analysiert den aktuellen Code auf Fehler, Verbesserungen und Sicherheitsprobleme.

---

## Skills — spezialisierte Fähigkeiten

Claude Code kann mit "Skills" erweitert werden. Skills sind vordefinierte Workflows für spezifische Aufgaben.

**Wichtige Skills bei RealRise:**

| Skill | Aktivierung | Wofür |
|-------|-------------|-------|
| `canvas-design` | automatisch bei Design-Aufgaben | UI/Design-Arbeit |
| `frontend-design` | automatisch bei HTML/CSS | Funnel-Design |
| `claude-api` | automatisch bei API-Code | Anthropic SDK |
| `code-review` | über `/review` | Code-Qualität |
| `pdf` | automatisch bei PDFs | PDF-Erstellung |
| `docx` | automatisch bei Word-Dokumenten | Word-Dateien |

Claude wählt den richtigen Skill automatisch — kein manuelles Aktivieren nötig.

---

## Memory-System

Claude Code kann sich Wissen über dein Projekt merken.

**Wie es funktioniert:**
- In `.claude/memory/` Ordner werden Markdown-Dateien gespeichert
- Diese werden automatisch bei jeder Session geladen
- Claude "kennt" damit immer den Projektkontext

**Wichtige Memory-Dateien:**
```
.claude/memory/
├── MEMORY.md          ← Index aller Memory-Dateien
└── project-context.md ← Projektwissen (Stack, Ziele, Konventionen)
```

**Memory selbst erweitern:**
```
Merke dir: Unser Standard-Farbschema ist Dunkelblau (#0a1628) und Gold (#d4af37)
```
Claude legt das automatisch in der Memory-Datei ab.

---

## CLAUDE.md — Projektregeln

Jedes Projekt kann eine `CLAUDE.md` Datei haben. Diese gibt Claude permanente Anweisungen für das Projekt.

**Inhalt (typisch):**
- Git-Workflow
- Welche Skills aktiviert werden sollen
- Projektkontext
- Sicherheitsregeln

Claude liest diese Datei bei jedem Start automatisch.

---

## Typischer Tagesablauf mit Claude Code

```
Morgens:
claude                       # Starten
/plan Heute baue ich [X]     # Planen
                             # Plan bestätigen → Implementierung

Content-Arbeit:
/funnel                      # Neuen Funnel bauen
/deploy                      # Deployen
/sync                        # Zu GitHub pushen

Abends:
/sync                        # Alle Änderungen sichern
```

---

## Häufige Fragen

**Brauche ich Programmierkenntnisse?**
Nein. Du beschreibst in normalem Deutsch, was du willst. Claude übersetzt das in Code.

**Was kostet Claude Code?**
Claude Code benötigt ein Anthropic-Konto mit API-Credits. Typische Kosten: €5–20/Monat je nach Nutzung.

**Kann Claude Code Fehler machen?**
Ja. Immer den Output testen bevor du deployed. Bei Fehlern: im Claude Code Interface beschreiben, was falsch ist → Claude korrigiert.

**Wie viel Zeit spart Claude Code?**
Bei Funnel-Pages: 2–3 Stunden Coding → 20 Minuten mit Claude Code. Bei Dokumenten: ähnliche Einsparung.
