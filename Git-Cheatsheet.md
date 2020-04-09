## Die allgemeinsten Git Befehle
* **git clone [URL]**
->repository lokal "klonen"
* **git rm [Dateiname(n)]**
->Eine Datei aus dem aktuellen Branch löschen
* **git status**
->Aktuelle Änderungen, Ungereimtheiten etc ausgeben
* **git add [Dateiname(n)]**
->Neue Dateien in die Erfassung hinzufügen
* **git commit**
->committen


## Alles zum Branchen (hahaha)
* **git branch -a**
->alle Branches (auch remote ausgeben)
* **git branch [Name des Branches]**
->Branch erstellen
* **git checkout [Name des Branches]**
->Branch zu editieren / angucken laden
* **git branch -d [Name des Branches]**
->lokalen Branch löschen (Man darf ihn nicht gerade "auschecken")
* **git checkout --track origin/[Name des Branches]**
->Eine lokale, an den Remotebranch gebundene, Kopie des Branches erstellen
* **git push origin [Name des Branches]**
->Aktuellen Branch auf definierten Remotebranch pushen
* **git push origin --delete [Name des Branches]**
->Remotebranch löschen


## Wie merge ich lokal
Lokal zu mergen heißt sich die aktuellen Versionen der Branche die man mergen will runterzuladen, diese dann lokal zu mergen und dann den gepushten Merge wieder zu pushen. In der Regel findet man den Code dafür (Linux Shell) bei Github (Unter "view command line instructions"). Hier trotzdem nochmal der Code in allgemein
* **git fetch origin**
->lokale Version aktualisieren
* **git checkout -b [Branch] origin[branch]**
->Zu dem zu mergenden Branch wechseln
Wenn das nicht geht, weil der lokale Branch bereits da ist, mit git checkout zu dem lokalen Branch wechseln und dann mit git pull origin [Branch] die aktuellste Version ziehen
* **git merge [Zielbranch]**
->Der eigentlich Mergebefehl. Dieser leitet durch alle Kollisionen bzw. ergibt am Ende lokal den gemergeten Zielbranch, so dass man diesen testen kann.

Wenn das alles soweit funktioniert hat kann mit 
* **git checkout [Zielbranch]**
* **git merge --no-ff [Branch]**
* **git push origin [Zielbranch]**

Die gemachten Merges auf das Remote Repo bringen