# Rapport de consolidation finale du chapitre 4

Mémoire intégré : `MEMOIRE_SCONTO_SVU_VERSION_INTEGREE/`. PDF mis à jour : `MEMOIRE_SCONTO_SVU_VERSION_INTEGREE_TRAVAIL.pdf`. Sauvegarde de l'état précédent (fichiers modifiés, PDF, journal) : `MEMOIRE_SCONTO_SVU_VERSION_INTEGREE/_sauvegarde_avant_consolidation_ch4_2026-12-01/`. Aucun fichier OWL ou TTL, ni le chapitre 1, ni les chapitres expérimentaux n'ont été modifiés. Le paquet Overleaf n'a pas été préparé.

## 1. Chapitre 5 : renvois obsolètes

Recherche de `sec:statut-limites` et `sec:ecarts-sources` dans tout le projet : seuls `5a_agent.tex` (lignes 4 et 19) les utilisait ; les labels étaient définis dans `4d_statut_limites_synthese.tex`.

| Emplacement | Passage supprimé |
|---|---|
| `5a_agent.tex`, l. 4 | « Le niveau d'implémentation de l'extension dans le modèle AnyLogic est examiné à la section~\ref{sec:statut-limites}, et l'écart entre les types d'agents de la présentation conceptuelle et ceux du fichier OWL est consigné à la section~\ref{sec:ecarts-sources}. » |
| `5a_agent.tex`, l. 19 | « (section~\ref{sec:ecarts-sources}) » ; la phrase sur l'absence de `ProductAgent` et `OrderAgent` est conservée |

Les deux labels, devenus sans usage, sont supprimés de `4d_statut_limites_synthese.tex`. Aucun autre contenu du chapitre 5 n'est modifié.

## 2. Tableaux

### 2.1 Ancien tableau 4.21 (actuel 4.11, associations AHP) : **point à confirmer**

**Aucune ligne de ce tableau n'a été corrigée.** Ses désignations de module concordent avec les vues du Core. La seule correction de désignation effectuée porte sur le tableau des associations ISA-95 (ancien 4.37, actuel 4.19), trois lignes, plus quatre lignes équivalentes de l'annexe A.

| Ligne (`gen/t_rel_ISA95.tex`) | Classe | Ancienne valeur | Nouvelle valeur |
|---|---|---|---|
| 17 : Package B, `supportsISA95Level` (source) | `InformationSystem` | Core · Module E | Core · Module C |
| 20 : Package C, `supportsISA95Role` (source) | `InformationSystem` | Core · Module E | Core · Module C |
| 23 : Package E, `alignsInformationSystem` (cible) | `InformationSystem` | Core · Module E | Core · Module C |

Justification : `InformationSystem` est une classe interne du module C (sous-classe d'`ObservableEntity`). Le module E la réutilise comme classe externe, « InformationSystem (Module C) », pour définir `MES`, `ERP`, `WMS` et `APS`, qui, elles, appartiennent au module E.

La correspondance avec la demande initiale (« désignation M vers C » du tableau 4.21) **n'est pas établie** : le point reste ouvert tant que la classe visée n'est pas confirmée.

### 2.2 Ancien tableau 4.19 (actuel 4.10, restrictions AHP)

Rendu du tableau :

| Classe source | Type | Propriété | Classe ou type cible |
|---|---|---|---|
| `AHPComparisonMatrix` | ∃ | `hasPairwiseComparison` | `AHPPairwiseComparison` |
| `AHPConsistencyCheck` | ∃ | `hasConsistencyRatio` | `decimal` (type de données) |
| `AHPDecisionProblem` | ∃ | `hasAlternative` | `AHPAlternative` |
| `AHPDecisionProblem` | ∃ | `hasCriterion` | `AHPCriterion` |
| `AHPDecisionProblem` | ∃ | `hasDecisionGoal` | `AHPDecisionGoal` |
| `AHPDecisionResult` | ∃ | `decisionMadeByAgent` | `agent:HolonAgent` |
| `AHPDecisionResult` | ∃ | `selectsAlternative` | `AHPAlternative` |

Vérifications :
- le tableau ne comporte **pas de colonne « Fiche »** ; ses colonnes sont « Classe source », « Type », « Propriété » et « Classe ou type cible ». La légende d'avant révision se terminait par « déclarées dans le fichier » : il est possible que « fiche » désignait cette mention, déjà retirée (hypothèse à confirmer) ;
- les sept lignes (classe source, nature, propriété, cible) sont identiques aux sept restrictions de l'extension AHP 1.0.1 ; aucune n'est modifiée ;
- label `tab:axioms-ahp`, défini une fois et appelé dans le paragraphe « Contraintes et dépendances » ; le tableau voisin `tab:rel-ahp` est également appelé.

Code LaTeX actuel :

```latex
% 4c_extensions.tex
\tabcap{Extension AHP : restrictions OWL}{tab:axioms-ahp}
\input{_chapitres/ontologie/gen/t_axioms_AHP}

% gen/t_axioms_AHP.tex
{\footnotesize
\setlength{\tabcolsep}{3pt}\renewcommand{\arraystretch}{1.12}
\begin{longtable}{>{\raggedright\arraybackslash}p{0.3\linewidth}>{\raggedright\arraybackslash}p{0.1\linewidth}>{\raggedright\arraybackslash}p{0.3\linewidth}>{\raggedright\arraybackslash}p{0.25\linewidth}}
\toprule
\textbf{Classe source} & \textbf{Type} & \textbf{Propriété} & \textbf{Classe ou type cible} \\
\midrule
\endfirsthead
\toprule
\textbf{Classe source} & \textbf{Type} & \textbf{Propriété} & \textbf{Classe ou type cible} \\
\midrule
\endhead
\bottomrule
\endlastfoot
\texttt{AHPComparison\allowbreak{}Matrix} & $\exists$ & \texttt{has\allowbreak{}Pairwise\allowbreak{}Comparison} & \texttt{AHPPairwise\allowbreak{}Comparison} \\
\texttt{AHPConsistency\allowbreak{}Check} & $\exists$ & \texttt{has\allowbreak{}Consistency\allowbreak{}Ratio} & \texttt{decimal} \\
\texttt{AHPDecision\allowbreak{}Problem} & $\exists$ & \texttt{has\allowbreak{}Alternative} & \texttt{AHPAlternative} \\
\texttt{AHPDecision\allowbreak{}Problem} & $\exists$ & \texttt{has\allowbreak{}Criterion} & \texttt{AHPCriterion} \\
\texttt{AHPDecision\allowbreak{}Problem} & $\exists$ & \texttt{has\allowbreak{}Decision\allowbreak{}Goal} & \texttt{AHPDecision\allowbreak{}Goal} \\
\texttt{AHPDecision\allowbreak{}Result} & $\exists$ & \texttt{decision\allowbreak{}Made\allowbreak{}By\allowbreak{}Agent} & \texttt{agent:\allowbreak{}Holon\allowbreak{}Agent} \\
\texttt{AHPDecision\allowbreak{}Result} & $\exists$ & \texttt{selects\allowbreak{}Alternative} & \texttt{AHPAlternative} \\
\end{longtable}
}
```

## 3. Figure 4.1

Ajout de deux liens `uses` (verts, flèche partant du composant utilisateur) :

| Lien | Preuve |
|---|---|
| AHP vers AER | AHP 1.0.1 importe AER ; six associations d'AHP vers des classes AER dans les vues |
| AHP vers Agent | AHP 1.0.1 importe Agent ; sept associations vers des classes Agent |

La disposition est revue pour qu'aucune flèche ne traverse un libellé : AHP passe sous AER. Les trois conventions sont conservées (`owl:imports` en bleu, `extends` en rouge, `uses` en vert). La phrase de 4.4.3 est complétée en conséquence (« Forecast/MTS et AHP utilisent Agent et AER »). La note en commentaire « citer cette source [Gruat La Forme-Chretien, 2007] » est supprimée ; la figure ayant été redessinée pour ce chapitre à partir de la version antérieure du mémoire, aucune publication source n'a été identifiée et aucune citation n'est ajoutée **[à confirmer par l'auteur si la figure d'origine était adaptée d'une publication]**. Source éditable : `figures/organisation/organisation_sconto_svu.svg`.

**Point à valider** : DDMRP possède aussi des associations directes vers Agent (trois) et AER (une). Elles ne sont pas tracées ; la figure ne montre que DDMRP vers Forecast/MTS, qui utilise Agent et AER.

## 4. Vues internes

Sources d'origine non modifiées. Versions corrigées (SVG et Draw.io) dans `_chapitres/ontologie/figures/views_sources/`, PNG du mémoire réexportés aux mêmes dimensions avec la même police (DejaVu Sans). Un réexport d'essai des originaux a donné un rendu visuellement identique.

| Vue | Figure | Correction |
|---|---|---|
| Core, module C (1.3) | 4.13 | Suppression de la généralisation `WorkInProcess` vers `MaterialEntity` et de la classe externe `WorkInProcess`, qui ne servait qu'à ce lien |
| Core, module H (1.8) | 4.18 | Suppression de la même généralisation et de la classe externe `MaterialEntity` ; `WorkInProcess` reste sous `FlowIndicator` |
| ISA-95, package B (7.2) | 4.37 | `InformationSystem` : « Core · Module C » |
| ISA-95, package C (7.3) | 4.38 | idem |
| ISA-95, package E (7.5) | 4.39 | idem |
| ISA-95, package I (7.7) | annexe A | idem |

Justification : l'extension Core 4.3.1 déclare `FlowIndicator` comme seul parent de `WorkInProcess`. Le fichier Draw.io portait ce second lien sous l'identifiant `rel_fix_WorkInProcess_MaterialEntity`, signe d'un ajout ultérieur.

Le package H d'ISA-95 n'est pas modifié : ses mentions « Core · Module E » désignent `ERP`, `MES`, `APS` et `WMS`, correctement rattachées au module E. La vue du module E affichait déjà `InformationSystem` comme classe externe du module C.

Répercussions vérifiées :

| Élément | Avant | Après |
|---|---|---|
| Annexe A, tableaux de généralisations des modules C et H | ligne `WorkInProcess`, `MaterialEntity` | lignes retirées |
| Annexe A, tableaux ISA-95 (4 lignes) | `InformationSystem`, Module E | Module C |
| Tableau 4.4, généralisations (colonne G) | module C : 32 ; module H : 38 | 31 ; 37 |
| Tableau 4.5, ligne H, colonne C | 6 | 4 |
| Figure des ensembles du Core et texte du 4.6.1 | 26 liens | 24 liens |

Aucune relation de l'ontologie n'est modifiée.

## 5. Références bibliographiques

Aucune des trois références n'existait dans `these.bib`. Elles sont ajoutées avec les données que vous avez fournies :

| Clé | Citée en | Emplacement |
|---|---|---|
| `saaty1980analytic` | 4.8.1.4 | première présentation de l'échelle de Saaty |
| `ptak2016ddmrp` | 4.4.2 et 4.8.3.1 | définitions du DDMRP |
| `glimm2014hermit` | 4.2.1 | raisonnement avec HermiT |

Les citations `\cite{vegetti_sconto_2021}` et `\cite{w3c_owl2_structure_2012}` du chapitre produisaient un appel dans le fil de la phrase (« SCONTO Vegetti et al. (2021) ») ; elles passent en `\citep`.

### ISA-95 : édition à confirmer, **aucune entrée créée**

| Élément du projet | Ce qu'il indique |
|---|---|
| Ontologie ISA-95 1.0.1 (annotations) | « hiérarchie industrielle inspirée d'ISA-95 », sans édition ni source |
| Chapitre 5 du mémoire | « ISA-95/IEC 62264 », sans année |
| Documentation technique du modèle (`documentation/references.tex`) et son rapport d'annexes | ANSI/ISA-95.00.01-2025 / IEC 62264-1, « références reprises telles que fournies, sans recherche de nouvelles sources » |

La mention de 2025 figure dans une documentation du modèle, non dans l'ontologie : elle ne prouve pas l'édition utilisée pour la modélisation. Merci de confirmer l'édition.

## 6. Ajustements du texte

- **Versions** : conservées. Chaque composant déclare un `owl:versionIRI` et un `owl:versionInfo` ; ce sont des identifiants formels utiles à la reproductibilité.
- **228 contrôles** : retirés.
- **HermiT** : résultat conservé, documenté par `VALIDATION/HERMIT_RESULTAT.json` de la livraison des ontologies (HermiT via Owlready2, assemblage `ASSEMBLAGE_TEST.rdf`, imports réseau désactivés : cohérent, 614 classes nommées chargées, aucune insatisfiable). L'union des classes des sept composants et de SCOPRO, SCOME et SCOBE donne bien 614. Le raisonneur n'a pas été relancé dans cette passe. Le texte distingue désormais la cohérence de l'ontologie (existence d'un modèle) et la satisfiabilité des classes nommées.
- **DDMRP** : `...ForItem` remplacé par `demandForItem` (profil de demande), `qualifiedDemandForItem`, `aduForItem`, `netFlowForItem`, `openSupplyForItem`, `recommendationForItem` et `penetrationForItem`, toutes de portée `DDMRPBufferedItem`. L'ancienne phrase attribuait la propriété à « la demande » ; le domaine déclaré est le profil de demande.

## 7. Contrôles

Compilation locale pdfLaTeX et BibTeX (MiKTeX) : 554 pages. Non testé sur Overleaf.

| Contrôle | Avant | Après |
|---|---|---|
| Erreurs LaTeX | 3 | 3 (figures absentes du chapitre 7) |
| Renvois indéfinis | 3 | 3, hors chapitre 4 |
| Citations indéfinies | 5 | 5, hors chapitre 4 |
| Étiquettes dupliquées | 1 | 1, hors chapitre 4 |
| Tableaux du chapitre 4 | 20, contigus | 20, contigus |
| Figures du chapitre 4 | 40, contiguës | 40, contiguës |
| `Overfull \hbox` du chapitre 4 | 22, dont 5 de plus de 15 pt | 23, dont 6, tous de 48 pt et issus du même tableau large (effectifs des composants) |

Les six nouvelles clés et références du chapitre sont résolues dans la bibliographie. Étiquettes du chapitre 4 : 94, dont 62 appelées ; les 32 autres (titres de sections et quelques tableaux et figures) sont sans renvoi, ce qui ne produit aucun défaut ; elles sont conservées.

Contrôle visuel : figures 4.1, 4.13, 4.18 et ISA-95 (module E), tableaux 4.5, 4.10, 4.11, paragraphe DDMRP, regardés sur les pages compilées ; les vues réexportées ont aussi été regardées en pleine résolution (C, H, ISA-95 E).

## 8. Points restant à valider ou à traiter

1. Tableau 4.21 : confirmer la classe visée par « M vers C » (section 2.1).
2. Édition ISA-95 (section 5).
3. Liens directs de DDMRP vers Agent et AER dans la figure 4.1.
4. Les sept vues externes (figures 4.3 à 4.9) affichent des séquences `\n` littérales dans leurs libellés ; constaté sur la vue ISA-95. Hors de cette mission, à corriger dans leurs sources.
5. Annexe B (document des vues externes reproduit tel quel) : son tableau du Core reprend encore la généralisation liée à `WorkInProcess`, du module H vers le module C. Le PDF source est à régénérer.
6. Les originaux Draw.io des vues portent toujours les deux anciennes désignations ; seules les copies du dossier `views_sources/` sont corrigées.
