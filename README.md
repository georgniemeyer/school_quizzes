# School Quizzes

Interaktive Lernquizze für den Unterricht. Jedes Quiz ist eine einzelne HTML-Datei: kein Build, keine Installation, einfach im Browser öffnen.

## Quizze

| Quiz | Fach und Stufe | Fragen | Modi | Direkt spielen |
| --- | --- | --- | --- | --- |
| [EU-Experten-Akademie](eu_quiz_4te_klasse.html) | Sachunterricht, 4. Klasse | 18 | Multiple Choice, Freitext | [Starten](https://georgniemeyer.github.io/school_quizzes/eu_quiz_4te_klasse.html) |

Weitere Quizze folgen. Neue Einträge kommen als eigene Zeile in diese Tabelle.

Der Direktlink funktioniert, sobald GitHub Pages für dieses Repository aktiviert ist (siehe unten).

## Verwenden

**Lokal**

1. Repository klonen oder die gewünschte HTML-Datei herunterladen.
2. Datei im Browser öffnen.

**Online mit GitHub Pages**

1. Öffne im Repository **Settings > Pages**.
2. Wähle den Branch `main` und den Ordner `/ (root)`.
3. Nach kurzer Zeit ist jedes Quiz unter `https://georgniemeyer.github.io/school_quizzes/<dateiname>.html` erreichbar.

Für die Weitergabe an eine Klasse reicht der Link. Die Kinder brauchen weder Konto noch Installation.

## Gemeinsame Grundlagen

Alle Quizze folgen demselben Aufbau, damit sie sich ähnlich bedienen und sich leicht erweitern lassen:

- Eine Datei pro Quiz mit HTML, CSS und JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (Browser-Build per CDN), [Lucide](https://lucide.dev/) für Icons, [canvas-confetti](https://github.com/catdad/canvas-confetti) für den Abschluss-Effekt
- Google Fonts: Fredoka und Plus Jakarta Sans
- Töne über die Web Audio API, es werden keine Audiodateien benötigt
- Fragen als Array im Skriptbereich der Datei

**Wichtig:** Tailwind, Icons, Konfetti und Schriften werden von externen Servern geladen. Ohne Internetverbindung funktionieren die Quizze nur eingeschränkt. In Schulnetzen mit gesperrten CDNs müssen die Bibliotheken lokal eingebunden werden.

## Neues Quiz hinzufügen

1. Eine bestehende Datei als Vorlage kopieren und umbenennen. Schema: `<thema>_quiz_<stufe>.html`.
2. Das Array `rawQuestions` mit den neuen Fragen füllen (Aufbau siehe unten).
3. Titel, Texte auf dem Startbildschirm und die feste Fragenzahl anpassen.
4. Die Datei hochladen und in der Tabelle oben ergänzen.

---

# EU-Experten-Akademie (4. Klasse)

Datei: `eu_quiz_4te_klasse.html`

Das Quiz prüft, ob Schülerinnen und Schüler die EU nicht nur aufzählen, sondern verstehen: Wie ist sie entstanden, wer entscheidet was, und warum sichert sie Frieden und Wohlstand?

## Themen

- Unterschied zwischen Europa und der EU
- Entstehung: EGKS (Montanunion, 1951) und EWG (Römische Verträge, 1957)
- Die sechs Gründungsstaaten
- Vertrag von Maastricht (1992/1993)
- Friedenssicherung und die vier Grundfreiheiten des Binnenmarkts
- Die fünf Organe: Kommission, Parlament, Rat der EU, Europäischer Rat, Gerichtshof
- Die drei Ebenen der Zusammenarbeit: wirtschaftlich, politisch, in Krisenzeiten
- Schengen, Brexit, Nicht-EU-Länder
- Geografie: höchster Berg und längster Fluss der EU

## Spielmodi

| Modus | So funktioniert er |
| --- | --- |
| Multiple Choice (Profi) | Vier Antworten pro Frage, die inhaltlich nah beieinander liegen. Die Reihenfolge wird bei jeder Frage und jedem Durchlauf neu gemischt. |
| Freitext-Challenge | Keine Antwortvorgaben. Die Antwort wird eingetippt und anhand von Schlüsselbegriffen ausgewertet. |

## Weitere Funktionen

- Tipp-Button mit fachlichem Hinweis zu jeder Frage
- Erklärung nach jeder Antwort, auch bei richtigen Antworten
- Fachlexikon als Overlay, jederzeit aufrufbar
- Punktestand und Fortschrittsanzeige
- Persönliche Urkunde mit Name, Datum und Modus, druckbar oder als PDF speicherbar
- Soundeffekte (abschaltbar) und Konfetti zum Abschluss

## Wie die Freitext-Auswertung arbeitet

Die Eingabe wird normalisiert: Groß- und Kleinschreibung, Satzzeichen und Umlaute spielen keine Rolle. Danach prüft die App, ob die erwarteten Schlüsselbegriffe enthalten sind. Bei manchen Fragen müssen mehrere Begriffe vorkommen, zum Beispiel mindestens drei der sechs Gründungsstaaten.

Das ist ein Abgleich von Stichwörtern, kein Sprachverständnis. Formuliert jemand eine richtige Antwort mit eigenen Worten, wird sie unter Umständen nicht erkannt. Deshalb zeigt die App nach jeder Freitext-Antwort die Musterlösung und bietet den Button **Punkt anerkennen**, mit dem die Lehrkraft oder das Kind den Punkt nachträglich vergeben kann.

## Fragen anpassen

Alle Fragen stehen im Array `rawQuestions` im Skriptbereich am Ende der Datei:

```js
{
  id: 1,
  category: "Grundlagen",
  icon: "🌍",
  title: "Fragetext",
  guidanceMC: "Hinweis im Multiple-Choice-Modus",
  guidanceFree: "Hinweis im Freitext-Modus",
  freeKeywords: ["begriff1", "begriff2"],  // Schlüsselbegriffe für die Freitext-Auswertung
  freeMinMatch: 1,                         // optional: wie viele Begriffe mindestens vorkommen müssen
  freeSampleAnswer: "Musterlösung",
  options: [
    { text: "Richtige Antwort", correct: true },
    { text: "Falsche Antwort", correct: false }
  ],
  hint: "Tipp",
  explanation: "Erklärung nach der Antwort"
}
```

Die Position der richtigen Antwort im Array ist egal, die App mischt die Optionen selbst. Die Zahl der Fragen wird automatisch aus dem Array gelesen. Nur die Texte "18 Fragen" auf dem Startbutton und "/ 18" in der Auswertung sind fest eingetragen und müssen bei einer Änderung angepasst werden.

## Inhaltlicher Stand

Die Fragen entsprechen dem Wissensstand zum Zeitpunkt der Erstellung, zum Beispiel 27 Mitgliedstaaten und der Brexit im Januar 2020. Prüfe Zahlen und Fakten, bevor du das Quiz im Unterricht einsetzt, und passe sie bei Änderungen an.

---

## Lizenz

Dieses Repo ist nach [MIT](https://github.com/georgniemeyer/school_quizzes/blob/main/LICENSE) lizensiert. Feel free to share, adapt, and build upon it!


## Kontakt

Entwickelt vom Produktteam von Leaders of AI. Fragen und Ideen gehören als Issue in dieses Repository.
