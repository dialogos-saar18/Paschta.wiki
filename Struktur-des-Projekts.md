#wichtige Variablen des Dialogs
#für Hauptdialog und generell mehr Beispielsätze? (Spracheingaben)
#Mehtode oder Funktion in Python die richtige Bezeichnung?

Unser Softwareprojekt Paschta lässt sich in 3 Komponenten aufteilen. Die Komponente, die Paschta zu einem Dialogsystem macht, ist die Dialogos Datei <code>Kochbuch_ohne_Liste.dos</code>, bzw. <code>Kochbuch_mit_Liste.dos</code>. Die Dialogos Datei enthält den Dialog, der die Interaktion mit dem Benutzer steuert, die Spracheingaben verarbeitet und dem Benutzer antwortet. Die zweite Komponente, der Jython Client fungiert als eine Art Schnittstelle zwischen der Dialogos Datei und dem 3. Teil von Paschta, den Python Skripten die die Rezeptklasse definieren, die dafür verantwortlich ist, die Chefkoch-Rezepte so zu verarbeiten, dass sie im Dialog genutzt werden können.
* <a href=#Dialog>Dialog</a>
* <a href=#Client>Client</a>
* <a href=#Rezeptklasse>Rezeptklasse</a>

## Dialog
Der Dialog besteht aus mehreren Abschnitten. Im Unterdialog <i>Initialisierung</i> wird der Nutzer aufgefordert, die URL für das gewünschte Rezept in das Textfeld einer GUI einzugeben. Der Dialog wird erst fortgesetzt, wenn DialogOS eine Bestätigung vom Client erhält, dass das Rezept eingelesen wurde. Daraufhin fragt der Dialog Informationen ab. Diese werden in den Variablen des Dialog (also innerhalb von DialogOS) abgelegt. Außerdem wird die Grammatik für die Spracherkennung des Hauptdialogs berechnet. Schließlich wird die Initialisierung per Sprachausgabe bestätigt. <br>
Im darauf#( )folgenden Einleitungsteil erhält der Nutzer die Möglichkeit, die Mengenangaben des Rezepts anzupassen. Die Ergiebigkeit des Rezepts wird dem Nutzer in Anzahl der geschätzten Portionen präsentiert. Die Umrechnung kann zusätzlich zu konkreten Portionen aber auch nach Mengenangaben für bestimmte Zutaten oder in Relationen (z. B. <i>"doppelte Menge"</i>, <i>"halbe Menge"</i>, <i>eineinhalbfache Menge"</i>) ausgeführt werden. Das System gibt dem  Nutzer die Möglichkeit, die gewünschte Skalierung über eine #Groundingfrage/Sicherheitsfrage/Bestätigungsfrage/? zu bestätigen. Wir halten diesen Teil für essenziell wichtig #für... . Daher kann der Nutzer die Frage nach den Mengenangaben nicht überspringen. Die Mengenangaben können im weiteren Dialogverlauf nicht mehr geändert werden. <br>
Sobald die Mengen feststehen, können diese jetzt auch in den Dialogvariablen gespeichert werden. Der Nutzer wird anschließend auf den Hilfedialog hingewiesen. Für Personen, die den Dialog noch nicht gut kennen, werden hier die Funktionen des Hauptdialogs erklärt. Dafür wird zuerst eine Übersicht über die Möglichkeiten geboten. Daraufhin können die einzelnen Punkte noch näher erklärt werden. Statt in den Hilfedialog kann der Nutzer auch direkt in den Hauptdialog wechseln. Der Hilfedialog ist auch vom Hauptdialog aus immer erreichbar. <br>
Der wichtigste Knoten des Hauptdialogs ist ein Spracherkennerknoten, der die Spracheingabe auf zehn Muster abgleicht. Diese entsprechen den folgenden zehn Fragetypen/##Informationstypen: <br>
<div align="center"><img src="https://user-images.githubusercontent.com/36304889/54755153-9cb1c200-4be5-11e9-9036-e0e63eed6736.png"></img></div>
<ol>
<li>Zutaten: Im Dialogverlauf können die Zutaten einzeln oder als vollständige Liste angehört werden. Außerdem kann man die Zutaten einzeln oder gesammelt, jeweils inklusive der Mengenangaben, auf eine "Einkaufsliste" setzen lassen. Die Einkaufsliste ist eine <code>.txt</code>-Datei, die in dem Ordner erstellt wird, in dem der CLient liegt. Die Datei wird nach dem Rezepttitel benannt.</li>
<li>Einkaufszettel: Die Zutatenliste inklusive der zugehörigen Mengenangaben wird auf eine "Einkaufsliste" geschrieben. Die Einkaufsliste ist eine <code>.txt</code>-Datei, die in dem Ordner erstellt wird, in dem der CLient liegt. Die Datei wird nach dem Rezepttitel benannt. Gegebenenfalls wird eine bereits vorhandene Einkaufsliste für das selbe Rezept überschrieben. </li>
<li>Anleitung: Die Zubereitungsanweisungen können gestaffelt oder zusammenhängend angehört werden. Das System beginnt immer mit dem ersten Schritt. </li>
<li><a name=Einzelschritt></a>Einzelschritt (<code>["anleitung",term]</code>): So kann durch die einzelnen Zubereitungsschritte navigiert werden. Durch die Variable <code>term</code> wird bestimmt, welcher Schritt ausgegeben werden soll. Mögliche Spracheingaben dafür sind beispielsweise <i>"nächster Schritt"</i>, <i>"vorheriger Schritt"</i>, <i>"erster Schritt"</i>, <i>"letzter Schritt"</i>, <i>"nochmal"</i>, sowie weitere ähnliche Formulierungen, die unter diese fünf Kategorien fallen. </li>
<li>Mengenangaben (<code>["zutaten", term]</code): Der Nutzer kann nach Mengenangaben für einzelne Zutaten fragen (z. B. <i>"Wie viel Zucker brauche ich?"</i>). Mit der Variablen <code>term</code> wird die Bezeichnung der Zutat übergeben. </li>
<li>Zusatzinformation (<code>["eigenschaft", term]</code>): In dieser Kategorie werden die Fragen nach den Eigenschaften des Rezepts zusammengefasst. Die jeweilige Eigenschaft wird in der Variablen <code>term</code> übergeben. Dazu gehören <i>Arbeitszeit</i>, <i>Ruhezeit</i>, <i>Koch-/Backzeit</i>, <i>Gesamtzeit</i>, <i>Schwierigkeitsgrad</i> und <i>Kalorien</i>. </li>
<li>#Existenzfrage für Zutaten (<code>["exists_zutat", term]</code>): Der Nutzer kann Fragen wie <i>"Brauche ich Milch?"</i> stellen. Mit der Variablen <code>term</code> wird die Bezeichnung der Zutat übergeben. </li>
<li>#Wiederholung/Veständnisfrage: Das System wird aufgefordert, die letzt Sprachausgabe zu wiederholen. </li>
<li>Hilfe: Der Dialog wird mit dem Hilfedialog fortgesetzt. </li>
<li>Ende: Das System verlässt den Hauptdialog. </li>
</ol>
Bevor der Dialog beendet wird, stellt das System noch eine #Bestätigungsfrage. Der Nutzer kann entweder den Dialog verlassen oder zum Hauptdialog zurückkehren.

## Client
Als Client bezeichnen wir das Objekt der Klasse <i>Main(Client)</i>, das bei der Ausführung von <code>paschtaClient.py</code> erzeugt wird. Vom Grundgerüst der Klasse <i>Client</i> haben wir nur die Funktion <code>output</code> ergänzt. Unser Client bildet die Schnittstelle zwischen den Ein- und Ausgabeknoten des Dialogs und dem Rezept/#<code>Recipe</code>-Objekt, in dem die Informationen aus dem Chefkochrezept verarbeitet werden. Genauer gesagt übersetzt der Client die Ausgaben des Dialogs, die der Funktion <code>output</code> als Argument <caode>value</code> übergeben werden, in Funktionsaufrufe auf dem Rezept/#<code>Recipe</code>-Objekt und sendet ggf. die Rückgabewerte dieser Funktionsaufrufe zurück an den Dialog. #tabellarische Auflistung aller Ausgaben und deren Funktionsaufrufe mit kurzer Beschreibung, was passiert <br>
Eine Ausnahme bildet der Funktionsaufruf <code>self.gui()</code>. Dieser geschieht während der Initialisierung des Dialogs. Die Funktion <code>gui()</code> öffnet eine GUI mit einer Eingabezeile, in die der Nutzer die URL des Chefkochrezepts eintragen kann. Desweiteren wird mit der URL das Objekt der Klasse <i>Recipe</i> erstellt, auf dem im weiteren Dialogverlauf gearbeitet wird. Die Funktion ist keine Funktion der Klasse <i>Recipe</i>, sondern eine Hilfsfunktion des Clients. Sie stellt eine direkte Schnittstelle zwischen Nutzer und Rezeptklasse und somit eine Ergänzung zum Dialog dar, die aber im Client realisiert wird.

## Rezeptklasse
Die Rezeptklasse vereint alle Funktionen, die es erlauben, Informationen aus dem Rezept abzufragen, diese abzuspeichern und zu bearbeiten. Ein Objekt der Klasse <code>Recipe</code> hat die folgenden Attribute:
<ul>
<li><code>self.title</code></li>
<li><code>self.anleitung</code></li>
<li><code>self.schritt</code></li>
<li><code>self.zutaten</code></li>
<li><code>self.portionen</code></li>
<li><code>self.eigenschaften</code></li>
</ul>
<code>self.schritt</code> wird mit <code>0</code> initialisiert; für die restlichen Attribute gibt es Initialisierungsfunktionen, die die Informationen aus dem Quelltext der #Rezeptseite beziehen/#extrahieren. Dafür benutzen wir den <code>BeautifulSoup</code>-Parser. Außerdem werden die Abkürzungen bei den Mengenangaben mit der Funktion <code>e_ausschreiben</code> aus <code>einheiten_transf.py</code> ausgeschrieben und Zeitangaben vereinheitlicht. <br>
Zu den Attributen gibt es auch entsprechende <code>get_</code>...-Funktionen, die für die entsprechenden Informationen Ausgabestrings berechnen:
<ul>
<li><code>get_title</code>: Gibt den Titel zurück.</li>
<li><code>get_schritt(argument)</code>: Gibt je nach Argument und abhängig vom Schrittzähler <code>self.schritt</code> einen Teil oder die ganze Zubereitungsanweisung zurück (siehe auch oben unter <a href=#Einzelschritt>Einzelschritt</a>). </li>
<li><code>get_zutat(bezeichnung)</code>: Gibt eine Auflistung von allen Zutaten (<code>bezeichnung</code> hat den Wert<i>"all"</i>) mit Mengenangaben im Sinner einer Einkaufsliste oder die Mengenangaben für eine bestimmte Zutat (<code>bezeichnung</code> ist die Bezeichnung der Zutat) zurück.<br>
Außerdem gibt es die Funktionen <code>ingredients()</code> und <code>einheiten()</i>, die eine <u>Liste</u> aller Zutatenbezeichnungen bzw. aller Einheiten, die im Rezept verwendet werden zurückgeben. Die Funktion <code>contains(zutat)</code> gibt als <i>String</i> einen Antwortsatz auf die Frage, ob eine bestimmte Zutat benötigt wird, zurück. </li>
<li><code>get_portions()</code>: Gibt zurück, für wie viele Portionen die Mengenangaben kalkuliert sind. </li>
<li><code>get_property(key)</code>: Gibt die Werte zu den zusätzlichen Informationen (z. B. Koch-/Backzeit, Kalorien, ...) eines Rezeptes zurück. </li>
</ul>
Weitere Funktionen sind:
<ul>
<li><code>einkaufszettel(option)</code>: Erstellt bzw. ergänzt eine Einkaufsliste als <code>.txt</code>-Datei, die nach dem Titel des Rezepts benannt ist. Die Funktion nimmt als Argument entweder <i>"all"</i> oder einen String, der in der entsprechenden Datei hinzugefügt wird. Im ersten Fall wird ein neuer, vollständiger Einkauszettel erstellt; evtl. bereits vorhandene Einträge werden überschrieben. </li>
<li><code>umrechnen(anzahl, angabe)</code>: Die Mengenangaben werden nach Personenanzahl oder nach der Menge einer bestimmten Zutat umgerechnet. Die Funktion benutzt die Funktionen <code>e_umrechnen</code> aus <code>einheiten_transf.py</code>, um zwischen verschiedenen Einheiten umzurechnen. </li>
</ul>
<br>
<br>
Autoren: Theresa Schmidt, Katharina Stein