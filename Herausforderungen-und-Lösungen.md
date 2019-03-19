Aussprachewörterbücher 
 '-> z.B. Rezeptsuche nicht wirklich möglich, da der Spracherkenner nur das erkennt, was in der Grammatik steht (=> riesige Grammatik / Lexikon nötig, Benutzernamen quasi unmöglich)

Bei der Umsetzung unserer Idee eines sprechenden Kochbuchs in die Praxis, stellten sich uns einige, mal mehr mal weniger große, Herausforderungen. Bei den Herausforderungen handelte es sich sowohl um technische Probleme, die es zu lösen galt, als auch um Fragen bezüglich des Aufbaus und der genauen Umsetzung unseres Dialogsystems. 

## Strukturierung

## Technik und Software

**Client vs. Plugin**  
Zu Beginn unseres Projekts standen wir vor der Frage, in welcher Form ob wir unser Programm in Form eines Clients oder eines Plugins für Dialogos schreiben sollten. Der Vorteil eines Plugins ist, dass es benutzerfreundlicher ist, da es im Gegensatz zum Client nicht extra gestartet werden muss, sondern direkt in Dialogos eingebunden ist. Eigentlich ist ein Plugin die "schönere" Variante, da es in Dialogos dann sogar einen extra Knoten für Paschta geben würde. Der Nachteil eines Plugins war unserer Meinung jedoch, dass wir uns dafür zuerst hätten Java aneignen müssen. Die Zeit, die wir in das Lernen von Java hätten investieren müssen, konnten wir so bereits in die Entstehung unseres Projekts stecken, da der Client in Jython implementiert werden konnte. Einen Vorteil des Clients sahen wir auch vor allem darin, dass der Client, wenn er einmal gestartet wurde, die ganze Zeit im Hintergrund weiterläuft. Das bot uns die Möglichkeit, zu Beginn des Dialogs ein Objekt der Klasse Rezept zu erzeugen, das für den kompletten Dialog bestehen bleibt und den aktuellen Zustand (z.B. Arbeitsschritt) speichert. Zudem waren wir auf diese Weise nicht abhängig, von den in Dialogos verfügbaren Variablen Typen, sondern konnten für die interne Repräsentation des Rezepts und der enthaltenen Informationen alle in Python verfügbaren Typen verwenden. 

**Jython**  
Die Entscheidung gegen ein Plugin und für einen Client ermöglichte es uns Jython als Programmiersprache zu verwenden und somit Code in Python Syntax schreiben zu können. Jedoch brachte die Verwendung von Jython auch einige technische Probleme mit sich. 

Um an die Informationen, wie Zubereitung, Zutaten etc. eines Rezepts zu gelangen, mussten wir den Quellcode parsen und die für uns relevanten Informationen extrahieren. Da es sehr viel Zeit in Anspruch genommen hätte, einen eigenen Parser zu schreiben, der mit regulären Ausdrücken sucht, entschieden wir uns dafür, die Python Bibliothek Beautiful Soup zu nutzen. Mit diesem Parser gestaltete sich die Informationsextraktion im Endeffekt wesentlich einfacher. 
Jedoch hatten wir zuerst das Problem, dass sich die Python Bibliothek nicht einfach im Client mit dem Befehl `from bs4 import BeautifulSoup` importieren ließ.  Wir stellten jedoch fest, dass sich dieses Problem sehr einfach umgehen ließ, da es keine Fehlermeldungen gibt, wenn man die Python Bibliothek in einem extra Modul importiert und dieses dann wiederum im Client importiert. Da wir, unter anderem auch aus Gründen der Übersichtlichkeit, die Rezeptklasse sowieso in einer gesonderten Python Datei implementieren wollten und der Parser nur beim Erstellen des Objekts der Klasse Recipe gebraucht wird, stellte das Importieren von Beautiful Soup kein Problem mehr dar. 

Die Problematik mit Jython bzw. Python und Java zeigte sich auch bei unserem Versuch, HTML Fragen zu stellen, um mit der URL den Quellcode eines Rezepts abfragen zu können. Zuerst verwendeten wir urllib2 für die Abfrage des Quellcodes:

~~~
class Recipe:  
       def __init__(self, url):  
                quellcode = urllib2.urlopen(url)  
                html = quellcode.read() 
~~~

Da wir zu Beginn noch keine GUI für die Abfrage des gewünschten Rezepts implementiert hatten, testeten wir unser Programm, indem wir unser Recipe Objekt mit einer bestimmten URL direkt in der __init__ Funktion des Clients erzeugten. Auf diese Weise funktionierte alles einwandfrei. Als wir jedoch das Objekt für ein Rezept nach Eingabe in der ULR in die GUI erzeugen wollten, mussten wir feststellen, dass die HTML Abfrage mit urllib2 nicht mehr funktionierte, wenn sie nicht direkt beim Starten des Clients ausgeführt wurde, sondern erst während dieser schon lief. Das Problem ließ sich lösen, indem wir anstatt der Python Bibliothek urllib2 die Java Klasse URLConnection verwendeten. Dafür mussten wir den Java Code für eine Verbindung per URL und das Lesen des HTML Textes in Jython Code umschreiben (siehe __init__ Funktion der Klasse Recipe). Mithilfe der Jython Implementierung der Java Klasse ließ sich das Problem lösen und ein Recipe Objekt konnte erfolgreich mit der in der GUI eingegebenen URL erstellt werden. 

**Grammatiken**

**Aussprache(wörterbücher)**

**Suchen nach Zutaten** 