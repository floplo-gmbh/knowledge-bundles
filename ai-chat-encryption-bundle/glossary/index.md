# Glossar — Was bedeutet X?

* [Anfrage-Schlüssel](request-key.md) - Der Schlüssel R, den der Browser beim Entsperren aus dem Tresorschlüssel ableitet und mit jeder Anfrage auf Inhaltsrouten mitschickt.
* [Briefkasten](mailbox.md) - Ein Schlüsselpaar je Konto: Der Server kann jederzeit etwas hineinlegen, aber nur mit dem Schlüssel lesen.
* [Dateischlüssel](file-key.md) - Ein eigener Schlüssel je Datei, der nie für Neues wiederverwendet wird.
* [Deckname](pseudonym.md) - Eine Kennung, die ein zweiter Dienst statt der Konto-Kennung kennt; je Dienst verschieden und ohne Zuordnung, die ohne Schlüssel lesbar ist.
* [Embedding](embedding.md) - Ein Zahlenvektor, der die Bedeutung eines Textes abbildet.
* [Ende-zu-Ende-Verschlüsselung](e2e.md) - Verschlüsselung, bei der nur die beiden Endpunkte den Klartext sehen; hier nicht gegeben.
* [Figur](figure.md) - Ein KI-Gesprächspartner im Chat, mit Namen, Persönlichkeit und Gedächtnis.
* [Grundschutz](baseline-protection.md) - Die Schutzstufe mit einem Schlüssel je Nutzer, den ein getrennter Schlüsseldienst verpackt.
* [Hintergrundlauf](background-run.md) - Eine Arbeit des Systems ohne Anfrage des Nutzers, etwa Gedächtnis nachziehen oder Titel erzeugen.
* [Köder-Konto](decoy-account.md) - Ein Konto, das niemand benutzt und kein planmäßiger Hintergrundlauf anfasst; jeder Abruf seines Schlüssels ist ein Alarm.
* [Konten-Budget](account-budget.md) - Die Zahl verschiedener Konten, deren Schlüssel ein Zugang neu abrufen darf, bevor eine Bremse verzögert.
* [Lauf](run.md) - Ein Arbeitsgang des KI-Dienstes mit einem oder mehreren Modellaufrufen.
* [Lauf-Fach](run-slot.md) - Ein befristeter Platz im flüchtigen Speicher, in dem Schlüsselmaterial für genau einen Lauf liegt.
* [Lesefenster](read-window.md) - Die Zeit, in der der Server Klartext lesen kann, weil ihm der Schlüssel für eine Anfrage oder einen Lauf vorliegt; bei einem Lauf Wartefrist plus Lauf-Frist plus kurzer Nachlauf des Puffers.
* [Marke](mark.md) - Ein HMAC über feste Angaben, der Veränderungen durch jemanden ohne Schlüssel erkennbar macht.
* [Mitschrift](model-trace.md) - Die Kopie eines Modellaufrufs im System: Anfrage, Antwort, Werkzeug-Argumente, Fehlertexte, Protokolle.
* [Nachweiswert](proof-value.md) - Ein Wert, den der Browser aus dem Ergebnis der Schlüsselableitung neben dem Schlüssel des Umschlags bildet und an den Server schickt, damit dieser den Umschlag nur gegen Nachweis herausgibt.
* [Nutzerschlüssel](user-key.md) - Der eigene Schlüssel je Konto, mit dem alle Inhalte dieses Kontos verschlüsselt sind.
* [Passkey](passkey.md) - Ein Anmeldeschlüssel auf dem Gerät, der über die PRF-Erweiterung einen Zufallswert zum Öffnen eines Umschlags liefern kann.
* [Rückruf](callback.md) - Eine Anfrage des KI-Dienstes an die Anwendung während eines Laufs.
* [Rückruf-Umschlag](callback-envelope.md) - Der verpackte Umschlag für Rückrufe; er trägt nur die zwei Teilschlüssel, nicht den Nutzerschlüssel.
* [Schlüsselableitung](key-derivation.md) - Ein absichtlich langsames Rechenverfahren, das aus einem Passwort oder Wörtercode einen Schlüssel macht.
* [Schlüsseldienst](key-service.md) - Ein eigener Server, der Schlüssel verpackt und entpackt, ohne sie herauszugeben.
* [Schutzstufe](protection-level.md) - Wer die Chat-Inhalte eines Systems lesen kann, in drei Stufen: Klartext, Grundschutz oder Tresor.
* [Sicherheitsereignis](security-event.md) - Eine Meldung, wenn eine Prüfung unstimmig ist, etwa eine ungültige Marke.
* [Steuer-Ablauf](control-flow.md) - Einer der fünf Abläufe, die den Tresorschlüssel selbst brauchen.
* [Suchwert](blind-index.md) - Ein mit geheimem Schlüssel gebildeter Wert, mit dem sich ein verschlüsselter Wert exakt finden lässt.
* [Teilschlüssel](sub-key.md) - Ein aus dem Anfrage-Schlüssel abgeleiteter Schlüssel für genau einen Zweck, den ein Dienst für eine Anfrage bekommt.
* [Tresor](vault.md) - Die Schutzstufe, bei der der Tresorschlüssel nur beim Nutzer liegt und der Server den Anfrage-Schlüssel nur während einer Anfrage und im Lauf nur Teilschlüssel kennt.
* [Tresorschlüssel](vault-key.md) - Ein zufälliger Schlüssel, der im Browser entsteht und in drei Umschlägen verpackt wird.
* [Umschlag](envelope.md) - Eine verpackte Schlüsselkopie: der Schlüssel liegt verschlüsselt neben den Daten.
* [Wechselnummer](rotation-number.md) - Der Zähler n, mit dem der Anfrage-Schlüssel R nach einer Frist wechselt; nicht geheim und nicht zu verwechseln mit einem Lauf des KI-Dienstes.
* [Wiederherstellungswörter](recovery-words.md) - Wörter aus einer festen Liste, die einen Umschlag des Tresorschlüssels öffnen, wenn Passwort und Passkey fehlen.
* [Zustandsmarke](state-mark.md) - Ein HMAC aus dem Anfrage-Schlüssel über Konto, Zustand und Wechselnummer, an dem sich eine gefälschte Marke für „wird ausgeschaltet“ oder „aus“ erkennen lässt; ein „aus“ ohne Marke erkennt sie nicht.
* [Zweck-Schlüssel](purpose-key.md) - Ein eigener Schlüssel im Schlüsseldienst für genau einen Zweck.
