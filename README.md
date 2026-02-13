# Agent Skills

Dieses Repository ist eine Sammlung von **Skills**: lokale, agentenlesbare Anleitungen, die du in Prompts referenzieren kannst (z.B. als `$skill-name`), damit ein Agent konsistent nach einem bewährten Workflow arbeitet.

## Repository-Layout

- `skills/<skill-name>/SKILL.md` – eigentlicher Skill-Inhalt (Markdown), optional mit YAML-Frontmatter (`name`, `description`).
- `skills/<skill-name>/agents/` – optionale Metadaten für bestimmte Agent-Umgebungen (z.B. `openai.yaml`).

## Verwendung

1. Stelle sicher, dass der Skill-Ordner in deinem Agent-Setup verfügbar ist (z.B. per Kopieren oder Symlink in dein Skills-Verzeichnis).
2. Referenziere den Skill im Prompt, z.B.:

```txt
Nutze $agents-md-bootstrapper, um dieses Repo zu analysieren und passende Skills in AGENTS.md zu importieren.
```

## Enthaltene Skills

| Skill | Beschreibung | Pfad |
| --- | --- | --- |
| `agents-md-bootstrapper` | Analysiert ein Code-Repo, findet passende Skills auf skills.sh, holt Bestätigung ein und importiert vollständige SKILL.md-Inhalte in AGENTS.md (optional auch CLAUDE.md/GEMINI.md-Stubs). | `skills/agents-md-bootstrapper` |

## Skill hinzufügen

Neue Skills liegen unter `skills/<skill-name>/` und sollten mindestens eine `SKILL.md` enthalten:

- Kurzer, eindeutiger Name (kebab-case).
- Prägnante `description` (1 Satz).
- Klare Schritte/Kommandos im Skill-Text, damit der Agent reproduzierbar handeln kann.
- Optional: `agents/openai.yaml` (oder andere UI-/Tool-Metadaten), wenn deine Umgebung das nutzt.
