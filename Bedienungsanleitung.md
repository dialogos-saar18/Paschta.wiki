<h3>Übersicht</h3>
<a href=#Aufbau>Aufbau und Funktionen des Dialogs</a><br>
<a href=#DialogOS>Installation von DialogOS</a><br>
<a href=#Client>Den Client starten</a><br>
<a href=#Dialog>Den Dialog starten</a><br>


<a name=Aufbau><h3>Aufbau und Funktionen des Dialogs</h3></a>
Unser Projekt setzt sich zusammen aus einem DialogOS-Dialog und einem Client. Für die Verwendung des sprachgsteuerten Kochbuchs muss zunächst der Client gestartet werden, dann kann der Dialog ausgeführt werden. <br>
Zuerst öffnet sich eine Eingabezeile, in der man die URL eines Rezeptes auf <i>chefkoch.de</i> eingeben kann. Der Dialog bestätigt das Laden des Rezepts. Dann kann man die Mengenangaben des Rezeptes umrechnen lassen. Als letzter Teil der Einleitung erhält der Benutzer die Möglichkeit, sich die Funktionsweise des Dialogs genauer erklären zu lassen. Man kann jederzeit auf diesen Hilfedialog zurückkehren. <br>
Im Hauptteil des Dialogs kann der Nutzer nach verschiedenen Informationen fragen. Dazu gehören eine Auflistung der Zutaten, sowie das Erstellen eines Einkaufszettels. Außerdem kann man auch nach einzelnen Zutaten fragen. Beispielsweise kann der Dialog auf Fragen der Form <i>"Wie viel [Zutat xy] brauche ich?"</i> oder <i>"Brauche ich [Zutat xy]?"</i> antworten. Ferner können die Zubereitungsanleitung und weitere Informationen wie Koch- oder Arbeitszeit, Angaben zu den Kalorien oder der Schwierigkeitsgrad abgefragt werden. <br>
Beim Beenden des Dialogs fragt das Dialogsystem zur Sicherheit nach, ob man wirklich beenden möchte.
Beispieldialoge finden sich <a href="User-Stories">hier</a>.

<a name=DialogOS><h3>Installation von DialogOS</h3></a>
Das Projekt <i>Paschta</i> basiert auf dem Dialogentwickler DialogOS. Dieses Programm realisiert Dialoge als Automaten mit verschiedenen Knoten für verschiedene Funktionalitäten. DialogOS ist so konzipiert, dass auch unerfahrene Nutzer leicht einfache Dialogsysteme entwickeln können. Gleichzeitig bietet es fortgeschritteneren Nutzern, viele Möglichkeiten, auch komplexe Projekte zu entwickeln. <br>
<a href= "https://www.dialogos.app/de/index.html">Mehr Informationen zu DialogOS</a>. <br>
- Für die Verwendung von DialogOS werden Java und JRE vorausgesetzt. Die Installationsdateien können beispielsweise <a href="https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html">hier</a> heruntergeladen werden. <br>
<u>Hinweis</u>: Falls nicht die aktuelle Java-Version installiert ist, muss Java möglicherweise neu installiert werden. Ein Update genügt unter Umständen nicht.
- DialogOS selbst kann <a href= "https://www.dialogos.app/de/index.html">hier</a> heruntergeladen werden. Bei der Installation kann man auswählen, welche Plugins im Programm installiert werden sollen. Die vorangewählten Plugins genügen für die Ausführung von <i>Paschta</i>.

<a name=Client><h3>Den Client starten</h3></a>

- Die Dateien aus diesem Repository herunterladen. Der <i>Paschta</i>-Ordner muss sich in einem Unterverzeichnis von <code>C:\\</code> befinden.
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
  <li>Mit <code>cd</code>, dann <i>Leerzeichen</i> und <i>Ordnername</i> kannst du in einen Unterordner wechseln.</li>
  <li>Mit <code>cd</code>, dann <i>Leerzeichen</i> und einem Pfad kann man direkt in den gewünschten Ordner wechseln.</li>
  <li>Mit <code>cd..</code> kann man eine Ordnerebene höher wechseln.</li>
  </ul>
  <h4>Beispiel:</h4>
  <img src="https://user-images.githubusercontent.com/36304889/52163374-64abf980-26e1-11e9-9c77-4f097fdb6837.JPG"></img>
  </details>

<a name=Dialog><h3>Den Dialog starten</h3></a>
<ul>
  <li>Den Dialog <code>kochbuch_ohne_liste.dos</code> im Ordner <i>Dialoge</i> auswählen öffnen. 
<br>
Wir empfehlen, den Dialog aus dem Programm heraus zu öffnen. Alternativ kann man den Dialog auch per Doppelklick auf die Datei öffnen.
<div style="float:left;"><img src="https://user-images.githubusercontent.com/36304889/54613668-647e7800-4a5b-11e9-8a9d-9c09eb265640.png" alt="Dialog mit DialogOS öffnen" height="240"></img>   <img src="https://user-images.githubusercontent.com/36304889/54614106-26ce1f00-4a5c-11e9-8565-6fc25eba009a.png" alt="Dialog aus DialogOS öffnen" height="240"></img></div></li>
<li>Im oberen Bereich des Fensters auf <code>Ausführen</code> klicken, um den Dialog zu starten.<br>
<img src="https://user-images.githubusercontent.com/36304889/52163474-cde03c80-26e2-11e9-8038-39111c5a537e.JPG"></li>
<li>Wir empfehlen, ein Blootooth-Headset zu benutzten, um den Dialog optimal zu benutzen.</li>
<li>(Der Dialog <code>kochbuch_mit_liste.dos</code> ist im jetztigen Zustand nicht verwendbar. Es müssen noch Ausbesserungen an der Zutatenliste vorgenommen werden. Möchte man den Dialog ausführen, muss im Scriptknoten <i>"Zutatenliste einlesen"</i> (hellblau, markiert mit einer roten Notiz) der Dateipfad für die Datei <code>Zutatenliste.txt</code> in der ersten Zeile ausgebessert werden. Dabei müssen Slashes (<code>/</code>), keine Backslashes (<code>\</code>) verwendet werden!)</li>
</ul>



<br>
<br>
Autor: Theresa Schmidt


<!-- <div style="float:right;"><img src="https://user-images.githubusercontent.com/36304889/52164739-7c41ad00-26f6-11e9-8a6c-f150a3346219.JPG" alt="Logo: Eule mit Chefkochmütze" height="180" align="right"></img></div> -->