## Die allgemeinsten Git Befehle
* **git rm [Dateiname(n)]**
->Eine Datei aus dem aktuellen Branch löschen
* **git status**
->Aktuelle Änderungen, Ungereimtheiten etc ausgeben
* **git add [Dateiname(n)]**
->Neue Dateien in die Erfassung hinzufügen
* **git commit**
->committen


## Alles zum Branchen (hahaha)
* **git clone [URL]**
->repository lokal "klonen"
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
