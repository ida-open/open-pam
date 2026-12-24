# Review-Report: Schlussprüfung zu vermittelten Sitzungen — 2026-12-24

**Review-Art:** Spezifikation — Nachprüfung der Korrekturen zu F-664 bis F-670 und der Stellen, die sie berühren, gegen
Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `sitzungen-entwurf`, Basis `98b0f63`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `e5e194bf8ed35f7300f7050e8812e7f7f3d366afa3e5f7555e198ba04d5b800a` |
| `spec/architecture.md` | `ee0d4e953658cce5f0b2d88539d6b75a15fdbb5ef25f6273fa57162a01d1adbd` |
| `spec/specification.md` | `adbaaa4cca9bd3a945943cfe14eabffa43432bd8ac26835f61290238b9ee8ba0` |

ADR und Architektur sind gegenüber der Drittprüfung unverändert. Alle drei Dateien waren zu Beginn und am Ende gleich.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-sitzungen-drittpruefung`, der Prüfauftrag und die acht Entscheidungen des Users
- Aus der Spezifikation LH-FA-08.a, `SPEC-053`, `SPEC-063` und `SPEC-065` bis `SPEC-068`, die geänderte Stelle in
  LH-FA-06.a sowie „Zuordnung nicht lesbar“ in LH-FA-18.a
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-664 | behoben | Schritt 5 verlangt ein `observe`, das nach dem Festhalten des Zustands und nach der letzten Beobachtung begann |
| F-665 | behoben | `REFUTED`, wieder führen, zurückziehen und beenden. Zu weit gefasst ist der Zusatz für `MISSING`: F-671 |
| F-666 | behoben | Abstand ein Viertel von `maxEnvironmentAge`, Lücke der ganze Wert |
| F-667 | im Kern behoben | `accountName` ist für `SessionView` festgelegt. Rest: F-672 |
| F-668 | behoben | Bestätigung in beiden Schemata und Verweis in LH-FA-06.a; die neue Fassung ersetzt meinen Vorschlag gleichwertig. Hinweis: F-673 |
| F-669 | behoben | Zuordnungen an Zulassungen zählen, auch in `SPEC-063` |
| F-670 | behoben | Nach dem ersten vollständigen `observe` gilt „Ende einer Zulassung“; `deadline` ist bestimmt |

## Die Fragen des Auftrags

- **F-664 an den übrigen Stellen:** Die Regel steht allgemein und gilt damit auch für „Fehlende Sitzung“, „Ungeklärte
  Zulassung“ und den Restore. Ein Zustand ohne Ausgang entsteht nicht: Wechselt der Zustand während einer Abfrage,
  entscheidet die nächste; wiederholtes `withdraw` und `terminate` ändert ihn nicht. Im Restore beginnt das erste
  `observe` ohnehin nach allem, was die Sicherung festhält.
- **F-665:** Zulassung und Sitzung haben nach der Rückkehr eine Folge, passend zu `SPEC-039`. Der Zusatz für `MISSING`
  braucht eine Grenze (F-671).
- **F-668, neue Fassung statt Einzelbestätigung:** Trägt. Das Konto bleibt gesperrt, bis die neue Fassung freigegeben
  ist; das verlangt zwei Personen, also nicht weniger als mein Vorschlag, und keine neue Rolle.
- **F-670 (a):** Die Fassung mit dem ersten vollständigen `observe` trägt. Liegt die letzte Abfrage der Sicherung länger
  als `retention` zurück, folgt weiter `MISSING`, sonst `CLOSED`.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-671 | LOW | **Fehler.** Der Zusatz für `MISSING` lässt sich so lesen, dass PAM jede wieder sichtbare Sitzung beendet, auch ohne Feststellung durch Personen. Fall: Der Adapter kann das Ende einmal nicht belegen und lässt die Sitzung weg, PAM führt sie als `MISSING`. Die nächste Abfrage zeigt sie wieder als laufend, Grant und `notAfter` gelten noch. PAM bricht eine berechtigte Sitzung ab. Liest man den Zusatz enger, fehlt für diesen Fall der Zustand: „Fehlende Sitzung“ nennt nur ihr Ende und die Feststellung. | `LH-FA-08`; `SPEC-067` | `spec/specification.md` · „das gilt auch für eine `MISSING` Sitzung“ (Z. 685); `spec/specification.md` · „bleibt Exposition, bis `observe` ihr Ende zeigt oder zwei nicht begünstigte“ (Z. 674) | Den Zusatz auf Sitzungen beschränken, deren Ende festgestellt war. In „Fehlende Sitzung“ ergänzen: „Zeigt `observe` sie vorher wieder als laufend, ist sie wieder `ACTIVE`, und es gelten die Regeln für laufende Sitzungen; war ihr Ende schon angeordnet oder fällig, beendet PAM sie.“ | Berechtigte Sitzung |
| F-672 | LOW | **Fehler.** Ein leeres `accountName` hat in `SessionView` zwei Bedeutungen: Die Ressource selbst ist das Konto, oder der Adapter kann es nicht feststellen. Unterscheiden soll das `code`, den es aber nur einmal je Antwort gibt. Fall: Bei Sitzung A ist das Konto nicht feststellbar, bei B meldet sich der Vermittler statt mit `deploy` mit der Ressource selbst an. Beide Felder sind leer, `code` ist gesetzt. PAM kann die Abweichung bei B nicht von der Lücke bei A trennen. Das geht auf meinen Vorschlag zu F-667 zurück. | `SPEC-068` | `spec/specification.md` · „lässt er das Feld leer und nennt den Grund in `code`“ (Z. 3414) | In `SessionView` eine Liste `undetermined` mit den Werten `PRINCIPAL`, `RESOURCE` und `ACCOUNT` statt der Angabe in `code` | Zweideutiges Feld |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-673 | INFO | **Ergänzung.** `confirmedDistinct` ist eine Liste von Namen. Namen wie `root` gibt es an vielen Ressourcen; später ist nicht erkennbar, welches Konto bestätigt wurde. Vorschlag: je Eintrag Bindung, `resourceKey` und Name. | `SPEC-053`, `SPEC-065`; `LH-FA-16` | `spec/specification.md` · „`confirmedDistinct` nennt die Zielkonten von Sitzungsregeln“ (Z. 3107); `spec/specification.md` · „`confirmedDistinct` nennt die eigenen Zielkonten ohne `account`“ (Z. 3284) | Nachweis |

## Fragen an den User

Keine.

## Nicht geprüft

- Stellen, die seit der Drittprüfung unverändert sind und die Korrekturen nicht berühren.
- Notfallzugriff (`LH-FA-09`), konkrete Vermittler, ein Build, Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Bereit für den Commit auf diesem Zweig. F-671 und F-672 sollten vor dem Merge nach `main` behoben sein; beide sind auf
wenige Zeilen begrenzt. F-673 ist freigestellt.
