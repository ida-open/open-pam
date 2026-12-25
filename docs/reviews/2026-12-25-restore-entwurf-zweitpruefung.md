# Review-Report: Zweitprüfung zu Neustart und Restore — 2026-12-25

**Review-Art:** Plan und Spezifikation — Korrekturen zu F-847 bis F-865 und deren Folgen, gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `restore-entwurf`, Basis `2901d30`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `534a5d37f4af80de43972327c14e0e001b4d89620d55cc83f1252a75847758d9` |
| `docs/plan/adr/README.md` | `c2e763235e334072139cb112a3d0c013d09f7a47c2673abe9aee8c552ebf3eed` |
| `spec/architecture.md` | `51601c53ec289a689fe798405f5654f4983be83301dfea3e0c31ef87dbefdffe` |
| `spec/specification.md` | `2b2a5e4ef6911c40da64db9f514657bcb3c007f85089bf6738214a9ae0974528` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den abweichenden Umsetzungen, `git diff HEAD`, `AGENTS.md`, der
  [erste Bericht](2026-12-25-restore-entwurf.md) und seine Grundlagen
- Aus der Spezifikation LH-FA-17.a, `SPEC-116` bis `SPEC-121`, aus LH-FA-18.a „Pflichten der Fachdomäne“,
  „Freigabesperren“ und „Restore“, dazu die Absätze „Restore“ in LH-FA-02.a, 06.a bis 09.a und 15.a
- Aus open-iam am Stand `061dc64fe` SPEC-674 Nr. 3 e), 675 und 677 Nr. 6
- Über die zwei Fragen des ersten Berichts hat der User noch nicht entschieden. Geprüft ist unter der Annahme, dass
  meine Vorschläge gelten.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-847 | im Kern behoben | Schlussmarke trägt; bei unvollständigem Abschnitt: F-869 |
| F-848 | behoben | Reihenfolge und zweiter Vergleich; Bezug auf den Start: F-873 |
| F-849 | teilweise | Eigener Restore geht auf; zurückgesetztes Protokoll: F-867 |
| F-850 | teilweise | Geltung geht auf; Ersetzen verliert Verbrauch und Enden: F-870 |
| F-851 | behoben | Notfall über die BLF: F-872 |
| F-852 | behoben | — |
| F-853 | teilweise | Übergabe an die Freigabesperren geht auf; das Abgleichen der Ursachen beim Start nimmt sie vorher weg: F-866 |
| F-854 | behoben | Nebenfall bei Vorgaben: F-875 |
| F-855 | behoben | Protokoll mit Befund: F-868 |
| F-856 | behoben | — |
| F-857 | behoben | — |
| F-858 | behoben | Wiederverwenden der Kennung: F-874 |
| F-859 | behoben | — |
| F-860 | behoben | Ende des Abschlusses: F-876 |
| F-861 | behoben | Nach einem Restore: F-871 |
| F-862 | behoben | Im neuen Abschnitt: F-870 |
| F-863 | behoben | — |
| F-864 | behoben | — |
| F-865 | behoben | — |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Neuer Abschnitt, mehrere Prozesse | Geht auf: Ein Prozess überträgt je Mandant, die Nummer steht vor dem Senden fest |
| Zweiter Restore vor den vorigen Abschnitt, angegeben | Geht auf: Die Nummer folgt der höchsten im Protokoll |
| Derselbe, nicht angegeben | Wird erkannt: Der eigene Stand kennt den jüngeren Abschnitt nicht |
| Zweiter Restore während des Abgleichs | Deckung: F-869 |
| Vollständigkeit bei gleichzeitigen Änderungen | Geht auf: Was währenddessen entsteht oder endet, hat einen eigenen Eintrag im neuen Abschnitt, und ein Ende ist endgültig |
| Absturz beim Eintragen | Geht auf: Ohne Vermerk belegen die vorigen weiter; doppelte Einträge schaden nicht |
| Wiederhergestellte Vormerkungen | Geht auf: Bekannte werden verworfen, andere neu nummeriert |
| Aufbewahrung alter Abschnitte | Sicherungen vor dem Abschnittswechsel bleiben prüfbar; Reste F-870, F-874 |
| Ende von `RESTORE_UNDECLARED` | Geht auf: Erst steht `RESTORE_UNVERIFIED`; die BLF nennt den Mandanten auch bei später Angabe |
| `RECOVERY_CHECK_PENDING` und der Vertrag der BLF | Code, eine Ursache je Bindung und Ende über `releaseExtensions` passen; Reihenfolge F-866 |
| `BINDING_REVALIDATION` | Bleibt bis nach dem Vergleich: geht auf |
| Entzüge vor dem Vergleich | Laufen auch nach einem unerkannten Restore nur einschränkend: geht auf |
| LH-FA-06.a bis 09.a und 18.a, „Restore“ | Nicht gedeckte Zeit belegt kein Unterbleiben: passt zu allen; Ausnahme nach einem vollständigen Abschnitt F-870 |
| LH-FA-15.a, „Restore“ | Belegte Bestätigung mit Frist: geht auf |
| Architektur | Stimmt überein, auch die Reihenfolge des neuen Abschnitts |
| ADR | Unverändert richtig |
| LH-FA-17, verbrauchte Übergabe | Weiter in jedem Fall sicher |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Alle fünf sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-866 | MEDIUM | **Fehler.** Eine ältere Regel beendet `RECOVERY_CHECK_PENDING` schon vor dem Vergleich. Beim Start gleicht PAM die Ursachen in der BLF mit seinen Freigabesperren ab und entfernt überzählige. Diese Ursache hat ausdrücklich keine Freigabesperre, ist also überzählig. Ebenso fällt `INITIALIZATION_CHECK_FAILED` weg; diese setzt die BLF statt der eigenen, wenn PAM nicht antworten konnte. Fall: Die Datenhaltung ist unangegeben zurückgesetzt, das Protokoll gestört. PAM setzt `TARGET_ENVIRONMENT_STALE`, entfernt die überzählige Ursache, liest die Umgebung und beendet auch die Sperre. Ein erweiternder Auftrag aus der Sicherung läuft. | `LH-FA-17`, Boundary; Entscheidung 5; `open-iam:SPEC-677` Nr. 6 f) | `spec/specification.md` · „Erst danach entfernt es überzählige auf demselben Weg“ (Z. 2285); `spec/specification.md` · „`RECOVERY_CHECK_PENDING` ist allein eine Ursache in der BLF“ (Z. 1975) | Dort ergänzen: „`RECOVERY_CHECK_PENDING` und `INITIALIZATION_CHECK_FAILED` entfernt es erst nach dem Vergleich (`InitializationHoldCheck`).“ | BLF |
| F-867 | MEDIUM | **Fehler.** Nach einem zurückgesetzten Protokoll endet `RECOVERY_LOG_INVALID` nie. Der neue Abschnitt macht nur Einträge des Protokolls bekannt, die der eigene Stand nicht kennt. Der umgekehrte Fall bleibt: Der eigene Stand führt weiter als übertragen, was dem Protokoll fehlt. Fall: Der eigene Stand hat 150 Einträge übertragen, das Protokoll endet nach dem Zurücksetzen bei 100. Zwei Personen bestätigen, der neue Abschnitt ist vollständig. Der nächste Vergleich vermisst wieder 101 bis 150, und Neues bleibt gesperrt. Ein abweichender Prüfwert im alten Abschnitt wirkt ebenso. | Entscheidung 6 | `spec/specification.md` · „Einträge bis dorthin gelten beim Vergleich als bekannt“ (Z. 1865); `spec/specification.md` · „Ihm fehlt, was der eigene Stand als übertragen führt“ (Z. 1853) | „Nach der Bestätigung vergleicht PAM ältere Abschnitte nicht mehr auf Fehlendes und Prüfwerte.“ Der erste Eintrag des neuen Abschnitts hält den bestätigten Befund fest | Abschnitt |
| F-868 | MEDIUM | **Fehler.** Ist ein Restore angegeben und das Protokoll zugleich zurückgesetzt oder verändert, fehlt eine Regel. „Beides“ steht nur für den Fall, dass PAM den Restore selbst erkennt. Bei einem angegebenen passt der Text zu `RECOVERY_LOG_INVALID`; dort heißt es, der eigene Stand gelte, weil er nicht zurückgesetzt sei. Fall: Das Protokoll wurde verändert, der Betreiber gibt den Restore gleich an. PAM beginnt vor jedem anderen Eintrag den neuen Abschnitt, und der alte belegt die Zugänge. Bei „Beides“ belegt das Protokoll außerdem gar nichts, auch keine Zugangssperre, die es noch nennt; sie wird nicht nachgebildet. | `LH-FA-17`, Negative; Entscheidung 6; LH-FA-18.a, „Restore“, Nr. 3 | `spec/specification.md` · „Es gilt `RESTORE_UNDECLARED`, und das Protokoll belegt nach der Angabe nichts“ (Z. 1856); `spec/specification.md` · „Der eigene Stand gilt weiter, denn er ist nicht zurückgesetzt“ (Z. 1854) | „Vor dem neuen Abschnitt prüft PAM auch bei einem angegebenen Restore, ob dem Protokoll etwas fehlt oder ein Prüfwert nicht passt. Dann ist das Ergebnis `BOTH`: Das Protokoll belegt keine Geltung. Enden, Verbrauch und Sperren, die es nennt, setzt PAM trotzdem.“ | Restore |
| F-869 | MEDIUM | **Fehler.** Ein zweiter Restore kann den offenen Zeitraum des ersten verdecken. Gedeckt ist der Zeitraum, wenn der letzte Eintrag eine Schlussmarke ist. Solange der neue Abschnitt nicht vollständig ist, belegt aber noch der vorige, dessen Ende nicht gedeckt war. Fall: Ein Grant wird kurz vor einem Absturz widerrufen, der Eintrag fehlt. Der Betreiber spielt die Sicherung ein. Noch vor dem Abgleich schließt er geordnet ab, spielt dieselbe Sicherung erneut ein und erklärt den Abschluss zu Recht. Der alte Abschnitt belegt den Grant, der Zeitraum gilt als gedeckt, und der widerrufene Grant gilt ohne Bestätigung weiter. | `LH-FA-17`, Boundary; Entscheidung 3 | `spec/specification.md` · „wenn der letzte Eintrag vor dem Restore eine Schlussmarke ist“ (Z. 1884); `spec/specification.md` · „Bis dahin belegen auch die vorigen“ (Z. 1868) | „Zählt noch ein früherer Abschnitt, muss auch dessen Zeitraum bis zu seinem Restore gedeckt gewesen sein; der erste Eintrag des neuen Abschnitts hält das fest.“ Sonst ist einzeln zu bestätigen, außer der neue Abschnitt nennt schon die Bestätigung des Grants | Marke |
| F-870 | MEDIUM | **Fehler.** Ein vollständiger Abschnitt verliert, was vorbei ist, aber noch zählt. Er nennt nur, was gilt, sperrt oder offen ist, und ersetzt ältere ganz. Eine verbrauchte und abgeschlossene Übergabe ist nichts davon. Fall: Eine Sicherung entsteht, danach erhält Person P Generation 5. Das Protokoll wird zurückgesetzt und ein neuer Abschnitt eingetragen, ohne diese Übergabe. Später spielt der Betreiber die Sicherung nach einem geordneten Abschluss ein. Das Protokoll gilt als lückenlos und nennt P nicht. PAM setzt `unknownHolders` nicht, ein Wechsel unterbleibt, und P kennt den Wert weiter. Dasselbe trifft beendete Grants einer Kette (LH-FA-03.a) und Feststellungen. | LH-FA-06.a, „Restore“, Nr. 2; LH-FA-03.a; Entscheidung 7 | `spec/specification.md` · „Ein vollständiger Abschnitt ersetzt alle älteren“ (Z. 1869); `spec/specification.md` · „trägt PAM alles ein, was gilt, sperrt oder noch offen ist“ (Z. 1867) | Das Ersetzen auf Geltung und Sperren begrenzen: „Verbrauch, Enden, Auslösungen und Feststellungen aus älteren Abschnitten zählen weiter, solange sie aufbewahrt sind.“ Fehlt ein Teil des Protokolls, weil es zurückgesetzt war, trägt PAM auch sie aus dem eigenen Stand nach | Abschnitt |

## Findings — LOW

Fehler sind F-871 bis F-875, Ergänzung ist F-876.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-871 | LOW | **Fehler.** `revision` kann nach einem Restore die falsche Änderung wählen. Entzüge und Schutzmaßnahmen laufen vor dem Vergleich, also bevor PAM die höchste Nummer im Protokoll kennt. Fall: Die Sicherung führt ein Objekt mit Stand 1. Danach ruhte es (2) und wurde wieder zugelassen (3). Nach dem Restore lässt PAM es erneut ruhen und zählt 2. Bis der neue Abschnitt vollständig ist, gewinnt Stand 3 und nennt es zugelassen. | F-861 | `spec/specification.md` · „die höchste entscheidet, gleich in welcher Reihenfolge“ (Z. 5133); `spec/specification.md` · „Nach einem Restore zählt PAM über der höchsten weiter“ (Z. 5134) | „Zuerst entscheidet der jüngere Abschnitt, darin die höchste `revision`.“ Vormerkungen aus der Zeit vor dem Vergleich stehen immer im neuen Abschnitt; das Weiterzählen entfällt | Reihenfolge |
| F-872 | LOW | **Fehler.** „Notfälle bleiben möglich“ stimmt nicht für jeden Weg. Solange das Protokoll beim Start nicht lesbar oder zurückgesetzt ist, hält `RECOVERY_CHECK_PENDING` in der BLF jede Erweiterung, auch die eines Notfall-Grants mit `PROVISIONED`. Fall: Die Person löst aus, der Grant und `IN_USE` entstehen, der Zugang nicht. Ebenso läuft eine begonnene Bereitstellung über die BLF dann nicht weiter, anders als „Nichts Neues“ sagt. | `LH-FA-09`; Frage 2 des ersten Berichts | `spec/specification.md` · „beginnt nichts Neues außer Notfällen, auch keine schon genehmigte Erweiterung“ (Z. 1833); `spec/specification.md` · „bis zwei Personen das bestätigt haben und der neue Abschnitt vollständig ist; Notfälle“ (Z. 1855) | „Möglich sind Notfälle nur über Wege, deren Recht nicht erst die BLF bereitstellt; andere sind so lange nicht bereit (`EMERGENCY_PATH_NOT_READY`).“ Bei `RECOVERY_LOG_INVALID` den Übergang nennen: PAM beendet `RECOVERY_CHECK_PENDING` erst mit dem vollständigen Abschnitt | Notfall |
| F-873 | LOW | **Fehler.** Welcher Vergleich `RECOVERY_CHECK_PENDING` beenden darf, steht nicht da. `RecoveryCheck` liegt in der Datenhaltung und kommt mit einer Sicherung zurück. Fall: Die Sicherung entstand zwischen einem Vergleich ohne Befund und dem Beenden der Ursache. Nach einem nicht angegebenen Restore findet der Prozess das Ergebnis `MATCHED` und beendet das Anhalten, ohne neu zu vergleichen. | `LH-FA-17`, Boundary | `spec/specification.md` · „PAM beendet sie, sobald der Vergleich mit dem Wiederherstellungsprotokoll ohne Befund ist“ (Z. 1976) | „… sobald ein Vergleich, den derselbe Prozess nach seinem Start begonnen hat, ohne Befund ist“ | Vergleich |
| F-874 | LOW | **Fehler.** Aufbewahren und Entfernen lassen Reste offen. Erstens hat ein Eintrag mit `LOG` keinen Gegenstand; wann er entfällt, ist unbestimmt. Entfernt PAM den Vermerk der Vollständigkeit, belegen wieder die alten Abschnitte. Zweitens hinterlässt jedes Entfernen Nummer und Prüfwert. Fall: Der Betreiber räumt einen gelöschten Mandanten auf und verwendet die Kennung erneut. Der neue Stand kennt die alten Nummern nicht, und PAM meldet `RESTORE_UNDECLARED`. | Entscheidung 7; F-858 | `spec/specification.md` · „entfernt die Einträge, bevor die Kennung wieder verwendet wird“ (Z. 1859); `spec/specification.md` · „entfernter Eintrag hinterlässt Nummer und Prüfwert“ (Z. 5131) | „`EPOCH` und `COMPLETE` bleiben, solange ihr Abschnitt oder ein älterer Einträge führt; von den Marken genügt die letzte.“ „Beim Entfernen eines ganzen Mandanten bleibt nichts zurück, auch keine Nummern“ | Aufbewahren |
| F-875 | LOW | **Fehler.** Die Zeile „gilt weiter“ passt nicht auf jede Vorgabe. LH-FA-02.a verlangt zusätzlich, dass keine weitere Vorgabe für dieselben Empfänger und Ressourcen fehlt. Fall: Nach der Sicherung kam eine strengere Vorgabe hinzu. Der Zeitraum ist gedeckt, die laxere belegt; die strengere wird nicht wiederhergestellt. Ihr Eintrag nennt weder Empfänger noch Ressourcen, PAM kann also nicht sagen, welche Vorgaben sie betrifft. | LH-FA-02.a, „Restore“ | `spec/specification.md` · „Geltung belegt, Prüfwert gleich, Zeitraum bis zum Ausfall gedeckt“ (Z. 1877); `spec/specification.md` · „Fassung belegen und zeigen, dass für ihre Empfänger und Ressourcen keine weitere Vorgabe“ (Z. 148) | Zur Zeile: „Nennt das Protokoll eine geltende Vorgabe oder Abbildung, die dem wiederhergestellten Stand fehlt, verlangt jede andere des Mandanten eine neue Freigabe.“ Enger geht es nur, wenn der Eintrag Empfänger und Ressourcen nennt | Vorgabe |
| F-876 | LOW | **Ergänzung.** Wie lange ein Abschluss wirkt, ist offen. Fall: Der Betreiber lässt abschließen, und die Umgebung startet einen Prozess von selbst neu. Nimmt der wieder Arbeit an, ist die Erklärung des Betreibers unbemerkt falsch; nimmt er nie wieder welche an, kommt PAM nach einer gewöhnlichen Wartung nicht zurück. | F-847 | `spec/specification.md` · „Kein Prozess nimmt dann noch eine“ (Z. 1826); `spec/specification.md` · „PAM überträgt alles und schreibt zuletzt die Schlussmarke“ (Z. 1827) | „Der Abschluss gilt für alle Prozesse, auch neu gestartete, bis der Betreiber ihn beendet oder einen Restore angibt. Danach schreibt PAM zuerst eine gewöhnliche Marke und nimmt erst dann wieder Arbeit an; Entzüge warten darauf nicht.“ Für eine Schutzmaßnahme in dieser Zeit gilt die Erklärung des Betreibers als falsch | Abschluss |

## Findings — INFO

Keine.

## Fragen an den User

Neue Personenfragen gibt es nicht. Zu den zwei offenen Fragen gehört für die Entscheidung noch:

1. **Einzelne Bestätigung nach jedem Absturz mit Restore.** Sie betrifft nicht nur Zugänge. Nach einem Absturz sind
   auch alle Regeln, Vorgaben, Abbildungen und Überprüfungspläne neu freizugeben, und jede Bindung und Adapterinstanz
   braucht einen anderen Beleg, den zwei Personen tragen. Das folgt aus LH-FA-02.a, LH-FA-09.a und LH-FA-18.a. Mein
   Vorschlag bleibt: ja.
2. **Notfall bei nicht lesbarem oder zurückgesetztem Protokoll.** Auch mit „ja“ gilt das beim Start nur für Wege, deren
   Recht nicht erst die BLF bereitstellt (F-872). Mein Vorschlag bleibt: ja, mit dieser Grenze.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 5 | 5 | 0 |
| LOW | 6 | 5 | 1 |
| INFO | 0 | – | – |

## Verdikt

Die Korrekturen tragen im Kern: Schlussmarke, Abschnitt ab der Angabe und die eigene Ursache in der BLF lösen die
früheren Fälle. Offen sind fünf Folgefehler. Vor dem Merge zu beheben sind F-866 bis F-870; F-866 hebt sonst den Schutz
aus F-853 wieder auf, und F-867 sperrt einen Mandanten auf Dauer. Danach genügt eine gezielte Nachprüfung.
