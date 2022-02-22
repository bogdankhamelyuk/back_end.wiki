# Allgemeine Struktur
Die Home-Seite besteht aus dem Einführungstext, kleiner Umfrage und der Taste. Das Ziel der Umfrage ist eine Repräsentation der Person zu bekommen. Diese Information ist sehr wichtig, damit das Verhalten des noch aufzubauenden Modells verstehen zu können und seine mögliche Schwächen zu erklären. 
<img width="1044" alt="image" src="https://user-images.githubusercontent.com/71139952/154640905-3c6a07e2-1110-4ef5-8eeb-4ffe03527674.png">

# Schutzmechanismus 
Die Ergebnisse der Umfrage werden in ```homepage.js``` gesammelt. Parallel dazu wird überpüft, ob der Benutzer alle Optionsliste ausgefüllt hat. Die Überprüfung ist ziemlich trivial: es wird eine Aufzählungsvariable erstellt, die sich mit der Änderung einer Optionsliste gleich auf 1 inkrementieren wird. Man muss auf 4 Fragen (bei der ursprünglichen Version des Projektes ist die Anzahl der Fragen 4) beantworten, was bedeutet, dass um auf die andere Seite wechseln zu dürfen, muss diese Aufzählungsvarible nicht kleiner als 4 sein. Ansonsten wird eine Textmeldung im rot ausgegeben, die den Benutzer bittet, die Umfrage vollständig zu beantworten.
<img width="1044" alt="image" src="https://user-images.githubusercontent.com/71139952/154641075-e5cdabca-f54e-45a4-b48d-5254b7567a9e.png">

# Speichern der Benutzerdaten
Das Speichern der Benutzerdaten erfolgt durch die Feautures der HTML 5. ```localStorage``` ist eine von diesen Features, die uns bestimmte Variable zwischen verschiedenen JS-Files zu nutzen erlaubt. Dieser Austausch ist dank dem Browser-Cache möglich. Somit definiert man eine Variable mit der ```localStorage.setItem``` Methode und bekommt den Wert der Variable mit ```localStorage.getItem```. 

