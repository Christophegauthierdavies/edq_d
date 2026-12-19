# Bases de données simulées

Données fictives, générées par simulation pour 1000 participants.

Couverture 2012-04-01 au 2024-03-31

Types comme `haven::read_sas()` : Numérique → `double` ; Alphanumérique → `character`
  (valeur à blanc = `""`, jamais `NA`) ; Date → `Date` avec `attr(, "format.sas") = "YYMMDD10"`.

Codes tirés des domaines de valeurs de la RAMQ (I-CLSC), complétés par le cadre normatif I-CLSC du MSSS.

## edq_ofeli

Variables issues de la table des participants. Mêmes 1000 enfants que les tables I-CLSC.

Format comme si on fait un `read.csv()` sur les données csv : `data.frame` ; codes, âges, poids et indicateurs → `integer` ;
  texte et dates (AAAA-MM-JJ, AAAA-MM) → `character` ; `NA` → `NA`, champ texte vide → `""`.

Variables dérivées recalculées à partir des tables simulées, selon les algorithmes du dictionnaire : `FIPA_*` (`ramq_fipa_40255`), `RPAM_ADMISS` et `RPAM_ADMISS_PS` (`ramq_admis_ass_med_40255`), `RAMQ_TERT_RSS_L` et `RAMQ_TERT_RSS_R` (`ramq_tert_clsc_40255`, sans les 99), `IDMS_QUINTMAT_*`, `IDMS_QUINTSOC_*` et `IDMS_ZONE_L` (`idms20xx_40255`, quintiles à 0 traités comme manquants). Égalité de modes : plus petit code, sauf les quintiles (plus défavorisé). La RSS de résidence ne change pas dans la cohorte : `RAMQ_TERT_RSS_L` = `RAMQ_TERT_RSS_R`.

## BDCU

Épisodes de soins d'urgence (`bdcu_soin_durg_40255`), consultations (`bdcu_cnsul_durg_40255`) et occupations de civière (`bdcu_occu_civie_40255`). Mêmes 1000 enfants que les tables I-CLSC.

Couverture 2014-04-01 au 2024-03-31

Types comme `haven::read_sas()`, comme I-CLSC ; Date-heure (format SAS E8601DT.) → `POSIXct` UTC avec `attr(, "format.sas") = "E8601DT"`.

Codes tirés des domaines de valeurs de la RAMQ (BDCU). 

## MED-ÉCHO

Séjours hospitaliers (`me_sejours_40255`), diagnostics (`me_diag_40255`), soins intensifs (`me_soins_40255`), interventions (`me_inter_40255`), services (`me_serv_40255`) et consultations (`me_consul_40255`). Mêmes 1000 enfants que les tables I-CLSC.

Couverture 2006-01-01 au 2024-03-31

Types comme `haven::read_sas()`, comme I-CLSC.

Codes tirés des domaines de valeurs de la RAMQ (MED-ÉCHO), complétés par les fichiers de l'ISQ et le cadre normatif MED-ÉCHO.
Diagnostics : 173 codes CIM-10-CA fréquents chez l'enfant (Gill et al., JAMA Netw Open 2022), 32 causes externes et des codes CIM-9 pour les séjours terminés avant le 2006-04-01.
Interventions : 88 codes CCI fréquents chez l'enfant (CCADTC avant le 2006-04-01). `COD_INTER` garde le code CCI complet (jusqu'à 10 caractères), même si va_v10 le déclare `$7`.

Cohérent avec `edq_ofeli` (séjour de naissance, poids, gestation, lieu de naissance, décès à l'hôpital) et avec la BDCU (admissions et transferts au départ de l'urgence).

## IDMS

Indice de défavorisation matérielle et sociale (INSPQ) de l'aire de diffusion de l'adresse de l'enfant, une table par recensement : `idms2006_40255`, `idms2011_40255`, `idms2016_40255` et `idms2021_40255`. Une ligne par enfant et par année. Mêmes 1000 enfants que les tables I-CLSC.

Années : recensement le plus proche (2006 → 2006-2008, 2011 → 2009-2013, 2016 → 2014-2018, 2021 → 2019-2023). Date de référence (`DAT_REF`) : 1er juillet de chaque année (adresse valide à la RAMQ au 1er juillet, selon la présentation « Fichier des variables communes » d'Enfants du Québec du 9 avril 2026), alors que l'adresse de `ramq_tert_clsc_40255` est au 1er avril. Un enfant né au Québec avant le 2 juillet a une ligne dès son année de naissance ; aucune ligne après le mois du décès ni pendant une période de non-admissibilité (`ramq_non_admis_40255`). `CP3` identique à celui de `ramq_tert_clsc_40255` pour la même année (sauf adresse indéterminée « 999 » dans `ramq_tert_clsc_40255`).

Types comme `haven::read_sas()`, comme I-CLSC.

Valeurs selon va_v10 et le guide du programme d'assignation de l'indice de l'INSPQ : quintiles 1 à 5 (1 = plus favorisé), « quartiles » 1 à 3 (les deux quartiles centraux regroupés), centiles 1 à 100.
Aire de diffusion sans indice (dont les RSS 17 et 18) : indices `NA`. Code postal non apparié : indices à 0, `TRAITEMENT` vide.
`CP3` cohérent avec la RSS de résidence de l'enfant ; indices stables à une même adresse dans une même table.

## RAMQ

Fiche d'identification (`ramq_fipa_40255`), non-admissibilité (`ramq_non_admis_40255`), admissibilité au régime public d'assurance médicaments (`ramq_admis_ass_med_40255`), services pharmaceutiques (`ramq_smed_96plus_40255`), services médicaux, dentaires et optométriques rémunérés à l'acte (`ramq_smod_96plus_40255`), diagnostics des factures (`ramq_smod_diag_40255`) et territoire CLSC au 1er avril (`ramq_tert_clsc_40255`). Mêmes 1000 enfants que les tables I-CLSC.

Couverture 2006-01-01 au 2024-03-31

Types comme `haven::read_sas()`, comme I-CLSC ; les dates AAAA-MM sont des textes de 7 caractères.

Codes tirés des domaines de valeurs de la RAMQ, complétés par les listes de valeurs de l'ISQ.
Diagnostics : CIM-9 (`NO_SEQ_SYS_CLA` « 12 ») ; depuis le 2019-07-09, CIM-9 ou CIM-10 (« 14 »), la part de CIM-10 augmentant chaque année. 104 problèmes de santé fréquents chez l'enfant, chacun avec son code CIM-9 et son code CIM-10 des répertoires de la RAMQ.
Médicaments : 105 produits pédiatriques fréquents (255 DIN) ; dénomination commune, forme, teneur et classe AHFS cohérentes avec le DIN (Base de données sur les produits pharmaceutiques de Santé Canada).
Actes : 58 actes de médecins, de dentistes (moins de 10 ans) et d'optométristes, vérifiés dans les manuels de facturation de la RAMQ.

Cohérent avec la cohorte et `edq_ofeli` (naissance, sexe, mois du décès), la BDCU (acte facturé pour chaque épisode d'urgence pris en charge), MED-ÉCHO (examen du nouveau-né, visites, chirurgies et anesthésies pendant les séjours, territoire CLSC) et IDMS (code postal). Aucun service pendant une période de non-admissibilité ; ordonnances remplies seulement pendant une période au régime public.

## RED

Naissances vivantes (`red_naiss_2006_2023_40255`, 915 enfants), appariement FIPA-RED (`app_fipa_nais_2006_2023_40255`, 1000 enfants) et décès (`red_deces_2006_2023_40255`, 3 enfants). Mêmes 1000 enfants que les tables I-CLSC.

Couverture 2006-01-01 au 2024-03-31, naissances et décès (hypothèse de travail, comme les autres banques ; selon la présentation « Fichier des variables communes » du 9 avril 2026, les vraies données vont jusqu'au 2022-12-31 pour les naissances et au 2021-12-31 pour les décès). Dans la simulation, toutes les naissances ont lieu avant le 2023-01-01 et le dernier décès en 2021.

Types comme `haven::read_sas()`, comme I-CLSC ; les dates AAAA-MM sont des textes de 7 caractères. Les variables de `app_fipa_nais_2006_2023_40255` sont en minuscules, comme dans va_v10.

Codes tirés des listes de valeurs de l'ISQ (liens de va_v10).
Municipalités : liste restreinte de 111 municipalités (codes postaux à 3 positions des tables IDMS et villes avec un hôpital). Pays de naissance des parents : 69 pays fréquents, les provinces et territoires du Canada. Causes de décès : 19 causes fréquentes chez l'enfant (CIM-10 de l'OMS), avec leur chapitre et leur catégorie NCHS.
`red_deces_2006_2023_40255` n'a que 3 lignes (3 décès dans la cohorte) : la plupart des codes de ses variables n'apparaissent pas.
Valeur inconnue codée comme dans les vraies données : `POIDSENF` = 9999, `DUREGROS` = 99, `SCOLMERE` = 99 (jamais vide).
`LANGPERE` : français et anglais codé 03, comme dans les vraies données selon `scripts/sociodemographique/naissance-lieu-langue.R` (la liste de l'ISQ donne 50, gardé pour `LANGMERE` et `LANGMAIS`) ; l'inuktitut du père est codé 04.

Appariement : O (certain) ou O* (incertain, seulement pour une naissance multiple) pour les enfants de `red_naiss_2006_2023_40255` ; N pour les enfants non appariés, dont les 76 enfants nés hors Québec.

Cohérent avec `edq_ofeli` (âges, langues, lieux de naissance, poids, gestation, type de naissance), MED-ÉCHO (ville de l'hôpital du séjour de naissance ; cause, lieu, coroner et autopsie des décès à l'hôpital), la BDCU (décès à l'urgence) et IDMS (code postal de résidence de la mère). Sans séjour de naissance dans MED-ÉCHO : maison de naissance, domicile, ailleurs, lieu inconnu ou hors Québec (3 en Ontario, 1 aux États-Unis).

Dans `edq_ofeli`, `REDNAIS_*`, `REDDEC_DECES_AAAAMM` et `COMB_*` sont recalculées à partir de ces tables : lieux 924 → 1 (Québec), autres codes du Canada → 2, autres pays → 3 ; langues 01, 02, 50, 51, 52, 53 → 1 à 6, autres → 7 ; `ETMATMER` 02, 05, 06 → 2 (mariée), 01, 03, 04, 07 → 1 ; `REDNAIS_ORDNAIS` = 0 pour une naissance simple ; `REDNAIS_RANAIS` = 0 pour une naissance hors Québec ; codes « indéterminé » → NA.

## Enfants nés hors Québec

76 enfants (environ 7 %) sont nés hors Québec et sont arrivés plus tard (au moins 30 jours après la naissance ; âge médian à l'arrivée 2,9 ans, de 0,2 à 13,8 ans). Aucune table ne contient de date d'arrivée.

`ramq_fipa_40255` et `edq_ofeli` gardent la vraie date de naissance. Les autres tables n'ont aucune donnée avant l'arrivée : I-CLSC, BDCU, MED-ÉCHO, IDMS, services RAMQ, territoire CLSC et admissibilité au régime public d'assurance médicaments.

Dans `edq_ofeli` : `EDU_LNAISENF` et `ME_LNAISENF` valent 2 ou 3 quand elles sont remplies ; pas de données RED ni ELDEQ 2 ; `IDMS_QUINTMAT_N` et `IDMS_QUINTSOC_N` vides si l'enfant est arrivé après son premier anniversaire ; EQDEM, OPES et données scolaires seulement si l'enfant était au Québec à la collecte.

## EQDEM

Enquête québécoise sur le développement des enfants à la maternelle (ISQ), éditions 2017 (`d40255_eqdem_2017`, 53 enfants, 263 variables) et 2022 (`d40255_eqdem_2022`, 55 enfants, 754 variables, dont les 500 poids d'autoamorçage `pdsboot_fin1` à `pdsboot_fin500`). Une ligne par enfant : les enfants avec `IND_EQDEM17` ou `IND_EQDEM22` = 1 dans `edq_ofeli`.

Collecte : février à mai 2017 (maternelle 2016-2017) et février à mai 2022 (maternelle 2021-2022).

Types comme `haven::read_sas()` : toutes les variables → `double`, sauf `CO_LANG_COMPL` → `character` (2 caractères). Valeur SAS « .I » (inconnue) → `tagged_na("i")` (`haven::na_tag(x) == "i"`) ; valeur « . » (sans objet) → `NA`. Noms, ordre et libellés selon les listes de variables 2017 et 2022 (`noindiv` en minuscules, sans libellé).

Codes tirés du cahier technique de l'EQDEM 2017 de l'ISQ, appliqués aussi à 2022 (pas de dictionnaire 2022). `QE4I` change de sens : « Autres » en 2017, « Technicienne en éducation spécialisée » en 2022 (« Autres » devient `QE4J`).
Scores, catégories et vulnérabilité calculés selon le code SAS du cahier, avec les seuils de vulnérabilité de 2012 : environ 10 % d'enfants vulnérables par domaine. Un enfant par domaine a un score inconnu (« .I ») ; aucun enfant n'a les cinq domaines inconnus.
Commissions scolaires : codes de Données Québec, sans les commissions scolaires crie et Kativik (hors population visée) ; écoles privées sans commission scolaire ni rang IMSE (« . »).

Cohérent avec la cohorte et `edq_ofeli` (sexe, âge à la date du questionnaire, RSS de résidence, lieu de naissance), le RED (langue parlée à la maison → langue maternelle), IDMS (quintiles, quartiles et zone de l'année de l'enquête : `idms2016_40255` pour 2017, `idms2021_40255` pour 2022 ; quintile à 0 ou manquant → « .I ») et `ramq_tert_clsc_40255` (CLSC, RLS et RTS en 2017). Aucun enfant des RSS 17 et 18 (hors population visée).

À confirmer : `EHDAA` (1 = Oui, 2 = Non) et `flag_EHDAA` (0 = Non, 1 = Oui), absents du cahier ; format de `CO_CLSC`, `CO_RLS`, `CO_RTS` et `CO_MRC` ; indice IDMS 2016 pour 2017 (le cahier cite l'édition 2011) ; poids d'autoamorçage simulés par école (multiplicité de Poisson).
