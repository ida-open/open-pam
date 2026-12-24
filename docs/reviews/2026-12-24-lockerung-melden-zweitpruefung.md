# Review-Report: Lockerung der Transportabsicherung melden, zweite Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-538 bis F-541, gegen den Vertrag, das Lastenheft
und die Hard Rules.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-2764a9fac`, Basis `74c30b2`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `d77c4bf7d93991bc205106dd3c3fdc86fd8562f84507744446bef86082269169` |

**Vertrag:** open-iam `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-lockerung-melden-nachpruefung` und der Prüfauftrag
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-538 | behoben | Die Wiederholung gilt je Ressource und höchstens einmal; eine Schleife ist ausgeschlossen |
| F-539 | behoben | Das Merkmal entfällt. Die Abweichung vom Vorschlag ist richtig: Steht das Entfernen in `HELD`, ist der Auftrag offen und `inSync` nie wahr; mein Satz hätte gerade dann nicht gegriffen |
| F-540 | behoben | Vor dem Bericht legt PAM keine Bindung an |
| F-541 | behoben | Jeder andere Unterschied wird weiter gemeldet |

## Die Fragen des Auftrags

- **Kann PAM erkennen, dass ein Auftrag in `HELD` ein Begrenzungsfeld entfernt?** Nicht unmittelbar, aber sicher
  schließen: F-545.
- **Endet jeder Weg?** Ja. Jeder führt in die Sperre, in „Neuaufbau“, in den Abbruch oder in die benannte Grenze. Die
  Wiederholung ist durch „höchstens einmal“ begrenzt; ein zweites `HELD` fällt unter die Grenze.
- **Geht verloren, dass die Schutzmaßnahmen nicht neu erfasst werden?** Sichtbar bleibt ihre Wirkung in der Anzeige und
  als eskalierte Exposition. Durchgesetzt wird sie nur noch nach einem Abbruch: F-543.
- **Passen Schritt 4, die Grenze, Nr. 4 und der Abbruch noch dazu?** Ja. Schritt 4 sperrt nicht, solange ein Entfernen
  in `HELD` steht. Nr. 4 behandelt weiter allein die Rückkehr nach der Sperre, Schritt 3 die davor. Der Abbruch erfasst
  Schutzmaßnahmen und Grundbedarf unverändert neu.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zertifikat dauerhaft abgelaufen | Kein `HELD`, Entzüge warten, PAM sperrt: geht auf |
| Zertifikat vor der Sperre erneuert, Wert war bestätigt | Kein Entfernen, Entzüge laufen, „Neuaufbau“, Schritt 3: geht auf |
| Zertifikat vor der Sperre erneuert, engerer Wert unbestätigt | Wiederholung, der engere Wert wird unnötig aufgegeben: F-542 |
| In der Wiederholung läuft das Zertifikat wieder ab | Schritt 2 endet, Entfernen wartet, PAM sperrt: geht auf |
| Danach noch einmal erneuert | Zweites `HELD`: benannte Grenze, Abbruch möglich |
| Zwei Gegenstellen, nur eine gesichert | Keine Schleife: geht auf |
| Schutzwirkung unbestätigt, Verbindung vor der Sperre zurück | Sichtbar, nicht mehr ausgeführt: F-543 |
| Klasse, deren Anwesenheit Zugang gibt | Kein Grundbedarf vorhanden: F-544 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-542 | LOW | **Ergänzung.** Die Wiederholung kann einen **engeren Wert unnötig aufgeben**. Fall: Bestätigt ist der Ablauf 1. März, freigegeben der 1. Januar; sein Auftrag wartete auf die Absicherung. Das Zertifikat wird erneuert, das Entfernen geht nach `HELD`, und PAM erfasst den Grundbedarf mit dem 1. Januar neu. Schritt 2 prüft sofort: Der Wert ist nicht bestätigt, und sein Auftrag wartet nicht auf die Absicherung, denn er hat noch gar nicht begonnen. PAM fällt auf den 1. März zurück, obwohl das Ziel den 1. Januar jetzt annähme. Der Verlust bleibt sichtbar, weil PAM den engeren Wert festhält. Im ersten Durchlauf besteht der Fall nicht, weil Nr. 1 auf nicht mehr ausführbare Aufträge wartet. | `LH-FA-10`, `LH-FA-18`; Vertrag: `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „neu und führt für sie Schritt 2 und danach diesen Schritt noch einmal aus“ (Z. 1412); `spec/specification.md` · „zeichnet PAM den Wert auf, den die BLF für dieses Feld zuletzt bestätigt hat“ (Z. 1403) | Nach „erfasst PAM den Grundbedarf dieser Ressource neu“ einfügen: „mit dem zuletzt verlangten Wert, wartet, bis er bestätigt ist oder sein Auftrag in `QUARANTINED` oder `HELD` steht oder auf die Transportabsicherung wartet,“ | Prüfung vor dem ersten Versuch |
| F-543 | LOW | **Ergänzung.** Eine nicht bestätigte **Schutzwirkung** bleibt sichtbar, wird aber nicht mehr ausgeführt, auch wenn das wieder möglich ist. Fall: Eine Schutzmaßnahme soll ein Konto deaktivieren, der Auftrag wartet auf die Absicherung. Schritt 3 beendet die Maßnahme, danach wird das Zertifikat erneuert. Das Konto bleibt aktiv, und niemand deaktiviert es mehr. Weil die Wirkung nicht bestätigt ist, sperrt PAM und zeigt sie zwei Personen; nach der Stilllegung ist sie eskalierte Exposition. Dass der Abbruch sie jetzt noch durchsetzen könnte, erfahren die Personen nicht. Nr. 4 bricht nicht von selbst ab, weil die Lesung schon beim Sperren gelang. | `LH-FA-10`, `LH-FA-18` | `spec/specification.md` · „Schutzmaßnahmen erfasst PAM dabei nicht neu“ (Z. 1413); `spec/specification.md` · „Scheiterte die Lesung beim Sperren an der Absicherung und gelingt sie jetzt“ (Z. 1436) | In Nr. 3 ergänzen: „Gelingt die Lesung der Umgebung, obwohl eine Schutzwirkung nicht bestätigt ist, weist PAM darauf hin, dass sie nach einem Abbruch noch durchgesetzt werden kann.“ Die Maßnahme neu zu erfassen, ist dafür nicht nötig | Ausführbare Schutzwirkung aufgegeben |
| F-544 | LOW | **Ergänzung.** Nicht jede Ressource hat einen Grundbedarf. Gibt ihre **Anwesenheit Zugang**, führt PAM keinen. Steht dort das Entfernen eines Begrenzungsfelds in `HELD`, sagt der Text, PAM erfasse den Grundbedarf „neu“, den es nie gab. Wörtlich umgesetzt verlangte PAM damit ein Konto, das nach dem letzten Bedarf deaktiviert oder gelöscht werden soll. Zugang entstünde nicht, denn ein erneutes Aktivieren ist eine Erweiterung und wird angehalten; die Deaktivierung entfiele aber. | `LH-FA-18.a`, „Letzter Bedarf“; Vertrag: `open-iam:SPEC-677` Nr. 1 b) | `spec/specification.md` · „erfasst PAM den Grundbedarf dieser Ressource neu und führt für sie“ (Z. 1411); `spec/specification.md` · „Einen Grundbedarf gibt es nicht. Die Klasse trägt“ (Z. 801) | „Hatte sie einen Grundbedarf, erfasst PAM ihn neu …“; sonst gilt die genannte Grenze | Voraussetzung nicht genannt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-545 | INFO | **Ergänzung.** Welches Feld ein Auftrag entfernt, zeigt die BLF nicht: `OrderSummary` nennt Art, Zustand und Gründe, keine Operation. PAM kann es trotzdem sicher schließen. Nach Schritt 3 lebt an der Ressource kein Bedarf mehr, und nur Erweiterungen kommen nach `HELD`. Von allen Entfernungen erweitert allein die eines Begrenzungsfelds, weil PAM andere Klassen nicht vorlegt. Ein Halbsatz dazu erspart der Umsetzung die Suche: `kind` ist `EXTENDING`, `state` ist `HELD`, und `demands` ist leer. | `open-iam:SPEC-675` Nr. 5 f), `open-iam:SPEC-677` Nr. 1 b) und Nr. 6 | `spec/specification.md` · „Steht danach und vor der Sperre an einer Ressource ein Auftrag, der ein Begrenzungsfeld entfernt, in `HELD`“ (Z. 1410) | Merkmal nicht genannt |

## Fragen an den User

Keine neue.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Neuer Zugang durch die Wiederholung | Keiner: Grants erfasst PAM nicht neu, und Erweiterungen bleiben angehalten |
| Bestätigter Wert am Ende des Bedarfs | Gilt in der BLF weiter als verlangt; es entsteht kein neues Entfernen |
| Reste des entfallenen Merkmals | Keine; die übrigen Stellen verweisen nur auf Nr. 4 |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb der Korrekturen, außer wo eine davon darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Kein Fehler, der den Commit hindert. F-542 bis F-544 sind je ein Satz oder Halbsatz und sollten mitgehen, F-545 ist
freigestellt.
