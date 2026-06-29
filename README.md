# claude-code-launcher-minimax-glm

Tier-getrennter Claude-Code-Wrapper für lokale Modelle (minimax + glm) hinter `ollama`,
plus ein Token-Auswerter für abgeschlossene Sessions.

## Skripte

| Skript | Zweck |
|---|---|
| `bin/cc-launcher` | Setzt Tier-Env-Vars (`OPUS`/`SONNET`/`HAIKU`/`SUBAGENT`) und startet `claude` |
| `bin/cc-token-check` | Liest Session-JSONLs und summiert Token-Verbrauch pro Modell |

## Installation

Die Skripte gehören nach `~/.local/bin/`:

```sh
# Repo klonen
git clone <repo-url> claude-code-launcher-minimax-glm
cd claude-code-launcher-minimax-glm

# Skripte nach ~/.local/bin/ verlinken (ausführbar bleiben durch Repo-Dateimodus)
ln -sf "$(pwd)/bin/cc-launcher"     ~/.local/bin/cc
ln -sf "$(pwd)/bin/cc-token-check"  ~/.local/bin/cc-token-check

# PATH prüfen
command -v cc            # → /home/<user>/.local/bin/cc
command -v cc-token-check
```

Falls `~/.local/bin` nicht im `PATH` liegt, in die Shell-Rc aufnehmen, z. B.:

```sh
# bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
# zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

## claude-Binary

`cc-launcher` legt beim ersten Aufruf automatisch einen Symlink
`~/.local/bin/claude` → `<claude-version>` an, sofern dort noch nichts liegt.
Idempotent, überschreibt nichts.

Default-Ziel:

```
~/.local/share/claude/versions/2.1.195
```

Override über Env-Var, falls die Version abweicht:

```sh
CLAUDE_TARGET=/pfad/zu/claude cc --version
```

Ist `CLAUDE_TARGET` nicht auffindbar, gibt `cc-launcher` einen Hinweis aus
und macht weiter — `claude` muss dann anderweitig im `PATH` liegen.

## Verwendung

### `cc` — Claude Code starten

```sh
cc                    # defaults (siehe unten)
cc --resume           # Session fortsetzen
OPUS_MODEL=glm-5.2:cloud cc
```

Defaults:

| Tier | Modell |
|---|---|
| Opus | `glm-5.2:cloud` |
| Sonnet | `minimax-m3:cloud` |
| Haiku | `minimax-m3:cloud` |
| Subagent | `minimax-m3:cloud` |

Zusätzlich gesetzt:

```
ANTHROPIC_BASE_URL=http://127.0.0.1:11434
ANTHROPIC_AUTH_TOKEN=ollama
ANTHROPIC_API_KEY=
CLAUDE_CODE_ATTRIBUTION_HEADER=0
```

### `cc-token-check` — Token-Verbrauch auswerten

```sh
# Innerhalb einer laufenden Claude-Code-Session (liest CLAUDE_CODE_SESSION_ID)
cc-token-check

# Bestimmte Session
cc-token-check <session-uuid>

# Alle bekannten Sessions aggregieren
cc-token-check --all
```

Ausgabe: Tabelle mit `Input` / `Output` und prozentualem Anteil pro Modell,
darunter der Anteil von `glm-5.2` an `(minimax + glm)` als Drift-Check.

## Voraussetzungen

- `bash`
- `python3` (für `cc-token-check`)
- laufendes `ollama` auf `127.0.0.1:11434` mit den Modellen
  `glm-5.2:cloud` und `minimax-m3:cloud`
