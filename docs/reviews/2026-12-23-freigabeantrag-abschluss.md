# Review-Report: freigabeantrag, Abschluss — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zum Rest von F-157 und zu F-166 bis F-168 gegen Lastenheft und externen
Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `5340cfc36bbe8cb31a81e5a0bef77849630c054bbdbb8a91c54f4495cf9a62b1` |
| `spec/architecture.md` (unverändert) | `e73ac1235a3cf113b92662047bf2cff737ffe29dbf4546155546688a05ae60e0` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-freigabeantrag-bestaetigung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-03`,
  `LH-FA-10`, `LH-FA-18`, `LH-QA-04`
- Externer Vertrag open-iam `1ef8d8a37`: `open-iam:SPEC-443`, `open-iam:SPEC-675` Nr. 5 und 7
- `AGENTS.md` (Hard Rules)
- Neue Findings nur, soweit sie durch diesen Diff entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-157 | behoben | Weder das Stellen noch eine Vorlage nach Schritt 4 berührt eine in der BLF `ACTIVE` Bindung |
| F-166 | behoben | Schritt 4 schließt die erneute Vorlage bei `ACTIVE` aus; `SPEC-006` nennt für Änderungen allein den Antrag |
| F-167 | behoben | PAM hält Erweiterungen selbst nach dem neuen Wert an; der alte Wert bei einem Ausfall von PAM ist benannt |
| F-168 | behoben | Die Folge einer unbekannten Antwort ist festgelegt, auch für die Nachfolge. Folgen: F-169 bis F-171 |

## Trägt die Wiederholung mit derselben `commandId`?

Ja, wenn der erste Aufruf gewirkt hat; `approveBinding` folgt `open-iam:SPEC-443` (`open-iam:SPEC-675` Nr. 5).

| Lage | Ergebnis |
|---|---|
| Erster Aufruf hat gewirkt | trägt; die Wiederholung liefert das erste Ergebnis ohne erneute Prüfung von Version und Zustand (Nr. 4) |
| Erster Aufruf hat nicht gewirkt | Die Wiederholung wird vollständig neu geprüft und kann jetzt erst wirken (Nr. 5); siehe F-169 |
| Bindung nach der Wirkung wieder gesperrt | Die Wiederholung liefert weiter das alte Ergebnis; siehe F-170 |
| Freigebende Person nicht mehr berechtigt | trägt; die BLF weist ab, eine berechtigte Person klärt über `binding` |
| Aufzeichnung abgelaufen oder nach einem Restore verloren | trägt; der erwartete Revisionsstand passt nicht mehr, die BLF weist ab (Nr. 10), dann Klärung über `binding` |
| Nachfolge | trägt; mit dem ersten Ergebnis folgt der Übergang der Grants |

## Neue Findings — MEDIUM

### F-169 — MEDIUM

- **Befund:** Hat der erste Aufruf nicht gewirkt, ist die Wiederholung selbst die Freigabe. Der Text verlangt davor
  keinen Vergleich und schließt ihn danach aus. Was sich seit dem ersten Aufruf geändert hat, hält die Freigabe damit
  nicht auf, soweit es nur PAM weiß. Am Ergebnis ist nicht erkennbar, welcher der beiden Aufrufe gewirkt hat.
- **Szenario:** Nach einem Versionswechsel gibt B den Antrag frei. Die Datenbank der BLF fällt aus, der Aufruf wirkt
  nicht, und PAM kennt die Antwort nicht. Inzwischen sperrt C den Adapter wegen Verdachts gegen seinen Code. Die Bindung
  ist in der BLF `PROPOSED`; `blockBinding` ruft PAM nur für `ACTIVE` Bindungen auf, der Revisionsstand bleibt also
  gleich. PAM wiederholt, die BLF gibt frei, und PAM behandelt den Antrag als ausgeführt. Der verdächtige Connector
  führt danach offene Entzüge mit Schreibzugangsdaten aus, obwohl die Sperre jeden Aufruf unterbinden soll. Ebenso wirkt
  ein Antrag, den A in dieser Zeit zurückgezogen hat.
- **Abgrenzung:** Erweiterungen hält `BINDING_REVALIDATION` weiter an. Ein ersetzter Antrag wirkt nicht, weil die neue
  Vorlage den Revisionsstand erhöht.
- **Quelle:** `LH-FA-18`, `LH-QA-04`; `open-iam:SPEC-443` Nr. 5
- **Pfad:** `spec/specification.md` · „War er erfolgreich, ist der Antrag ausgeführt, ohne dass PAM seinen Inhalt“
- **Klasse:** Prüfung vor der Wirkung umgangen

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-170 | LOW | Die Wiederholung liefert den Zustand des ersten Aufrufs, nicht den jetzigen. `SPEC-006` hält in `state` den „Stand der letzten Antwort der BLF“. Wurde die Bindung nach der Wirkung wieder gesperrt, führt PAM sie dann als `ACTIVE`, bis es `binding` liest oder die BLF etwas abweist. | `open-iam:SPEC-443` Nr. 4 | `spec/specification.md` · „erhält das erste Ergebnis, wenn er gewirkt hat“ | Aussage und Verfahren weichen ab |
| F-171 | LOW | Die Wiederholung muss auch nach einem Neustart von PAM gelingen. Dass PAM die `commandId` vor dem Aufruf dauerhaft festhält oder aus dem Antrag ableitet, steht nicht da; `ApprovalRequest` nennt sie nicht. | `LH-QA-04` | `spec/specification.md` · „Aufruf mit derselben `commandId`“ | Regel nicht umsetzbar |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Schritt 4 und Schritt 6 gegen „Rückweg“, Aktualisierung und Nachfolge | geprüft, ohne Befund; dort ist die vorzulegende Bindung nie `ACTIVE` |
| Schritt 9 gegen `open-iam:SPEC-677` Nr. 6 | geprüft, ohne Befund |
| `SPEC-017` · Zitat von `open-iam:SPEC-443` | geprüft, ohne Befund |
| `spec/architecture.md` gegen die geänderten Schritte | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-169 bis F-171.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 0 |

F-157 und F-166 bis F-168 sind behoben.

**Finding-Klassen dieses Laufs:** Prüfung vor der Wirkung umgangen · Aussage und Verfahren weichen ab (nach F-167
erneut) · Regel nicht umsetzbar (nach F-162 erneut)

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` allein wegen F-169. Der Weg über die `commandId` trägt; offen ist
nur der Fall, in dem erst die Wiederholung wirkt.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
