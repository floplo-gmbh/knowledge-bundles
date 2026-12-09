---
id: decision:e2e-vs-server-ai
type: decision
title: "Echtes Ende-zu-Ende oder KI auf dem Server?"
description: "Wie man mit dem Umstand umgeht, dass das Modell den Klartext braucht: Modell im Browser, vertrauliche Rechenumgebung, Schlüssel nur während der Anfrage oder Schlüssel beim Betreiber."
tags: [entscheidung, ende-zu-ende]
relations:
  - predicate: constrains
    target: concept:key-per-request
  - predicate: constrains
    target: concept:threat-model
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: proton-lumo
    resource: https://proton.me/blog/lumo-security-model
    title: Proton, Lumo security model
  - id: brave-leo
    resource: https://brave.com/blog/browser-ai-e2ee/
    title: Brave, Leo adds End-to-end Encryption, Oblivious HTTP, and Verifiable Confidential Computing
  - id: venice-tee
    resource: https://docs.venice.ai/guides/features/tee-e2ee-models
    title: Venice, TEE and E2EE models
  - id: nvidia-cc
    resource: https://docs.nvidia.com/confidential-computing/release-notes/r595-trd1.md
    title: NVIDIA Trusted Computing Solutions, Release Notes r595 TRD1
  - id: trailofbits-whatsapp
    resource: https://blog.trailofbits.com/2026/04/07/what-we-learned-about-tee-security-from-auditing-whatsapps-private-inference/
    title: Trail of Bits, What we learned about TEE security from auditing WhatsApp's Private Inference
  - id: csa-confidential-ai
    resource: https://labs.cloudsecurityalliance.org/research/csa-research-note-confidential-ai-inference-tee-limits-20261/
    title: Cloud Security Alliance, Confidential AI Under Pressure
  - id: apple-pcc
    resource: https://security.apple.com/blog/private-cloud-compute/
    title: Apple Security Research, Private Cloud Compute
  - id: teefail
    resource: https://thehackernews.com/2025/10/new-teefail-side-channel-attack.html
    title: The Hacker News, New TEE.Fail side-channel attack
  - id: code-verify
    resource: https://engineering.fb.com/2022/03/10/security/code-verify/
    title: Meta Engineering, Code Verify
---

# Echtes Ende-zu-Ende oder KI auf dem Server?

## Kontext

Bei einem Chat zwischen zwei Menschen heißt [Ende-zu-Ende-Verschlüsselung](../glossary/e2e.md): Nur die Geräte der beiden kennen den Schlüssel, der Server speichert und leitet nur Unlesbares weiter. Bei einem KI-Chat ist einer der beiden Enden ein Sprachmodell. Läuft es auf dem Server, muss der Server den Klartext sehen, sonst kann das Modell nicht antworten.

Diese Entscheidung legt fest, was der Entwurf daraus macht und was es den Nutzern darüber sagt. In einer Chat-Anwendung mit [Figuren](../glossary/figure.md) entsteht jede Antwort in einem [Lauf](../glossary/run.md). Sie prägt das [Bedrohungsbild](../concepts/threat-model.md) und das Konzept [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).

## Optionen

1. **Modell im Browser oder auf dem Gerät des Nutzers.** Der Klartext verlässt das Gerät nie.
   - **Vorteile:** echtes Ende-zu-Ende, auch gegen den Betreiber und den Modellanbieter.
   - **Nachteile:** Das Modell ist auf das beschränkt, was das Gerät rechnen kann; Bildgenerierung, Gedächtnis und Hintergrundarbeit müssten aufs Gerät wandern (eigene Einschätzung, nicht belegt).
   - **Kostet an Funktion:** Modellqualität und fast alle Funktionen, die der Server für die Figuren erledigt.
2. **Vertrauliche Rechenumgebung auf dem Server.** Eine Hardware-Umgebung verschlüsselt den Arbeitsspeicher und belegt per Fernnachweis (Attestation), welcher Code läuft. Der Betreiber des Rechenzentrums sieht den Klartext nicht.
   - **Vorteile:** Der Klartext ist auch während der Verarbeitung abgeschirmt; die Funktionen auf dem Server bleiben.
   - **Nachteile:** nur auf Rechenzentrums-Grafikkarten und bei wenigen Anbietern; Schutz gegen Fehler in Software und Betrieb nur so gut wie die Prüfung; physische Angriffe auf den Speicherbus sind laut Herstellern nicht abgedeckt (Pressebericht, siehe unten).
   - **Kostet an Funktion:** Anbieterwahl und ein eigener Betriebs- und Prüfaufwand (eigene Einschätzung).
3. **Schlüssel nur während der Anfrage ([Tresor](../glossary/vault.md)).** Der Schlüssel liegt nur beim Nutzer; ein daraus abgeleiteter [Anfrage-Schlüssel](../glossary/request-key.md) kommt mit jeder Anfrage zum Server und wird danach vergessen. Der Server sieht den Klartext, solange er die Anfrage und den Lauf bearbeitet.
   - **Vorteile:** Gespeicherter Bestand soll auch für den Betreiber unlesbar sein, solange niemand während eines Laufs den [Rückruf-Umschlag](../glossary/callback-envelope.md) entpackt, auch nicht einen noch geltenden aus einem früheren Lauf, und die Anwendung nicht geändert ist (mit Grenzen, siehe [Grenzen je Schutzstufe](../reference/limits.md)); die Funktionen, die der Nutzer selbst auslöst, laufen weiter, zum Teil verzögert (siehe [Was es kostet](../reference/costs.md)).
   - **Nachteile:** Während der Anfrage und des Laufs ist der Klartext auf dem Server (siehe [Lesefenster](../glossary/read-window.md)); wer in diesem Fenster den Server übernimmt, liest mit. Den Nutzerschlüssel hat der Betreiber mit Schlüsseldienst und Datenbank über den [Rückruf](../glossary/callback.md)-[Umschlag](../glossary/envelope.md) dauerhaft, sobald ein Lauf läuft oder ein Umschlag noch entpackbar ist (siehe [Grenzen je Schutzstufe](../reference/limits.md)).
   - **Kostet an Funktion:** [Hintergrundläufe](../glossary/background-run.md) ohne Nutzer, Verwaltung und Missbrauchsprüfung sehen im Tresor nichts; dazu kommen Verzögerungen und eine Suche mit Obergrenze (siehe [Was es kostet](../reference/costs.md)).
4. **Schlüssel beim Betreiber ([Grundschutz](../glossary/baseline-protection.md)).** Die Hülle um den [Nutzerschlüssel](../glossary/user-key.md) öffnet ein [Schlüsseldienst](../glossary/key-service.md), nicht der Nutzer.
   - **Vorteile:** Das Ziel ist, dass keine Funktion wegfällt (mit kleinen Ausnahmen bei der Suche, siehe [Was es kostet](../reference/costs.md)); ein Datenbank-Diebstahl soll keine lesbaren Inhalte liefern.
   - **Nachteile:** Der Betreiber kann lesen; seine Verwaltung tut es nur mit Freigabe und Protokoll, ein Schutz vor ihm ist es nicht.
   - **Kostet an Funktion:** wenig (Suche mit Obergrenze); die Zusage an die Nutzer ist kleiner.

### Wortwahl gegenüber den Nutzern

Zusätzlich ist zu klären, wie man es nennt. „Ende-zu-Ende“ ist bei Option 3 und 4 falsch, weil der Server den Klartext sieht. Genauer sind Sätze wie „deine gespeicherten Chats sind in unserer Datenbank verschlüsselt; bei jeder Nutzung sieht unser Server den Text, und wer bei uns Datenbank und Schlüsseldienst kontrolliert, kann sich dabei Zugang zu deinem Schlüssel verschaffen; vor dem Diebstahl der Datenbank schützt die Verschlüsselung“ (Option 3) oder „Chats sind in unserer Datenbank verschlüsselt“ (Option 4), jeweils mit dem Zusatz, dass das Modell den Text bei der Verarbeitung sehen muss. Wo die Zusage endet, steht in [Grenzen je Schutzstufe](../reference/limits.md).

## Was andere tun

Proton verschlüsselt jede Anfrage an den Modell-Server mit einem Einmalschlüssel, der für den Modell-Server verpackt ist; der Modell-Server sieht den Klartext nur während der Verarbeitung. Den Verlauf speichert Proton getrennt mit einem Schlüssel des Nutzers, der vom Konto-Passwort entsperrt wird. Proton nennt das nicht Ende-zu-Ende, sondern „User-to-Lumo“-Verschlüsselung, weil das Modell Klartext lesen muss. Das sind Herstellerangaben; eine unabhängige Prüfung nennt die Quelle nicht.[^proton-lumo]

Brave verschlüsselt jeden Prompt auf dem Gerät, sodass nur eine geprüfte vertrauliche Rechenumgebung ihn entschlüsseln kann; Brave nennt die lückenlose Prüfbarkeit der ganzen Kette noch Forschungsarbeit.[^brave-leo] Venice trennt zwei Modi: Im TEE-Modus sieht Venice den Klartext, im E2EE-Modus nicht; es gibt das nur für Textmodelle (Herstellerdoku, Stand März 2026).[^venice-tee] Apple beschreibt für Private Cloud Compute zustandslose Verarbeitung, keinen privilegierten Laufzeitzugriff und ein öffentliches Transparenzlog (Herstellerblog).[^apple-pcc]

Zur Technik: Vertrauliche GPUs gibt es nach der Liste von NVIDIA nur bei Rechenzentrumskarten (aus der Liste geschlossen, nicht ausdrücklich verneint).[^nvidia-cc] Trail of Bits fand bei einem Audit der WhatsApp-Umgebung Lücken in Umsetzung und Betrieb, keine Grundsatzfehler; ein kompromittierter TEE konnte einen alten Nachweis wiederverwenden.[^trailofbits-whatsapp] Die Cloud Security Alliance hält fest, dass der Nachweis nur zeigt, welche Software läuft, nicht dass sie fehlerfrei ist; Inferenz-Engine und Betrieb gehören zur vertrauten Basis.[^csa-confidential-ai] Physische Angriffe am Speicherbus ordnen AMD und Intel laut einem Pressebericht als nicht abgedeckt ein (Nachrichtenseite, nicht unabhängig geprüft).[^teefail]

Bei Web-Apps liefert der Betreiber den Code aus; ein böswilliger oder gehackter Server kann Schadcode ausliefern, was die Grundannahme Ende-zu-Ende-verschlüsselter Dienste unterläuft. Als Gegenmittel nennt Meta die Erweiterung Code Verify, die Hashes ausgelieferter Skripte vergleicht (nur bei einem Dienst im Einsatz).[^code-verify]

## Worauf es ankommt

- Muss das Modell auf dem Server laufen, damit die Funktionen möglich sind, die ihr wollt?
- Wem müsst ihr misstrauen: dem Dieb der Datenbank, dem eigenen Betreiber, dem Hoster, dem Modellanbieter?
- Gibt es Anbieter vertraulicher Rechenumgebungen für das Modell, das ihr braucht, und wer prüft den Nachweis?
- Welche Worte versprecht ihr den Nutzern, und halten sie einer Nachfrage stand?

## Empfehlung

**Empfohlen:** Option 4 für alle Konten und Option 3 als wählbare zweite [Schutzstufe](../glossary/protection-level.md). Echtes Ende-zu-Ende (Option 1) und vertrauliche Rechenumgebungen (Option 2) verfolgt der Entwurf bewusst nicht. Die Oberfläche soll kein „Ende-zu-Ende“ versprechen; ein Generalschlüssel beim Betreiber ist im Entwurf nicht vorgesehen.

Begründung: Das Modell und die Funktionen der Figuren laufen auf dem Server, das Gerät kann sie nicht ersetzen. Vertrauliche Rechenumgebungen verlangen einen anderen Aufbau, wenige Anbieter und eigene Prüfung, und laut Cloud Security Alliance gab es 2026 Angriffe auf vertrauliche Rechenumgebungen, die allerdings einen böswilligen Host voraussetzen.[^csa-confidential-ai] Dafür soll der Tresor gespeicherte Daten gegen nachträglichen Zugriff schützen, auch beim eigenen Betreiber, solange niemand während eines Laufs den Rückruf-Umschlag entpackt, auch nicht einen noch geltenden aus einem früheren Lauf, und die Anwendung nicht geändert ist; gegen einen Betreiber, der es darauf anlegt, schützt er nicht (siehe [Grenzen je Schutzstufe](../reference/limits.md)).

Wähle stattdessen Option 1, wenn dein Modell klein genug für das Gerät ist und du auf Gedächtnis, Bilder und Hintergrundarbeit des Servers verzichten kannst. Wähle stattdessen Option 2, wenn ein Anbieter vertraulicher Rechenumgebungen dein Modell anbietet und du den Fernnachweis selbst prüfen oder prüfen lassen kannst.

## Stand

**Empfohlen:**

- Grundschutz für alle, Tresor wählbar, kein Versprechen „Ende-zu-Ende“, kein Generalschlüssel; vertrauliche Rechenumgebungen und Modell im Browser sind nicht im Umfang. Einzelne Punkte sind offen (siehe [Grenzen je Schutzstufe](../reference/limits.md)).

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen): Kopien und abgeleitete Daten (zum Beispiel [Embeddings](../glossary/embedding.md)) gehören vor der Wahl der Schutzstufe in die Inventur.

**Ungeprüft oder offen:**

- Ob Modellanbieter und Bildgenerierung Anfragen aufbewahren, ist nicht geprüft (siehe [Grenzen je Schutzstufe](../reference/limits.md)).
- Die Aussage, ein Versprechen „Ende-zu-Ende“ sei hier irreführend, ist eine Einschätzung; eine Rechtsprüfung steht aus.
- Ob im Grundschutz wirklich keine Funktion wegfällt, ist ungeprüft; Ausnahmen bei der Suche sind absehbar.
- Ob die Zusagen von Proton, Brave, Venice und Apple unabhängig geprüft wurden, ist nicht belegt.

[^proton-lumo]: Proton, Lumo security model, https://proton.me/blog/lumo-security-model
[^brave-leo]: Brave, Leo adds End-to-end Encryption, Oblivious HTTP, and Verifiable Confidential Computing, https://brave.com/blog/browser-ai-e2ee/
[^venice-tee]: Venice, TEE and E2EE models, https://docs.venice.ai/guides/features/tee-e2ee-models
[^nvidia-cc]: NVIDIA Trusted Computing Solutions, Release Notes r595 TRD1, https://docs.nvidia.com/confidential-computing/release-notes/r595-trd1.md
[^trailofbits-whatsapp]: Trail of Bits, What we learned about TEE security from auditing WhatsApp's Private Inference, https://blog.trailofbits.com/2026/04/07/what-we-learned-about-tee-security-from-auditing-whatsapps-private-inference/
[^csa-confidential-ai]: Cloud Security Alliance, Confidential AI Under Pressure, https://labs.cloudsecurityalliance.org/research/csa-research-note-confidential-ai-inference-tee-limits-20261/
[^apple-pcc]: Apple Security Research, Private Cloud Compute, https://security.apple.com/blog/private-cloud-compute/
[^teefail]: The Hacker News, New TEE.Fail side-channel attack, https://thehackernews.com/2025/10/new-teefail-side-channel-attack.html
[^code-verify]: Meta Engineering, Code Verify, https://engineering.fb.com/2022/03/10/security/code-verify/
