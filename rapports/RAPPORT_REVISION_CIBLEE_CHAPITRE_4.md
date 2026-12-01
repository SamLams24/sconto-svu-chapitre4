# Rapport de révision ciblée du chapitre 4

Mémoire intégré : `MEMOIRE_SCONTO_SVU_VERSION_INTEGREE/`. PDF mis à jour : `MEMOIRE_SCONTO_SVU_VERSION_INTEGREE_TRAVAIL.pdf`. Sauvegarde des fichiers modifiés, du PDF et du journal d'avant révision : `MEMOIRE_SCONTO_SVU_VERSION_INTEGREE/_sauvegarde_avant_revision_ch4_2026-12-01/`. Aucun fichier OWL ou TTL, `main.tex`, chapitre 1, chapitre multi-agents ou chapitre expérimental n'a été modifié ; aucune opération Git.

Vos corrections de `redaction_memoire.txt` ont servi de base : périmètre sans « livraison », sept sous-ontologies dont DDMRP, mention des 228 contrôles de validation, légendes et conventions sans référence à la livraison, suppression de la section de statut.

## 1. Décisions à prendre (points non réglés)

| N° | Point | État | Proposition |
|---|---|---|---|
| 1 | Le chapitre 5 (`5a_agent.tex`, l. 4 et l. 19) renvoie encore au « niveau d'implémentation » et à « l'écart » entre types d'agents | Ce chapitre était exclu. Les deux étiquettes sont conservées sur la synthèse (section 4.9) pour éviter un renvoi cassé, mais les deux phrases annoncent un contenu qui n'existe plus | Supprimer la phrase « Le niveau d'implémentation de l'extension [...] à la section~\ref{sec:ecarts-sources}. » (l. 4) et, l. 19, « (section~\ref{sec:ecarts-sources}) ». Les deux étiquettes pourront ensuite être retirées. Les sections Agent et AER du chapitre 5 gardent d'ailleurs le même vocabulaire (« telle que livrée », « le fichier OWL ») : elles peuvent faire l'objet d'une passe identique |
| 2 | « Désignation M vers C » (ancien tableau 4.21, associations AHP) | Les 28 désignations de module de ce tableau sont conformes aux vues. Une erreur de ce type a été trouvée et corrigée dans le tableau ISA-95 (`InformationSystem` : module E remplacé par module C). Les en-têtes Ms et Mc sont désormais expliqués dans les légendes | Confirmer que c'était bien l'erreur visée, sinon indiquer la ligne |
| 3 | « Fiche et classe cible » (ancien tableau 4.19, restrictions AHP) | Les 7 restrictions sont identiques à celles de l'ontologie. En-têtes précisés (« Classe source », « Classe ou type cible », `decimal` étant un type) et préfixe `agent:` ajouté à `HolonAgent` | Préciser si une autre correction était attendue |
| 4 | Mentions de « logs » et « warnings » (4.7.2) | Aucune mention de ce type dans le texte du chapitre. Les légendes ont été placées au-dessus des tableaux, annoncés avant leur apparition | Préciser le passage si autre chose était visé |
| 5 | Références manquantes | Les marqueurs « réf. à ajouter » sont retirés. `these.bib` ne contient aucune entrée pour la méthode AHP (Saaty), DDMRP, ISA-95 (IEC 62264) ni HermiT ; aucune n'a été inventée | Fournir ces quatre références |
| 6 | Représentations qui contredisent le texte ou l'ontologie | Les vues des modules C et H affichent `WorkInProcess` aussi sous `MaterialEntity` (l'ontologie ne déclare que `FlowIndicator`). La vue ISA-95 et l'annexe A placent `InformationSystem` au module E. Diagrammes et annexes non modifiés | Corriger les vues sources si vous le souhaitez |
| 7 | Exemple 4.7.3 | « Entreprise AXY_SA » est conservé tel quel | Vérifier le nom (le mémoire parle ailleurs de XYZ SA) |
| 8 | Annexes A à C | Leurs introductions gardent un vocabulaire documentaire (« document de référence », « contrôlés contre les fichiers OWL ») ; hors périmètre | Les réviser dans une passe dédiée |

## 2. Figure 4.1 mise à jour

L'ancienne image `fig.4.1.png` (sans DDMRP) est remplacée par une figure redessinée dans le même style (paquets à onglet, mêmes couleurs, liens `owl:imports`, `extends`, `uses`, légende) : `_chapitres/ontologie/figures/organisation/organisation_sconto_svu.png`, source éditable `.svg` dans le même dossier. L'image d'origine est conservée, non modifiée.

Ajouts : DDMRP (étend le noyau, utilise Forecast/MTS) ; « Forecast » nommé « Forecast/MTS » ; onglet « Core ontology » écrit en entier. Comme sur l'original, les utilisations d'Agent et d'AER par AHP ne sont pas dessinées, ni l'accès de DDMRP à AER et Agent par Forecast/MTS ; la hiérarchie des importations (figure 4.2) les porte. Je peux ajouter ces liens.

## 3. Sections corrigées

| Section | Intervention |
|---|---|
| 4.1 | Phrases redondantes retirées ou fondues ; annonce du plan alignée sur la nouvelle structure |
| 4.2 | Conclusion répétant les quatre objectifs supprimée |
| 4.2.1 (« Périmètre de la formalisation ») | Plus de livraison, de rapport de validation ni de documents de référence |
| 4.3 | Conclusion répétant les sept principes supprimée |
| 4.4 à 4.4.3 | Sept sous-ontologies ; paragraphe DDMRP ajouté ; commentaires sur la portée du diagramme retirés |
| 4.4.4 | « Trois constats se dégagent » remplacé par une présentation directe des importations |
| 4.4.5, 4.4.6 | Vues externes et articulation décrites sans référence aux fichiers ni commentaire sur les dénombrements |
| 4.4.7 | Réécrite sans jugement sur la valeur de preuve du diagramme |
| 4.5 (« Conventions de représentation des vues ») | Grille Formalisé / Illustré / Implémenté et son tableau supprimés ; conventions graphiques conservées |
| 4.6.1 | « Un point de terminologie est à signaler » remplacé ; légendes des tableaux et de la figure des dépendances reformulées |
| 4.6.9 (module H) | Commentaire sur l'écart entre vue et fichier supprimé |
| 4.6.10 (module I) | Dernière phrase reformulée |
| 4.6.12 (modules K et L) | Remarques sur le contenu des vues retirées |
| 4.6.13 (« Notation floue des scores et propriétés de données ») | Présentation positive de la classe et des quatre propriétés, d'après l'ontologie |
| 4.7 à 4.7.3 | Tableaux annoncés, légendes au-dessus, formules « garantit ainsi » et conclusions répétitives retirées ; « sM1.3 (Produce and Test) » sans tiret long |
| 4.8 | Introduction réécrite, marqueurs de références retirés |
| 4.8.1, 4.8.2, 4.8.4 | « Le fichier compte / impose » remplacé par la description de l'extension |
| 4.8.3 (DDMRP) | Décrite comme composante de l'ontologie ; commentaires sur le modèle exécutable supprimés |
| 4.8.4.4 | Alignement indicatif formulé sans référence aux commentaires du fichier |
| Synthèse (4.9) | Formulations défensives retirées ; tableau annoncé et légendé au-dessus |

Les noms SCONTO-SVU et SCOR-VSM sont écrits avec un trait d'union simple dans tout le chapitre (les autres chapitres gardent leur graphie).

## 4. Contenus supprimés de l'ancienne section 4.9

Supprimés : 4.9.1 (tableau d'implémentation par composant), 4.9.2 (correspondance DDMRP et modèle exécutable), 4.9.3 (tableau des écarts entre sources : analyse éditoriale, sans conclusion scientifique propre), 4.9.4 (conséquences pour la lecture), 4.9.5 (limites). Aucune description ontologique n'y figurait de façon exclusive : importations (4.4.4), `FuzzyPerformanceGradeSet` (4.6.13), restrictions ISA-95 (4.8.4.4) et objets d'activité des agents (chapitre 5) sont décrits ailleurs. Aucun contenu n'a donc été déplacé. La synthèse finale est conservée et devient la section 4.9.

## 5. Tableaux

La numérotation sautait un numéro sur deux (4.1, 4.3, 4.5...) ; elle est maintenant continue.

| Ancien | 4.1 | 4.3 | 4.5 | 4.9 | 4.11 | 4.13 | 4.14 | 4.16 | 4.17 | 4.19 | 4.21 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Nouveau | 4.1 | 4.2 | 4.3 | 4.4 | 4.5 | 4.6 | 4.7 | 4.8 | 4.9 | 4.10 | 4.11 |

| Ancien | 4.23 | 4.25 | 4.27 | 4.29 | 4.31 | 4.33 | 4.35 | 4.37 | 4.46 |
|---|---|---|---|---|---|---|---|---|---|
| Nouveau | 4.12 | 4.13 | 4.14 | 4.15 | 4.16 | 4.17 | 4.18 | 4.19 | 4.20 |

Supprimés : anciens 4.7, 4.39, 4.41 et 4.43. Données des tableaux inchangées, sauf les corrections du point 2 et 3 de la section 1. Ancien 4.13 : légende au-dessus, noms de règles qui débordaient désormais coupés dans leur colonne. Tableau des liens entre modules maintenu sur une page.

## 6. Figures repositionnées

Chaque vue des modules A à J suit immédiatement le paragraphe qui la décrit ; les vues K et L suivent leur section commune. Aucune figure perdue ni dupliquée (40 figures, numérotées de 4.1 à 4.40). Les vues en pleine page paysage laissent des pages de texte courtes : c'est la contrepartie de ce placement. Légendes harmonisées : « Stockage, en-cours et flux matière », « Individus d'AggregationFunction », « Individus d'AggregationRule ».

## 7. Références et renvois

- Bibliographie : les trois clés du chapitre (`vegetti_sconto_2021`, `w3c_owl2_structure_2012`, `ascm_scor_ds`) existent et sont résolues. Aucune entrée ajoutée.
- `\refmanquante` : aucune occurrence ; la commande est retirée du préambule du chapitre.
- Renvois : ceux vers les sections supprimées sont retirés (chapitre 4 et annexe C) ; voir le point 1 pour le chapitre 5.

## 8. Contrôles de compilation et de rendu

Compilation pdfLaTeX et BibTeX par `COMPILER_LE_MEMOIRE.sh` (environnement local MiKTeX ; non testé sur Overleaf). PDF final : 554 pages (556 avant).

| Contrôle | Avant | Après | Remarque |
|---|---|---|---|
| Erreurs LaTeX | 3 | 3 | les trois figures absentes du chapitre 7 |
| Renvois indéfinis | 3 | 3 | `attribut`, `hierarchie des processus SCOR`, `tab:acteurs_logistique` : hors chapitre 4 |
| Citations indéfinies | 5 | 5 | `law`, `melo`, `pedron2025collaboration`, `sen`, `ver` : hors chapitre 4 |
| Étiquettes dupliquées | 1 | 1 | `fig:flux descendant` (chapitre 3) |
| Figures introuvables | 3 | 3 | `figures_sconto_revision/figure_5_2` à `5_4` (chapitre 7) |
| `Overfull \hbox` (mémoire) | 386 | 357 | |
| `Overfull \hbox` (chapitre 4) | 50, dont 20 de plus de 15 pt | 22, dont 5 | les 5 restants (48 pt) existaient déjà : ils proviennent d'un tableau généré à colonnes larges |

Le chapitre 4 n'introduit aucune erreur, aucun renvoi ni citation indéfinis, aucune étiquette dupliquée. Tous ses tableaux ont un titre ; tableaux (4.1 à 4.20) et figures (4.1 à 4.40) sont numérotés sans saut. Deux avertissements « Column C is already defined » subsistent (définitions de colonne déjà présentes avant la révision).

Contrôle visuel : pages des sections 4.2 à 4.7, des tableaux AHP, DDMRP et ISA-95, de la synthèse, de la figure 4.1 et des vues des modules A et B, regardées en vignettes, avec agrandissement des pages où un défaut apparaissait. Les autres vues des modules ont été contrôlées par la liste des figures (ordre et pagination), non page par page.

## 9. Fichiers réellement modifiés

Dans `Manuscrit_these/_chapitres/ontologie/` : `4_ontologie.tex`, `4a_cadre.tex`, `4b_core.tex`, `4c_extensions.tex`, `4d_statut_limites_synthese.tex` (réduit à la synthèse, nom conservé), `annexes.tex` (un renvoi), `ontologie_preamble.tex`, `gen/t_xmatrix.tex`, `gen/t_axioms_AHP.tex`, `gen/t_axioms_Forecast.tex`, `gen/t_axioms_ISA95.tex`, `gen/t_rel_ISA95.tex`, `gen/fig_1_4.tex`, `gen/fig_1_11.tex`, `gen/fig_1_12.tex`.

Créés : `figures/organisation/organisation_sconto_svu.png` et `.svg`.

## 10. Conséquence pour Overleaf

Le paquet `PATCH_OVERLEAF_SCONTO_SVU/` et son archive ont été construits **avant** cette révision : ils ne doivent pas être appliqués en l'état. Ils sont à régénérer.
