---
id: concept:asymmetric-encryption
type: concept
title: "Grundsatz 2: Schreiben ohne Lesen"
description: "Verschlüsseln braucht kein Geheimnis, Lesen braucht den privaten Schlüssel. Der öffentliche Schlüssel darf nicht untergeschoben werden."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:encrypted-at-rest
  - predicate: uses
    target: concept:trust-anchors
  - predicate: decided_in
    target: decision:local-vs-service
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: age-pq
    resource: https://age-encryption.org/pq-warning
    title: Age and Post-Quantum Cryptography
---

# Grundsatz 2: Schreiben ohne Lesen

## Worum es geht

Geschützte Werte werden (nach [Grundsatz 1](encrypted-at-rest.md)) **asymmetrisch** verschlüsselt: Zum Verschlüsseln genügt ein öffentlicher Schlüssel, zum Lesen braucht es den privaten. Wer neue Werte einträgt, muss damit kein Geheimnis besitzen. Der private Schlüssel bleibt dort, wo er nur nach Freigabe durch einen Menschen benutzt wird (siehe [Grundsatz 5](human-proof.md)).

## Warum

Schreiben und Lesen sind verschiedene Rechte. Ein Agent, der einen neuen Wert eintragen soll, braucht den privaten Schlüssel nicht, und ein Skript, das Werte nur ablegt, soll nichts entschlüsseln können. Mit einem symmetrischen Schlüssel müsste jeder, der schreibt, auch lesen können.

## Entscheidungen, die du triffst

Der öffentliche Schlüssel ist kein Geheimnis, aber seine **Herkunft** ist sicherheitsrelevant. Wer ihn austauschen kann, bestimmt, für wen neue Werte verschlüsselt werden. Zwei Wege:

- **Datei im Repository.** Einfach und nachvollziehbar, die Änderung steht im Verlauf. Kostet: Wer die Datei ändern kann, schiebt unbemerkt einen eigenen Schlüssel unter, wenn niemand den Stand prüft (siehe [Grundsatz 6](trust-anchors.md)).
- **Vertrauenswürdige Quelle, die ihn aus dem privaten Schlüssel ableitet.** Der öffentliche Schlüssel wird beim Schreiben aus dem privaten abgeleitet, den nur der Mensch freigibt. Kostet: Zum Schreiben ist die Quelle nötig, also je nach Aufbau auch die Freigabe des Menschen.

Wo die verschlüsselten Werte liegen, ist eine eigene Entscheidung: [Lokal verschlüsselt oder externer Dienst](../decisions/local-vs-service.md).

Beispiele für Werkzeuge mit diesem Modell sind age und SOPS. Der Grundsatz lässt sich auch mit anderen Mitteln einhalten.

## Grenzen

- Ein untergeschobener öffentlicher Schlüssel erlaubt dem Angreifer, **alle neuen Werte** zu lesen, die danach geschrieben werden. Bereits vorhandene Werte bleiben gesichert, solange sie nicht mit dem untergeschobenen Schlüssel neu verschlüsselt werden, etwa beim Bearbeiten oder Rotieren.
- Der öffentliche Schlüssel erlaubt Ersetzen und Hinzufügen, nicht Lesen. Das ist gewollt, aber ein Ersetzen kann Werte unbrauchbar machen.
- Verschlüsselt mit klassischen Schlüsseln und im Repository abgelegt, ist ein Chiffrat dem Risiko „jetzt sammeln, später entschlüsseln“ ausgesetzt. Hybride Post-Quanten-Empfänger sind eine Option mit Kosten (siehe [Getrennte Dateien oder Verschlüsselung je Wert](../decisions/files-vs-per-value.md)).
- Der Grundsatz sagt nichts darüber, wie der private Schlüssel selbst aufbewahrt wird. Das behandeln [Grundsatz 4](guard-process.md) und [Grundsatz 5](human-proof.md).

Weiter: [Grundsatz 3: Zwei Schutzstufen](protection-levels.md).
