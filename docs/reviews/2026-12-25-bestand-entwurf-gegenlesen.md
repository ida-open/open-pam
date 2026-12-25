# Review-Report: Gegenlesen zu effektiven Rechten und Bestandsaufnahme — 2026-12-25

**Review-Art:** Plan und Spezifikation — Bearbeitung von F-913 bis F-920 aus
[2026-12-25-bestand-entwurf-nachpruefung.md](2026-12-25-bestand-entwurf-nachpruefung.md) in der Spezifikation, gegen
Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `bestand-entwurf`, Basis `1e83bc5`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2a19c21a23b351aae525347c07465cc227bd16ad1e2bf58d0b62e726f5397cf2` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `f33c6d902c114b9d71feef63af739f2f55e4b5fc4cad25f063f2f542dabaeb4d` |
| `spec/specification.md` | `f4233aac7ed2190033588c0d012b2a3b7897d05499547a30d4273064d6d05544` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, die Entscheidungen des Users, der Report der Nachprüfung
- Die geänderten Stellen in LH-FA-05.a, 09.a, 14.a und 17.a, `SPEC-001`, `SPEC-034`, `SPEC-090`, `SPEC-122` und
  `SPEC-123`; dazu LH-FA-18.a, Schritt 6, LH-FA-18.b (Nachfolge) und `SPEC-116`
- Die drei Fragen sind noch nicht entschieden. Geprüft ist die Umsetzung meiner Vorschläge, zu Frage 1 der geänderte.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-913 bis F-920

| ID | Stand | Hinweis |
|---|---|---|
| F-913 | behoben | Beide Bindungen werden gefragt; das trifft auf das fehlende alte Profil: F-921 |
| F-914 | behoben | `member` bleibt gleich; das passt zu `PTC-CT-08` |
| F-915 | im Kern behoben | Der Antrag bleibt gültig; Platz für das Ergebnis fehlt: F-922 |
| F-916 | behoben | Sperre nur bei `RIGHTS_BOUNDED`; Klasse und mehrere neue Namen sind möglich |
| F-917 | behoben | Die Art bleibt an diesen Konten `FOREIGN` |
| F-918 | im Kern behoben | Angabe ist unabhängig von `RIGHTS_OBSERVATION`; Klasse F-923 |
| F-919 | im Kern behoben | Eintrag steht in der Tabelle; `transition` F-924 |
| F-920 | behoben | — |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| `STALE` | Endende Grants und geänderte Zuordnungen machen den Antrag nicht mehr hinfällig |
| `approvedBy` | Bleibt bei übersetzten Abbildungen gleich; die freigebende Person sieht geänderte Namen mit der Nachfolge |
| Gesperrter Adapter | Der Regelweg bleibt offen: `SPEC-122` ruft den Adapter nicht auf, sein Profil ist ohne Code lesbar; ausgebaut: F-921 |
| Gesperrter Adapter mit `RIGHTS_BOUNDED` | Bleibt offen: Die Grants enden, ihre Entzüge gehen auf die neue Bindung über |
| Vergleichstabelle in LH-FA-17.a | Geht auf: Restore vor den Übergang ergibt einen abweichenden Prüfwert, der Grant endet; danach stimmt er |
| Klasse ohne stabile Kennung | Kein Grant, der einem Konto des Empfängers ein Recht gibt; die Bindung bleibt möglich, wie Entscheidung 3 es verlangt |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Ein Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-921 | MEDIUM | **Fehler.** Bei der häufigsten Nachfolge kann die Zuordnung an der alten Bindung nie lesbar sein. Lesbar ist sie nur, wenn das Profil die Klasse in `stableAccountKeys` nennt. Von einem Adapter ist aber nur eine Version einbindbar, und Vorlage und Freigabe folgen nach dem Austausch. Fall: Version 2 löst Version 1 ab, weil sich Klassen geändert haben. Beim Vorlegen gibt es das Profil von Version 1 nicht mehr. Die Zuordnung an der alten Bindung gilt als nicht lesbar, und jeder Grant mit einem Konto des Empfängers endet mit dem Übergang. Ebenso, wenn ein gesperrter Adapter schon ausgebaut ist. | LH-FA-18.b, „Nachfolge“ und „Dauerhaft gesperrter Adapter“; F-913, F-918 | `spec/specification.md` · „Sonst, auch wenn eine Zuordnung nicht lesbar ist, endet der Grant mit dem Übergang“ (Z. 423); `spec/specification.md` · „nicht nennt, gilt die Zuordnung als nicht lesbar“ (Z. 5449); `spec/specification.md` · „Freigabe folgen unmittelbar danach. Dazwischen trägt die alte Bindung die Versionssperre“ (Z. 3195) | In `SPEC-122`: „Das zählt, wenn PAM ein Konto festhält. Für ein schon festgehaltenes Konto fragt PAM `accountsOf` und `ownerOf` weiter, auch wenn das Profil der alten Bindung nicht mehr vorliegt.“ Die Angabe wurde beim Entstehen geprüft; an der neuen Bindung gilt sie wie sonst | Nachfolge |

## Findings — LOW

Alle drei sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-922 | LOW | **Fehler.** Was die freigebende Person zuletzt sah, hat keinen Platz im Antrag. Für hinzugekommene Entzüge gibt es `addedRemovals`, für geänderte Konten und endende Grants kein Feld. Fall: PAM stürzt nach dem Aufruf der BLF ab, der Antrag ist `EXECUTING`. Danach stellt PAM fest, dass die Freigabe gewirkt hat, und holt den Übergang nach. Welche Kennungen und welches Ende freigegeben waren, ist nicht mehr zu sehen. | F-915; LH-FA-18.a, Schritt 6, „Unbekannte Antwort der BLF“ | `spec/specification.md` · „und jeden Grant, der dadurch endet, und hält beides mit der Freigabe fest“ (Z. 4069); `spec/specification.md` · „addedRemovals: List<Text>“ (Z. 3999) | In `ApprovalRequest` neben `addedRemovals`: `successionAccounts: Map<Text, Text>?` und `endedGrants: Set<UUID>`, gefüllt mit der Entscheidung. Der Übergang nutzt allein sie; ein Grant, der danach endet, bleibt beendet | Schema |
| F-923 | LOW | **Fehler.** Zu welcher Klasse ein Konto gehört, erfährt PAM nicht. `stableAccountKeys` gilt je Klasse, `accountsOf` nennt aber nur Kennungen je Bindung. Fall: Eine Bindung verwaltet Rollen und kennt lokale Konten mit stabiler Kennung und Verzeichniskonten ohne. Der Grant nennt die Klasse der Rolle. Ob die Zuordnung als lesbar gilt, hängt davon ab, welche Klasse gemeint ist. | F-918 | `spec/specification.md` · „AccountsResult = ACCOUNTS { accountKeys: Set<Text> }“ (Z. 5444); `spec/specification.md` · „jede Klasse, deren Ziel Konten eine stabile Kennung“ (Z. 3444) | „`stableAccountKeys` nennt die Klasse des Teils, der einem Konto ein Recht gibt (`class` in `SPEC-088`), und nur, wenn alle Konten, die er treffen kann, eine stabile Kennung haben.“ Dann genügt der Vertrag, wie er ist | Vertrag |
| F-924 | LOW | **Fehler.** Welchen `transition` der Übergang im Protokoll trägt, steht nicht da. `CONFIRMED` läge nahe, zählt aber beim Abgleich als Bestätigung des Gegenstands durch eine Person und ersetzt die Deckung eines früheren Abschnitts. Fall: Nach einem Restore ist ein Grant noch einzeln zu bestätigen, der frühere Zeitraum war nicht gedeckt. Trägt der spätere Übergang `CONFIRMED`, gilt er beim nächsten Restore als bestätigt. | F-919; LH-FA-17.a, „Gedeckt“ | `spec/specification.md` · „Übergang bei einer Nachfolge (LH-FA-18.b) mit neuem Prüfwert und den neuen Teilen“ (Z. 2004); `spec/specification.md` · „der jüngere nennt schon die Bestätigung des Gegenstands“ (Z. 2104); `spec/specification.md` · „transition: OPENED“ (Z. 5370) | In `SPEC-116`: „Ein Übergang ist `SET` mit der nächsten `revision`. Er ersetzt Teile und Prüfwert, bestätigt den Gegenstand aber nicht.“ | Restore |

## Findings — INFO

Keine.

## Fragen an den User

Keine neuen. Offen sind weiter die drei Fragen aus Erst- und Zweitprüfung; ohne Antwort darauf steht der Text unter
Vorbehalt.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 3 | 3 | 0 |
| INFO | 0 | – | – |

## Verdikt

Vor dem Merge zu beheben ist F-921; F-922 bis F-924 sind kleine Ergänzungen an Schema und Text. Werden alle vier wie
vorgeschlagen umgesetzt und entscheidet der User die drei Fragen im Sinn der Vorschläge, ist aus meiner Sicht keine
weitere Prüfrunde nötig.
