# Review-Report: Übernahmeaufträge und Abgleich mit open-iam 494ad8051, Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-302 bis F-319; geprüft ist der Unterschied zur Vorfassung und was
er berührt.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-494ad8051`, Basis `7ac4868`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `0faf8a2c5aa00bd25cbc652b49391b2f0a73c0fbb4615c8d84c41ccdea8ae24f` |

Verglichen wurde mit der Fassung aus dem Report `2026-12-23-uebernahmeauftraege-und-abgleich-494ad8051`. Die Architektur
ist seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `494ad8051`: `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 2, 4 und 5,
  `open-iam:SPEC-677` Nr. 2, 3, 5 und 7, `open-iam:SPEC-679` Nr. 1
- Auskunft von open-iam: Der Fall eines von Hand hinzugefügten, nicht genannten Mitglieds ist dort noch in Klärung.
- Die Abweichungen von den Vorschlägen zu F-307, F-310, F-314 und F-316 sind laut Auftrag bewusst.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-302 | behoben | Die Freigabe folgt nach dem Ende wie sonst, auch wenn der letzte Bedarf schon vorher entfallen ist |
| F-303 | behoben | Aktivieren, Deaktivieren und das unverändert gezeigte Feld sind geregelt |
| F-304 | teilweise | Die Zuordnung ist klar. `ReleaseCheck` kann sie aber nicht sehen: F-322 |
| F-305 | behoben | Bestandslauf, Löschen auch des umbenannten Objekts, Ende der Exposition erst durch zwei Personen |
| F-306 | behoben | `KEEP` zuerst, kein selbsttätiges Neuerteilen, der Bezug zur verlorenen Übernahme stimmt wieder. Neuer Rest: F-327 |
| F-307 | teilweise | PAM wartet statt abzubrechen. Das Warten erzeugt F-323, F-324, F-325 und F-328 |
| F-308 | teilweise | Beide Ausnahmen stehen da, der Folgesatz ist dadurch missverständlich: F-326 |
| F-309 | behoben | Höchstens zwei weitere, die vom Beginn zählen nicht |
| F-310 | bewusst offen | §6 nimmt nichts vorweg: Ob die Übernahme gelingt, bleibt offen. Bis dahin sicher ist es erst mit F-321 |
| F-311 | behoben | Beide Reste sind genannt |
| F-312 | behoben | Der Text nennt beide Enden des Wartens selbst |
| F-313 | behoben | Die Felder nennen alle Unterschiede, die aufgeschobenen als „folgt später“ |
| F-314 | behoben | Kein Widerspruch: Weder Spezifikation noch Lastenheft verlangen einen Bedarf mit Abwesenheit; Löschen läuft über „Letzter Bedarf“. Kein Rest von `absenceDemanded` |
| F-315 | behoben | Die Liste ist lesbar und vollständig; die Ausnahme steht am Anfang |
| F-316 | unverändert | Hinweis; laut Auftrag bleibt der Text |
| F-317 | offen | Entscheidung des Auftraggebers |
| F-318 | behoben | „Sonst ist er `FAILED`“ |
| F-319 | behoben | „kein anderer Auftrag“, „außerhalb dieser Übernahme“ |
| F-320 | offen | Folgt mit dem Commit von open-iam |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-321 | MEDIUM | Während der Übernahme kann der `DriftHandler` von PAM die Entfernung selbst auslösen. Fall: Die Bindung trägt `removeSurplus = true`. Jemand fügt während der Übernahme von Hand ein Mitglied hinzu. Ein Auftrag der Übernahme liest es und legt es PAM vor, PAM antwortet `RESTRICT`, und die BLF legt zur selben Sollversion einen Entzug an. Nimmt PAM ihn als gewöhnlichen an, wird ein Mitglied entfernt, das keine der beiden Personen gesehen hat. Weist PAM ihn als weiteren der Übernahme ab, ist `refusedAt` gesetzt, und die Übernahme scheitert. Beides nimmt vorweg, was §6 offen lässt. | `open-iam:SPEC-677` Nr. 7 c) und d); `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „ob die Übernahme trotzdem gelingt“ (§6); „Zusätzliches oder unbekannte Richtung, und die Bindung erlaubt es“ („Abweichungen“) | Erste Zeile der Tabelle in „Abweichungen“: „An der Ressource ist eine Übernahme offen“ → `REPORT_ONLY`. In §6 nennen. Das ist sicher und legt nicht fest, ob die Übernahme gelingt | Zweiter Weg umgeht die Regel |
| F-322 | MEDIUM | `ReleaseCheck` erhält nur Ressource und Sollversion, nicht den Auftrag. Die strenge Regel des Antrags trifft deshalb jeden Auftrag derselben Sollversion. Der Text begrenzt sie zeitlich nicht. Fall 1: Der Antrag wird vor dem ersten Auftrag zurückgezogen oder hinfällig. Ein älterer wartender Entzug an einer eigenen Ressource hat dieselbe Sollversion; weil der Antrag nicht in `EXECUTING` steht, erhält er `WITHDRAWN` und endet. Fall 2: Nach `ADOPTED` entscheidet eine Person `REMOVE_SURPLUS`. Der Entzug trägt noch dieselbe Sollversion und endet ebenso. Der Satz „folgen den gewöhnlichen Regeln“ lässt sich so nicht umsetzen. | `open-iam:SPEC-674` Nr. 3 (`ReleaseCheck.current`); `open-iam:SPEC-677` Nr. 2 c) | `spec/specification.md` · „`ReleaseCheck` antwortet dafür nur `RELEASED`, solange der Antrag in `EXECUTING` steht“ | Fenster festlegen: „Diese Regel gilt für die Sollversion des Antrags vom ersten angenommenen Auftrag bis zum Ende der Übernahme. Vorher, danach und ohne angenommenen Auftrag gilt die gewöhnliche.“ In diesem Fenster gibt es keine anderen offenen Aufträge, weil die BLF sie mit der Aufnahme beendet | Prüfung ohne nötige Angabe |
| F-323 | MEDIUM | Solange der Antrag in `EXECUTING` wartet, nimmt PAM an der Ressource keinen anderen Auftrag wieder auf, auch keinen Entzug. „Freigabeantrag“ sagt dagegen: „ein offener Antrag hält keinen Entzug an.“ Fall: Eine eigene Ressource wird erneut übernommen, eine frühere Erweiterung hat einen ungeklärten Ausgang, und ein Entzug steht in `QUARANTINED`. Die BLF ließe ihn mit Nachweis trotz der Sperre laufen. PAM wartet auf die Übernahme, die Übernahme auf den ungeklärten Aufruf, und der Zugang bleibt ohne Frist bestehen. Der Teil „kein `RESUME`“ stammt aus dem Vorschlag zu F-307 und war dort zu weit gefasst. | `open-iam:SPEC-677` Nr. 3 e); `LH-FA-10` | `spec/specification.md` · „keinen anderen Auftrag mit `RESUME` wieder auf“; „ein offener Antrag hält keinen Entzug an“ | Auf eine Ressource ohne Eigentumsnachweis begrenzen; dort bewirkt `RESUME` ohnehin nichts. An einer eigenen gehen Entzüge vor, und die Übernahme wartet | Entzug wartet auf Erweiterung |
| F-324 | MEDIUM | PAM liest die Vorschau nur vor dem ersten Aufruf erneut. Seit PAM wartet, können zwischen erstem und wirksamem Aufruf Stunden liegen. Fall: Ein Betreiber entfernt in dieser Zeit von Hand ein Mitglied, das „bleibt“. Beim nächsten Aufruf vergleicht PAM nicht mehr, und die Übernahme fügt es wieder hinzu. Bestätigt ist das nur für eine Entfernung **während** der Übernahme; hier hatte sie noch nicht begonnen. | Entscheidung des Auftraggebers; Auskunft von open-iam; `open-iam:SPEC-675` Nr. 5 c) | `spec/specification.md` · „vor dem ersten auch die Vorschau durch erneutes Lesen“ | „solange noch kein Auftrag angenommen ist, vor jedem Aufruf auch die Vorschau durch erneutes Lesen“ | Prüfung veraltet beim Warten |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-325 | LOW | Zwei Regeln zum Warten widersprechen sich. Vor jedem Aufruf prüft PAM Voraussetzung 1, also auch „kein anderer Auftrag läuft“ und „kein Ausgang ungeklärt“; weicht etwas ab und gibt es keinen Auftrag, ist der Antrag hinfällig. „Kein Auftrag entstanden“ sagt für genau diese beiden Fälle: warten. | Maintainability | `spec/specification.md` · „Weicht etwas ab, auch Kennung“; „wartet und ruft nach erneuter Prüfung wieder auf“ | Beim ersten Satz ergänzen: „Läuft allein noch ein anderer Auftrag oder ist ein Ausgang ungeklärt, wartet PAM.“ | Widerspruch zweier Regeln |
| F-326 | LOW | „Deckt die Freigabe einen davon nicht“ folgt jetzt direkt auf die beiden Ausnahmen und liest sich, als seien diese gemeint. Gemeint sind die getragenen Entzüge. Auch „beide bleiben geschuldet“ stimmt für das Löschen nicht: Mit der Aufnahme endet die Löschfreigabe, und bei lebendem Bedarf ist kein Löschen mehr geschuldet. Beim zurückgehaltenen Entzug fehlt, dass die Vorschau ihn als nicht enthalten zeigt. | `open-iam:SPEC-675` Nr. 5 d) (2) und Absatz zur Löschfreigabe | `spec/specification.md` · „Zwei trägt er nicht“ | Reihenfolge tauschen: erst „Deckt die Freigabe einen getragenen nicht …“, dann die Ausnahmen; geschuldet bleibt der zurückgehaltene, und die Vorschau zeigt ihn als „nicht enthalten“ | Bezug unklar |
| F-327 | LOW | Nach `KEEP` verwirft PAM den alten Löschauftrag. Das ist unnötig, weil `KEEP` ihn schon überholt, und kann schaden: Trägt er neben dem Löschen einen eigenen geschuldeten Entzug, gibt `DISCARD` ohne lebenden Bedarf auch diesen auf. Der neue Auftrag, den die BLF nach `KEEP` dafür anlegt, hat dann nach dem Wortlaut des Vertrags nichts mehr zu entfernen. PAM führt den Entzug weiter als Exposition, ausgeführt wird er aber nicht. | `open-iam:SPEC-675` Nr. 2 c) (5); `open-iam:SPEC-677` Nr. 2 b) und Nr. 5 | `spec/specification.md` · „verwirft danach einen Auftrag dieser Behandlung“ | Das Verwerfen streichen. Steht der alte in `QUARANTINED`, beendet ihn `RESUME` mit `ORDER_SUPERSEDED`, ohne etwas aufzugeben; `ORDER_DECISION` braucht die Person dann nicht | Verwerfen gibt zu viel auf |
| F-328 | LOW | Einen wartenden Antrag in `EXECUTING` kann allein die antragstellende Person zurückziehen; ersetzbar ist er nicht. Fall: Der Ausgang eines Aufrufs lässt sich nicht klären, und sie ist abwesend. Solange sich nichts am Inhalt ändert, kann niemand den Antrag beenden. | `SPEC-037` | `spec/specification.md` · „Abweichend davon kann die antragstellende Person“ | Jede Person zulassen, die Übernahmen stellen oder freigeben darf; das Zurückziehen erweitert nichts | Ausweg an eine Person gebunden |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-329 | INFO | Für die Umsetzung: Das Zurückziehen und die Annahme eines Auftrags müssen sich über dieselbe Zeile des Antrags ausschließen. Sonst liest der Rückzug „kein Auftrag“, während ein laufender Aufruf einen annimmt. `refusedAt` läuft dagegen in eigener Transaktion und darf an dieser Sperre nicht hängen bleiben (F-298). Ein eigener Datensatz für `refusedAt` löst beides. | `SPEC-037` | `spec/specification.md` · „danach nimmt PAM zu ihm keinen mehr an“ | Umsetzung |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Liste zu `ProvisioningAuthority` | Kein Widerspruch zu Restore, „Letzter Bedarf“ und den Abschnitten, auf die sie verweist |
| „Verlorene Kennung“ | Kein Widerspruch zu „Fehlen im Ziel feststellen“ und `SPEC-039`; die strengere Regel ist als Ausnahme erkennbar |
| Ausgänge in `SPEC-037` | `ADOPTED`, `FAILED`, `STALE` und `WITHDRAWN` schließen einander aus; ein verspäteter Aufruf legt nach jedem Ende keinen Auftrag mehr an |
| Zurückziehen gegenüber `SPEC-034` | Die Abweichung ist ausdrücklich |
| Feste Entscheidungen | Eine Berührung, F-324; sonst kein Widerspruch |

## Nicht geprüft

- Unveränderte Teile der Spezifikation, soweit keine Korrektur sie berührt.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 4 |
| LOW | 4 |
| INFO | 1 |

Von F-302 bis F-319 sind zwölf behoben, drei teilweise (F-304, F-307, F-308); F-310, F-316 und F-317 sind bewusst offen
oder unverändert.

## Verdikt

**Aus Review-Sicht noch nicht freigebbar.** F-321 bis F-324 sind vor dem Commit zu klären, jeweils mit einem Satz oder
einer Tabellenzeile. Drei der vier gehen auf das neue Warten und auf die Zuordnung der Aufträge zurück. Danach genügt
eine Prüfung der geänderten Stellen.
