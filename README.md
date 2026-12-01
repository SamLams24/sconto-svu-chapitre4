# SCONTO-SVU : chapitre 4, formalisation ontologique

Dépôt de relecture du chapitre 4 d'un mémoire de thèse en préparation. Version du 1er décembre 2026.

## Pour commencer

| Contenu | Lien |
|---|---|
| Chapitre compilé (82 pages, pages 125 à 206 du mémoire) | [pdf/Chapitre4_SCONTO-SVU.pdf](pdf/Chapitre4_SCONTO-SVU.pdf) |
| Index des 40 figures et 20 tableaux | [FIGURES_ET_TABLEAUX.md](FIGURES_ET_TABLEAUX.md) |
| Dernière passe : changements, preuves, points à valider | [rapports/RAPPORT_CONSOLIDATION_FINALE_CHAPITRE_4.md](rapports/RAPPORT_CONSOLIDATION_FINALE_CHAPITRE_4.md) |
| Révision éditoriale précédente | [rapports/RAPPORT_REVISION_CIBLEE_CHAPITRE_4.md](rapports/RAPPORT_REVISION_CIBLEE_CHAPITRE_4.md) |

## Organisation

```text
pdf/                                    chapitre 4 compilé
sources/Manuscrit_these/_chapitres/ontologie/
    4_ontologie.tex                     fichier maître du chapitre
    4a_cadre.tex                        4.1 à 4.5 : objectifs, principes, organisation, conventions
    4b_core.tex                         4.6 et 4.7 : noyau, règles de calcul, exemple
    4c_extensions.tex                   4.8 : AHP, Forecast/MTS, DDMRP, ISA-95
    4d_statut_limites_synthese.tex      4.9 : synthèse
    ontologie_preamble.tex              paquets et commandes propres au chapitre
    gen/                                tableaux et appels de figures
    figures/organisation/               figure 4.1 (PNG et SVG)
    figures/ext/                        vues externes
    figures/views/                      vues internes
    figures/views_sources/              sources SVG et Draw.io des vues corrigées
sources/references_chapitre4.bib        références citées dans le chapitre
rapports/                               rapports de révision
```

## Ce qu'il faut savoir pour relire

- Le PDF est extrait du mémoire compilé : les renvois vers les autres chapitres et les annexes y portent leur numéro, mais ces parties ne figurent pas dans ce dépôt.
- Les sources LaTeX ne se compilent pas seules : elles dépendent de la classe et du préambule du mémoire.
- Le rapport le plus récent prime lorsqu'il contredit le précédent.
- Les fichiers de l'ontologie (OWL/Turtle) ne sont pas inclus.

## Points ouverts

La liste complète est dans la section 8 du rapport de consolidation : désignation visée dans l'ancien tableau 4.21, édition de la norme ISA-95, liens directs de DDMRP dans la figure 4.1, libellés des vues externes et tableau de l'annexe B.

## Droits

Travail non publié. Tous droits réservés. Mise en ligne à des fins de relecture ; aucune réutilisation sans l'autorisation de l'auteur.
