# Knowledge Bundles

Wissenspakete im [Open Knowledge Format v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md): Markdown mit YAML-Frontmatter, ein `index.md` je Ordner, Begriffe, Konzepte und Entscheidungen als verlinkte Knoten. Lesbar für Menschen und für KI-Agenten.

Die Bundles sind Vorschläge mit sicheren Lücken, kein fertiges Wissen: Sie erklären Abläufe und Entscheidungen und führen dich zu deiner eigenen Wahl. Wie sie gemeint sind, steht in der [Haltung](llm-system-bundle/approach.md); jedes Bundle trägt sie als `approach.md`.

| Bundle | Worum es geht | Einstieg |
|---|---|---|
| [`llm-system-bundle`](llm-system-bundle/) | Architektur-Leitfaden für den Bau eines eigenen LLM-, Agenten- und Chatbot-Systems, mit geführter Umsetzung, Konzepten, Entscheidungen und Glossar. | [README](llm-system-bundle/README.md) |
| [`agent-safe-secrets-bundle`](agent-safe-secrets-bundle/) | Secrets in Repositories, in denen Coding-Agents arbeiten: verschlüsselt ablegen, nur im Wächter entschlüsseln, die Passphrase gibt nur ein Mensch ein. | [README](agent-safe-secrets-bundle/README.md) |
| [`ai-chat-encryption-bundle`](ai-chat-encryption-bundle/) | Referenzentwurf für KI-Chat-Anwendungen, deren Modell auf dem Server rechnet: gespeicherte Chats mit Schlüsseln je Nutzer verschlüsseln, Schutzstufen, Entscheidungen mit Optionen und Kosten, Grenzen. Nicht erprobt, kein Sicherheitsversprechen. | [README](ai-chat-encryption-bundle/README.md) |

Jedes Bundle hat eine eigene Version (`manifest.yaml`) und eine eigene Änderungshistorie (`log.md`). Die Bundles sind auf Deutsch.

## Prüfen

Jedes Bundle bringt eine eigene Integritätsprüfung mit:

```bash
cd agent-safe-secrets-bundle
deno run --allow-read scripts/check_bundle.ts
```

Die Prüfung B9 des LLM-Bundles (`generated.at` gegen die Versionsgeschichte) braucht eine Git-Historie, in der jede Änderung einzeln steht; dieses Repo trägt einen Commit je Version, deshalb läuft sie hier nicht mit.

## Lizenz

[CC0 1.0](LICENSE): frei verwendbar, auch kommerziell, ohne Namensnennung.

## Mitwirken

Die Bundles werden an anderer Stelle gepflegt und hier als fertiger Stand veröffentlicht. Hinweise und Fehler gern als Issue.
