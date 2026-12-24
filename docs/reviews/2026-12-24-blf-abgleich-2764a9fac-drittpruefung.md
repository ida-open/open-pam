# Review-Report: Abgleich mit open-iam 2764a9fac, dritte Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf „Mit Rest stilllegen“ Nr. 2 und die Lesung in Nr. 4 (Korrekturen zu
F-520 bis F-526), gegen den Vertrag, das Lastenheft und die Hard Rules.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-2764a9fac`, Basis `a994a92`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `d783a79fd3e0c5123e61ddcc05b62bd5b1d097eca9f733ccc339a3020b287167` |

**Vertrag:** open-iam `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-blf-abgleich-2764a9fac-zweitpruefung` und der Prüfauftrag
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-520 | behoben | Der zuletzt bestätigte Wert ist PAM bekannt; ohne einen entfällt das Feld |
| F-521 | teilweise | Wartet der Auftrag auf die Absicherung, geht es weiter. Dieselbe Sackgasse bleibt, wenn erst der neue Auftrag nicht bestätigt werden kann: F-527 |
| F-522 | behoben | Der kurze Weg verlangt jede festgehaltene Wirkung als bestätigt |
| F-523 | als Grenze benannt | Wirkung gering: Die Stilllegung stockt, es öffnet sich nichts, und der Abbruch bleibt. Die Klärung mit open-iam liegt beim User |
| F-524 | behoben | Die Reihenfolge der vier Schritte ist eindeutig |
| F-525 | weitgehend behoben | Festgehalten und gezeigt; über Neubeginn und Abbruch hinweg nicht gesichert: F-528 |
| F-526 | behoben | Jeder andere Ausgang der Lesung ist gleich behandelt |

## Die Fragen des Auftrags

- **Kann „beginnt Nr. 2 von vorn“ endlos laufen?** Nicht aus sich heraus. Jeder Neubeginn setzt voraus, dass eine nicht
  gesicherte Verbindung wieder gesichert wird; danach laufen die Entzüge, und jeder Durchlauf hat weniger offen. Nur
  eine ständig wechselnde Verbindung wiederholt ihn, und dann bleibt der Abbruch.
- **Stimmt es mit dem Abbruch überein?** Vor der Sperre beginnt PAM neu, nach der Sperre wird abgebrochen. Das ist
  richtig, weil unter der Sperre kein Entzug läuft. Beim Grundbedarf weichen beide voneinander ab: F-528.
- **Entstehen neue Zugriffe?** Nein. Grants erfasst PAM nicht neu, der Grundbedarf gibt keinen Zugang, und Erweiterungen
  bleiben angehalten, weil `BINDING_RETIRING` weiter besteht. Höchstens entsteht ein noch ausstehendes Konto ohne
  Zugang.
- **Wird das Festgehaltene auf jedem Weg gezeigt?** Auf dem Weg über Sperre, Nr. 3 und Nr. 5 ja. Der kurze Weg steht nur
  offen, wenn alles bestätigt ist. Neubeginn und Abbruch: F-528.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zertifikat abgelaufen, Begrenzungsfeld wartet auf die Absicherung | Schritt 2 entfällt dafür, Bedarf endet, PAM sperrt: geht auf |
| Danach Zertifikat vor der Sperre erneuert | Neubeginn, Wert wird bestätigt, Entzüge laufen: geht auf |
| Ziel erreichbar, letzter Ablauf abgewiesen | Früherer Wert bestätigt, Bedarf endet: geht auf, vorbehaltlich der Grenze zu `HELD` |
| Ziel dauerhaft abgeschaltet, letzter Ablauf nie bestätigt | Warten ohne Ende: F-527 |
| Ablauf abgewiesen, danach Zertifikat abgelaufen | Warten ohne Ende: F-527 |
| Nur eine Schutzwirkung offen | Sperre, Anzeige und zwei Personen: geht auf |
| Lesung scheitert beim Sperren mit Zeitüberschreitung | Personen sehen das Ergebnis und dürfen bestätigen: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-527 | MEDIUM | **Fehler, Sackgasse.** Schritt 2 wartet auf die Bestätigung der BLF und nennt **kein Ende**, wenn sie nicht kommen kann. Fall: Das Ziel ist dauerhaft abgeschaltet, der letzte Ablauf wurde nie bestätigt, sein Auftrag steht in `QUARANTINED`, wartet also nicht auf die Absicherung. PAM zeichnet den früheren Wert auf. Der neue Auftrag scheitert ebenso beim Lesen und endet in `QUARANTINED`; `RESUME` ist ab Nr. 1 ausgeschlossen. PAM wartet weiter, und der Bedarf endet nie. Dasselbe geschieht, wenn das Ziel den Wert früher abgewiesen hat und danach das Zertifikat abläuft: Der neue Auftrag wartet dann auf die Absicherung, die Bedingung wurde aber schon vorher geprüft. Die benannte Grenze nennt allein `HELD`. Nötig ist das Warten hier nicht, denn das spätere Entfernen scheitert am selben Hindernis und gilt damit als nicht mehr ausführbar. | `LH-FA-18`; Vertrag: `open-iam:SPEC-119` Nr. 3, `open-iam:SPEC-675` Nr. 7 f) (2), `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „PAM wartet auf die Bestätigung der BLF“ (Z. 1403); `spec/specification.md` · „wartet sein Auftrag nicht auf die Transportabsicherung, zeichnet PAM den Wert auf“ (Z. 1401); `spec/specification.md` · „Ab dieser Prüfung nimmt PAM an der Bindung keinen Auftrag mit `RESUME` wieder auf“ (Z. 1390) | „PAM wartet, bis die BLF ihn bestätigt oder der neue Auftrag in `QUARANTINED` steht oder auf die Transportabsicherung wartet; dann geht es mit Schritt 3 weiter.“ Bleibt das Entfernen danach doch in `HELD`, gilt die genannte Grenze | Warten ohne Ende |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-528 | LOW | **Ergänzung.** Eine festgehaltene **Verengung** kann verloren gehen. (a) Neubeginn: Im ersten Durchlauf hält PAM fest, dass der engere Wert aufgegeben ist. Beginnt Nr. 2 von vorn, ist der frühere Wert bestätigt, und nichts zeigt mehr auf den engeren; ob das Festgehaltene bleibt, steht nicht da. (b) Abbruch: Er setzt allein die Schutzmaßnahmen wieder ein. Der Grundbedarf fehlt danach oder nennt den späteren Ablauf, obwohl die letzte Freigabe den kürzeren verlangte. Beim Neubeginn in Schritt 3 erfasst PAM den Grundbedarf dagegen neu. Neue Zugriffe entstehen in keinem Fall; ein nicht entzogener bleibt aber länger gültig, als freigegeben war. | `LH-FA-10`, `LH-FA-18` | `spec/specification.md` · „War der nicht bestätigte Wert enger, hält PAM das wie eine nicht bestätigte Schutzwirkung fest“ (Z. 1405); `spec/specification.md` · „PAM Grundbedarf und Schutzmaßnahmen neu und beginnt Nr. 2 von vorn“ (Z. 1409); `spec/specification.md` · „setzt PAM schon beendete Schutzmaßnahmen zuerst wieder ein“ (Z. 1455) | Sagen: Festgehaltenes bleibt bei einem Neubeginn stehen, bis es bestätigt ist. Der Abbruch erfasst auch den Grundbedarf wieder, mit dem Wert, den die letzte Freigabe verlangte | Festgehaltenes nicht durchgängig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-529 | INFO | **Ergänzung.** Woran PAM vor der Sperre erkennt, dass die Verbindung wieder gesichert ist, steht nicht da. Nach Nr. 4 sagt die eigene Lesung über den Weg der BLF wenig. Vor der Sperre laufen die Aufträge noch; maßgeblich sollte sein, dass keiner mehr mit `TRANSPORT_NOT_SECURED` wartet. | `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „Wird eine vorher nicht gesicherte Verbindung vor der Sperre wieder gesichert“ (Z. 1408) | Merkmal nicht genannt |

## Fragen an den User

Keine neue. Die beiden bekannten Fragen, zur Lockerung nach der Freigabe und zu `HELD` an open-iam, sind unverändert
offen.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Anhalten vor jeder Änderung | Schritt 1 geht allen anderen voraus |
| Lesung in Nr. 4 | Kein Fall mehr ohne Folge, keine Sackgasse |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb von Nr. 2 und der Lesung in Nr. 4, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

Vor dem Commit ist F-527 zu beheben; ein Satz in Schritt 2 genügt. F-528 und F-529 sind ebenso kurz und sollten
mitgehen. Werden die Vorschläge so übernommen, ist keine weitere Prüfrunde nötig.
