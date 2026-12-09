---
id: concept:delete-model-traces
type: concept
title: "Mitschriften der Modellaufrufe löschen"
description: "Spuren eines Modelllaufs sind Klartext-Kopien des Chats; sie werden nach dem Lauf gelöscht oder gar nicht erst geschrieben."
tags: [logs, traces, löschen]
relations:
  - predicate: uses
    target: concept:key-per-request
  - predicate: uses
    target: concept:per-user-keys
  - predicate: decided_in
    target: decision:operator-access
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: otel-genai
    resource: https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md
    title: GenAI client inference spans (semantic-conventions-genai)
  - id: otel-genai-exc
    resource: https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-exceptions.md
    title: GenAI exceptions (semantic-conventions-genai)
  - id: otel-py-openai
    resource: https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation-genai/openai.html
    title: OpenTelemetry Python, OpenAI Instrumentation
  - id: langfuse-mask
    resource: https://langfuse.com/docs/observability/features/masking
    title: Langfuse, Masking
  - id: langfuse-retention
    resource: https://langfuse.com/docs/administration/data-retention
    title: Langfuse, Data Retention
  - id: langsmith-hide
    resource: https://docs.langchain.com/langsmith/mask-inputs-outputs
    title: LangSmith, Prevent logging of sensitive data in traces
  - id: phoenix-mask
    resource: https://arize.com/docs/phoenix/tracing/how-to-tracing/advanced/masking-span-attributes
    title: Arize Phoenix, Masking span attributes
  - id: helicone-omit
    resource: https://docs.helicone.ai/features/advanced-usage/omit-logs
    title: Helicone, Omit logs
  - id: litellm-logging
    resource: https://docs.litellm.ai/docs/proxy/logging
    title: LiteLLM Proxy, Logging
  - id: aisdk-telemetry
    resource: https://ai-sdk.dev/docs/ai-sdk-core/telemetry
    title: AI SDK Core, Telemetry
  - id: owasp-logging
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
    title: OWASP Logging Cheat Sheet
  - id: pg-continuous-archiving
    resource: https://www.postgresql.org/docs/current/continuous-archiving.html
    title: PostgreSQL, Continuous Archiving and Point-in-Time Recovery (PITR)
  - id: pg-vacuum
    resource: https://www.postgresql.org/docs/current/routine-vacuuming.html
    title: PostgreSQL, Routine Vacuuming
---

# Mitschriften der Modellaufrufe löschen

## Worum es geht

Wenn der KI-Dienst ein Modell aufruft, schreibt er gern mit: die Anfrage, die Antwort, die Argumente und Ergebnisse von Werkzeugen, Zwischenergebnisse, Fehlertexte, ein Ereignisprotokoll und einen Puffer für den Antwortstrom. Zusammen heißen sie hier [Mitschriften](../glossary/model-trace.md) (englisch „traces“). Sie helfen bei der Fehlersuche. Aber sie sind Kopien des Chats in Klartext. Ein Tresor, der den Chat in der Tabelle verschlüsselt und die Kopie daneben liegen lässt, schützt nichts.

## Wie es funktioniert

- **Verschlüsseln der Mitschriften reicht nur mit dem richtigen Schlüssel.** Schützt sie ein anderer Schlüssel als der Nutzerschlüssel, öffnet ihn der Betreiber, nicht der Nutzer. Für ein Konto mit [Tresor](../glossary/vault.md) wäre das ein Leseweg am [Nutzerschlüssel](../glossary/user-key.md) vorbei. Die einfachste Lösung ist deshalb nicht Umschlüsseln, sondern Löschen.
- **Anfrage gar nicht erst schreiben.** Steht die Angabe auf „löschen“, wird die Anfrage nicht in die Datenbank geschrieben.
- **Löschen nach dem Ende des ganzen Laufs samt Folgeläufen.** Ein Lauf ruft Folgeläufe auf (siehe [Lauf](../glossary/run.md)). Gelöscht wird, wenn der Lauf mit allen Folgeläufen fertig ist und der Antworttext in den Chat übernommen wurde. Angehaltene Läufe behalten ihre Einträge bis zum Ende oder Ablauf.
- **Aufräumer für verwaiste Läufe.** Stürzt der Dienst mitten in einem Lauf ab, meldet nie jemand das Ende, und die Einträge blieben lesbar liegen. Ein Aufräumer löscht solche Läufe samt Folgeläufen nach einer Frist; sie liegt deutlich über der Lauf-Frist (Regel, keine Zahl).
- **Lesbare Nebenspalten leeren.** Spalten neben den eigentlichen Daten, die Inhalte spiegeln (Vorschauen, Zwischenergebnisse, Protokolle), werden geleert statt verschlüsselt.
- **Puffer für gestreamte Antworten kürzen.** Der flüchtige Puffer wird kurz nach dem Ende des [Laufs](../glossary/run.md) gelöscht, statt noch lange lesbar zu liegen. Wo etwas bleiben muss, wird es als benannte Ausnahme mit Frist geführt.
- **Zwei Schalter.** Eine Einstellung des KI-Dienstes legt die Vorgabe fest (empfohlen: löschen, in allen Umgebungen). Eine Angabe je Aufruf übersteuert sie in beide Richtungen; sie kommt nur von der Anwendung, nie vom Browser, und gilt auch für Kindläufe.
- **Tresor löscht immer.** Ein Tresor-Konto schickt stets „löschen“. Ein Merker „behalten“ wirkt dort nicht, sonst könnte der Betreiber Chats über Mitschriften lesen. In anderen Konten setzt den Merker je Konto nur eine Freigabe mit Protokoll, und er läuft nach einer Frist ab. Der KI-Dienst erzwingt „löschen“ selbst, sobald an einem Lauf ein Tresor-Fach hängt, auch wenn der Aufruf „behalten“ sagt. Ein Testkonto in einer lokalen Entwicklungsumgebung darf dagegen „behalten“ wählen.
- **Was bleibt:** Kosten, Schritte, Dauer. Nur Inhalte verschwinden.

Verwandt: Logs sollen generell keine Personendaten enthalten, auch nicht pseudonymisiert. OWASP zählt Passwörter, Zugriffstoken, Schlüssel, Zahlungsdaten, sensible Personendaten und Zugangsdaten in Adressen zu dem, was in der Regel nicht direkt ins Log gehört, sondern entfernt, maskiert, gehasht oder verschlüsselt werden sollte.[^owasp-logging]

## Was Beobachtungswerkzeuge standardmäßig tun

Wer ein Werkzeug für Beobachtung oder Tracing von Modellaufrufen einsetzt, muss die Erfassung des Inhalts ausdrücklich prüfen. Die Standardwerte unterscheiden sich:

| Werkzeug | Inhalt standardmäßig | Schalter |
|---|---|---|
| OpenTelemetry (GenAI-Konventionen, Status „Development“) | Opt-in; die Spezifikation warnt, die Nachrichten enthielten wahrscheinlich Personendaten[^otel-genai] | Umgebungsvariable in der Python-OpenAI-Instrumentierung, ältere Fassungen mit Wert „true“[^otel-py-openai] |
| Arize Phoenix / OpenInference | erfasst (beide Standardwerte „False“) | Variablen oder Konfiguration zum Verbergen von Ein- und Ausgaben[^phoenix-mask] |
| Vercel AI SDK | zeichnet Ein- und Ausgaben standardmäßig auf | Optionen zum Abschalten je Aufruf; Dauer-Metriken laufen weiter[^aisdk-telemetry] |
| LiteLLM-Proxy | Nachrichten und Antworten gehen an die Logging-Ziele, bis sie abgeschaltet werden | Schalter `turn_off_message_logging`; Kosten und andere Metadaten bleiben[^litellm-logging] |
| LangSmith | Standardwert nennt die Seite nicht; die Beispiele deuten an, dass ohne Einstellung erfasst wird (eigene Deutung, nicht belegt)[^langsmith-hide] | Variablen zum Verbergen von Ein- und Ausgaben; Metadaten werden weiter gesendet |
| Langfuse | Seite nennt keinen Schalter „Inhalt nicht erfassen“; Maskierung per Funktion[^langfuse-mask] | Aufbewahrung je Projekt einstellbar, mindestens 3 Tage; ohne Einstellung wird nichts automatisch gelöscht[^langfuse-retention] |
| Helicone | Ein Header lässt Anfrage und Antwort ungespeichert, sendet sie aber trotzdem; nur ein besonderer Schalter im asynchronen Python-Logger verhindert die Übertragung[^helicone-omit] | Header zum Auslassen |

Daraus folgt eine Faustregel (eine Ableitung, die keine der Quellen ausdrücklich nennt): Wer Personendaten an ein Modell schickt, schaltet die Inhaltserfassung in jedem Werkzeug ausdrücklich ab oder maskiert sie. Fehlertexte bleiben ein eigener Weg: Die OpenTelemetry-Konventionen warnen, dass die Fehlermeldung sensible Informationen enthalten kann,[^otel-genai-exc] und ein Schalter im Werkzeug schützt nicht, wenn der Anwendungscode die Ausnahme selbst loggt (Ableitung, nicht belegt).

## Was es nicht leistet

- **Fehlersuche wird schwerer.** Was genau ans Modell ging, lässt sich im Betrieb nicht mehr nachlesen. Wer Details eines Laufs nachlesen muss, nutzt ein Testkonto mit „behalten“ in einer lokalen Entwicklungsumgebung. Ansichten, die die Spalten nach dem Lauf brauchen, müssen vorher geprüft werden.
- **Das Modell hat die Daten gesehen.** Das Löschen betrifft die eigenen Spuren, nicht Aufbewahrung beim Anbieter des Modells. Die Fristen dort sind Sache des Vertrags; sie sind hier nicht belegt, siehe [Grenzen je Schutzstufe](../reference/limits.md).
- **Der Lauf selbst bleibt ein Lesefenster:** Während er läuft, liegt der Klartext im Speicher, siehe [Lesefenster](../glossary/read-window.md).
- **Sicherungen,** die vor dem Löschen entstanden sind, enthalten noch Mitschriften, siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md). Das gilt auch bei Datenbanken mit Write-Ahead-Log und Punkt-in-Zeit-Wiederherstellung, etwa PostgreSQL: Dort liegt das Write-Ahead-Log (WAL), aus dem sich jeder Stand zwischen zwei Sicherungen nachspielen lässt,[^pg-continuous-archiving] und gelöschte Zeilen bleiben als tote Zeilen liegen, bis die Datenbank sie aufräumt.[^pg-vacuum] Die Spur verschwindet dort erst mit dem Ablauf der Sicherungen (WAL und PITR). Dass das Löschen die Mitschriften auch aus diesen Stellen entfernt, darf man nicht zusagen.

## Stand

**Empfohlen:**

- Löschen statt Aufbewahren oder Umschlüsseln; Einstellung des Dienstes plus Angabe je Aufruf; Tresor-Konten schicken immer „löschen“, der KI-Dienst erzwingt es bei einem Tresor-Fach.
- Anfrage wird bei „löschen“ nicht geschrieben; Nebenspalten werden geleert; Löschen nach dem Ende des Laufs samt Folgeläufen; ein Aufräumer löscht verwaiste Läufe samt Folgeläufen nach einer Frist.
- Die Alternativen waren: nur Tresor-Konten löschen und andere unter dem Nutzerschlüssel behalten, oder behalten und umschlüsseln. Empfohlen ist die Kombination aus Einstellung des Dienstes und Angabe je Aufruf.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Protokolle, Spuren und Fehlerberichte“ und „Zwischenspeicher und Puffer“.

**Ungeprüft oder offen:**

- Ob Ansichten (etwa die Übersicht über Läufe und Folgeläufe) die Spalten nach dem Lauf brauchen, ist vor dem Einsatz zu prüfen.
- Ob sich der Inhalt des Ereignisprotokolls leeren lässt, hängt vom eingesetzten Lauf-Motor ab und ist je System zu prüfen.
- Der Puffer für gestreamte Antworten wird kurz nach dem Lauf gelöscht; Ausnahmen und ihre Fristen legt jedes System selbst fest und benennt sie.
- Welche Bibliotheken Prompts in Fehlertexte schreiben, ist nicht belegt; die Tabelle zeigt Standardwerte nach den verlinkten Seiten und kann veralten (die Konventionen von OpenTelemetry sind im Status „Development“ und in ein eigenes Repository umgezogen).
- Aufbewahrungsdauer bei Modellanbietern: nicht Teil dieses Knotens.

Weiter mit der [Prüfliste: jeden Leser gegen den Schlüssel prüfen](../reference/key-reach-checklist.md).

[^otel-genai]: GenAI client inference spans (semantic-conventions-genai), https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md
[^otel-genai-exc]: GenAI exceptions (semantic-conventions-genai), https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-exceptions.md
[^otel-py-openai]: OpenTelemetry Python, OpenAI Instrumentation, https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation-genai/openai.html
[^langfuse-mask]: Langfuse, Masking, https://langfuse.com/docs/observability/features/masking
[^langfuse-retention]: Langfuse, Data Retention, https://langfuse.com/docs/administration/data-retention
[^langsmith-hide]: LangSmith, Prevent logging of sensitive data in traces, https://docs.langchain.com/langsmith/mask-inputs-outputs
[^phoenix-mask]: Arize Phoenix, Masking span attributes, https://arize.com/docs/phoenix/tracing/how-to-tracing/advanced/masking-span-attributes
[^helicone-omit]: Helicone, Omit logs, https://docs.helicone.ai/features/advanced-usage/omit-logs
[^litellm-logging]: LiteLLM Proxy, Logging, https://docs.litellm.ai/docs/proxy/logging
[^aisdk-telemetry]: AI SDK Core, Telemetry, https://ai-sdk.dev/docs/ai-sdk-core/telemetry
[^owasp-logging]: OWASP Logging Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
