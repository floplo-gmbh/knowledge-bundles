---
id: decision:search-strategy
type: decision
title: "Wie suchen, wenn alles verschlüsselt ist?"
description: "Wie Gedächtnis, Verlaufssuche und Vektorvergleich arbeiten, wenn die Datenbank nichts mehr lesen kann: in der Anwendung, über ein verdecktes Stichwortverzeichnis oder mit lesbaren Embeddings."
tags: [entscheidung, suche, embeddings]
relations:
  - predicate: constrains
    target: concept:search-in-application
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: ciphersweet-security
    resource: https://ciphersweet.paragonie.com/security
    title: CipherSweet, Security Properties
  - id: vec2text
    resource: https://arxiv.org/abs/2310.06816
    title: Text Embeddings Reveal (Almost) As Much As Text (EMNLP 2023)
  - id: vec2text-repro
    resource: https://arxiv.org/pdf/2507.07700
    title: Reproduktion der Embedding-Inversion über mehrere Datensätze
  - id: dcpe-eprint
    resource: https://eprint.iacr.org/2026/2941
    title: IACR ePrint 2026/2941 (abstandserhaltende Verschlüsselung)
  - id: ironcore-cloaked
    resource: https://ironcorelabs.com/docs/cloaked-ai/how-it-works/
    title: IronCore Cloaked AI, How it works
  - id: cipherstash-proxy
    resource: https://github.com/cipherstash/proxy
    title: CipherStash Proxy
  - id: acra
    resource: https://github.com/cossacklabs/acra
    title: Acra (Cossack Labs)
  - id: pg-encryption
    resource: https://www.postgresql.org/docs/current/encryption-options.html
    title: PostgreSQL, Encryption Options
  - id: owasp-crypto-storage
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
    title: OWASP Cryptographic Storage Cheat Sheet
---

# Wie suchen, wenn alles verschlüsselt ist?

## Kontext

Eine [Figur](../glossary/figure.md) mit Gedächtnis sucht ständig: in früheren Nachrichten, in Fakten über den Nutzer, nach ähnlichen Aussagen. Ohne Verschlüsselung läuft das in der Datenbank, mit Vektorvergleich und Volltextsuche. Verschlüsselte Spalten kann die Datenbank weder vergleichen noch indizieren. Wer verschlüsselt, muss die Suche neu denken. Das Konzept steht in [Suche und Vektorvergleich in der Anwendung](../concepts/search-in-application.md).

Wichtig ist ein Punkt, der leicht übersehen wird: [Embeddings](../glossary/embedding.md) sehen unlesbar aus, verraten aber Inhalt. Wer nur den Text verschlüsselt und die Embeddings lässt, lässt eine zweite Kopie liegen.

## Optionen

1. **In der Anwendung auf entschlüsselten Daten.** Alles ist verschlüsselt, auch Embeddings und Stichwörter. Die Anwendung lädt die Daten des einen Nutzers, entschlüsselt sie mit seinem [Nutzerschlüssel](../glossary/user-key.md) und vergleicht selbst. Die Datenbank entschlüsselt nie.
   - **Vorteile:** kein Klartext-Nebenkanal; der [Tresor](../glossary/vault.md) passt später ohne Umbau, weil die Suche nie auf Klartext in der Datenbank angewiesen war.
   - **Nachteile:** Rechenzeit in der Anwendung; die Menge je Nutzer muss begrenzt sein; Suchen müssen nachgebaut werden, auch Eigenheiten wie der Wortstamm („Katzen“ findet „Katze“).
   - **Kostet an Funktion:** eine Obergrenze für die Verlaufssuche, auch mit Zeitraum; sehr alte Stellen in sehr langen Chats werden dann nicht gefunden. Dazu entfallen die Volltextsuche über alle Nutzer (etwa für die Verwaltung), die Sortierung nach verschlüsselten Feldern in der Datenbank und die Fehlersuche per Abfrage an Klartext-Spalten.
2. **Verdecktes Stichwortverzeichnis in der Datenbank.** Zu jedem Wort steht ein mit Schlüssel gebildeter [Suchwert](../glossary/blind-index.md), nach dem die Datenbank sucht.
   - **Vorteile:** schnell und in der Datenbank.
   - **Nachteile:** Es zeigt Häufigkeiten und Gleichheit; ein Tresor, der später dazukommt, bräuchte einen Umbau.
   - **Kostet an Funktion:** Volltextsuche, Sortierung und Rangfolgen gehen damit nicht.
3. **Embeddings lesbar lassen.** Nur der Text wird verschlüsselt, die Vektoren bleiben im Klartext und die Datenbank vergleicht sie weiter.
   - **Vorteile:** Die Suche in der Datenbank bleibt unverändert, und sie ist schnell.
   - **Nachteile:** Aus Embeddings lässt sich Text weitgehend zurückgewinnen; ein Auszug der Datenbank (Dump) enthielte den Inhalt doch.
   - **Kostet an Funktion:** das Ziel selbst: Der Schutz der Inhalte wäre verfehlt.
4. **Fertige Zwischenstücke oder abstandserhaltende Verfahren.** Proxy-Produkte, die Suchen auf verschlüsselten Werten erlauben, oder Verfahren, die Ähnlichkeit auf verschlüsselten Vektoren erhalten.
   - **Vorteile:** Teile der Suche gehen in der Datenbank.
   - **Nachteile:** Entweder liegt der Schlüssel bei einem Hersteller-Dienst, oder die Suche bleibt auf exakte Treffer beschränkt; eine Bedeutungssuche über Vektoren leistet keines von beiden.
   - **Kostet an Funktion:** Abhängigkeit, Lizenzfragen.

## Was andere tun

Ein Suchwert nach dem Muster von CipherSweet erlaubt Gleichheitssuche mit möglichen Falschtreffern, aber ohne Falschnegative. Nicht unterstützt sind deterministische oder ordnungserhaltende Verschlüsselung, Volltextsuche und Sortierung auf der Datenbank.[^ciphersweet-security] Das passt zu OWASP: Verschlüsselte Felder lassen sich nicht per SQL filtern, sortieren oder indexieren, außer über einen Suchwert.[^owasp-crypto-storage]

Aus Embeddings lässt sich Text weitgehend zurückgewinnen: Eine Studie stellte aus Embeddings 92 Prozent von Texten mit 32 Token Länge exakt wieder her und 89 Prozent der vollen Namen aus klinischen Notizen, die Autoren empfehlen, Embeddings wie Klartext zu behandeln.[^vec2text] Eine Reproduktion bestätigt die Wirkung über mehrere Datensätze, abhängig von der Textlänge.[^vec2text-repro]

Abstandserhaltende Verfahren leaken die Geometrie: Ein bekanntes Paar aus Klartext und Chiffretext reichte in einer Studie, um Embeddings mit etwa 0,997 Kosinus-Ähnlichkeit zu rekonstruieren.[^dcpe-eprint] IronCore Cloaked AI nutzt ein solches Verfahren mit einstellbarem Zielkonflikt, unter AGPL plus kommerzieller Lizenz; ob es gegen bekannte Klartext-Paare sicher ist, ist nicht belegt.[^ironcore-cloaked] CipherStash Proxy erlaubt Gleichheit, Vergleich, Sortierung und LIKE auf verschlüsselten Werten, mit Schlüsseln über einen Hersteller-Dienst; Ordnungsindizes verraten immer mindestens die Ordnung (Folgerung).[^cipherstash-proxy] Acra (freie Fassung) sucht nur auf exakte Treffer.[^acra] Als Beispiel nennt die Dokumentation von PostgreSQL für einen nicht vertrauenswürdigen Datenbankserver die clientseitige Verschlüsselung.[^pg-encryption]

## Worauf es ankommt

- Wie viele Daten hat ein Nutzer, die eine Suche braucht? Die Menge je Nutzer ist meist deutlich kleiner als die Menge je Anwendung (Annahme, nicht gemessen).
- Welche Suchen laufen über alle Nutzer? Die lassen sich in der Anwendung nicht ohne Weiteres lösen.
- Kann die Suche dasselbe Ergebnis liefern wie vorher, einschließlich Wortstamm und Rangfolge?
- Was zeigt ein Suchwert den Leuten, die die Datenbank haben (Gleichheit, Häufigkeit)?
- Wie schnell muss die Suche sein, und wo ist die Grenze, ab der man Teile zurückholt?

## Empfehlung

**Empfohlen:** Option 1. Alles wird verschlüsselt, auch Embeddings und Stichwörter; gesucht wird in der Anwendung auf den Daten des einen Nutzers; Vektoren eines Nutzers gehen nie als Parameter in SQL. Die Verlaufssuche bekommt eine Obergrenze an Zeilen, auch wenn ein Zeitraum angegeben ist. Die Vektoren der Figuren sind öffentlich, unverschlüsselt und dürfen zwischengespeichert werden. Wer eine bestehende Suche umstellt, schreibt vorher je Suche einen Test mit festen Daten, der Rangfolge und Treffer festhält; derselbe Test muss danach grün sein.

Als Rückfall gilt nur für die Verlaufssuche, falls die Messung zu langsam ausfällt: ein verdecktes Stichwortverzeichnis (Option 2), dann mit erneuter Rückfrage, denn es zeigt Häufigkeiten und macht den Tresor umbaupflichtig. Option 3 ist verworfen. Die fertigen Zwischenstücke wurden geprüft und lösen die Bedeutungssuche nicht.

Begründung: Es gibt keinen Klartext-Nebenkanal, und der Tresor kann ohne Umbau darauf aufbauen.

Wähle stattdessen Option 2, wenn die Menge je Nutzer so groß ist, dass der Vergleich in der Anwendung zu langsam wird, und du Häufigkeiten in der Datenbank und einen Umbau für den Tresor hinnimmst. Wähle stattdessen Option 4, wenn du genau die Suchen brauchst, die ein Produkt abdeckt, und dem Hersteller-Dienst den Schlüssel anvertrauen kannst. Wähle Option 3 nie, wenn der Schutz der Inhalte das Ziel ist.

## Stand

**Empfohlen:**

- Option 1 mit Obergrenze für die Verlaufssuche (auch mit Zeitraum), Rückfall nur dort. Die Messung ist offen (siehe unten).
- Hinkt der Suchindex über den Verlauf hinter neuen Nachrichten her, nimmt die Suche in beiden Stufen neuere Nachrichten des laufenden Chats direkt aus den rohen Nachrichten dazu.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Suchindizes und abgeleitete Daten“. Dazu gehört jede Suche, die als Datenbankabfrage Klartext oder Embeddings braucht (Vektorvergleich, Volltext mit Wortstämmen).

**Ungeprüft oder offen:**

- Miss vor dem Einsatz, ob Suchen je Nutzer über kleine Mengen laufen und die Anwendung selbst vergleichen kann; das ist nicht gemessen.
- Alle Grenzwerte sind begründete Startwerte: Die Obergrenze der Verlaufssuche richtet sich nach einer Zielzeit von etwa 500 ms beim 95. Perzentil, weil der Nutzer diese Suche selbst anstößt und kurz warten kann; lokal gemessene Zeiten gelten mit einem Sicherheitsfaktor für den Betrieb (eine Annahme).
- Wie die Wortstamm-Suche genau nachgebildet wird, ist offen.
- Eine Bibliothek für den Suchwert ist noch nicht gewählt.

[^ciphersweet-security]: CipherSweet, Security Properties, https://ciphersweet.paragonie.com/security
[^owasp-crypto-storage]: OWASP Cryptographic Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
[^vec2text]: Text Embeddings Reveal (Almost) As Much As Text (EMNLP 2023), https://arxiv.org/abs/2310.06816
[^vec2text-repro]: Reproduktion der Embedding-Inversion über mehrere Datensätze, https://arxiv.org/pdf/2507.07700
[^dcpe-eprint]: IACR ePrint 2026/2941, https://eprint.iacr.org/2026/2941
[^ironcore-cloaked]: IronCore Cloaked AI, How it works, https://ironcorelabs.com/docs/cloaked-ai/how-it-works/
[^cipherstash-proxy]: CipherStash Proxy, https://github.com/cipherstash/proxy
[^acra]: Acra (Cossack Labs), https://github.com/cossacklabs/acra
[^pg-encryption]: PostgreSQL, Encryption Options, https://www.postgresql.org/docs/current/encryption-options.html
