Die aktuelle Version von _Paschta_ bietet bereits die grundlegenden Funktionen, die ein Dialogsystem für die Zubereitung von Rezepten zur Verfügung stellen sollte. Das Programm bietet dem Benutzer die Möglichkeit, alle wichtigen Informationen, die während dem Kochen benötigt werden, wie u.a. die Zutatenmengen und die Arbeitsschritte, zu erfragen und sie sich vorlesen zu lassen, ohne dass die Notwendigkeit besteht, die Arbeit zu unterbrechen um sich die Hände zu waschen. Es handelt sich bei _Paschta_ also bereits um ein funktionstüchtiges "sprechendes Kochbuch", das zur Unterstützung beim Kochen genutzt werden kann. 

Gleichzeitig hat unser Programm auch viel Potenzial für Erweiterungen, die es dem Benutzer erlauben würden, _Paschta_ noch einfacher und vielfältiger verwenden zu können.   
Bei den meistern der hier aufgeführten Erweiterungen handelt es sich um Funktionalitäten, die die Arbeit mit _Paschta_ für den Benutzer noch attraktiver machen könnten.  Für die nächste Version des Programms stehen jedoch auch noch 2 Änderungen an, die notwendig sind, um _Paschta_, mit seinen aktuellen Funktionalitäten, vollständig nutzen zu können (siehe [Wichtige Erweiterungen](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#wichtige-erweiterungen)).

### Übersicht
[Wichtige Erweiterungen](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#wichtige-erweiterungen)  
[Benutzerprofile](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#benutzerprofile)  
[Zutateninfos](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#zutateninfos)  
[Mehrere Rezepte](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#mehrere-rezepte)  
[Suchanfragen](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#suchanfragen)  
[Benutzerfreundlichkeit verbessern](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#benutzerfreundlichkeit-verbessern)  
[Fazit](https://github.com/dialogos-saar18/Paschta/wiki/Future-Work#fazit)

### Wichtige Erweiterungen

Wie unter [[Herausforderungen und Lösungen]] beschrieben, ist es uns bisher noch nicht gelungen, eine umfangreiche Liste mit Zutaten in die dynamische Grammatik des Spracherkenners zu integrieren. Diese Erweiterung ist für allem für die `contains` Funktion (also die Möglichkeit, zu erfragen ob eine bestimmte Zutat benötigt wird) essentiell. Auch für die Rezeptsuche (siehe unten) ist es notwendig, dass der Spracherkenner die Namen von Zutaten und Gerichten verstehen und verarbeiten kann. Daher steht es im Vordergrund, dieses Problem in Zukunft zu lösen. 

Bei vielen Rezepten kommt es vor, dass die Zutaten in der Auflistung so unterteilt sind, dass man schon an der Zutatenliste erkennen kann, für welchen Teil des Gerichts eine Zutat benötigt wird (siehe Abb 1). Da wir die Zutatenangaben in der Rezeptklasse in Form von dictionaries speichern, mit den Zutaten als keys, würde bei dem Beispiel in der Abbildung die erste Mengenangabe für Zucker einfach überschrieben werden mit der Mengenangabe für die Füllung. Aus zeitlichen Gründen konnten wir dieses Problem nicht mehr lösen, aber aufgrund der Häufigkeit von mehrfachen Nennungen einer Zutat zählt dies zu den derzeit wichtigsten geplanten Änderungen. 

Das Programm würde dann so abgeändert werden, dass der Benutzer auf die Frage _"Wie viel Zucker brauch ich?"_ folgende Antwort bekäme: _"Du brauchst insgesamt 200 Gramm Zucker. 150 g Zucker für den Teig und 50 g Zucker für die Füllung."_  Optimal wäre auch die Möglichkeit, direkt _"Wie viel Zucker brauche ich für den Teig?"_ fragen zu können.

![Abb 1: Rezepte mit Zutatenaufteilung](https://user-images.githubusercontent.com/36165516/54492862-6238e400-48ca-11e9-99ad-7cb6377692ef.png)

### Benutzerprofile

Eine sehr praktische Erweiterung, die ihrerseits viele Möglichkeiten für zusätzliche Funktionalitäten bietet, ist das Anlegen von Benutzerprofilen. 

Aktuell ist das einzige, das nach dem Beenden des Programms weiter besteht, die Textdatei, die den Einkaufszettel enthält. Das Speichern benutzerbezogener Daten kann das Kochen mit _Paschta_ für den Benutzer noch komfortabler und individueller machen und ist zudem nützlich, wenn mehrere Personen in einem Haushalt _Paschta_ nutzen.

Eine Herausforderung beim Gestalten des Dialogs war die Frage, wie lange die Anleitungen sein sollten, die dem Benutzer die Funktionsweise des Dialogs erklären (siehe [Strukturierung](https://github.com/dialogos-saar18/Paschta/wiki/Herausforderungen-und-L%C3%B6sungen#strukturierung)). Benutzerprofile würden die Möglichkeit bieten, abzuspeichern, wie oft jemand schon mit _Paschta_ gekocht hat, bzw. wie lange das letzte Mal her ist, und die Länge der Anleitungen dementsprechend anzupassen. So muss man, wenn man jeden Tag mit _Paschta_ kocht, sich nicht jedes Mal die Erklärungen anhören. Gleichzeitig bekommt aber ein neuer Benutzer, oder jemand, der _Paschta_ schon lange nicht mehr verwendet hat, alle Informationen mitgeteilt, die er für die Verwendung des Programms benötigt. 

Wir würden außerdem gerne speichern, wie viel Zeit ein Benutzer für ein bestimmtes Rezept benötigt. Bei den Zeitangaben in den Rezepten handelt es sich eher um "Richtwerte", da jeder in einem anderen Tempo arbeitet. Deshalb werden wir die gespeicherten Zeiten mit den Angaben im Rezept vergleichen, um daraus bei neuen Rezepten die Zeiten besser abschätzen zu können und an den Benutzer anzupassen.

Zudem planen wir, dem Benutzer die Möglichkeit zu geben, Allergien oder Lebensmittel, die nicht gemocht werden, anzugeben. Diese werden dann im Profil des Benutzers abgespeichert. Sollte dann ein Chefkoch Rezept ausgewählt werden, in dem eine der gespeicherten Zutaten vorkommt, wird _Paschta_ automatisch darauf hinweisen und nachfragen, ob der Benutzer trotzdem fortfahren möchte, oder ein anderes Rezept auswählen möchte. 

Immer wieder kommt es vor, dass man ein Rezept für ein neues Gericht ausprobiert, das einem so gut schmeckt, dass man es gerne öfters kochen würde. Gerade bei Rezepten, die man im Internet gefunden hat, kann es einen unter Umständen viel Zeit kosten, genau das gleiche Rezept unter all den verfügbaren noch einmal wiederzufinden. Wir werden die Benutzerprofile so konzipieren, dass Rezepte abgespeichert werden können, damit man sie jederzeit schnell wiederfindet, wenn man sie noch einmal zubereiten möchte. Aber nicht nur Rezepte, die schon einmal gekocht wurden, können abgespeichert werden, sondern auch Rezepte, die man gerne einmal ausprobieren würde. Das wird es den Benutzern auch erleichtern, von unterwegs ohne langes Suchen auf ein Rezept zugreifen zu können, um sich z.B. per Sprachbefehl einen Einkaufszettel schreiben zu lassen, den man dann im Supermarkt direkt auf dem Handy dabei hat. 

Das Abspeichern bereits gekochter Rezepte im Benutzerprofil bietet außerdem die Möglichkeit, auch individuelle Änderungen, die man gemacht hat, festzuhalten. Viele kennen das Problem, dass man ein Rezept abändert und beim nächsten Mal nicht mehr genau weiß, was genau man anders gemacht hat. Wir werden es dem Benutzer ermöglichen, diese Änderungen abzuspeichern, so dass beim Auswählen eines Rezepts das Programm nachfragt, ob das Originalrezept oder die abgeänderte Version gewünscht ist. 

### Zutateninfos

Immer mal wieder kommt es beim Kochen vor, dass im Rezept eine Zutat erwähnt wird, von der man noch nie gehört hat oder nicht weiß, um was es sich dabei handelt. Deshalb wäre es praktisch, wenn _Paschta_ eine Art "Nachschlagefunktion" anbieten würde. Diese wird voraussichtlich so realisiert werden, dass sich bei Nachfrage des Benutzers der Browser öffnet und die Suchergebnisse für die unbekannte Zutat anzeigt oder direkt z.B. den entsprechenden Wikipedia öffnet. 

Mit dieser Erweiterung bekommt der Benutzer die Möglichkeit, wenn er z.B. vorgelesen bekommt: _"Du brauchst 100g Guter Heinrich"_, direkt nachzufragen, um was es sich dabei eigentlich handelt. Bekommt der Benutzer dann als Antwort direkt die Suchergebnisse von Google, kann er sich, wortwörtlich, selbst eine Bild davon machen, was genau er für die Zubereitung benötigt. 

![Abb 2: Suchergenis für Guter Heinrich](https://user-images.githubusercontent.com/36165516/54492836-3158af00-48ca-11e9-9ec9-8feb5f339a90.png)

### Mehrere Rezepte 

Bei der aktuellen Version von _Paschta_ muss man direkt zu Beginn auswählen, für welches Rezept man das Programm verwenden möchte. Im weiteren Verlauf des Dialogs gibt es keine Möglichkeit mehr, das Rezept zu ändern. Möchte man ein neues Gericht kochen, muss auch _Paschta_ neu gestartet werden. In der Praxis kommt es jedoch auch häufiger vor, dass man mehrere Gerichte parallel zubereiten möchte, z.B. wenn man ein ganzes Menü kocht. 

Für zukünftige Versionen von _Paschta_ planen wir, die parallele Vorbereitung Gerichte verschiedener Rezepte möglich zu machen. Wir werden den Client so anpassen, dass nicht nur ein Objekt der _Rezeptklasse_ erstellt wird, sondern die Möglichkeit besteht, eine Liste mit _Recipe Objekten_ von unterschiedlichen Rezepten zu erzeugen. Zwischen diesen Rezepten kann dann im Dialog, wie im Beispiel, beliebig oft gewechselt werden. 

Beispiel:  
_S: Dein nächster Schritt lautet: Die Tomaten, die Paprika und die Zucchini dazugeben und alles 20 min köcheln lassen.  
B: Wechsel zum 2. Rezept  
S: Du befindest dich jetzt im Rezept "Mascarponeparfait". Was möchtest du wissen?  
B: Wie geht es weiter?_  

Der Vorteil ist vor allem, dass Ruhezeiten oder Kochzeiten, in denen man nicht weiterarbeiten kann, dazu nutzen kann mit einem anderen Rezept fortzufahren. Anstatt aber den Dialog abbrechen zu müssen und dann beim erneuten Starten wieder zu dem Schritt, an dem man aufgehört hat, zurückkehren zu müssen, kann man einfach zwischen den Rezepten wechseln und genau an der Stelle, an der man aufgehört hat, weiter machen. 

### Suchanfragen

Zu unseren ursprünglichen Zielen gehörte auch, eine Rezeptsuche über Sprachbefehl anzubieten. Auch wenn wir diese sowohl aus zeitlichen Gründen als auch aus der Überlegung heraus, wie hilfreich eine Suche per Dialogsystem sei, nicht umgesetzt haben, steht sie noch auf unserer Liste der zukünftigen Erweiterungen. Denn auch wenn man ein sprechendes Kochbuch nicht primär dazu nutzen wird, ein Rezept zu suchen, sondern eher für ein bereits ausgewähltes Rezept, so könnte die Rezeptsuche unter bestimmten Umständen durchaus von Nutzen sein. Folgender Beispielausschnitt eines Dialogs wird dann möglich sein:

_B: Such mir ein Rezept mit Hähnchen, Zitrone und Nudeln  
S: Die ersten 5 Rezepte für Hähnchen, Zitrone und Nudeln sind:  
	1. Zitronenhuhn mit Spaghetti  
	2. Nudeln mit Salbei Zitronenhähnchen  
	…  
S: Welches der Rezepte möchtest du gerne kochen oder möchtest du die nächsten 5 Ergebnisse hören?_  


### Benutzerfreundlichkeit verbessern

Derzeit ist _Paschta_ nur als Client für Dialogos verfügbar. Dies hat den kleinen Nachteil, dass der Client zusätzlich zu Dialogos extra über die Kommandozeile gestartet werden muss. Um die Benutzerfreundlichkeit zu verbessern planen wir deshalb, ein Plugin für _Paschta_ zu implementieren, sodass das zusätzliche Starten des Clients in Zukunft wegfällt. 

Außerdem ist geplant, einen Alexa Skill für _Paschta_ bereitzustellen, damit unser Programm noch komfortabler über Alexa genutzt werden kann. 

### Fazit

Obwohl auch die aktuelle Version von _Paschta_ schon funktionstüchtig ist und als Unterstützung beim Kochen genutzt werden kann, bieten sich noch viele Möglichkeiten, _Paschta_ zu erweitern, um den Benutzer optimal zu unterstützen. 

Autor: Katharina Stein