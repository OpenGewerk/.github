# Wer was entscheidet

OpenGewerk ist ein kleines Projekt mit einem Maintainer. Diese Seite sagt, wer welche Aufgabe hat und wie Entscheidungen fallen. Sie gilt für alle Repositories der Organisation.

## Rollen

| Rolle | Wer | Aufgaben |
| --- | --- | --- |
| Maintainer | [@Musiker15](https://github.com/Musiker15) | Prüft und mergt Pull Requests, beantwortet Issues und Sicherheitsmeldungen, pflegt Konzepte und Fahrplan, veröffentlicht die Fassungen, betreut Website und Discord-Server und achtet auf den [Verhaltenskodex](CODE_OF_CONDUCT.md) |
| Mitwirkende | Alle, die ein Issue, eine Discussion oder einen Pull Request eröffnen oder etwas fachlich prüfen | Halten sich an die [Beitragsregeln](CONTRIBUTING.md) und den Verhaltenskodex |

## Wie entschieden wird

- Eine kleine Korrektur wird in ihrem Pull Request entschieden.
- Alles Größere beginnt als Issue oder Discussion, damit es besprochen ist, bevor jemand baut. Was gebaut wird, steht danach im Konzept des Repositories unter `docs/konzept/`.
- Der Maintainer hört sich die Argumente an und entscheidet dann, auch im Streitfall. Entscheidung und Grund stehen im Issue oder im Pull Request.
- Eine Entscheidung, die schwer umkehrbar ist, wird als Architecture Decision Record festgehalten, siehe [Beitragsregeln](CONTRIBUTING.md#architekturentscheidungen).
- Bei Regeln aus Normen, Steuer- und Arbeitsrecht zählt die Fundstelle. Eine Mehrheit ersetzt sie nicht.
- Gibt es etwas Neues zu sagen, lässt sich jede Entscheidung wieder aufrollen.

Änderungen kommen über Pull Requests nach `main`, und gemergt wird, wenn die Prüfungen bestanden sind.

## Maintainer werden

Einen festen Weg gibt es nicht. Wer eine Weile gut mitgearbeitet hat und mehr übernehmen möchte, kann fragen oder wird gefragt.

## Wenn der Maintainer ausfällt

Vertrauenspersonen haben Zugang zu allem, was das Projekt braucht: zum GitHub-Konto, zu den Domains, zu Docker Hub und zu den Servern. Fällt der Maintainer aus, können sie innerhalb einer Woche Issues beantworten, Pull Requests mergen und Fassungen veröffentlichen oder das Projekt an jemanden übergeben, der das tut. Vorher entscheiden sie nicht mit.

Einen Schlüssel zum Signieren muss niemand übergeben: Die Releases signiert der Workflow auf GitHub über Sigstore. Und weil Anwendungen, Spezifikation und Website unter freien Lizenzen stehen, darf jeder mit einer Kopie unter eigenem Namen weitermachen.
