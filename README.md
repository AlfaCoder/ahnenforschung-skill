<p align="center"><img src=".claude-plugin/icon.png" width="96" alt=""></p>

# Ahnenforschung mit KI – Skill für Claude

**Familienforschung (Genealogie) in Deutschland und Polen mit Claude.**
Ein Agent-Skill, mit dem Claude den Arbeitsregeln erfahrener Familienforscher folgt: jede Angabe mit Fundstelle, ein klarer Status (belegt, überliefert, vermutet), systematische Folgesuchen nach jedem Fund und Umwege, wenn die Kirchenbücher enden.

*[English summary below](#english).*

## Was der Skill kann

- **Vorgehen:** vom Bekannten ins Unbekannte, Generation für Generation; nach jedem Fund die nächsten Suchen (neue Schreibweise, neuer Ort, Paten und Zeugen, nächste Generation).
- **Quellen:** Kirchenbücher, Standesamtsregister, Kriegs- und Verlustlisten; Archion, Matricula, FamilySearch, Geneteka, Skanoteka, PTG, Arolsen; Wege über die Kirchenbücher hinaus (Stadt- und Gemeindeakten, Zunft- und Bürgerbücher, Steuerlisten, polnische Lustrationen).
- **Lesen:** Kurrent, Latein, Polnisch und Russisch, mit einem Stufenplan für schwer lesbare Einträge.
- **Ordnung:** Vorlagen für Stammbaum, Recherche-Log, Fundstellen und Archivanfragen, damit nichts doppelt gesucht wird.
- **Ehrlichkeit:** Register sind keine Beweise; was nur überflogen wurde, gilt nicht als „ohne Treffer“.

Der Skill ist für Deutschland und Polen geschrieben (einschließlich Westpreußen, Posen, Schlesien, Ostpreußen und Kongresspolen; für Schlesien und Ostpreußen vor allem die Archivwege). Für andere Länder gelten nur seine allgemeinen Methodenregeln. Er antwortet in der Sprache, in der man ihn anspricht.

## Beispiele

- „Hier ist ein Foto eines Taufeintrags von 1842 in Kurrent. Lies ihn mir vor und übersetze ihn.“
- „Mein Urgroßvater wurde 1890 in Kongresspolen geboren, der Eintrag ist auf Russisch. Was steht da, und wo suche ich seine Eltern?“
- „Entwirf eine Anfrage an das Staatsarchiv Lublin nach den Taufbüchern einer Pfarrei vor 1830.“
- „Meine Linie endet um 1750 in einem Dorf in Sachsen. Welche Quellen gibt es davor?“
- „Ich will einen Stammbaum anfangen und weiß nur die Namen meiner Großeltern. Wie gehe ich vor?“

## Installation

### Claude Code

```
/plugin marketplace add AlfaCoder/ahnenforschung-skill
/plugin install ahnenforschung-mit-ki@ahnenforschung-skill
```

Oder im Terminal:

```
claude plugin marketplace add AlfaCoder/ahnenforschung-skill
claude plugin install ahnenforschung-mit-ki@ahnenforschung-skill
```

Der Skill lädt von selbst, wenn es um Familienforschung geht; direkt aufrufen geht mit `/ahnenforschung-mit-ki:ahnenforschung`. Aktualisieren: `claude plugin update ahnenforschung-mit-ki@ahnenforschung-skill`, danach Claude Code neu starten.

### Claude Desktop und claude.ai

1. Unter [Releases](https://github.com/AlfaCoder/ahnenforschung-skill/releases) die Datei `ahnenforschung.zip` herunterladen. Wer selbst zippt: den **Ordner** `skills/ahnenforschung` zippen, nicht seinen Inhalt; in der ZIP-Datei muss oben der Ordner `ahnenforschung/` stehen.
2. In claude.ai **Customize → Skills** öffnen (in der Desktop-App in der Seitenleiste **Customize → Skills**), dann **Add → Upload skill** und die ZIP-Datei wählen.
3. Den Skill dort **einschalten**. In Team- und Enterprise-Konten muss die Verwaltung eigene Skills erlauben.

## Was der Skill tut und was nicht

Der Skill besteht nur aus Text (Anleitung und Nachschlagedateien). Er enthält keine Programme, sammelt keine Daten und verbindet sich mit keinem Dienst. Wenn Claude Websuche oder einen Browser hat, leitet der Skill die Recherche dort an, Abfragen in Portalen aber nur, wenn man sie selbst auslöst oder erlaubt; sonst liefert er Suchpläne und Links, die man selbst öffnet. Passwörter, Zahlungen und Anfragen an Archive erledigt immer der Mensch selbst.

## Grenzen und Verantwortung

- **KI kann sich verlesen oder etwas erfinden.** Jede Lesung, Übersetzung und Zuordnung vor dem Übernehmen am Originalscan prüfen. Der Skill verlangt dafür Fundstelle und Status, ersetzt aber nicht den eigenen Blick.
- **Daten lebender Personen** (Namen, Geburtsdaten, Adressen) gehören nicht ungefragt ins Netz; für Veröffentlichungen ist jede Nutzerin und jeder Nutzer selbst verantwortlich.
- **Nutzungsbedingungen der Portale** (Archion, FamilySearch, Ancestry, Archive) gelten unabhängig vom Skill: keine Massenabfragen, keine Weitergabe von Scans ohne Erlaubnis.
- Der Skill ist keine Rechtsberatung; Angaben zu Fristen und Auskunftsrechten vor Anträgen beim Amt prüfen.

## Tests (Evals)

Im Ordner `evals/` liegen zehn Testfälle mit erfundenen Namen. Sie prüfen, ob Claude mit dem Skill nach den Regeln arbeitet: Status belegt/überliefert/vermutet, keine erfundenen Quellen, Register nicht als Negativbeweis, Unleserliches nicht raten, Umwege statt „Linie endet“, KI-Angaben prüfen, Lebende schützen, Akt übersetzen und aufschlüsseln, Entwurf statt Versand. Ein Fall prüft, dass der Skill bei einer fachfremden Frage nicht anspringt.

```
claude plugin eval . --judge-model sonnet --threshold 0.8
```

Jeder Fall läuft dreimal mit und dreimal ohne Skill. Stand 13.12.2026 (Version 1.0.1): alle zehn Fälle bestanden, mit Skill im Schnitt deutlich bessere Antworten als ohne. Ein voller Lauf kostet etwa 10 US-Dollar Modellnutzung.

## Fehlerbehebung

- **Skill wird nicht benutzt:** In claude.ai unter Customize → Skills prüfen, ob er eingeschaltet ist. In Claude Code mit `/plugin` nachsehen, ob das Plugin aktiv ist und Fehler meldet.
- **Upload schlägt fehl:** Meist liegt `SKILL.md` direkt in der ZIP-Datei statt im Ordner `ahnenforschung/`. Den Ordner selbst zippen.
- **Antworten zu allgemein:** Den Skill direkt ansprechen („Nutze den Ahnenforschung-Skill …“) und möglichst Ort, Jahr und Konfession nennen.

## Anleitung und Hintergrund

Die ausführliche Anleitung mit Beispielen, Vorlagen und Lesehilfen steht auf **[ahnenforschung-mit-ki.de](https://ahnenforschung-mit-ki.de)**. Der Skill entstand aus einer echten Familienrecherche in Deutschland und Polen.

Fehler oder Ideen: bitte als [Issue](https://github.com/AlfaCoder/ahnenforschung-skill/issues) melden.

## Lizenz

MIT – frei nutzbar, veränderbar und weitergebbar, auch kommerziell. Siehe [LICENSE](LICENSE).

---

<a id="english"></a>
## English summary

**Genealogy research in Germany and Poland with Claude.** This Agent Skill makes Claude follow the working rules of experienced family historians: every fact gets a source citation and a status (documented / reported (family tradition or secondary information) / assumed); every find triggers systematic follow-up searches; and when parish registers run out, it knows the detours (town and guild records, tax lists, Polish crown surveys/lustracje).

It covers German and Polish archives and databases (Archion, Matricula, FamilySearch, Geneteka, Skanoteka, PTG, Arolsen), reading Kurrent, Latin, Polish and Russian records, and templates for a research log, citations and archive requests. The skill text is written in German; Claude answers in the user's language. Outside Germany and Poland only its general method applies.

**Install:** in Claude Code run `/plugin marketplace add AlfaCoder/ahnenforschung-skill` and `/plugin install ahnenforschung-mit-ki@ahnenforschung-skill`. In claude.ai or Claude Desktop download `ahnenforschung.zip` from Releases and upload it under Customize → Skills → Add → Upload skill, then switch it on.

The skill is text only: no code, no data collection, no network connections of its own. AI can misread records: always check against the original scan. Respect portal terms of use and the privacy of living persons. License: MIT.
