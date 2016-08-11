## Git (in Test) - Dezentral
 
    Git for Win mit Package "msysGit", als erstes installieren (http://git-scm.com/download/win)
    Tortoise Git (x64bits) "TortoiseGit-1.8.7.0-64bit.msi": http://code.google.com/p/tortoisegit/wiki/Download
    Source Tree (Win7+) http://www.sourcetreeapp.com/

### Die erste Schritte

    User Configuration
    Local repository and operations
    Remote repositorie(s)
    Portable repositoy

### Hier ein Vorschlag, wie man mit den Veränderungen des Codes eines Projekt handeln kann:

    Ziehn des Projekt auf dein Account (Erstellung oder Replizierung in Lokal)
    Generieren eine Branch für die Änderung ("Feature_issNNRedMine" branch )
    Ändern des Programmcodes mit Komentaren die erklären was und warum (beachten was für eine Einfluss auf den restliche Framwork haben kann)
    Senden ein Pull von lokal Branch zu Develop-Branch

(Die Workflow wäre Etwas ähnlich als bei GitFlow)

### Interesanten Möglichkeiten bei beiden:

    Integration mit RedMine: http://code.google.com/p/redmine-projects/ -> TurtleMine (Tortoise Redmine Issues Plugin)
    Integration/Nutzung mit unsere Entwiklungsumgebung in Embarcadero XE
    Die Nutzung von PuTTY
    Integration mit SVN````

### Alternativen:

    .bat Datei to remove build Foders ... (https://code.google.com/p/delphisorcery/)
    .gitignore template for Delphi projects (https://github.com/github/gitignore)

Write the ignore entries in .gitignore in the containing directories of the items. This allows you to synchronize the ignore list with remote repository. 
## 