# ✅ Bones pràctiques de Pull Requests (PR)

Aquest document recull les bones pràctiques per crear Pull Requests clares, coherents i fàcils de revisar dins del projecte.

---

## 1️⃣ Abans de crear una PR

Abans d’obrir una Pull Request, assegura’t que:

- La branca està actualitzada amb `main`  
  ```bash
  git checkout main
  git pull
  git checkout <teva-branca>
  git merge main


<img width="1225" height="628" alt="Branching" src="https://github.com/user-attachments/assets/77a0ae2e-18ab-49b4-b9d4-91ab95e4f847" />


* El codi compila i passa typecheck / lint.
* La PR resol un sol objectiu clar.
* No hi ha fitxers accidentals (builds, assets locals, proves, etc.).

## 2️⃣ Nomenclatura de branques

**Format recomanat:**
* feature/<descripcio-curta>
* refactor/<descripcio-curta>
* fix/<descripcio-curta>

_Exemples:_

* refactor/game-controller
* feature/game-answer-endpoint
* fix/auth-token-expiry

## 3️⃣ Missatges de commit

El projecte utilitza [Conventional Commits](https://github.com/cpcastells/M12Projecte/blob/main/docs/COMMITS.md).

* **Format:**

<tipus>(<àmbit>): descripció curta en infinitiu

* **Tipus més habituals:**

* feat – nova funcionalitat
* fix – correcció d’error
* refactor – canvi intern sense funcionalitat nova
* chore – tasques tècniques (configuració, dependències)

_Exemples:_
* refactor(joc): ajusta el game controller a l'esquema i al GameState
* feat(joc): afegeix endpoint per validar resposta del puzzle
* fix(auth): corregeix validació del token JWT

## 4️⃣ Títol de la Pull Request

**El títol ha de ser:**

* Curt
* Descriptiu
* Coherent amb els commits

_Exemples correctes:_

* Refactor: ajusta el game controller a l'esquema i al GameState
* Feat: endpoint per validar resposta del puzzle
* Fix: error en la recuperació de la partida activa


## 5️⃣ Cos de la Pull Request
**Estructura recomanada:**
```

### Context
Breu explicació del problema o del motiu del canvi.

### Canvis principals
- Llista clara dels canvis realitzats
- Què s’ha afegit, ajustat o refactoritzat

### Notes
- Decisions de disseny
- Limitacions actuals
- Passos previstos en futures iteracions (si escau)

```

## 6️⃣ Què hauria de fer (i no fer) una PR
### Hauria de:

* Resoldre un únic objectiu
* Millorar la claredat del codi
* Preparar el terreny per funcionalitats futures
* Explicar el per què, no només el què

### ❌ No hauria de:

* Barrejar refactors amb funcionalitats noves
* Incloure canvis no relacionats
* Canviar el contracte backend/frontend sense justificació
* Introduir fitxers locals o temporals


## 7️⃣ Revisió de Pull Requests
### Quan revises una PR:

```
* Revisa la lògica, no només l’estil
* Comprova que encaixa amb el model del projecte
* Fes comentaris constructius

```
## 8️⃣ Relació amb Taiga / gestió de tasques

En la mesura de lo possible, s'hauria de relacionar cada PR amb una tasca concreta per facilitar el seguiment per part del ProductOwner.
En tancar la PR (ojo, sempre que sigui possible el propietari de la PR es gestionarà el merge!!!!):

* Actualitza l’estat de la tasca
* Deixa un breu resum del que s’ha fet

---

## 📘 Recursos per aprendre Markdown

****Deixo 2 pàgines molt interessants per aprendre a documentar en Markdown:

### Markdown Live Preview
Editor en línia per practicar Markdown amb previsualització immediata.  
És ideal per aprendre la sintaxi bàsica i comprovar ràpidament com es renderitzarà el contingut.

🔗 https://markdownlivepreview.com/

---

### Introducció a Markdown – Programming Historian
Guia completa en castellà sobre Markdown, orientada a documentació i textos tècnics.  
Explica els conceptes clau, la sintaxi i bones pràctiques d’escriptura.

🔗 https://programminghistorian.org/es/lecciones/introduccion-a-markdown


