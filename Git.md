## Repo auschecken

Um an einem der Repos arbeiten zu können muss es erst ausgecheckt werden:
```
git clone https://github.com/oavkdtv/davedb-app.git
```
Danach einfach den Ordner in VSCode öffnen.

## Änderungen einchecken

### 1. Stage changes
Zum einchecken von Änderungen müssen die Änderungen zu erst 'gestaged' werden. Das geht über einen Klick auf das '+' Symbol neben dem File im VSCode Git View 
[[images/git_add.png]]
oder per cli:
``` bash
git add .      # fügt alle Änderungen hinzu
git add <file> # fügt nur Änderungen an dem file hinzu
```

### 2. commit
Nun müssen die Änderungen 'committed' werden, um sie in das lokale git repo zu speichern. Hierzu muss eine commit message eingegeben werden. Der commit erfolgt dann über einen Klick auf das 'Häkchen'-Symbol in VSCode 
[[images/git_commit.png]]
oder per cli:
```
git commit -m 'some commit message'
```
Die Commit Message sollte dabei immer die tatsächlichen Änderungen beschreiben, z.B. `new GET /users route added` und nicht nur oberflächlich sein ('bug fixes') oder auf stories ('implemented story xy') verweisen.

### 3. pull
WICHTIG: Da es sein kann, dass jemand anders bereits Änderungen vorgenommen hat, muss vor einem push die Code Base mit einem 'pull' synchronisiert werden. Dabei werden die aktuellsten Änderungen von github geladen. Dies kann wiederum in VSCode über das '...' Menü ausgeführt werden
[[images/git_context.png]]
 oder per cli:
```
git pull
```

### 4. push
Um nun die Änderungen an das remote git repo auf github zu 'schicken' ist ein 'push' notwendig. Dieser kann in VSCode über das '...' Menü ausgeführt werden oder per cli:
```
git push origin master
```
