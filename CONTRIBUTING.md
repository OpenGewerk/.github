# Mitwirken an OpenGewerk

Schön, dass du hier bist. Diese Regeln gelten für alle Repositories der Organisation `opengewerk`.

Die Handwerkersoftware läuft: Kunden, Objekte und Aufträge, Angebot bis Rechnung mit E-Rechnung, der Regiebericht mit Unterschrift und die Zeiterfassung auf der Baustelle, auch ohne Netz. Der Kanzlei-Hub ist noch ein Konzept mit einer API-Spezifikation. Fachliche Rückmeldung aus dem Betriebsalltag ist deshalb weiter mehr wert als jeder Pull Request: Was fehlt in der Belegkette? Welche Frist überwacht heute niemand? Welche Prüfung im Elektrohandwerk läuft noch auf Papier, weil keine Software sie abbildet?

## Wo was hingehört

| Anliegen | Ort |
| --- | --- |
| Frage, Idee, Erfahrungsbericht, noch kein konkreter Vorschlag | Discussions des passenden Repositories |
| Kurze Frage, Zuruf, jemanden erreichen | [Discord](https://discord.gg/NRrEvbQdxz) |
| Austausch unter Betrieben, Erfahrungen, Vergleich mit anderer Software | [r/OpenGewerk](https://www.reddit.com/r/OpenGewerk/) auf Reddit |
| Konkreter Fehler | Issue mit der Vorlage *Fehlerbericht* |
| Konkreter Funktionswunsch oder Konzeptänderung | Issue mit der Vorlage *Funktionswunsch* |
| Sicherheitslücke | **Nicht** öffentlich, siehe [SECURITY.md](SECURITY.md) |
| Änderung an Dokument, Spezifikation oder Code | Pull Request |

Welches Repository das richtige ist:

- [`opengewerk`](https://github.com/OpenGewerk/opengewerk) für alles, was der Handwerksbetrieb benutzt.
- [`opengewerk-haustechnik`](https://github.com/OpenGewerk/opengewerk-haustechnik) für alles, was der Betreiber eines Gebäudes und seine Haustechnik benutzen.
- [`opengewerk-kanzlei`](https://github.com/OpenGewerk/opengewerk-kanzlei) für alles, was die Steuerberaterkanzlei benutzt.
- [`opengewerk-api-spec`](https://github.com/OpenGewerk/opengewerk-api-spec) für alles, was zwischen beiden über die Leitung geht.
- [`opengewerk-website`](https://github.com/OpenGewerk/opengewerk-website) für die Seite unter opengewerk.de.

Im Zweifel reicht ein Issue im Hauptrepository, es wird dann verschoben.

Der [Discord-Server](https://discord.gg/NRrEvbQdxz) ist für das Dazwischen: eine kurze Frage, ein Zuruf, jemanden erreichen. Er ersetzt die Discussions nicht, denn ein Chatverlauf ist nicht durchsuchbar. Was dort geklärt wird und für andere zählt, gehört hinterher in eine Discussion oder ein Issue, sonst findet es in einem halben Jahr niemand wieder.

Das Subreddit [r/OpenGewerk](https://www.reddit.com/r/OpenGewerk/) ist für den Austausch unter Betrieben: Erfahrungen aus dem Alltag, Vergleiche mit anderer Software, Fragen zum Selbsthosten. Auch dort gilt: was als Fehler oder Wunsch übrig bleibt, wird ein Issue. Eine Sicherheitslücke gehört weder dorthin noch in den Discord, sondern auf den Weg in der [SECURITY.md](SECURITY.md).

## Labels und Vorlagen

Alle Repositories haben dieselben sechs Labels: *Fehler*, *Funktionswunsch*, *Dokumentation*, *Konzept*, *Gute erste Aufgabe* und *Hilfe gesucht*, mit denselben Farben und Beschreibungen. `opengewerk`, `opengewerk-haustechnik` und `opengewerk-kanzlei` haben dazu je ein Label für ihre Module und Bereiche. Ein neues Repository bekommt die sechs mit `gh label clone opengewerk/opengewerk-api-spec --repo opengewerk/<neues-repository>`, danach werden die englischen Vorgaben von GitHub gelöscht.

Die Vorlagen für Issues in diesem Repository unter `.github/ISSUE_TEMPLATE` gelten für jedes Repository der Organisation ohne eigene, heute für die Website und für dieses Repository selbst. Die Anwendung, die Haustechnik, der Kanzlei-Hub und die Spezifikation haben eigene.

## Sprache

- Dokumente, Issues, Pull-Request-Beschreibungen, Labels und Oberflächentexte sind auf **Deutsch**.
- Eingebürgerte Fachbegriffe bleiben englisch: Pull Request, Issue, Commit, Branch, Repository, Scope, Webhook.
- **Code ist Englisch**, ohne Ausnahme: Bezeichner, Kommentare, Testnamen und die Namen von Code-Dateien, auch in Migrationen und in den Skripten der Workflows. Deutsch bleibt, was ein Mensch in einer Oberfläche liest, etwa ein `name:` eines Workflows oder die Meldung einer Prüfung.
- Feldnamen in Datenstrukturen und JSON-Schemas sind englisch, ihre Beschreibungen deutsch.
- Lizenztexte werden nicht übersetzt.

## Dateien

Das gilt für jede Datei in jedem Repository der Organisation, und die CI prüft es bei jedem Push:

- **UTF-8 ohne BOM.** Umlaute stehen direkt im Text, ä ö ü ß, kein HTML-Escaping.
- **LF als Zeilenende**, geregelt über `.gitattributes`. Unter Windows nichts an `core.autocrlf` drehen, das erledigt die Datei.
- Einrückung und Leerzeichen richten sich nach `.editorconfig`.
- Keine Platzhalter wie TODO, TBD oder Beispieltext in committeten Dateien. Was noch nicht existiert, wird in einem Satz beschrieben.
- Im Hauptrepository ist die Formatierung Teil der Prüfung: vor dem Commit `pnpm run format`, sonst wird der Job "Typprüfung, Lint und Tests" rot. Markdown, Workflows und Migrationen nimmt `.prettierignore` aus.

## Code-Stil

- Geschrieben wird TypeScript im Modus `strict`. Es gelten die empfohlenen Regeln von [ESLint](https://eslint.org/docs/latest/rules/) und [typescript-eslint](https://typescript-eslint.io/rules/), dazu die eigenen des Projekts in [`eslint.shared.js`](https://github.com/OpenGewerk/opengewerk/blob/main/eslint.shared.js), jede mit ihrem Grund daneben.
- Für die Formatierung ist Prettier zuständig, eingestellt in `.prettierrc.json`.
- Die CI prüft beides bei jedem Pull Request in den Repositories der Anwendungen. Ein Verstoß macht sie rot.

## Tests

Jede neue Funktion und jede Korrektur eines Fehlers bringt Tests für die automatische Testreihe mit, im selben Pull Request. Der Test zu einer Korrektur schlägt ohne sie fehl. Was kein Test prüfen kann, etwa eine Formulierung oder eine Farbe, probierst du aus und schreibst in den Pull Request, wie.

Wie die Tests laufen, steht in der Entwicklungsanleitung des Repositories, für die Handwerkersoftware unter [Entwicklung](https://github.com/OpenGewerk/opengewerk/blob/main/docs/entwicklung.md). Liest eine Änderung fremde Daten, spricht sie mit einem weiteren Server oder braucht sie mehr Rechte, gehört sie auch in das [Sicherheitsmodell](https://github.com/OpenGewerk/opengewerk/blob/main/docs/sicherheit.md).

## Commits

- Eine Commit-Nachricht sagt auf Deutsch, was sich ändert, in der Gegenwartsform: `Scope-Tabelle um Zuordnung zu Endpunkten ergänzt`.
- Erste Zeile kurz, danach Leerzeile, dann bei Bedarf die Begründung. Das Warum gehört in den Text, nicht in den Code.
- Ein Commit ist eine Änderung. Aufräumen und Inhalt nicht mischen.

## Pull Requests

1. Fork anlegen oder, mit Schreibrechten, einen Branch von `main` abzweigen.
2. Änderung umsetzen und `CHANGELOG.md` unter `## [Unreleased]` ergänzen, im passenden Abschnitt und mit einem Satz, warum. Das gehört zu jedem Pull Request in einem Repository mit CHANGELOG; `.github` und `opengewerk-website` haben keines.
3. Pull Request eröffnen, die Vorlage ausfüllen und auf das zugehörige Issue verweisen. Soll der Pull Request ein Issue schließen, gehört unter den deutschen Text eine englische Zeile `Closes #<Nummer>`: GitHub erkennt nur die englischen Schlüsselwörter, ein „Schließt #12“ bewirkt nichts.
4. Auf die Prüfung warten. `main` ist geschützt, direkte Pushes gibt es nicht.

Kommt der Pull Request aus einem Fork, von außerhalb der Organisation oder von Dependabot, prüft ihn ein Maintainer vor dem Merge. Ein automatisches Security-Review läuft dort nicht, und darauf warten musst du auch nicht.

Ein Pull Request eines Mitglieds aus einem Branch des Repositorys bekommt das automatische Security-Review, ein Entwurf erst, wenn er bereit zur Prüfung ist. Es erscheint als Review am Pull Request und als Prüfung `PR-Security-Review`. Als Befund am Pull Request gilt nur, was er einführt, ändert oder neu erreichbar macht. Steht die Zeile eines solchen Befunds im Diff, hängt es einen Kommentar an diese Zeile, liegt sie sonst in einer geänderten Datei, an die Datei, höchstens 50 neue je Lauf; was darüber hinausgeht, außerhalb der geänderten Dateien liegt oder in einer Datei, die GitHub bei sehr großen Pull Requests nicht mehr auflistet, steht nur im Review. Eine Schwachstelle, die schon vorher bestand und die der Pull Request weder ändert noch neu erreichbar macht, bleibt privat, auch wenn er ihre Datei ändert: Sie steht als Code-Scanning-Alert im Repository, den nur sieht, wer dort schreiben darf. Ist der Befund eines solchen Kommentars behoben, stellt ein späterer Lauf das fest, antwortet im Thread und schließt ihn. Ein Fehler, der schon vorher bestand und keine Schwachstelle ist, steht im Review unter "Nebenbei gefunden" und macht die Prüfung nicht rot. Konnte das Review mangels Guthaben nicht abschließen, bleibt die Prüfung neutral, und am Pull Request erscheint kein Review. Geprüft wird jeweils der neueste Commit; wird nur Titel oder Beschreibung geändert, startet kein neues Review. Issues, die der Pull Request schließt und die jemand von außerhalb der Organisation geschrieben hat oder die in einem Repository eines anderen Eigentümers liegen, misst es nicht, und das Review nennt sie. Ändern sich Head oder Zielzweig, während das Review läuft, wird die Prüfung nicht grün: neutral, wenn es nichts findet und keinen Thread offen lässt, sonst rot. Wird der Pull Request erst danach auf einen anderen Zielzweig umgestellt, prüft erst ein neuer Push oder das Wiederöffnen neu. Pull Requests des Coding-Agents von CodeRabbit aus einem Branch des Repositorys prüft es wie die eines Mitglieds. Ein Approve gibt es ihnen nie: Findet das Review etwas oder bleibt es unklar, bittet es um Änderungen, sonst bleibt es bei einem Kommentar. Das Review ist ein Hinweis, keine Freigabe: gemergt wird nach dem Blick eines Menschen.

Große Änderungen bitte vorher als Issue oder Discussion abstimmen. Ein fertiger Pull Request, dessen Richtung nicht passt, ist für beide Seiten ärgerlich.

## Änderungen an den Konzeptdokumenten

Die Konzepte unter `docs/konzept/` sind die verbindliche Quelle für den Funktionsumfang, auch jetzt, wo es Code gibt: was gebaut wird, steht zuerst dort. Für sie gilt zusätzlich:

- Versionsnummer in der Kopfzeile anheben und das Änderungsprotokoll am Dateiende ergänzen.
- Falsches wird an der Stelle selbst korrigiert, an der es steht. Eine Richtigstellung 400 Zeilen weiter unten liest niemand rechtzeitig.
- Betrifft die Änderung mehrere Repositories, im Pull Request darauf hinweisen.
- Rechtliche Aussagen brauchen eine Fundstelle: Paragraf, Norm oder Frist. Eine allgemeine Einschätzung reicht nicht.
- Jeder Punkt der Feature-Gliederung hat eine Phase in Abschnitt 10. Wer einen Punkt einträgt, trägt seine Phase im selben Zug ein.

## Änderungen an der API-Spezifikation

- Erst den Vertrag ändern, dann die Implementierungen. Nie umgekehrt.
- Prüfen, ob die Änderung ein Breaking Change ist. Die Kriterien stehen in der README von `opengewerk-api-spec`.
- Scopes, Endpunkte und Webhooks müssen zwischen Spezifikation und Konzeptdokumenten übereinstimmen.

## Formulare und Grenzwerte für ein Gewerk

Prüfprotokolle und andere Formulare sind Dateien, kein Code. Sie liegen im Paket ihres Gewerks unter `packages/gewerke/<gewerk>/` im Repository [`opengewerk`](https://github.com/OpenGewerk/opengewerk): die Definition als JSON unter `formulare/`, die Grenzwerte als Regeln mit Fundstelle unter `regeln/`, beide im `manifest.json` des Pakets eingetragen. Das erste Paket ist Elektro und PV mit dem Prüfprotokoll nach DIN VDE 0100-600. Wie eine Definition aufgebaut ist, zeigt dessen Datei, und die Feldarten beschreibt das Kapitel zur Formular-Engine in der [Entwicklung](https://github.com/OpenGewerk/opengewerk/blob/main/docs/entwicklung.md).

- Eine gemergte Definition wird nicht mehr geändert. Wer sie verbessert, legt eine neue Datei mit der nächsten Fassung an (`<schlüssel>.v2.json`), denn ein ausgefülltes Formular wird mit der Fassung gelesen, in der es entstanden ist.
- Ein Grenzwert steht nie im Formular, sondern als Regel mit Gültigkeitsbeginn und Fundstelle, also Norm, Ausgabe und Abschnitt. Ein Wert ohne Fundstelle wird nicht übernommen.
- Die Tests des Pakets prüfen, was ohne Code schiefgehen kann: ein Schlüssel zweimal, eine Auswahl ohne Möglichkeiten, eine Einheit oder Regel, die es nicht gibt. `pnpm run test` im Paket genügt.
- Grenzwerte brauchen eine fachkundige Abnahme. Wer beruflich prüft, ist dafür besonders willkommen; jede fachliche Frage bekommt ein eigenes Issue.

## Architekturentscheidungen

Entscheidungen, die schwer umkehrbar sind oder mehrere Module betreffen, werden als Architecture Decision Record festgehalten, siehe `docs/adr/` im Hauptrepository. Wer eine bestehende Entscheidung umstoßen will, schreibt ein neues Record und setzt das alte auf `überholt durch`. Weicht der Code in einem Punkt ab, ohne die Entscheidung umzustoßen, bekommt das Record einen datierten Nachtrag mit Grund; umgeschrieben wird ein angenommenes Record nicht.

## Lizenz deiner Beiträge

Mit einem Pull Request stellst du deinen Beitrag unter die Lizenz des jeweiligen Repositories: AGPL-3.0 für `opengewerk`, `opengewerk-haustechnik`, `opengewerk-kanzlei` und `opengewerk-website`, Apache-2.0 für `opengewerk-api-spec`. Ein Contributor License Agreement gibt es nicht, und das ist eine Festlegung, keine Lücke: Ein CLA bräuchte das Projekt nur, um seinen eigenen Code später zusätzlich unter eine geschlossene Lizenz stellen zu können. Genau das soll es nicht geben. Siehe Leitentscheidung 9 der Feature-Gliederung.

## Umgang miteinander

Es gilt der [Verhaltenskodex](CODE_OF_CONDUCT.md) der Organisation. Wer was entscheidet, steht in der [GOVERNANCE.md](GOVERNANCE.md).
