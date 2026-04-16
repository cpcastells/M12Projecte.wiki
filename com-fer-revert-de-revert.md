COM FER UN REVERT DE REVERT :

# Ponte en main y actualízalo
1.git checkout main
2.git pull origin main

# Ve a tu rama donde siguen estando tus cambios este ejemplo práctico de revert PR#50. En el caso de rama con cambios o conflictos la solución es otra.
3git checkout NOMRAMA
# o la rama donde tenías esa PR

# Comprueba qué commits tuyos están ahí
git log --oneline

Busca el commit o commits que correspondían a la PR revertida.

en mi caso :
dj_ya@Yas MINGW64 ~/Desktop/M12 (feature/game-state-unlock-room) 
$ git log --oneline ed16662 (HEAD -> feature/game-state-unlock-room) 
Merge pull request #50 from cpcastells/feature/game-state-unlock-room

Una vez tenemos el código del commit donde han hecho revert:
Crea luego crea una rama nueva desde main:

git checkout main
git checkout -b feature/recover-my-pr

Y reaplica tus commits con cherry-pick:

### git cherry-pick ID_DEL_COMMIT

resumen:
git checkout main
git pull origin main
git checkout -b feature/recover-unlock-room
git cherry-pick eeedd3c
git push origin feature/recover-unlock-room

comando con el que comprobamos que se ha hecho bién el main: 
### $ git log --oneline main -20
db28e23 (origin/main, main, feature/game-state-unlock-room)
 Revert "Merge pull request #50 from cpcastells/feature/game-state-unlock-room"