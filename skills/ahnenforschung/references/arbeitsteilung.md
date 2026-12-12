# Arbeitsteilung: Hilfsagenten und Prüfung von außen

Gilt für laufende Projekte mit Dateizugriff. Bei einer Einzelfrage brauchst du beides nicht.

## Inhalt
- [Hilfsagenten](#hilfsagenten)
- [Prüfung von außen](#prüfung-von-außen)

## Hilfsagenten

Wenn deine Umgebung Hilfsagenten (Subagenten) mit wählbarem Modell anbietet, gib mechanische Aufgaben an ein kleineres, günstigeres Modell ab und behalte die Urteile selbst. Es lohnt sich erst bei größeren Mengen (etwa ab 20 Abfragen, Dateien über 200 Zeilen oder vielen Seiten); sonst kostet die Übergabe mehr, als sie spart.

- **Abgeben (kleinstes Modell):** große Protokolle nach einem Namen oder Ort durchsuchen und das Gefundene mit Datei und Zeile zusammenfassen; Listen und Tabellen aus vorhandenen Dateien zusammenstellen.
- **Abgeben (mittleres Modell):** eine festgelegte Liste von Datenbankabfragen abarbeiten, aber nur, wenn der Mensch diese Abfragen erlaubt hat und die Nutzungsbedingungen des Portals es zulassen (Harte Regel 3 in [../SKILL.md](../SKILL.md)). Ein Browser-Agent in der angemeldeten Sitzung des Menschen gilt als automatisierter Zugriff: vor der Delegation die Nutzungsbedingungen des Portals prüfen; wo automatisierte Zugriffe verboten oder unklar geregelt sind (z. B. FamilySearch), fragt kein Hilfsagent ab, sondern der Mensch selbst. Je Portal nur ein Agent, keine Massenabfragen, keine Downloads ganzer Bestände. Außerdem: Seiten eines Jahrgangs vorsichten und Kandidaten mit Bildnummer melden (unverbindlich, Harte Regel 11).
- **Selbst behalten:** strittige Lesungen, Zuordnungen (ist das dieselbe Person?), Status-Entscheidungen, Schlüsse über Herkunft, alles, was in den Stammbaum geht.

Auftrag an einen Hilfsagenten:
- genaue Aufgabe mit Ausgabeformat; nur Fakten mit Fundstelle melden, nichts folgern, keine Projektdateien ändern, wenn das nicht ausdrücklich der Auftrag ist;
- einheitliche Rückgabe: Tabelle mit Fundstelle; „nicht gefunden“ getrennt von „nicht lesbar“; gelesener Bereich (Bilder x–y);
- Bilder vor dem Ansehen auf den nötigen Ausschnitt zuschneiden;
- keine Zugangsdaten; im Konto des Menschen nur lesen und ansehen, und nur in einer Sitzung, in der er angemeldet ist und das ausdrücklich erlaubt hat: nichts absenden, nichts bestellen, keine Einstellungen ändern, nichts herunterladen ohne seine Erlaubnis.

Kandidaten der Hilfsagenten prüfst du am Scan nach, bevor etwas als belegt gilt.

## Prüfung von außen

Bei jeder neuen Generation, jeder Zuordnung ab „sehr wahrscheinlich“, jeder als beendet erklärten Linie und jedem Text für Dritte lässt du einen **frischen Prüf-Agenten ohne Vorwissen aus deiner Sitzung** gegenlesen, mit einem Modell, das mindestens so stark ist wie deins. Gibt es keine Hilfsagenten, bitte den Menschen um eine zweite Sitzung dafür. Der Prüfer bekommt Daten und Frage, nicht deine Schlussfolgerung, und diese Prüfliste:

- Hat jede Angabe eine Fundstelle und den richtigen Status? Ist etwas als belegt markiert, das nur überliefert oder ein Index-Treffer ist?
- Stützt sich ein „nicht gefunden“ nur auf ein Register oder einen Index?
- Welche Querverweise und welche Umwege sind weder erledigt noch als offen notiert?
- Gibt es widersprüchliche Angaben (Daten, Namen, Orte), die nicht benannt sind?
- Was müsste der Mensch fragen oder anfordern, steht aber nicht in `OFFENE_PUNKTE.md`?
- Enthält ein Text für Dritte heikle Funde, Daten Lebender oder Bilder, deren Nutzungsrechte nicht geklärt sind?
- Stichprobe: einige zitierte Scans öffnen und strittige Stellen **blind** lesen, ohne die vorhandene Transkription, und erst danach vergleichen.

Der Prüfer liefert eine Liste von Einwänden mit Datei und Stelle, keine Note. Du arbeitest die Einwände ab. Einwände, die du für unzutreffend hältst, gibst du dem Menschen ungekürzt mit deiner Begründung weiter; er entscheidet. Prüfung, Einwand und Reaktion kommen mit Datum in `PRUEFUNGEN.md` (Vorlage in [vorlagen.md](vorlagen.md)).
