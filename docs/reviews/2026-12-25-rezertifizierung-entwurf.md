# Review-Report: Entwurf zur Rezertifizierung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-15 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `rezertifizierung-entwurf`, Basis `main` `b13605c`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `c0810f0da40710065cb76c1544f4397993667db62371abf3ff341da12c239bcf` |
| `docs/plan/adr/README.md` | `5c7393d4bd71fc9ab527240ddd8530efeabcd34b50e153e47e83666e5d2e7d77` |
| `spec/architecture.md` | `b5c05a16bc61609e744bad1047b84aa84b9148f7c3f351150b2723c447b91dd8` |
| `spec/specification.md` | `5bc3ad38fc333d0df9ea472ae4cf0201b905d29376732485bacf7e77bca50a14` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den acht Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, `spec/lastenheft.md` LH-FA-15 und
  die berührten Anforderungen
- Aus der Spezifikation LH-FA-15.a, `SPEC-097` bis `SPEC-100` und die Stellen in LH-FA-02.a, 03.a, 06.a bis 09.a, 18.a
  und 18.b, auf die der Entwurf wirkt
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt |
| 2 | Umgesetzt |
| 3 | Umgesetzt; nicht lesbare Gruppe: F-756 |
| 4 | Umgesetzt |
| 5 | Umgesetzt; Bedeutung von „ruht“: F-749, Ablauf bei Ausfall: F-751 |
| 6 | Umgesetzt, aber über andere Regeln unwirksam: F-750 |
| 7 | Umgesetzt; Folgen unvollständig: F-753 |
| 8 | Umgesetzt; vorgelegte Fassung: F-758 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-15, bestätigt | Mit Audit-Ereignis in einer Einheit: geht auf |
| LH-FA-15, Frist verstreicht | Freigegebene Folge: geht auf, offen F-751 |
| LH-FA-15, nicht berechtigt | Abgewiesen und festgehalten: geht auf |
| LH-FA-15, dauerhafte Ausnahmen | Vorgaben und Regeln erfasst, Bindungen nicht: F-762 |
| LH-FA-02, 03, 10 | Bestätigen erweitert nichts, Enden folgt dem Widerruf: geht auf |
| LH-FA-07 | Wechselregel gilt immer weiter: geht auf |
| LH-FA-08 | Schutz bei ruhender Sitzungsregel: F-749 |
| LH-FA-09 | Kein Widerspruch: Dort sperren überfällige Tests und Nachprüfungen einer Auslösung nicht; hier geht es um die Regel selbst, und der Plan entscheidet. Offen F-750 |
| LH-FA-16, 17 | Audit geht auf; Restore: F-757 |

## Durchgespielte Umgehungen

| Fall | Ergebnis |
|---|---|
| Neue Fassung kurz vor Ablauf | Zwei Personen geben neu frei; das entspricht Entscheidung 8: geht auf |
| Verlängerung ohne Genehmigung | Zählt ab dem Beginn der Kette: geht auf |
| Neue Fassung des Plans kurz vor Ablauf | Frist beginnt womöglich neu: F-755 |
| Nachfolge | Plan erfasst nichts mehr: F-752 |
| Restore | Neue Frist, einmal: geht auf |
| Zwei Personen bestätigen sich gegenseitig | Zulässig: Frage 3 |
| Bestätigung und Ablauf gleichzeitig | Was zuerst festgeschrieben ist: geht auf |
| Mehrere Pläne mit verschiedener Folge | Beide gelten, also die strengere: geht auf |
| Laxere Vorgabe, während die strenge ruht | Die ruhende trifft weiter zu: geht auf |
| Eine Person beendet viele Objekte | Einzeln, mit Begründung und nur bei offener Überprüfung: von Entscheidung 7 gedeckt |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-749 | MEDIUM | **Fehler: Was „ruht“ für Bestehendes heißt, widerspricht sich, und die übrigen Abschnitte kennen es nicht.** Fall 1: Der Plan lässt Grants unter einer ruhenden Vorgabe bis zu ihrem Ende laufen. Zugleich entsteht unter ihr „keine Herausgabe, keine Sitzung“; der Grant läuft, ist aber nutzlos. Fall 2: Eine Abbildung ruht, Grants sollen weiterlaufen. Dass Ruhen bei einer Neubewertung nichts beendet, steht nur bei der Vorgabe; die nächste Änderung einer Mitgliedschaft beendet sie. Fall 3: Ein Grant in `SCHEDULED` erreicht seinen Beginn; ob er wartet, endet oder beginnt, ist offen. Fall 4: Eine Sitzungsregel mit `unknownSessions = TERMINATE` ruht. Gilt sie dann nicht mehr, meldet PAM fremde Sitzungen nur noch, statt sie zu beenden. Fall 5: Eine Notfallregel ruht; die in ihr genannten Personen dürften andere Regeln für das Ziel freigeben. Die Abschnitte dort prüfen nur, ob eine Regel „gilt“. | Entscheidung 5 des Users; `LH-FA-15`, `LH-FA-08` | `spec/specification.md` · „Unter einem ruhenden Objekt entsteht nichts Neues“ (Z. 1276); `spec/specification.md` · „laxere an ihre Stelle tritt; ihr Ruhen allein beendet bei einer Neubewertung keinen Grant“ (Z. 1278) | Eine Regel für alle Abschnitte: „Ein ruhendes Objekt gilt nicht, wo etwas Neues eine geltende Vorgabe oder Regel verlangt. Überall sonst gilt es weiter: für ‚trifft zu‘, Ausschlüsse von Personen, Eindeutigkeit, Beobachtung und Beenden, laufende Vorgänge und die Neubewertung.“ Dazu je Art: Unter einer Vorgabe oder Abbildung entstehen keine Anträge und Grants; bestehende, auch in `SCHEDULED`, folgen `endGrants` und bleiben sonst voll nutzbar. Unter einer Herausgabe- oder Sitzungsregel beginnt keine Herausgabe oder Sitzung. LH-FA-02.a, 06.a, 08.a und 09.a verweisen mit je einem Halbsatz darauf | Ruhen |
| F-750 | MEDIUM | **Fehler: Ein Notfallweg fällt aus, obwohl der Plan ihn weiter gelten lässt.** Der Weg braucht eine geltende Herausgabe- oder Sitzungsregel oder eine Abbildung. Diese ruhen ohne Entscheidung immer. Fall: Für die Notfallregel ist Weitergelten mit Eskalation gewählt. Die Überprüfung der Herausgaberegel desselben Kontos läuft ab, sie ruht. Im Notfall entsteht „keine Herausgabe“. Die Wahl aus Entscheidung 6 ist wirkungslos, und wer den Plan freigibt, erfährt es nicht. | Entscheidung 6 des Users; `LH-FA-09` (verfügbare Notfallwege) | `spec/specification.md` · „ruht oder gilt weiter und eskaliert, wie der Plan es festlegt“ (Z. 1271); `spec/specification.md` · „Die Herausgabe-, Sitzungs- und Wechselregel, die er braucht“ (Z. 1058) | „Nach einer ausgebliebenen Entscheidung bleibt eine ruhende Herausgabe-, Sitzungsregel oder Abbildung für Auslösungen einer Notfallregel nutzbar, die weiter gilt.“ Nach `END` gilt das nicht; dann meldet PAM den Weg als nicht nutzbar. Das ist eine Ausnahme von Entscheidung 5, deshalb Frage 1. Mindestens zeigt PAM die Abhängigkeit beim Freigeben des Plans | Notfallweg |
| F-751 | MEDIUM | **Fehler: Die Frist läuft auch ab, wenn PAM keine Entscheidung annehmen konnte.** Bei Ausfall des Audits, unklarer Zeit, nicht lesbarer Zuordnung oder Gruppe und während eines Ausfalls von PAM ist keine Bestätigung möglich. Danach behandelt PAM abgelaufene sofort. Fall: Das Audit fällt am Freitag aus, am Sonntag enden Fristen, am Montag ist es wieder da. Alle fälligen Grants enden, jede fällige Vorgabe und Regel ruht und braucht je zwei Personen, je nach Plan auch die Notfallregeln, und das mitten in einer Störung. Die prüfenden Personen hatten keine Möglichkeit zu entscheiden. Nach einem Restore räumt der Text diese Zeit ein. | `LH-FA-15`, `LH-FA-09`; Entscheidung 5 | `spec/specification.md` · „nach einem Ausfall behandelt PAM“ (Z. 1285); `spec/specification.md` · „kann. Die Frist läuft dabei weiter“ (Z. 1263) | „Konnte PAM vor dem Ablauf keine Bestätigung annehmen, endet die Frist frühestens `remindBefore` nach dem Ende des Hindernisses.“ Schweigen bleibt keine Bestätigung. Fehlt nur eine zulässige Person, läuft die Frist weiter. Frage 2 | Frist bei Ausfall |
| F-752 | MEDIUM | **Fehler: Eine Nachfolge beendet die Überprüfung unbemerkt.** Ein Plan kann seinen Umfang auf Bindung und Klasse begrenzen. Übersetzt werden Vorgaben, Abbildungen und Grants, Pläne nicht. Fall: Ein Plan erfasst alle Vorgaben und Grants der Bindung 1. Sie geht auf Bindung 2 über; kein Plan erfasst die Objekte mehr, offene Überprüfungen sind `CLOSED`, und alles läuft ohne Überprüfung weiter. Offen ist auch, ob eine ruhende Vorgabe nach der Übersetzung noch ruht, denn der Stand hängt an ihrer Fassung. | `LH-FA-15`; LH-FA-18.b, „Nachfolge“ | `spec/specification.md` · „Eine Nachfolge ändert die Frist nicht“ (Z. 1237); `spec/specification.md` · „oder dass kein Plan es mehr erfasst“ (Z. 4277) | Im Übergang übersetzt PAM auch den Umfang der Pläne und überträgt `ReviewStatus` samt Ruhen und offene Überprüfungen auf die übersetzte Fassung. In LH-FA-02.a, „Nachfolge einer Bindung“ und LH-FA-18.b nennen. Regeln, die für die neue Bindung neu freigegeben werden, erfasst der übersetzte Plan dann ohne weiteres | Nachfolge |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-753 | LOW | **Fehler.** Die Folgen von `END` sind nicht vollständig. (a) Eine Vorgabe oder Abbildung ruht dann; ob ihre Grants enden, sagt der Text nur für die ausgebliebene Entscheidung. Fall: Jemand beendet eine Vorgabe als unberechtigt, und zehn Grants darunter laufen weiter, obwohl der Plan bei bloßem Schweigen ihr Ende verlangt. (b) Eine Wechselregel gilt weiter, bis zwei Personen sie zurückziehen. Tut das niemand, hat die Entscheidung keine Wirkung und keinen Ausgang. | Entscheidung 7 des Users | `spec/specification.md` · „ruht sofort (unten), bis sie nach ihren eigenen Regeln zurückgezogen ist“ (Z. 1246) | (a) `endGrants` gilt auch bei `END`; die prüfende Person sieht vorher die betroffenen Grants. (b) Die Wechselregel bleibt als beanstandet ausgewiesen, und PAM eskaliert, bis sie zurückgezogen oder neu freigegeben ist | Folgen von END |
| F-754 | LOW | **Fehler.** Gilt ein Objekt nach Ablauf weiter, soll eine verspätete Bestätigung genügen. Die Überprüfung ist dann aber `LAPSED`, und wie daraus eine Bestätigung wird, steht nicht da. `END` ist gar nicht erwähnt. Fall: Eine Notfallregel ist überfällig, die Person will bestätigen; es gibt keine offene Überprüfung. | `SPEC-098`; Entscheidung 6 | `spec/specification.md` · „Gilt es weiter, genügt“ (Z. 1282) | „Gilt das Objekt weiter, eröffnet PAM mit dem Ablauf sofort eine neue Überprüfung.“ Das passt zu ‚höchstens eine `OPEN`‘, ergibt die wiederholte Eskalation je `decideWithin` von selbst und lässt beide Entscheidungen zu; `overdue` bleibt bis dahin gesetzt | Zustand |
| F-755 | LOW | **Fehler.** Eine neue Fassung des Plans kann die Frist erneuern. Ist ein Objekt beim Freigeben schon länger ungeprüft, beginnt `decideWithin` neu; ob das auch für eine schon offene Überprüfung gilt, ist offen. Fall: Kurz vor jedem Ablauf geben zwei Personen eine unwesentlich geänderte Fassung frei, und die Überprüfung läuft nie ab. Unklar ist auch, welche Fassung für eine offene gilt. | `LH-FA-15` (Folgen ausbleibender Entscheidungen) | `spec/specification.md` · „des Plans schon länger ungeprüft, eröffnet PAM sofort“ (Z. 1238) | „Eine offene Überprüfung behält ihr `dueAt` oder bekommt ein früheres; prüfende Personen und Folgen richten sich nach der geltenden Fassung.“ Erfasst die neue das Objekt nicht mehr, ist sie `CLOSED`; das sieht, wer sie freigibt | Geänderter Plan |
| F-756 | LOW | **Fehler.** PAM soll zeigen und eskalieren, wenn keine zulässige prüfende Person übrig bleibt, und bei mehreren Plänen die Freigabe dann abweisen. Nennt der Plan eine Gruppe, kann PAM das nicht feststellen: `membership` beantwortet nur, ob eine genannte Person dazugehört. Außerdem ist nicht gesagt, was gilt, wenn die Mitgliedschaft beim Bestätigen nicht lesbar ist, sei es der prüfenden Person oder als Empfänger der Vorgabe. | `SPEC-091`; LH-FA-15.a | `spec/specification.md` · „begünstigt und in keiner erfassten Notfallregel als auslösende Person genannt“ (Z. 1225); `spec/specification.md` · „bleibt niemand übrig, weist PAM die Freigabe ab“ (Z. 1231) | Die Aussage auf einzeln genannte Personen beschränken und bei Gruppen „nicht feststellbar“ anzeigen. Nicht lesbar: keine Bestätigung (`GROUP_MEMBERSHIP_UNREADABLE`), `END` nur für einzeln genannte Personen; die Zeit zählt nach F-751 nicht | Gruppen |
| F-757 | LOW | **Fehler.** LH-FA-18.a, „Restore“ soll klären, ob ein Objekt vor dem Restore ruhte. Die Liste dort nennt weder Überprüfungen noch Pläne noch den Stand „ruht“. Und was gilt, wenn der Beleg fehlt, ist nicht gesagt. Fall: Eine Sitzungsregel wurde nach der Sicherung beendet; nach dem Restore gilt sie wieder, und niemand wird darauf hingewiesen. | `LH-FA-17` | `spec/specification.md` · „Restore ruhte, gleichen die Personen nach LH-FA-18.a“ (Z. 1291); `spec/specification.md` · „Notfallregeln samt Auslösungen und Sperren, Übernahmen, aufgegebene Zuordnungen“ (Z. 2084) | Pläne und Überprüfungen samt ruhenden Objekten in die Liste aufnehmen. „Ist nicht belegt, dass ein erfasstes Objekt nicht ruhte, zeigt PAM das bei der neu eröffneten Überprüfung an.“ Ein Ruhen ohne Beleg wäre strenger, legte nach jedem Restore aber alles still | Restore |
| F-758 | LOW | **Fehler.** Ein ruhendes Objekt gilt wieder, wenn zwei Personen es wie eine neue Fassung freigeben. Dass sie sehen, wer es warum beendet hat, steht nicht da, ebenso wenig, was mit einer vorher vorgelegten Fassung ist. Fall: Eine neue Fassung liegt seit Tagen vor. R beendet die Regel mit der Begründung Missbrauch. Eine Stunde später gibt jemand die alte Vorlage frei, und die Regel gilt wieder. Bei Sperren im Notfall ist genau das ausgeschlossen (F-682). | Entscheidung 8 des Users | `spec/specification.md` · „ruhendes Objekt gilt erst wieder, wenn zwei Personen es wie eine neue Fassung“ (Z. 1282) | „Wer freigibt, sieht Entscheidung und Begründung. Eine vor dem Ruhen vorgelegte Fassung ist neu vorzulegen.“ | Wieder zulassen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-759 | INFO | **Ergänzung.** `GrantEndReason` hat keinen Wert für einen Grant, der nach einer Überprüfung endet. Vorschlag: `REVIEW_LAPSED`; bei `END` genügt `REVOKED` mit `endedBy`. | `SPEC-090`; `LH-FA-16` | `spec/specification.md` · „GrantEndReason = EXPIRED“ (Z. 4205) | Endgrund |
| F-760 | INFO | **Ergänzung.** Ein Grant ohne Genehmigung zählt ab dem Beginn seiner Kette. War ein früherer Grant der Kette schon bestätigt, ist die Verlängerung trotzdem sofort wieder fällig. Vorschlag: ab der letzten Bestätigung eines Grants der Kette, sonst ab ihrem Beginn. | LH-FA-15.a, Schritt 1 | `spec/specification.md` · „übernimmt den Beginn seiner Kette“ (Z. 1237) | Kette |
| F-761 | INFO | **Ergänzung.** Beim Zurückziehen einer Notfallregel meldet PAM es sofort allen, die sie als zu benachrichtigen nennt. Beim Ruhen fehlt das, obwohl der Weg ebenso ausfällt. Vorschlag: gleich behandeln. | `LH-FA-09` | `spec/specification.md` · „ruht sofort (unten)“ (Z. 1246) | Notfallregel |
| F-762 | INFO | **Ergänzung.** Das Lastenheft nennt auch dauerhafte Ausnahmefreigaben. Die Freigabe einer Bindung kann solche enthalten, etwa Operationen ohne Nachweis (`unprovenOperations`) und `unguardedClasses`. Kein Plan kann sie erfassen. Vorschlag: `BINDING` als weitere Art, ohne Entscheidung mit Weitergelten und Eskalation, oder die Grenze nennen. | `LH-FA-15` | `spec/specification.md` · „ReviewObjectKind = GRANT“ (Z. 4247) | Ausnahmen |

## Fragen an den User

1. **Notfallweg und ruhende Regeln (F-750).** Soll ein Notfallweg, der nach dem Plan weiter gilt, auch dann nutzbar
   bleiben, wenn die Herausgabe- oder Sitzungsregel oder die Abbildung, die er braucht, mangels Entscheidung ruht? Mein
   Vorschlag: ja, nur für den Notfall und mit Eskalation. Hat jemand sie ausdrücklich beendet: nein.
2. **Frist bei einer Störung (F-751).** Soll die Frist länger laufen, wenn PAM wegen einer Störung keine Bestätigung
   annehmen konnte? Mein Vorschlag: ja, um die Zeit `remindBefore` nach dem Ende der Störung.
3. **Bestätigen wie Freigeben?** Beim Freigeben sind mehr Personen ausgeschlossen als beim Bestätigen: Auslösende
   Personen einer Notfallregel geben für dasselbe Konto keine anderen Regeln frei, und Vorgaben ohne Genehmigung geben
   sich zwei Personen nicht gegenseitig frei. Bestätigen dürften sie sie. Sollen dieselben Ausschlüsse gelten? Mein
   Vorschlag: ja, denn eine Bestätigung ersetzt die erneute Freigabe.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| F-748 (Anzeige bei der Nachfolge) | Behoben, auch die Wiederholung bei der Freigabe |
| „Zuordnung nicht lesbar“ | Passt zu Plan und Bestätigung; `END` bleibt möglich |
| Architektur, ADR und Index | Passen zum Text; kein Verweis auf ADR, Slice oder Welle in `spec/` |
| Codes | `SPEC-099` und `SPEC-100` stimmen mit dem Text überein |

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 4 |
| LOW | 6 |
| INFO | 4 |

## Verdikt

Noch nicht bereit für den Commit. Der Aufbau trägt, aber F-749 bis F-752 sind vorher zu beheben. F-750 und F-751
brauchen zuerst die Antworten auf die Fragen 1 und 2. Die LOW-Findings sollten in derselben Runde mitgehen, die
INFO-Findings sind freigestellt.
