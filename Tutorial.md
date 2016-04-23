# Tutorial

## Grundvorraussetzungen
Man benötigt einen GitHub Account.


***


## Schritt 1
Erstelle ein neues Repository oder nutze ein bestehendes.


***


## Schritt 2
Travis CI ist kein Build-Tool. Deshalb muss du zum builden deiner Applikation ein Tool wie Maven, Grade oder Ant verwenden. Stelle sicher, dass die dafür nötigen Konfigurationsdateien (z.B. pom.xml) vorhanden sind.


***


## Schritt 3
Ein wichtiger Bestandteil von CI ist die automatisierte Ausführung von Tests. Stelle deshalb sicher, dass für alle relevanten Bereiche deiner Applikation Tests vorhanden sind. Ich verwende bei diesem Tutorial Java und als Testframework JUnit.


***


## Schritt 4
Die Konfiguration des CI Prozesses erfolgt in der .travis.yml. Die Datei muss im Rootverzeichnis des Repositories liegen.
Dies ist eine Beispielskonfiguration für Java und Maven: [.travis.yml](https://github.com/SeanAda/TravisCI_Demo/blob/master/.travis.yml).
Falls du eine andere Programmiersprache benutzt oder weitere Einstellungen tätigen willst bekommst du hier weitere Informationen: [Getting started](https://docs.travis-ci.com/user/getting-started/)


***


## Schritt 4
Damit bei jedem commit auf das Repository automatisch der CI Prozess abläuft muss du dich bei Travis einloggen ([Travis CI](https://travis-ci.org)). Dazu wird der GitHub Account verwendet.
Füge dein Repository mit der Travis-Konfigurationsdatei hinzu. Du kannst weitere Einstellungen tätigen wann Travis die Aktion ausführen soll.


***


## Schritt 5
Teste deine Einstellungen indem du eine Änderung auf GitHub commitest und der CI Prozess ausgeführt wird. Wenn ein Fehler auftritt wirst du per Email benachrichtigt. Du kannst den aktuellen Stand auf der TravisCI Webseite verfolgen und Dir die Log-Files anschauen.