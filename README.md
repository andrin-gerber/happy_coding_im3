# Projektdokumentation Kinosterben in der Schweiz

## Über das Projekt
Das Datenjournalismus-Projekt analysiert den tiefgreifenden Wandel der Schweizer Kinolandschaft von den 1960er-Jahren bis in die Gegenwart. Anhand historischer und aktueller Daten wird sichtbar gemacht, wie viele Kinos verschwunden sind, wie sich ihre Standorte verlagert und Kapazitäten verändert haben.

Dieses Projekt entstand im Rahmen des Moduls Interaktive Medien III und wurde von den Studierenden Andrin Gerber, Benita Gautschi (Backend), Andri Csetreki und Jan Beatrix (Frontend) durchgeführt. Während die Backend-Entwickler die Daten beschafft, aufbereitet und bereitgestellt haben, gestalteten die Frontend-Entwickler daraus die visuelle Geschichte, die die Daten anschaulich und erlebbar macht.

---
## Learnings
### Wiederverwendbarkeit des Codes verbessern
Im Verlauf des Projekts haben wir erkannt, wie wichtig wiederverwendbarer und übersichtlich strukturierter Code ist. Beispielsweise haben wir die Gemeinden, die vom Kanton Bern zum Kanton Jura wechselten, zunächst in einem langen Codeblock einzeln zusammengeführt. Später erkannten wir mithilfe von KI, dass sich dieser Vorgang deutlich einfacher lösen lässt. Deshalb fassten wir den Code in einer einzigen Funktion zusammen. Dadurch wurde er kürzer, verständlicher und konnte einfacher auf weitere Fälle angewendet werden.

### Zuerst planen und strukturieren, danach programmieren
Eine wichtige Erkenntnis war für uns, dass die Programmierung nicht direkt am Computer beginnen sollte. Zuerst planten wir den Ablauf auf Papier und strukturierten ihn. Dadurch wurde frühzeitig sichtbar, welche Arbeitsschritte notwendig sind und wie die einzelnen Bestandteile miteinander zusammenhängen. Eine sorgfältige Planung half uns enorm, unnötige Umwege und Fehler während der Programmierung zu vermeiden.

### Programmieren ohne KI
Wir haben im Backend festgestellt, dass das Programmieren ohne KI-Unterstützung teilweise mehr Freude bereitet und zu einem grösseren Lerneffekt führt. Wenn wir Lösungen selbst entwickeln, müssen wir uns intensiver mit dem Code und seiner Funktionsweise auseinandersetzen. KI kann bei konkreten Problemen oder zur Optimierung bestehender Lösungen hilfreich sein. Sie sollte jedoch nicht das eigene Nachdenken und Ausprobieren ersetzen.

### Umgang mit fehlenden Werten
Bei der Arbeit mit Daten mussten wir uns auch mit fehlenden Werten auseinandersetzen. Dabei reicht es nicht aus, diese automatisch zu entfernen. Stattdessen muss bei jeder Visualisierung geprüft werden, weshalb Werte fehlen und welche Darstellung inhaltlich sinnvoll ist. Beim ersten Diagramm zeigte sich beispielsweise, dass das Verbinden von Datenpunkten eine Entwicklung darstellen kann, die einfacher zu lesen ist, ohne den Unterbrüchen durch fehlende Messungen in gewissen Jahren.

### Datenflüsse auf Papier visualisieren
Das Aufzeichnen von Datenflüssen auf Papier half uns dabei, komplexe Datenstrukturen besser zu verstehen. Insbesondere bei Arrays war es hilfreich, deren tatsächlichen Aufbau sowie die enthaltenen Werte und Ebenen grafisch darzustellen. Dadurch konnten wir nachvollziehen, wie wir die Daten aus dem Array bekommen und an welcher Stelle sich eventuell Fehler eingeschlichen haben.

### Zahlen in eine Geschichte umwandeln
Eine Data Story besteht nicht nur aus Zahlen und Diagrammen. Die Daten müssen so aufbereitet und interpretiert werden, dass daraus eine interessante und aussagekräftige Geschichte entsteht. Deshalb beschäftigten wir uns damit, welche Entwicklung ein Diagramm zeigt, weshalb diese relevant ist und welche Schlussfolgerungen daraus gezogen werden können. Die Visualisierungen sollten die Daten somit nicht nur abbilden, sondern eine verständliche Aussage zum Kinosterben vermitteln und nicht nur abbilden, was man bereits weiss.

---
## Schwierigkeiten
- Zu Beginn des Projekts waren wir etwas verloren mit den JSON-Dateien. Es dauerte etwas, um zu verstehen, welche Daten vorhanden sind und wie man diese lesen muss.
- Für einen Teil der Untersuchung wurde die Anzahl Kinos pro Gemeinde pro Jahr analysiert. Während des Projekts haben wir bemerkt, dass 1979 der Kanton Jura gegründet wurde und in diesem Rahmen einige Gemeinden vom Kanton Bern in den Kanton Jura übergegangen sind. Diese Gemeinden existierten im Datensatz deshalb zweifach, aber jeweils nur mit einem Teil der Daten. Dieses Problem mussten wir manuell beheben und die zwei Gemeinden (BE und JU) zu einer zusammenführen.
- Eine weitere Herausforderung war es, die passenden Darstellungsformen für unsere Daten zu finden, sodass die Diagramme aussagekräftig und leicht verständlich, aber trotzdem vollständig und umfänglich sind.
- Erst nachdem wir das Projekt Kollegen ausserhalb unserer Arbeitsgruppe gezeigt haben, haben wir realisiert, dass wir nicht präzise genug die Daten beschrieben und interpretiert haben. Danach haben wir versucht die Daten nicht nur zu beschreiben, sondern auch zu interpretieren. 
- Eine weitere Schwierigkeit war den Code sauber zu behalten. Als wir die Korrektur mit KI durchegführt haben wurde der Code oft durcheinander gebracht. Bis wir den Code für unseren Geschmack wieder hergestellt hatten, ging uns wertvolle Zeit verloren. Es wäre von Vorteil wenn KI demnächst nur punktuell eingesetzt wird.

---
## Benutzte Ressourcen
### Backend
- Alle Daten zur Kinoinfrastruktur in der Schweiz stammen vom Bundesamt für Statistik:
    - [Kinoinfrastruktur nach Gemeinde und Kinotyp](https://statistik.admin.ch/de/asset/36476430)
    - [BFS API (JSON)](https://www.pxweb.bfs.admin.ch/api/v1/de/px-x-1602010000_101/px-x-1602010000_101.px)
- Für die Darstellung der Gemeinden auf der Karte waren die Koordinaten jeder Gemeinde nötig. Auch diese bezogen wir vom Bundesamt für Statistik:
    - [Gemeindekoordinaten BFS](https://www.agvchapp.bfs.admin.ch/de/kennzahlen/results?SnapshotDate=01.01.2026&Unit=Communes&IncCentroid=True)

- Zur Fehlerbehebung und Optimierung des Codes wurde KI verwendet:
    - Copilot
    - Claude AI

### Frontend

- Die folgenden Quellen wurden zur Erklärung der Daten genutzt:
    - [Kinoinfrastruktur nach Gemeinde und Kinotyp](https://statistik.admin.ch/de/asset/36476430)
    - [Schweizer Kinosterben bedeutet kein Leinwandsterben](https://www.srf.ch/kultur/film-serien/film-und-kinostatistik-schweizer-kinosterben-bedeutet-kein-leinwandsterben)
    - [Zur Blütezeit gab es 634 Kinos in der Schweiz – so viele sind davon noch übrig](https://www.watson.ch/schweiz/gesellschaft-politik/626873324-nach-corso-aus-wie-sich-die-schweizer-kinolandschaft-veraendert-hat)
    - [Mangel an US-Blockbustern sorgte 2025 für sinkende Kinoeintritte](https://www.blick.ch/people-tv/kino/rueckgaengige-kinoeintritte-in-der-schweiz/vq1wlhh)
- Die folgenden Quellen wurden für die Darstellung der Grafiken genutzt:
    - [Leaflet](https://leafletjs.com/)
    - [chart.js](https://www.chartjs.org/)
- Zur Recherche, Fehlerbehebung und Optimierung des Codes wurde KI verwendet:
    - Copilot
    - Claude AI
    - Gemini

---

## Screenshots

### Desktop

<p align="center">
  <img src="readme_assets/desktop.png" alt="Desktop-Ansicht" width="900">
</p>

### Mobile

<p align="center">
  <img src="readme_assets/mobile.png" alt="Mobile-Ansicht" width="400">
</p>

---

## Marktstand

Uns war es wichtig den Datenfluss richtig darzustellen. Deshalb haben wir diesen auf dem Pinboard gross viualisiert. Ausserdem wollten wir den Marktstand übersichtlich gestalten und haben dafür 4 Posten erstellt. 
1. Generell zum Projekt
2. Backend
3. Frontend
4. Fazit und Learnings

Und ja, wir waren die Gruppe, die alle mit Popkorn versorgt hat :)

<p align="center">
  <img src="readme_assets/marktstand.jpeg" alt="Marktstand" width="900">
</p>


<p align="center">
  <img src="readme_assets/datenfluss.jpeg" alt="Datenflussidagramm" width="400">
</p>
