# Konzepte — Bedrohungsbild, Schutzstufen und Bausteine

* [Bedrohungsbild](threat-model.md) - Wer an die Chats will: Dieb der Datenbank oder Sicherung, Eindringling auf dem laufenden Server, der Betreiber selbst, jemand mit dem entsperrten Handy; dazu Modellanbieter und Schadcode in der Seite.
* [Drei Schutzstufen](protection-levels.md) - Klartext, Grundschutz und Tresor: Der Unterschied ist allein, wer die äußere Schicht öffnet.
* [Schlüssel je Nutzer und Umschläge](per-user-keys.md) - Jeder Nutzer soll einen eigenen Schlüssel haben, der verpackt neben den Daten liegt; Bindung der Zeile an das Konto, Formatversion, Schlüsselwechsel und Löschen durch Schlüsselvernichtung.
* [Getrennter Schlüsseldienst](key-service.md) - Ein eigener Server verpackt und entpackt Schlüssel nur für die Anwendung, mit getrennten Zugängen, Alarmen, Protokoll, Ausfallverhalten und Wiederaufbau-Übung.
* [Bremse nach Konten vor dem Schlüsseldienst](account-brake.md) - Eine Schicht vor dem Dienst zählt verschiedene Konten statt Anfragen und verzögert neue Konten über einem Budget; dazu Köder-Konten und was ein Angreifer je Stufe und Wissen erreicht.
* [Ein Tresorschlüssel, drei Umschläge](vault-key.md) - Ein zufälliger Schlüssel im Browser, den Passwort, Passkey und Wiederherstellungswörter getrennt verpacken.
* [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md) - Im Tresor soll es auf dem Server keinen entsperrten Zustand geben: Ein Anfrage-Schlüssel kommt mit jeder Anfrage und wechselt regelmäßig, ein Zustandsbeweis schützt vor stillem Wechsel, und für einen Lauf bleiben nur Teilschlüssel in einem befristeten Fach.
* [Briefkasten für spätere Ergebnisse](mailbox.md) - Der Server soll jederzeit etwas für den Nutzer ablegen, aber nur mit dem Schlüssel des Nutzers wieder lesen können.
* [Hintergrundarbeit ohne Schlüssel](background-without-key.md) - Überspringen ohne Versuch zu verbrauchen, merken und beim Zurückkommen nachholen; die Figur meldet sich ohne Inhalt.
* [Deckname zwischen zwei Systemen](pseudonym.md) - Der KI-Dienst kennt statt der Konto-Kennung nur einen Deckname, den ein geheimer Schlüssel außerhalb beider Datenbanken bildet.
* [Suchwert mit geheimem Schlüssel](blind-index.md) - Exakte Suche über verschlüsselte Werte wie E-Mail-Adressen, ohne dass der Klartext in der Datenbank steht.
* [Suche und Vektorvergleich in der Anwendung](search-in-application.md) - Wenn alles verschlüsselt ist, lädt die Anwendung die Daten eines Nutzers, entschlüsselt sie und vergleicht selbst.
* [Mitteilungen ohne Inhalt](content-free-notifications.md) - Push und E-Mail sollen nur melden, dass etwas da ist, nie was.
* [Sperren nur auf dem Gerät](device-lock.md) - Das Gerät merkt sich den Tresorschlüssel; Sperren und automatisches Sperren wirken bewusst nur dort, wo sie ausgelöst werden, und „Alle anderen Geräte sperren“ läuft in zwei Phasen mit Gegenprobe und Rücklauf vor der Übernahme.
* [Mitschriften der Modellaufrufe löschen](delete-model-traces.md) - Spuren eines Modelllaufs sind Klartext-Kopien des Chats und werden nach dem Lauf gelöscht oder gar nicht erst geschrieben.
