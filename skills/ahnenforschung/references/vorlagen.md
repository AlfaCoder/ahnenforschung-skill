# Vorlagen

Vorlagen für einen Projektordner und für Anfragen; ähnlich auf https://ahnenforschung-mit-ki.de/vorlagen/. Vorlagen und Briefe in der Sprache des Menschen ausgeben; Briefe an polnische Stellen auf Polnisch.

## Inhalt
- [Ordnerstruktur für ein Forschungsprojekt](#ordnerstruktur-für-ein-forschungsprojekt)
- [Datei REGELN.md](#datei-regelnmd)
- [Datei OFFENE_PUNKTE.md](#datei-offene_punktemd)
- [Leitfaden: Gespräch mit Zeitzeugen](#leitfaden-gespräch-mit-zeitzeugen)
- [Datei PRUEFUNGEN.md](#datei-pruefungenmd)
- [Datei QUELLEN.md](#datei-quellenmd)
- [Datei quellen/FUNDSTELLEN.md](#datei-quellenfundstellenmd)
- [Datei recherche.md](#datei-recherchemd)
- [Datei ANFRAGEN.md](#datei-anfragenmd)
- [Datei stammbaum.md](#datei-stammbaummd)
- [Datei quellen/Namensregister.md](#datei-quellennamensregistermd)
- [Datei anfragen/VORLAGEN.md](#datei-anfragenvorlagenmd), darin Anfragen an: deutsches Standesamt oder Stadtarchiv, polnisches Staatsarchiv, polnisches Standesamt (USC), Arolsen Archives oder Bundesarchiv; Forumsbeitrag auf Polnisch

## Ordnerstruktur für ein Forschungsprojekt

```
ahnenforschung/
  LIESMICH.md                    wie der Ordner gedacht ist
  REGELN.md                      Arbeitsregeln für den Assistenten
  QUELLEN.md                     welche Website wofür, Zugang, Stolpersteine
  ANFRAGEN.md                    jede Anfrage mit Datum und Status
  OFFENE_PUNKTE.md               was nur der Mensch klären kann: Familie fragen, Ämter, vor Ort
  PRUEFUNGEN.md                  Einwände des unabhängigen Prüfers und was daraus wurde
  recherche.md                   Suchprotokoll der Hauptlinie: Funde und Leerläufe mit Datum
  stammbaum.md                   Personen mit Daten, Status und Fundstelle
  quellen/
    FUNDSTELLEN.md               jede Fundstelle: Archiv, Buch, Seite, Akt-Nr., Link
    Namensregister.md            alle Namensträger, auch ohne erkennbaren Bezug
    kirchenbuecher/              Belegbilder, sprechend benannt
  zweig-ehepartner/              weiterer Zweig, z. B. die Linie des Ehepartners
    recherche.md                 eigenes Suchprotokoll
    stammbaum.md                 eigene Personen
    FUNDSTELLEN.md               eigene Fundstellen
    belege/                      eigene Belegbilder
  anfragen/
    VORLAGEN.md                  Briefe an Standesamt, Archive, Forum
  dokumente/                     Familienpapiere, Fotos
```

Jeder weitere Familienzweig (etwa die Linie des Ehepartners) bekommt einen eigenen Unterordner mit Suchprotokoll, Stammbaum und Fundstellen; die Tabelle „Zweige“ in REGELN.md sagt, welche Datei wozu gehört. Zusammengeführt wird erst, wenn der Mensch es entscheidet. Belegbilder benennen nach dem Muster Ort_Buch_Jahr_Bild_Ereignis_Nr.jpg.

## Datei REGELN.md

~~~markdown
# Arbeitsregeln für die Familienforschung

Lies vor jeder Recherche QUELLEN.md, ANFRAGEN.md und die Dateien des Zweigs,
um den es geht (Tabelle unten). Recherchiere nichts, was dort schon erledigt
oder ohne Treffer steht. Große Protokolle nicht ganz lesen: erst nach Name,
Ort oder Archiv durchsuchen, dann den passenden Abschnitt lesen.

## Zweige
| Zweig | Personen | Suchprotokoll | Fundstellen |
|---|---|---|---|
| [Hauptlinie, z. B. Familie des Vaters] | stammbaum.md, quellen/Namensregister.md | recherche.md | quellen/FUNDSTELLEN.md |
| [Linie des Ehepartners] | zweig-ehepartner/stammbaum.md | zweig-ehepartner/recherche.md | zweig-ehepartner/FUNDSTELLEN.md |

Zweige nicht mischen: Funde aus einem Zweig nur in dessen Dateien eintragen,
bis ich die Zusammenführung freigebe. Neuer Zweig = neuer Unterordner und neue
Zeile in dieser Tabelle.

## Status
- belegt: zeitnaher Originaleintrag zum Ereignis, am Scan selbst gesehen, mit Fundstelle
  (Archiv, Bestand, Buch, Seite/Bild, Akt-Nr.); „belegt (Abschrift)“, wenn nur meine
  Abschrift mit Fundstelle vorliegt; „belegt (amtliche Abschrift)“ für später ausgestellte
  Urkunden, Registerausdrucke, odpis oder Taufscheine
- überliefert: Familienerzählung und spätere Angaben aus zweiter Hand
  (z. B. Geburtsort oder Alter in einem Heirats- oder Sterbeakt)
- vermutet: plausibel, aber ohne Beleg; dazuschreiben, welche Akte es klären würde
- Ein Index-Treffer ist ein Hinweis, noch kein Beleg.

## Regeln
1. Archive, Bestände, Signaturen und Links nur nennen, wenn sie belegt sind. Sonst „ungeprüft“.
2. Portale nur abfragen, wenn ich die Abfrage auslöse oder erlaube, und nach deren
   Nutzungsbedingungen; ein Browser-Agent in meiner Sitzung gilt als automatisierter Zugriff.
   Wo das verboten oder unklar ist, frage ich selbst ab.
   Keine Massenabfragen, keine Komplett-Downloads.
3. E-Mails, Forenbeiträge und Zahlungen erledige ich selbst. Der Assistent schreibt Entwürfe nach anfragen/.
4. Unsichere Lesungen mit [?] markieren, lieber „nicht lesbar“ als geraten.
5. Daten lebender Personen nicht in Foren oder auf Websites; Namensregister und Stammbaum
   mit Lebenden bleiben privat. Heikle Funde erst mit mir besprechen. Vor jeder Veröffentlichung von Scans die Bedingungen der Quelle prüfen.

## Nach jedem Fund prüfen
1. Neue Schreibweise: in allen Quellen suchen, die für die alte schon abgefragt wurden.
2. Neuer Ort: dort und in den Nachbarpfarreien suchen.
3. Neue Person im Akt (Eltern, Paten, Zeugen mit dem Familiennamen): eigene Akten prüfen.
4. Neue Generation: sofort in den Stammbaum des Zweigs, mit Status und Fundstelle,
   und gleich die nächste Generation suchen. Notieren, wie weit die Linie jetzt reicht.
5. Bestandslücke: klären, wo die fehlenden Jahre liegen.
6. Hinweis aus Zeitung, Buch, Forum oder anderer KI: bis zum Ende verfolgen.

## Nach jeder Sitzung
- Funde in die Fundstellen-Datei des Zweigs, Personen in dessen Stammbaum
- Suchen mit und ohne Treffer ins Suchprotokoll des Zweigs, mit Datum
- Eine Spur ist erst erledigt mit: belegt / ohne Treffer durchgesehen (Buch, Jahre)
  / Quelle fehlt, liegt vermutlich in … Sonst als offen mit nächstem Schritt
- Verschickte Anfragen in ANFRAGEN.md
- Was nur ich klären kann (Familie fragen, Amt anschreiben, vor Ort, bezahlen),
  in OFFENE_PUNKTE.md; Erledigtes dort abhaken
- Register gelten nicht als vollständig: „nicht im Register“ heißt erst
  „nicht da“, wenn der Jahrgang seitenweise gelesen ist
- Ein frischer Prüf-Agent liest Funde und Protokoll gegen und listet Lücken;
  der Assistent bewertet seine Arbeit nicht selbst
~~~

## Datei OFFENE_PUNKTE.md

~~~markdown
# Offene Punkte für den Menschen

Was der Assistent nicht selbst erledigen kann. Neueste oben in jedem Abschnitt.
Erledigt: abhaken, Datum und Ergebnis dazu, nach einem Monat ins Archiv unten.

## A. Familie fragen
| Nr. | Zweig | Wen | Frage / was fotografieren | Wozu (welche Lücke, Spur) | Priorität | seit | Status |
|---|---|---|---|---|---|---|---|
| A1 | [Hauptlinie] | [Großmutter] | [z. B. Familienstammbuch: Heiratsurkunde fotografieren] | [Ort der Heirat fehlt] | hoch | [TT.MM.JJJJ] | offen |

## B. Ämter, Archive, Pfarrämter
| Nr. | Zweig | Stelle | Was anfordern | Wer ist berechtigt, welche Nachweise | Kosten | Entwurf | Priorität | Wiedervorlage | Status |
|---|---|---|---|---|---|---|---|---|---|
| B1 | [Hauptlinie] | [Standesamt X] | [Geburtsurkunde Nr. …] | [Sohn der eingetragenen Person; Ausweis, eigene Geburtsurkunde als Abstammungsnachweis; beim Amt bestätigen lassen] | [vorher erfragen] | anfragen/[Datei] | mittel | [6 Wochen nach Versand] | Entwurf / gesendet am … / Antwort offen |

## C. Selbst erledigen (vor Ort, Login, Bezahlen, Forum)
| Nr. | Zweig | Was | Wo | Wozu | Priorität | Status |
|---|---|---|---|---|---|---|

## Erledigt
~~~

## Leitfaden: Gespräch mit Zeitzeugen

- Offen fragen („Erzähl mal von …“), nicht nur Ja/Nein; nach Spitznamen, Rufnamen und Hofnamen fragen.
- Fotos und Dokumente mitbringen und gemeinsam ansehen; Rückseiten fotografieren.
- Gezielt nach Papieren fragen: Familienstammbuch, Ahnenpass, Taufscheine, Konfirmationsscheine, Militärpapiere (Wehrpass, Soldbuch, Entlassungsschein), Feldpost, Sterbebilder, Traueranzeigen, Meister- und Gesellenbriefe.
- Nach Orten, Paten, Nachbarn, Berufen, Umzügen und nach Verwandten fragen, die mehr wissen könnten.
- Wörtlich mitschreiben, mit Datum und Namen der erzählenden Person; alles daraus ist „überliefert“.

## Datei PRUEFUNGEN.md

~~~markdown
# Prüfungen von außen

| Datum | Was geprüft (Personen, Dateien) | Prüfer (Modell / Person) | Einwand | Reaktion (geändert / begründet verworfen, vom Menschen entschieden) |
|---|---|---|---|---|
~~~

## Datei QUELLEN.md

~~~markdown
# Quellen: welche Website wofür

| Website / Archiv | wofür | Zugang (Konto, Kosten) | Stolpersteine, Tricks |
|---|---|---|---|
| [Name, Link] | [Region, Zeitraum, Art der Akten] | [frei / Konto / Abo] | [z. B. drosselt bei schnellen Abfragen] |

Neue Website oder neuer Trick beim Zugang: sofort hier eintragen.
~~~

## Datei quellen/FUNDSTELLEN.md

~~~markdown
# Fundstellen

| Person | Ereignis | Datum | Archiv / Bestand | Signatur | Buch, Jahrgang | Bild / Seite | Akt-Nr. | Link | abgerufen am | Datei | Inhalt kurz | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Vorname Name] | Taufe | [TT.MM.JJJJ] | [Archiv, Bestand] | [Signatur] | [Buch, Jahr] | [Bild] | [Nr.] | [Link zum Scan] | [TT.MM.JJJJ] | [Dateiname] | [Eltern, Paten, Ort] | belegt |
~~~

## Datei recherche.md

~~~markdown
# Recherche-Log

## Stand und nächste Schritte
- [Person]: [was offen ist, nächster Schritt]

## Protokoll (neueste oben)

### [TT.MM.JJJJ] [Person]: [Frage]
- Quelle: [Datenbank oder Buch], [Region oder Bestand], [Jahrgänge], [Schreibweisen]
- Umfang: vollständig gelesen / nur Register / nur Index
- Ergebnis: [Fund mit Fundstelle] oder „ohne Treffer“
- Folgesuchen: [aus den sechs Prüfungen], offen / erledigt
~~~

## Datei ANFRAGEN.md

~~~markdown
# Anfragen

| Stelle | Gegenstand | verschickt am | Antwort am | Status | Datei |
|---|---|---|---|---|---|
| [Archiv, Standesamt] | [Akt, Person, Jahr] | [TT.MM.JJJJ] | | offen | anfragen/[Datei] |

Vor jeder neuen Anfrage hier nachsehen: keine Stelle doppelt anschreiben.
~~~

## Datei stammbaum.md

~~~markdown
# Stammbaum

## [Vorname Name] (Generation [1 = du, 2 = Eltern …])

| Angabe | Wert | Status | Quelle (Fundstelle) |
|---|---|---|---|
| Geburt / Taufe | | | |
| Heirat(en) | | | |
| Tod / Begräbnis | | | |
| Wohnorte | | | |
| Beruf | | | |
| Konfession | | | |
| Eltern | | | |
| Geschwister | | | |
| Kinder | | | |
| Historischer Zusammenhang | | | |

Leere Felder bleiben leer. Nichts ergänzen, was nicht belegt oder überliefert ist.
~~~

## Datei quellen/Namensregister.md

~~~markdown
# Namensregister

Alle gefundenen Träger der Familiennamen, auch ohne erkennbaren Bezug.
Privat: enthält Lebende; nicht veröffentlichen, für Dritte eine Fassung ohne Lebende.
Bezug: ★★★ in der Linie belegt · ★★ wahrscheinlich verwandt · ★ nur gleicher Name

| Name (wie im Akt) | Ereignis, Jahr | Ort / Pfarrei | Eltern / Partner | Fundstelle | Bezug | Notiz |
|---|---|---|---|---|---|---|
| | | | | | ★ | |

Schreibweisen bisher: [alle Varianten, die gesucht wurden]
~~~

## Datei anfragen/VORLAGEN.md

~~~markdown
# Vorlagen für Anfragen

Kurz, mit allem Bekannten, mit Bitte um vorherige Kostenmitteilung. Entwürfe hier ablegen, Versand in ANFRAGEN.md eintragen.

## Anfrage an ein deutsches Standesamt oder Stadtarchiv

```
Betreff: Anfrage [Geburts-/Heirats-/Sterbeeintrag] [Name], [Jahr]

Sehr geehrte Damen und Herren,

ich erforsche meine Familiengeschichte und bitte um einen beglaubigten
Registerausdruck bzw. eine Kopie des vollständigen [Eintrags] einschließlich
aller Hinweise und Randvermerke von
  [Vorname Name], [geboren/verheiratet/gestorben] am [Datum] in [Ort],
  Registernummer [Nr., falls bekannt].
Ich bin [Verwandtschaft, z. B. Enkel]; ein Nachweis liegt bei.
Falls der Eintrag nach Ablauf der Schutzfrist im Archiv liegt, wäre ich für
einen Hinweis auf die zuständige Stelle dankbar.
Bitte teilen Sie mir die Kosten vorab mit.

Mit freundlichen Grüßen
[Name, Anschrift, E-Mail]
```

## Anfrage an ein polnisches Staatsarchiv (Akten nach Ablauf der Fristen)

Für Akten, die schon im Staatsarchiv liegen (Geburten älter als 100, Heiraten und Sterbefälle älter als 80 Jahre). Vorher auf szukajwarchiwach prüfen, ob der Jahrgang schon gescannt ist. Eine Suche durch das Archiv heißt „kwerenda“ und ist meist gebührenpflichtig.

```
Temat: Kwerenda genealogiczna – [Imię Nazwisko], [miejscowość], [lata]

Szanowni Państwo,

zajmuję się historią mojej rodziny i uprzejmie proszę o przeprowadzenie
kwerendy oraz o skan lub kopię aktu [urodzenia/małżeństwa/zgonu]:
  [Imię Nazwisko], [data lub lata], USC/parafia [miejscowość],
  zespół [nazwa/numer zespołu, jeśli znany], sygnatura [jeśli znana],
  nr aktu [jeśli znany].
Proszę o wcześniejszą informację o kosztach.

Z poważaniem
[Imię Nazwisko, adres, e-mail]
```

## Anfrage an ein polnisches Standesamt (USC, Akten innerhalb der Fristen)

Für jüngere Akten im Standesamt. Ein vollständiger Auszug heißt „odpis zupełny“ (gibt den ganzen Akt mit Randvermerken wieder). Berechtigt sind u. a. die Person selbst, Ehegatten, Vorfahren, Nachfahren und Geschwister (Skill-Referenz lesehilfe.md, Abschnitt „Schutzfristen und Auskunftsrechte“); die Verwandtschaft ist mit Urkunden nachzuweisen. Welche Nachweise, Gebühren und welcher Antragsweg (oft Formular oder elektronisch) gelten, beim USC erfragen.

```
Temat: Wniosek o odpis zupełny aktu [urodzenia/małżeństwa/zgonu] – [Imię Nazwisko]

Szanowni Państwo,

uprzejmie proszę o wydanie odpisu zupełnego aktu [urodzenia/małżeństwa/zgonu]:
  [Imię Nazwisko], [data], [miejscowość], nr aktu [jeśli znany].
Jestem [stopień pokrewieństwa, np. wnukiem/wnuczką] tej osoby;
pokrewieństwo dokumentują załączone akty: [lista].
Proszę o informację o opłacie i wymaganych dokumentach.

Z poważaniem
[Imię Nazwisko, adres, e-mail]
```

## Anfrage an Arolsen Archives oder das Bundesarchiv

Für Personalunterlagen der Wehrmacht hat das Bundesarchiv (Abteilung PA) eigene Antragsformulare auf seiner Website; diese verwenden statt eines freien Briefs. Der Brief unten passt für Arolsen und allgemeine Anfragen.

```
Betreff: Anfrage zu [Name], geb. [Datum] in [Ort]

Sehr geehrte Damen und Herren,

ich bitte um Auskunft über alle Unterlagen zu
  [Name], geboren [Datum] in [Ort],
  [Schicksal: z. B. Kriegsgefangener, ab [Jahr] Zivilarbeiter in [Ort];
  Soldat, Einheit falls bekannt].
Bereits bekannt sind: [Fundstellen mit Signaturen].
Ich bin [Verwandtschaft].

Mit freundlichen Grüßen
[Name, Anschrift, E-Mail]
```

## Forumsbeitrag (Polnisch)

```
Temat: [Nazwisko] – [miejscowość / parafia], [lata]

Dzień dobry,

szukam informacji o [Imię Nazwisko], ur. ok. [rok] w [miejscowość],
parafia [parafia].
Sprawdziłem/Sprawdziłam już: [Geneteka, księgi, roczniki, pisownie].
Znalazłem/Znalazłam: [akt, rok, numer, sygnatura].
Moje pytanie: [jedno konkretne pytanie].

Będę wdzięczny/wdzięczna za każdą wskazówkę.
Pozdrawiam
[Imię]
```
~~~
