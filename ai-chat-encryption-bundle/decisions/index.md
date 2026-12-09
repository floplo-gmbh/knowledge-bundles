# Entscheidungen — Welche Wahl habe ich?

* [Welcher Schlüsseldienst?](key-service-choice.md) - Wer die Hülle um die Nutzerschlüssel öffnet: selbst betriebener Dienst, Cloud-Dienst, Schlüssel in der Umgebung oder die Datenbank selbst.
* [Wie Massenabrufe bremsen?](brake-choice.md) - Was einen Eindringling beim Abrufen vieler Schlüssel aufhält: Ratenbegrenzung, automatische Sperre, Bremse nach Konten, Vermittler oder zwei Nachweise.
* [Echtes Ende-zu-Ende oder KI auf dem Server?](e2e-vs-server-ai.md) - Wie man damit umgeht, dass das Modell den Klartext braucht, und was man den Nutzern darüber sagt.
* [Tresor wahlweise oder für alle?](vault-optional-or-all.md) - Ob jedes Konto den Tresor bekommt, nur wer ihn wählt, oder nur ausgewählte Konten, und was mit Konten ohne Geheimnis ist.
* [Passwort, Passkey oder beides?](unlock-secret.md) - Welches Geheimnis den Tresorschlüssel öffnet, mit Regeln für Passwort und Ableitung.
* [Wie viele Wiederherstellungswörter?](recovery-word-count.md) - Länge des Notfall-Codes, mit offener Rechnung und dem Abstand zu 128 Bit.
* [Was passiert bei vergessenem Geheimnis?](forgotten-secret.md) - Zweites Geheimnis, Versuchszähler in Hardware, anderes Gerät oder Neuanfang mit leerem Verlauf.
* [E-Mail verschlüsseln oder auslagern?](email-handling.md) - Wie die Adresse eines Kontos gespeichert wird, von Klartext bis zu Konten ohne E-Mail.
* [Zahldaten in einen eigenen Dienst?](payment-separation.md) - Wie weit Zahlung und Konto getrennt werden, bis hin zu Guthabencodes.
* [Wie suchen, wenn alles verschlüsselt ist?](search-strategy.md) - Suche in der Anwendung, verdecktes Stichwortverzeichnis oder lesbare Embeddings.
* [Was darf die Verwaltung sehen?](operator-access.md) - Einsicht der Verwaltung je Schutzstufe, Meldungen im Tresor, KI-Hilfswerkzeuge ohne Text.
