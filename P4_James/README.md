# Sujet 07 · Santander Transaction — Guide pas à pas

**Étudiant :** ZOGO James — Porteur P4 — Séance 01
**Étapes assignées :** 1.7 (trous) · 1.11 (cardinalité) · 1.12 (cibles)
**Fichier de travail :** `Sujet_07_Santander_Transaction_resolu.ipynb`

Ce document explique, le plus simplement possible, **ce qu'il fallait faire**, **ce qui a été fait** et **ce qu'on a trouvé** à chaque étape. Tous les chiffres viennent de l'exécution du notebook sur les fichiers `train.csv` (160 000 clients) et `a_decider.csv` (40 000 clients).

---

## Sommaire

1. [Le problème en une phrase](#1-le-problème-en-une-phrase)
2. [Petit lexique](#2-petit-lexique)
3. [Étape 0 — Préparation](#3-étape-0--préparation)
4. [Étape 1.7 — Trous et doublons](#4-étape-17--trous-et-doublons)
5. [Étape 1.11 — Cardinalité](#5-étape-111--cardinalité)
6. [Étape 1.12 — Cible](#6-étape-112--cible)
7. [Résumé des décisions](#7-résumé-des-décisions)
8. [Comment relancer le travail](#8-comment-relancer-le-travail)

---

## 1. Le problème en une phrase

La banque sait, pour **160 000 clients** (`train.csv`), si chacun a fait une transaction (`target = 1`) ou non (`target = 0`). Elle veut **deviner** la réponse pour **40 000 autres clients** (`a_decider.csv`).

Chaque client est décrit par **200 nombres**, `var_0` à `var_199`. On ne sait pas ce qu'ils représentent.

Pour deviner, on apprend des régularités sur les clients connus, puis on les applique aux clients inconnus. Le programme qui fait cela s'appelle un **modèle**.

Avant de construire un modèle, il faut **comprendre et vérifier** les données. C'est l'objet des trois étapes assignées.

---

## 2. Petit lexique

| Mot | Sens simple |
|---|---|
| **Ligne** | Un client. |
| **Colonne / variable** | Une information sur le client (ici, un nombre). |
| **Cible (`target`)** | La réponse qu'on cherche à deviner : 1 = transaction, 0 = pas de transaction. |
| **Trou** | Une case sans vraie valeur (vide, ou remplie avec une valeur bidon comme `-999999`). |
| **Doublon** | Une ligne qui est la copie exacte d'une autre. |
| **Cardinalité** | Le nombre de valeurs différentes que prend une variable. |
| **Modèle** | Le programme qui apprend et devine. Ici, une **régression logistique**. |
| **Validation** | Une partie des clients connus qu'on cache au modèle pour vérifier s'il devine bien. |
| **AUC** | Une note entre 0,5 (hasard) et 1 (parfait) qui dit si le modèle classe bien les « 1 » au-dessus des « 0 ». |

---

## 3. Étape 0 — Préparation

### Ce qu'il fallait faire
Faire tourner le notebook de départ, qui plantait.

### Ce qui n'allait pas, et la correction

| Erreur | Cause | Correction |
|---|---|---|
| `No module named 'pandas'` | La bibliothèque pandas n'était pas installée. | Une cellule `%pip install` l'installe. |
| `name 'sys' is not defined` | Le module `sys` était utilisé sans être importé. | On n'utilise plus `sys` : le dossier des données est réglé avec la variable `DOSSIER`. |
| `name 'product' is not defined` | `product` (du module `itertools`) n'était pas importé. | Toutes les importations sont regroupées dans une seule cellule au début. |
| Données rechargées à chaque étape | Chaque cellule relisait les fichiers CSV. | Les fichiers sont chargés **une seule fois**. |

### Résultat
- `train` : **160 000 lignes × 202 colonnes** (l'identifiant `ID_code`, la cible `target` et les 200 variables).
- `a_decider` : **40 000 lignes × 201 colonnes** (pas de `target`, puisque c'est elle qu'on cherche).

---

## 4. Étape 1.7 — Trous et doublons

### Ce qu'il fallait faire
1. Chercher les **trous** (valeurs manquantes).
2. Compter les **lignes strictement identiques**.
3. Pour chaque cas, **afficher le nombre**, **décider** si on garde ou si on retire, et **donner la raison**.

### 4.1 Les trous

**Pourquoi c'est important :** un modèle ne sait pas calculer avec une case vide. Et si une case contient une valeur bidon, il la prend pour une vraie mesure.

**Ce qui a été fait :**
- On a compté les cases vides (`NaN`) avec `isna()`.
- On a aussi cherché les **trous déguisés**, c'est-à-dire des valeurs bidon (`-999999`, `9999999999`) parfois mises à la place d'une case vide.

**Résultat :**

| Vérification | train | a_decider |
|---|---|---|
| Cases vides | **0** | **0** |
| Valeurs bidon | **0** | **0** |

Toutes les valeurs sont comprises entre −90,25 et 74,03 : aucune valeur aberrante.

**Décision : rien à corriger.**
**Raison :** il n'y a aucun trou. Si on en avait trouvé, on les aurait remplacés par la médiane de la colonne plutôt que de supprimer des clients.

### 4.2 Les doublons

**Pourquoi c'est important :** une ligne copiée compte deux fois pendant l'apprentissage. En plus, quand on coupe les données en « apprentissage » et « validation », une copie peut tomber dans chaque partie. Le modèle a alors déjà vu la réponse, et son score paraît meilleur qu'il ne l'est.

**Ce qui a été vérifié, et les résultats :**

| Question | Résultat |
|---|---|
| Un même identifiant apparaît-il deux fois dans une table ? | **0** dans `train`, **0** dans `a_decider` |
| Des lignes ont-elles exactement les mêmes 200 valeurs ? (on ignore l'identifiant) | **0** dans `train`, **0** dans `a_decider` |
| Un client est-il dans les deux tables avec le même identifiant ? | **0** |
| Une ligne de `a_decider` est-elle la copie d'une ligne de `train` sous un autre identifiant ? | **0** |

Pour la dernière question, on calcule une « empreinte » (un *hash*) de chaque ligne : deux lignes identiques ont la même empreinte. On compare ensuite les empreintes des deux tables.

**Décisions :**
1. **`train` : on GARDE les 160 000 lignes.** Il n'y a aucun doublon à retirer.
   *Règle qu'on aurait appliquée sinon :* retirer les copies, car elles comptent double et gonflent le score.
2. **`a_decider` : on ne retire rien, et on ne retirerait rien de toute façon.**
   *Raison :* la banque attend une prédiction pour **chacun** des 40 000 clients. Supprimer une ligne ferait disparaître un client de la liste.
3. **Pas de fuite de réponse** : aucun client de `a_decider` ne se trouve déjà dans `train`.

### Conclusion de l'étape 1.7
Les données sont **propres** : **0 trou** et **0 doublon**. On garde tout.

---

## 5. Étape 1.11 — Cardinalité

### Ce qu'il fallait faire
Compter, pour chaque variable, le **nombre de valeurs différentes** qu'elle prend, et en tirer des décisions.

### Comment lire la cardinalité

| Cardinalité | Ce que c'est | Exemple | Que faire ? |
|---|---|---|---|
| 1 valeur | Variable **constante** | Une colonne qui vaut toujours 0 | La retirer : elle n'apprend rien |
| 2 valeurs | Variable **binaire** | 0 = non, 1 = oui | La garder |
| 3 à 20 valeurs | **Compteur** ou catégorie déguisée en nombre | 1 = Nord, 2 = Sud… | Peut-être la traiter comme une catégorie |
| 21 à 1 000 | Moyenne | Un âge | La garder |
| Plus de 1 000 | **Continue** | Un montant, une mesure | La garder telle quelle |

### Ce qui a été fait
1. On a compté les valeurs différentes de chacune des 200 variables, avec la fonction `nunique()`.
2. On a classé les variables dans ces familles.
3. On a cherché les **colonnes en double** (deux colonnes qui contiennent exactement les mêmes valeurs).

### Résultats

| Famille | Nombre de variables |
|---|---|
| Constante (1 valeur) | **0** |
| Binaire (2 valeurs) | **0** |
| Faible (3 à 20 valeurs) | **0** |
| Moyenne (21 à 1 000) | **1** (`var_68`, 447 valeurs) |
| Élevée (plus de 1 000) | **199** |

- Variable la **plus** variée : `var_45`, avec **140 250** valeurs différentes sur 160 000 lignes.
- Variable la **moins** variée : `var_68`, avec **447** valeurs. Elle reste continue : ses valeurs ont 4 décimales mais sont serrées dans un petit intervalle.
- En moyenne, une variable prend environ **86 000** valeurs différentes dans `train`.
- Colonnes en double : **0**.

**Une précaution de lecture.** Dans `train`, chaque variable a en moyenne des valeurs différentes pour **54 %** des lignes, contre **79 %** dans `a_decider`. Ce n'est pas un problème : `a_decider` a 4 fois moins de lignes, et plus il y a de lignes, plus les mêmes valeurs ont de chances de se répéter. Il faut donc comparer les deux tables en **pourcentage** et non en nombre brut, et garder en tête cet effet de taille.

### Décision
**On garde les 200 variables telles quelles.**
**Raison :** aucune n'est constante, binaire, catégorielle ou en double. Ce sont toutes des **variables continues** : pas besoin de les transformer en catégories.

---

## 6. Étape 1.12 — Cible

### Ce qu'il fallait faire
Étudier la colonne à prédire (`target`), et comprendre ce que sa répartition change pour **mesurer** un modèle et pour **l'utiliser**.

### 6.1 Répartition de la cible

| target | Sens | Nombre de clients |
|---|---|---|
| 0 | Pas de transaction | 143 922 |
| 1 | Transaction | 16 078 |

**Taux de « 1 » : 10,05 %**, soit environ **1 client sur 10**.

La cible est **déséquilibrée** : il y a 9 fois plus de « 0 » que de « 1 ».

**Conséquence :** un modèle « paresseux » qui répond toujours 0 a déjà **89,95 %** de bonnes réponses… sans rien avoir appris. Le pourcentage de bonnes réponses (l'**exactitude**) est donc un **mauvais juge**.

### 6.2 Partie A — L'AUC expliquée sur 6 clients inventés

| Client | Réponse réelle | Score donné par le modèle |
|---|---|---|
| a | 1 | 0,9 |
| b | 1 | 0,6 |
| c | 1 | 0,3 |
| d | 0 | 0,7 |
| e | 0 | 0,2 |
| f | 0 | 0,1 |

On forme toutes les paires « un 1 contre un 0 » : 3 × 3 = **9 paires**. Une paire est **bien classée** quand le « 1 » a un score plus haut que le « 0 ».
- Mal classées : b contre d (0,6 < 0,7) et c contre d (0,3 < 0,7), soit 2 paires.
- Bien classées : les **7 autres**.

**AUC = 7 / 9 = 0,7778.** Le calcul à la main donne le même résultat que la fonction `roc_auc_score` de scikit-learn.

**À retenir :** l'AUC répond à la question « si je prends un 1 et un 0 au hasard, quelle est la chance que le modèle donne un score plus haut au 1 ? ». 0,5 = hasard, 1 = parfait.

### 6.3 Partie B — Comparer des « candidats » sur les vraies données

On coupe `train` en deux :
- **75 %** (120 000 clients) pour apprendre ;
- **25 %** (40 000 clients) pour vérifier. C'est la **validation**.

L'option `stratify` garde le même taux de « 1 » (10,05 %) dans les deux parties.

| Candidat | Exactitude | AUC | AUC-PR |
|---|---|---|---|
| Toujours 0 | 89,95 % | 0,500 | 0,101 |
| Hasard | 50,52 % | 0,509 | 0,103 |
| Règle simple (moyenne des écarts à la moyenne) | 85,23 % | 0,693 | 0,225 |
| **Régression logistique** | **91,41 %** | **0,859** | **0,508** |

**Lecture :**
- « Toujours 0 » a une très bonne exactitude (90 %), mais une AUC de 0,5 : il ne sait pas du tout trier les clients.
- La régression logistique ne gagne qu'**1,5 point** d'exactitude, mais son AUC passe de 0,50 à **0,86**. C'est la seule qui trie vraiment les clients.
- L'**AUC-PR** mesure la qualité sur les « 1 » seulement. Le hasard obtient 0,10 (le taux de « 1 »). Le modèle obtient 0,51, soit environ **5 fois mieux**.

**Conclusion : on juge les modèles à l'AUC, pas à l'exactitude.**

### 6.4 Partie C — Choisir le seuil de contact selon les coûts

Le modèle donne à chaque client une probabilité `p` de faire une transaction. Il faut choisir à partir de quelle valeur on **contacte** le client.

Deux erreurs sont possibles :
- **Faux négatif (FN)** : on ne contacte pas un client qui aurait fait une transaction. C'est une vente manquée, coût fixé à **10**.
- **Faux positif (FP)** : on contacte un client pour rien. Coût fixé à **1**.

**Le seuil théorique.** On contacte quand le risque de manquer une vente coûte plus cher que l'appel :
`p × 10 > (1 − p) × 1`, donc `p > 1 / 11 ≈ 0,091`.

**Comparaison des politiques (sur les 40 000 clients de validation) :**

| Politique | Coût total | FN | FP | Clients contactés |
|---|---|---|---|---|
| Ne contacter personne | 40 190 | 4 019 | 0 | 0 |
| Contacter tout le monde | 35 981 | 0 | 35 981 | 40 000 |
| **Modèle, seuil 0,091** | **16 887** | 827 | 8 617 | 11 809 |
| Modèle, seuil 0,5 (par défaut) | 29 691 | 2 917 | 521 | 1 623 |

**Lecture :**
- Avec le seuil par défaut de **0,5**, le modèle ne contacte que 1 623 clients et rate **2 917** ventes.
- Avec le seuil **0,091**, il contacte 11 809 clients, ne rate que **827** ventes, et le coût total baisse de **53 %** par rapport à la meilleure politique simple (« contacter tout le monde » : 35 981).
- En essayant 90 seuils, le meilleur mesuré est **0,10** (coût 16 858), très proche du seuil théorique.

**Et si les coûts changent ?** On garde un coût FP de 1 et on fait varier le coût FN :

| Coût FN / coût FP | Meilleure politique simple | Modèle | Gain |
|---|---|---|---|
| 2 | 8 038 | 5 998 | 25 % |
| 5 | 20 095 | 11 284 | 44 % |
| 9 | 35 981 | 15 961 | 56 % |
| 10 | 35 981 | 16 887 | 53 % |
| 20 | 35 981 | 23 071 | 36 % |
| 50 | 35 981 | 31 018 | 14 % |

**Lecture :**
- Le modèle bat toujours les politiques simples, quel que soit le rapport des coûts.
- Le gain est le plus fort autour d'un rapport de **9**. C'est justement le rapport entre les « 0 » et les « 1 » de la cible (90 % / 10 % = 9). Au-delà, contacter tout le monde devient une politique simple assez bonne, et le modèle apporte moins.
- La formule générale à retenir : `seuil = coût FP / (coût FP + coût FN)`.

### Conclusion de l'étape 1.12
1. La cible est déséquilibrée : **10,05 %** de « 1 ».
2. On juge donc un modèle à l'**AUC**, pas à l'exactitude. Notre modèle de base atteint **0,86**.
3. On ne garde pas le seuil par défaut de 0,5. Avec les coûts 10 et 1, on contacte un client dès que `p ≥ 0,09` : cela divise presque par deux le coût total.

---

## 7. Résumé des décisions

| Étape | Constat | Décision | Raison |
|---|---|---|---|
| 1.7 Trous | **0** case vide, **0** valeur bidon | Rien à corriger | Les données sont complètes |
| 1.7 Doublons `train` | **0** ligne identique, **0** identifiant en double | Garder les 160 000 lignes | Rien à retirer |
| 1.7 Doublons `a_decider` | **0** doublon, **0** copie de `train` | Ne rien retirer | Chaque client doit recevoir une prédiction ; pas de fuite |
| 1.11 Cardinalité | 199 variables > 1 000 valeurs, 1 variable à 447 valeurs, 0 constante, 0 colonne en double | Garder les 200 variables telles quelles | Ce sont toutes des variables continues |
| 1.12 Cible | **10,05 %** de « 1 » | Juger à l'AUC ; contacter si `p ≥ 0,09` | L'exactitude est trompeuse ; le seuil 0,5 rate trop de ventes |

### Points en suspens
- **Hypothèse :** les coûts 10 (vente manquée) et 1 (appel inutile) viennent du code de départ. Ils ne sont pas donnés par la banque : si elle donne d'autres coûts, il suffit de changer `COUT_FN` et `COUT_FP` dans le notebook.

---

## 8. Comment relancer le travail

1. Mets dans un même dossier : `Sujet_07_Santander_Transaction_resolu.ipynb`, `train.csv` et `a_decider.csv`.
   Attention : ton fichier s'appelle peut-être `train_2.csv`. Renomme-le en `train.csv`.
2. Ouvre le notebook dans Jupyter.
3. Lance la première cellule (`%pip install …`), puis redémarre le noyau (*Kernel → Restart*).
4. Lance toutes les cellules dans l'ordre (*Run → Run All Cells*). Le tout prend une à deux minutes.
5. Si ton ordinateur est lent, mets `ECHANTILLON = 20_000` dans la cellule 0.b : seules les 20 000 premières lignes seront lues. Les chiffres changeront un peu.
