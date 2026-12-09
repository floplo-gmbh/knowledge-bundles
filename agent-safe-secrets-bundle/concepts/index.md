# Konzepte — Bedrohungsmodell und zehn Grundsätze

* [Bedrohungsmodell](threat-model.md) - Ein Agent arbeitet als derselbe Benutzer wie du: Was ein Schutz dagegen leisten kann und was nicht.
* [Grundsatz 1: Verschlüsselt ablegen](encrypted-at-rest.md) - Geschützte Werte liegen verschlüsselt im Repository und nie als Klartextdatei auf der Platte.
* [Grundsatz 2: Schreiben ohne Lesen](asymmetric-encryption.md) - Verschlüsseln braucht kein Geheimnis, Lesen braucht den privaten Schlüssel. Der öffentliche Schlüssel darf nicht untergeschoben werden.
* [Grundsatz 3: Zwei Schutzstufen](protection-levels.md) - Offene Werte für Entwicklung und geschützte Werte, ein Schema mit Beschreibung je Variable, neue Variablen sind geschützt.
* [Grundsatz 4: Nur im Speicher eines Wächters entschlüsseln](guard-process.md) - Entschlüsselt wird nur im Speicher eines Wächter-Prozesses, der den Schlüssel nie herausgibt und seinen Zwischenspeicher zeitlich begrenzt.
* [Grundsatz 5: Passphrase nur durch einen Menschen](human-proof.md) - Die Passphrase gibt ein Mensch frei. Wer sie bequem abrufbar hält, sichert sie mit einem Nachweis, den kein Programm allein erbringt.
* [Grundsatz 6: Vertrauensanker gegen untergeschobene Schlüssel](trust-anchors.md) - Ein Vertrauensanker bindet den öffentlichen Schlüssel an einen geprüften Stand, damit niemand unbemerkt einen eigenen unterschiebt.
* [Grundsatz 7: Mehrere Schichten gegen Versehen](defense-layers.md) - Agenten erkennen, Leseregeln der Agent-Werkzeuge, Hooks vor Werkzeugaufrufen und eine Prüfung vor dem Commit: alles Heuristiken, keine Grenze.
* [Grundsatz 8: Ausrollen ohne Platte](deploy-without-disk.md) - Beim Ausrollen schreibt der Arbeitsrechner geschützte Werte nie auf die Platte. Auf dem Zielserver liegen sie als Datei mit engen Rechten.
* [Grundsatz 9: Grenzen offen sagen](honest-limits.md) - Ein Schutzmuster dokumentiert seine Grenzen offen, damit niemand mehr Sicherheit annimmt, als es liefert.
* [Grundsatz 10: Zugriffe nachvollziehen und Kompromittierung planen](accountability.md) - Jede Freigabe und Entschlüsselung hinterlässt eine Spur, für den Ernstfall liegt ein Plan bereit, und Secrets werden dort gesucht, wo sie ungewollt landen.
