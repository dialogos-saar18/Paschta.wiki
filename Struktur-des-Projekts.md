#wichtige Variablen des Dialogs
#für Hauptdialog und generell mehr Beispielsätze? (Spracheingaben)

Unser Softwareprojekt Paschta lässt sich in 3 Komponenten aufteilen. Die Komponente, die Paschta zu einem Dialogsystem macht, ist die Dialogos Datei <code>Kochbuch_ohne_Liste.dos</code>, bzw. <code>Kochbuch_mit_Liste.dos</code>. Die Dialogos Datei enthält den Dialog, der die Interaktion mit dem Benutzer steuert, die Spracheingaben verarbeitet und dem Benutzer antwortet. Die zweite Komponente, der Jython Client fungiert als eine Art Schnittstelle zwischen der Dialogos Datei und dem 3. Teil von Paschta, den Python Skripten die die Rezeptklasse definieren, die dafür verantwortlich ist, die Chefkoch-Rezepte so zu verarbeiten, dass sie im Dialog genutzt werden können.

## Dialog
Der Dialog besteht aus mehreren Abschnitten. Im Unterdialog <i>Initialisierung</i> wird der Nutzer aufgefordert, die URL für das gewünschte Rezept in das Textfeld einer GUI einzugeben. Der Dialog wird erst fortgesetzt, wenn DialogOS eine Bestätigung vom Client erhält, dass das Rezept eingelesen wurde. Daraufhin fragt der Dialog Informationen ab. Diese werden in den Variablen des Dialog (also innerhalb von DialogOS) abgelegt. Außerdem wird die Grammatik für die Spracherkennung des Hauptdialogs berechnet. Schließlich wird die Initialisierung per Sprachausgabe bestätigt. <br>
Im darauf#( )folgenden Einleitungsteil erhält der Nutzer die Möglichkeit, die Mengenangaben des Rezepts anzupassen. Die Ergiebigkeit des Rezepts wird dem Nutzer in Anzahl der geschätzten Portionen präsentiert. Die Umrechnung kann zusätzlich zu konkreten Portionen aber auch nach Mengenangaben für bestimmte Zutaten oder in Relationen (z. B. <i>"doppelte Menge"</i>, <i>"halbe Menge"</i>, <i>eineinhalbfache Menge"</i>) ausgeführt werden. Das System gibt dem  Nutzer die Möglichkeit, die gewünschte Skalierung über eine #Groundingfrage/Sicherheitsfrage/Bestätigungsfrage/? zu bestätigen. Wir halten diesen Teil für essenziell wichtig #für... . Daher kann der Nutzer die Frage nach den Mengenangaben nicht überspringen. <br>
Sobald die Mengen feststehen, können diese jetzt auch in den Dialogvariablen gespeichert werden. Der Nutzer wird anschließend auf den Hilfedialog hingewiesen. Für Personen, die den Dialog noch nicht gut kennen, werden hier die Funktionen des Hauptdialogs erklärt. Dafür wird zuerst eine Übersicht über die Möglichkeiten geboten. Daraufhin können die einzelnen Punkte noch näher erklärt werden. Der Hilfedialog ist auch vom Hauptdialog aus immer erreichbar. <br>
Der wichtigste Knoten des Hauptdialogs ist ein Spracherkennerknoten, der die Spracheingabe auf zehn Muster abgleicht. Diese entsprechen den folgenden zehn Fragetypen/##Informationstypen:<br>
<img src="https://user-images.githubusercontent.com/36304889/54755153-9cb1c200-4be5-11e9-9036-e0e63eed6736.png">
<ol>
<li>Zutaten: Im Dialogverlauf können die Zutaten einzeln oder als vollständige Liste angehört werden. Außerdem kann man die Zutaten einzeln oder gesammelt, jeweils inklusive der Mengenangaben, auf eine "Einkaufsliste" setzen lassen. Die Einkaufsliste ist eine <code>.txt</code>-Datei, die in dem Ordner erstellt wird, in dem der CLient liegt. Die Datei wird nach dem Rezepttitel benannt.</li>
<li>Einkaufszettel: Die Zutatenliste inklusive der zugehörigen Mengenangaben wird auf eine "Einkaufsliste" geschrieben. Die Einkaufsliste ist eine <code>.txt</code>-Datei, die in dem Ordner erstellt wird, in dem der CLient liegt. Die Datei wird nach dem Rezepttitel benannt. Gegebenenfalls wird eine bereits vorhandene Einkaufsliste für das selbe Rezept überschrieben. </li>
<li>Anleitung: Die Zubereitungsanweisungen können gestaffelt oder zusammenhängend angehört werden. Das System beginnt immer mit dem ersten Schritt. </li>
<li>Einzelschritt (<code>["anleitung",term]</code>): So kann durch die einzelnen Zubereitungsschritte navigiert werden. Durch die Variable <code>term</code> wird bestimmt, welcher Schritt ausgegeben werden soll. Mögliche Spracheingaben dafür sind beispielsweise <i>"nächster Schritt"</i>, <i>"vorheriger Schritt"</i>, <i>"erster Schritt"</i>, <i>"letzter Schritt"</i>, <i>"nochmal"</i>, sowie weitere ähnliche Formulierungen, die unter diese fünf Kategorien fallen. </li>
<li>Mengenangaben (<code>["zutaten", term]</code): Der Nutzer kann nach Mengenangaben für einzelne Zutaten fragen (z. B. <i>"Wie viel Zucker brauche ich?"</i>). Mit der Variablen <code>term</code> wird die Bezeichnung der Zutat übergeben. </li>
<li>Zusatzinformation (<code>["eigenschaft", term]</code>): In dieser Kategorie werden die Fragen nach den Eigenschaften des Rezepts zusammengefasst. Die jeweilige Eigenschaft wird in der Variablen <code>term</code> übergeben. Dazu gehören <i>Arbeitszeit</i>, <i>Ruhezeit</i>, <i>Koch-/Backzeit</i>, <i>Gesamtzeit</i>, <i>Schwierigkeitsgrad</i> und <i>Kalorien</i>. </li>
<li>#Existenzfrage für Zutaten (<code>["exists_zutat", term]</code>): Der Nutzer kann Fragen wie <i>"Brauche ich Milch?"</i> stellen. Mit der Variablen <code>term</code> wird die Bezeichnung der Zutat übergeben. </li>
<li>#Wiederholung/Veständnisfrage: Das System wird aufgefordert, die letzt Sprachausgabe zu wiederholen. </li>
<li>Hilfe: Der Dialog wird mit dem Hilfedialog fortgesetzt. </li>
<li>Ende: Das System verlässt den Hauptdialog. </li>
</ol>
Bevor der Dialog beendet wird, stellt das System noch eine #Bestätigungsfrage. Der Nutzer kann entweder den Dialog verlassen oder zum Hauptdialog zurückkehren.


## Client

## Rezept Klasse