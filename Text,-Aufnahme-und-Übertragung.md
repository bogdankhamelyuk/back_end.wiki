# Allgemeine Struktur
Auf der Aufnahme-Seite wird der zufällig generierte Text ausgegeben. Unter dem Text sind zwei Taste (Start und Stop) und die Stoppuhr. 
<img width="846" alt="image" src="https://user-images.githubusercontent.com/71139952/154646786-b03247bd-bcaa-4e84-b6fb-136002a3a4b8.png">

# Ausgabe der Texte
Die Ausgabe der Texte findet in ```text.js``` statt. In einem Textarray werden die Texte gesammelt. Den Text kann man mit der entsprechenden Nummer aus dem Array herausziehen. Deshalb ist es nur nötig eine zufällige Zahl mit der mathematischen Funktion ```Math.random()```zu generieren und das Resultat in eine Ganzzahl mit ```Math.floor()``` zu wechseln: ```var rand_num = Math.floor(Math.random() * (text_array.length - 0) + 0)```. 

Das 0 bedeutet die untere Grenze (also Beginn des Arrays) des Umfanges, zwischen welchem, die Zahl erstellt wird. Es ist auch wichtig die Zahl zu speichern, um später Die Ausgabe des Textarrays mit der generierten Zahl wird direkt ins ```recorder.html``` hinzugefügt. 
# Stoppuhr
Die Stoppuhr sind in ```stopwatch.js``` beschrieben. Das erwähnungswürdige Merkmal ist die ```setInterval```-Methode, mithilfe derer eine Funktion mit dem bestimmten Interval wiederholen wird: 
```counter = setInterval(timerCycle, 1000)```. Hier muss man eine Variable mit der Methode initialisieren, damit man später beim Drucken der Stop-Taste der Funktionslauf abgebrochen werden könnte: 
```clearInterval(counter)```.
# Sprachaufnahme
Die Sprachaufnahme ist in ```recorder.js``` programmiert. Hier nutzt man die ```getUserMedia()```-Methode. Nach der Erlaubnis des Benutzers für die Verwendung seines Mikrofons oder seiner Kamera, erstellt die Methode ein ```MediaStream```-Interface (im Code ist das Interface einfach als ```stream``` bezeichnet). Das Interface beinhaltet das ausgewählte Stream (Audio-Stream), das später mit dem ```MediaRecorder()``` Konstruktor und seinen Methoden in ein vollständiges Audiofile zusammengesetzt wird. Die Zusammensetzung findet nach dem Stoppen der Aufnahme, also wenn ```MediaRecorder.stream === "inactive"```ist. Mit dem ```Blob```-Konstruktor wird das blob (binary large object) erstellt. Der Konstruktor benötigt zwei Übertragungsparametern: ein Array (oder ein Mix von verschiedenen Objekten, die ins blob hingelegt werden) und eine Option (in der Option wählt man z.B. Audiocoding aus). Ursprünglich gedacht wurde, dass es um unkomprimierte Datentyp (.wav) gehen musste. Der Grund dafür war die falsche Vorstellung über die Komplizität der Aufnahme in einem anderen Datenformat, als .wav . Jedoch hat das Format einen großen Nachteil - seine Größe. Da eine Minute der .wav-Datei circa 10MB groß ist, ist es nicht möglich solche Aufnahmen über ```HTTP``` zu übertragen. Die Lösung ist ein Wechsel auf das .mp3-Format, das kleineren Speicherverbrauch hat.

# Audioübertragung 
Nach der Aufnahme findet gleich die Übertragung des neuerstellten Audios über die ```POST```-Anfrage des ```HTTP```-Protokolls statt. Dafür hat man ```Fetch API``` verwendet. Das Interface wurde in 2017 entwickelt und bietet daher mehr Features, als das alte XMLHttpRequest(), das schon in 1998 veröffentlicht wurde. Am Ende der Übertragung fragt man nach, ob das File erfolgreich abgesendet wurde. Falls ja, dann wird eine neue Seite mit der Dankbarkeit für die Teilnahme.

# Schwachstelle
Es lauft leider nicht alles perfekt, wie man das erwarten hätte. Aus den unbekannten Gründen verliert das Audiofile seine Codec-Information. Die kann man wiederherstellen, indem man wandelt das Audio auf einer Webseite in .mp3 um und ladet es herunter. Eine Konvertierung von .mp3 zu .mp3 macht ja wenig sinn, jedoch mit dieser Konvertierung bekommen Audiodateien ihre Codec-Information, was erlaubt sie abzuspielen. Unten sieht man zwei Screenshots, die die Unterschiede zwischen nicht-abspielbaren und abspielbaren Audios darstellt:

<img width="400" alt="image" src="https://user-images.githubusercontent.com/71139952/154706675-1f346444-afe4-4968-8e84-e061bff89787.png">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/71139952/154706989-84df1c77-0bea-439d-8377-4f3f93f98b50.png">



