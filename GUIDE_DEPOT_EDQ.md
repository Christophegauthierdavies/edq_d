# Guide du dépôt edq_d

Ce document explique comment le dépôt GitHub d'Enfants du Québec est organisé, comment il fonctionne du point de vue de la programmation (Git, GitHub, R), et ce qui a été fait jusqu'ici.

État décrit : branche `main` au 19 décembre 2026.

---

## 1. Ce que contient le dépôt

```
edq_d/
├── README.md                        présentation générale
├── .github/
│   ├── CONTRIBUTING.md              comment contribuer
│   ├── PULL_REQUEST_TEMPLATE.md     gabarit des pull requests
│   ├── ISSUE_TEMPLATE/              gabarit pour proposer une variable
│   ├── construction_dictionnaire/   programmes qui fabriquent le dictionnaire
│   │   ├── build_dictionary.R
│   │   └── export_excel.R
│   └── workflows/
│       └── build-dictionnaire.yml   automatisation GitHub Actions
├── scripts/<thème>/*.R              scripts R qui créent les variables dérivées
├── dictionnaires/
│   ├── dictionnaire.csv / .json / .md / .xlsx   dictionnaire des variables dérivées
│   └── données_bruts/
│       ├── va_v10.xlsx              dictionnaire officiel des tables brutes (CADRISQ)
│       └── readme.md
├── bd_simulation/                   tables fictives (.RData) + readme.md
└── Projets/                         projets de recherche (à venir)
```

Thèmes de `scripts/` : `education`, `enquetes`, `sante-physique`, `services`, `sociodemographique`.

### Deux dictionnaires, deux rôles

| | Données brutes | Variables dérivées |
|---|---|---|
| Fichier | `dictionnaires/données_bruts/va_v10.xlsx` | `dictionnaires/dictionnaire.md` (+ `.csv`, `.json`, `.xlsx`) |
| Décrit | les tables telles que livrées au CADRISQ | les variables créées par nos scripts R |
| Exemple | `DUREGROS` (table `red_naiss`) | `REDNAIS_GESTA`, `COMB_GESTA` |
| Mise à jour | à chaque nouvelle version de va (v11, …) | automatique, à partir des scripts |

---

## 2. Notions de Git et GitHub utilisées

| Terme | Ce que c'est |
|---|---|
| **Dépôt** (repository) | Le dossier du projet, avec tout son historique. Le nôtre est **public** : n'importe qui peut le lire, ce qui permet de lire les fichiers directement depuis R. |
| **Commit** | Une sauvegarde datée d'un ensemble de modifications, avec un message qui explique le changement. |
| **Branche** | Une copie de travail parallèle. `main` est la version officielle. Les modifications se font sur une autre branche (par exemple `claude/idms-date-juillet`) pour ne pas toucher `main` directement. |
| **Push** | Envoyer ses commits locaux vers GitHub. |
| **Pull / fetch** | Récupérer la dernière version de GitHub. |
| **Pull request (PR)** | Une demande d'intégrer une branche dans `main`. On peut y relire les changements avant d'accepter. |
| **Fusion** (merge) | Accepter la PR : les changements entrent dans `main`. |
| **Conflit** | Deux branches ont modifié les mêmes lignes ; il faut choisir quoi garder avant de fusionner. |

**Le piège le plus fréquent :** une modification poussée sur une branche n'apparaît pas sur `main` tant que sa PR n'est pas fusionnée. Si on regarde `main` sur GitHub, on ne voit donc « rien de changé ». Pour voir le résultat avant la fusion, il faut choisir la branche dans le menu déroulant de GitHub ou ouvrir la PR.

**Façon de travailler retenue :** cloner le dépôt, modifier les fichiers, faire un commit, pousser sur une branche, ouvrir une PR, puis fusionner. On évite de copier-coller dans l'éditeur web de GitHub.

---

## 3. Le dictionnaire des variables dérivées : comment il se fabrique

### 3.1 Le tag `# @dict:` dans les scripts R

Chaque variable est documentée **dans le script qui la crée**, juste au-dessus du code :

```r
# @dict: NOM_VARIABLE | Description | Domaine de valeurs | Fichier(s) source | Variable(s) source
```

Exemple réel (`scripts/sociodemographique/defavorisation-idms.R`) :

```r
# @dict: IDMS_QUINTMAT_L | Quintile de défavorisation matérielle le plus fréquent durant le suivi | Quintile (1-5), voir codification IDMS | idms2006/2011/2016/2021_40255 (combinés) | QUINTMAT
```

Règles : un tag par variable, les 4 séparateurs `|` toujours présents (un champ peut rester vide). Le gabarit est dans `scripts/_template/script_template.R`.

Le **thème** est déduit du dossier : un script dans `scripts/services/` donne le thème `services`. Un sous-dossier donne un sous-thème.

### 3.2 Les programmes qui compilent

- `.github/construction_dictionnaire/build_dictionary.R` lit tous les scripts de `scripts/`, repère les lignes `# @dict:`, coupe chaque ligne aux `|`, et écrit `dictionnaire.csv`, `dictionnaire.json` et `dictionnaire.md` (avec une table des matières par thème). Les tags incomplets sont listés dans `dictionnaires/tags_incomplets.csv`.
- `.github/construction_dictionnaire/export_excel.R` lit le JSON et produit `dictionnaire.xlsx` (un onglet « Toutes les variables » et un onglet par thème).

Les trois versions (csv, json, md) viennent de la même source : elles restent donc synchronisées tant qu'on passe par les tags.

### 3.3 L'automatisation (GitHub Actions)

Le fichier `.github/workflows/build-dictionnaire.yml` dit à GitHub : « à chaque push sur `main` qui touche `scripts/**/*.R` ou `.github/construction_dictionnaire/**`, installe R, lance les deux programmes, et fais un commit des fichiers de `dictionnaires/` ». C'est pourquoi on voit des commits signés `github-actions` intitulés « Régénère le dictionnaire de données ».

Conséquence pratique : on n'édite pas `dictionnaire.md` à la main (il serait écrasé à la prochaine compilation). On modifie le tag dans le script.

> **Attention :** le workflow régénère aussi `dictionnaire.xlsx`. Si le fichier Excel doit rester mis à jour à la main, il faut retirer l'étape « Générer le classeur Excel » du workflow. Ce point n'est pas encore tranché.

### 3.4 Ajouter une nouvelle variable (procédure)

1. Créer ou modifier le script du bon thème dans `scripts/<thème>/`.
2. Ajouter un tag `# @dict:` complet au-dessus du code de chaque nouvelle variable.
3. Commit, push sur une branche, PR, fusion.
4. Après la fusion, GitHub Actions met à jour le dictionnaire tout seul.

---

## 4. Les bases de données simulées (`bd_simulation/`)

Tables **fictives** (1000 enfants) qui reprennent les noms de tables et de variables de `va_v10.xlsx`. Elles servent à écrire et tester des programmes sans accès aux vraies données. Le détail de chaque banque est dans `bd_simulation/readme.md`.

### 4.1 Format des fichiers

- Un fichier `.RData` par table, par exemple `me_sejours_40255.RData`. Chaque fichier contient un seul objet R qui porte le nom de la table.
- Les types imitent ce que donne `haven::read_sas()` : numérique → `double`, alphanumérique → `character` (vide = `""`, jamais `NA`), date → `Date`.
- Les colonnes portent des **attributs** (`label`, `format.sas`), comme après une lecture SAS. Quand on modifie une table par programme, il faut les conserver.
- L'identifiant commun à toutes les tables est `NOINDIV`.

### 4.2 Périodes de couverture

Selon la présentation « Fichier des variables communes » d'Enfants du Québec (9 avril 2026) :

| Banque | Couverture |
|---|---|
| RAMQ (FIPA, admissibilité, services, territoire CLSC au 1er avril) | 2006-01-01 au 2024-03-31 |
| MED-ÉCHO + SIRTQ (hospitalisations) | 2006-01-01 au 2024-03-31 |
| BDCU (urgences) | 2014-04-01 au 2024-03-31 |
| I-CLSC (services sociaux) | 2012-04-01 au 2024-03-31 |
| IDMS | adresse au **1er juillet** de chaque année |
| RED | vraies données : naissances jusqu'au 2022-12-31, décès jusqu'au 2021-12-31. Pour la simulation, on a décidé de faire comme si RED allait jusqu'au 2024-03-31. |
| EDU-PPS (éducation) | 2006 au 30-06-2024 (date à confirmer) |

### 4.3 Lire une table depuis GitHub, sans rien télécharger à la main

```r
load(url("https://raw.githubusercontent.com/Christophegauthierdavies/edq_d/main/bd_simulation/me_sejours_40255.RData"))
load(url("https://raw.githubusercontent.com/Christophegauthierdavies/edq_d/main/bd_simulation/ramq_fipa_40255.RData"))
```

- `load()` crée directement les objets `me_sejours_40255` et `ramq_fipa_40255` dans R.
- Pour une autre table, on change seulement le nom du fichier à la fin de l'adresse.
- **Pourquoi `raw.githubusercontent.com` ?** L'adresse `github.com/.../blob/...` renvoie la page web qui affiche le fichier (du HTML). `raw.githubusercontent.com` renvoie le fichier brut, ce dont `load()` a besoin. La forme `https://github.com/Christophegauthierdavies/edq_d/raw/main/bd_simulation/<fichier>.RData` marche aussi (GitHub redirige vers raw).
- Ça fonctionne parce que le dépôt est public.
- Ces adresses lisent la branche `main`.

### 4.4 Jumeler deux tables

```r
sejours_fipa <- merge(me_sejours_40255, ramq_fipa_40255, by = "NOINDIV", all.x = TRUE)
```

- `by = "NOINDIV"` : la clé de jumelage.
- `all.x = TRUE` : on garde toutes les lignes de la première table (tous les séjours), même si l'enfant n'est pas dans la seconde. Sans cette option, on ne garde que les lignes présentes dans les deux.
- `me_sejours_40255` (MED-ÉCHO) a **une ligne par séjour hospitalier**. Un enfant peut avoir plusieurs séjours : le résultat a 1387 lignes, pas 1000. (`va_v10.xlsx` indique « 1 ligne par individu » pour cette table, ce qui semble une erreur.)
- Tables liées à MED-ÉCHO : `me_diag` (diagnostics), `me_inter` (interventions), `me_serv` (services), `me_soins` (soins intensifs), `me_consul` (consultations).

---

## 5. Historique de ce qui a été fait

| Pull request | Contenu | État |
|---|---|---|
| [#1](https://github.com/Christophegauthierdavies/edq_d/pull/1) | Table des matières dans `dictionnaire.md` | Ouverte, **inutile** (déjà faite autrement sur `main`) et en conflit : à fermer |
| [#2](https://github.com/Christophegauthierdavies/edq_d/pull/2) | Projet « Age_TDAH et réussite académique » : plan d'analyse et présentation (`.qmd`) dans `projet/age-tdah-reussite-academique/` | Ouverte. Depuis, `main` a un dossier `Projets/` : le projet devrait probablement aller là |
| [#3](https://github.com/Christophegauthierdavies/edq_d/pull/3) | Renommage `bd_simulé/` → `bd_simulation/` (accent retiré) | **Fusionnée** |
| [#4](https://github.com/Christophegauthierdavies/edq_d/pull/4) | IDMS simulé au 1er juillet, couverture RED au 2024-03-31 | Ouverte, prête à fusionner |

### Détail de la correction IDMS (PR #4), côté programmation

Les tables IDMS simulées avaient leur date de référence (`DAT_REF`) au 1er avril ; la vraie date est le 1er juillet. Étapes :

1. **Changer la date** : `DAT_REF` = 1er juillet de `ANNEE`, en conservant la classe `Date` et les attributs (`label`, `format.sas`).
2. **Retirer les lignes devenues incohérentes** :
   - 1 ligne après le mois du décès (un enfant décédé en mai 2014 ne peut pas avoir d'adresse au 1er juillet 2014) ;
   - 52 lignes pendant une période de non-admissibilité à la RAMQ (`ramq_non_admis_40255`).
3. **Ajouter les lignes manquantes** : 199 enfants nés au Québec entre le 2 avril et le 1er juillet avaient déjà une adresse au 1er juillet de leur année de naissance. On a copié la ligne de l'année suivante (même adresse). Quand l'année de naissance relève d'un autre recensement (2008, 2013, 2018), les indices ont été pris chez un autre enfant du même code postal à 3 positions (`CP3`) dans la bonne table.
4. **Recalculer les variables dérivées** d'`edq_ofeli` (`IDMS_QUINTMAT_L/N`, `IDMS_QUINTSOC_L/N`, `IDMS_ZONE_L`). Avant, on a vérifié que notre recalcul reproduisait **exactement** les anciennes valeurs à partir des anciennes tables. Ça a fait ressortir deux règles implicites : un quintile 0 (code postal non apparié) est traité comme manquant, et ZONE est regroupée en 2 catégories (4 → 2, sinon 1) avant de prendre la valeur la plus fréquente.
5. **Valider** : toutes les dates au 1er juillet, aucune ligne avant la naissance ni après le décès, pas de doublon `NOINDIV` × `ANNEE`, attributs identiques aux originaux, fichiers lisibles en R et en Python.

Principe général : quand on modifie des données simulées, on vérifie d'abord qu'on sait reproduire l'existant, puis on applique le changement, puis on contrôle la cohérence entre les tables.

---

## 6. Points en suspens

- **PR #4** : à fusionner.
- **PR #1** : à fermer sans fusionner.
- **PR #2** : décider si le projet TDAH va dans `Projets/` plutôt que `projet/`.
- **Excel du dictionnaire** : le workflow régénère `dictionnaire.xlsx` automatiquement ; à retirer si le fichier doit rester manuel.
- **RED 2023 à mars 2024 dans la simulation** : ajout de naissances 2023 (nouveaux enfants dans toutes les tables) et éventuellement d'un décès. Trois choix restent à confirmer : naissances jusqu'au 2023-12-31 ou au 2024-03-31, passer à environ 1058 enfants, un décès ou aucun.
- **Aire ouverte** : aucun code dans le dépôt ; il faut la source et les codes à retenir.
- **Variables citées dans le plan TDAH mais absentes du dictionnaire** : `IDMS_QUINTMAT_4`, `IDMS_QUINTSOS_4` (le dictionnaire a `IDMS_QUINTMAT_N/L/R` et `IDMS_QUINTSOC_N/L/R`), `IND_PLAN_INTER` (à créer).

---

## 7. Aide-mémoire R

```r
# Lire une table simulée depuis GitHub
load(url("https://raw.githubusercontent.com/Christophegauthierdavies/edq_d/main/bd_simulation/ramq_fipa_40255.RData"))

# Aperçu
dim(ramq_fipa_40255)        # nombre de lignes et de colonnes
names(ramq_fipa_40255)      # noms des colonnes
head(ramq_fipa_40255)       # premières lignes
str(ramq_fipa_40255)        # types des colonnes
attributes(ramq_fipa_40255$NAIS_AAAAMMJJ_FIPA)   # label, format SAS

# Jumeler
x <- merge(table_a, table_b, by = "NOINDIV", all.x = TRUE)

# Compter les enfants distincts
length(unique(x$NOINDIV))
```
