<br>

Readme + Grundsätzliche Funktionsweise näher erläutern = kurzer Abriss: was kann der Dialog, wofür braucht man ihn?

<br>
<br>
#Funktionsweise
<br>
Das Projekt <i>Paschta</i> basiert auf dem Dialogentwickler DialogOS. Diese Programm realisiert Dialoge als Automaten mit verschiedenen Knoten für verschiedene Funktionalitäten. DialogOS ist so konzipiert, dass auch unerfahrene Nutzer leicht einfache Dialogsysteme entwickeln können. Gleichzeitig bietet es fortgeschritteneren Nutzern, viele Möglichkeiten, auch komplexe ##Dialoge zu entwerfen. <br>
<a href= "https://www.dialogos.app/de/index.html">Mehr Informationen</a>.
<br>

<h3>DialogOs installieren</h3>

- Für die Verwendung von DialogOS werden Java und JRE vorausgesetzt. Die Installationsdateien können beispielsweise <a href="https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html">hier</a> heruntergeladen werden. <br>
<u>Hinweis</u>: Falls nicht die aktuelle Java-Version installiert ist, muss Java möglicherweise neu installiert werden. Ein Update genügt unter Umständen nicht.
- DialogOS selbst kann <a href= "https://www.dialogos.app/de/index.html">hier</a> heruntergeladen werden. Bei der Installation kann man auswählen, welche Plugins im Programm #installiert werden sollen. Die vorangewählten Plugins genügen für die Ausführung von <i>Paschta</i>.

<h3>Den Client starten</h3>

- #Das Repository herunterladen#. Der <i>Paschta</i>-Ordner muss sich in einem Unterverzeichnis von <code>C:\</code> befinden.
- In der Kommandozeile in den Ordner navigieren (dafür auf Windows <i>cmd.exe</i> verwenden oder in der <i>PowerShell</i> zuerst ```cmd``` eingeben).
- ```gradlew runClient``` eingeben und die ```Enter```-Taste drücken.
- Warten, bis ```new state: CONNECTING```angezeigt wird.
- <details>
  <summary>Navigation auf der Kommandozeile</summary>
  <br>
  <ul>
  <li><code>cmd.exe</code> ausführen (einfach in die Suche eingeben)</li>
  <li>Jede Befehlszeile beginnt mit dem Pfad zu dem Ordner, in dem man sich gerade befindet. Dahinter kann man einen Befehl eintippen und mit der <code>Enter</code>-Taste bestätigen.</li>
  <li>Mit <code>dir</code> kann man sich den Inhalt des aktuellen Ordners anzeigen lassen.</li>
  <li>Mit <code>cd</code>, dann _Leerzeichen_ und _Ordnername_ kannst du in einen Unterordner wechseln.</li>
  <li>Mit <code>cd</code>, dann _Leerzeichen_ und einem Pfad kann man direkt in den gewünschten Ordner wechseln.</li>
  <li>Mit <code>cd..</code> kann man eine Ordnerebene höher wechseln.</li>
  </ul>
  <h4>Beispiel:</h4>
  <img src="https://user-images.githubusercontent.com/36304889/52163374-64abf980-26e1-11e9-9c77-4f097fdb6837.JPG"></img>
  </details>

<h3>Den Dialog starten</h3>

- Den Dialog ```kochbuch_ohne_liste.dos``` im Ordner ```Dialoge``` auswählen öffnen. 
<img src="https://user-images.githubusercontent.com/36304889/54613668-647e7800-4a5b-11e9-8a9d-9c09eb265640.png" alt="Dialog mit DialogOS öffnen"></img>
<img src="https://user-images.githubusercontent.com/36304889/54614106-26ce1f00-4a5c-11e9-8565-6fc25eba009a.png" alt="Dialog aus DialogOS öffnen"></img>
<br>Alternativ kann man zunächst DialogOS starten und dann im Programm den Dialog öffnen.
- Im oberen Bereich des Fensters auf ```Ausführen``` klicken, um den Dialog zu starten.<br>
![ausfuhren](https://user-images.githubusercontent.com/36304889/52163474-cde03c80-26e2-11e9-8038-39111c5a537e.JPG)
- Wir empfehlen, ein Blootooth-Headset zu benutzten, um den Dialog optimal zu benutzen.
- In ```kochbuch_mit_liste.dos```muss im Scriptknoten (hellblau, markiert mit einer roten Notiz) _"Zutatenliste einlesen"_ der Dateipfad für die Datein ```Zutatenliste.txt``` in der ersten Zeile ausgebessert werden. Dabei müssen Slashes (```/```), keine Backslashes (```\```) verwendet werden!

### Feedback geben
-	Probleme, Wünsche, Anregungen, Fragen! Es soll Spaß machen, mit dem Dialog zu kochen. Es soll einfach und intuitiv sein.
-	Sei gnadenlos! Je mehr Input wir bekommen, desto mehr Potential hat das Gesamtergebnis.
<!-- - <a href="https://github.com/dialogos-saar18/Paschta/issues/new">Hier</a> kannst du uns schreiben.-->


Autor: Theresa Schmidt