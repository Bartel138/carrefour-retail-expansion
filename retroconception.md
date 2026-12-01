Rétro-conception — Projet Carrefour
Expansion retail & formats de magasins (Microsoft Fabric)
1) Contexte du projet
Carrefour veut améliorer son expansion en implantant des magasins adaptés aux territoires. Aujourd'hui, la question n'est pas "où existe-t-il un magasin" mais "où faut-il implanter, quel format, et est-ce rentable". Le projet change d'échelle par rapport au projet Citiz : on travaille à l'échelle des communes et bassins de vie, pas en carroyage 200 m. Il intègre la concurrence locale et prédit le format le plus rentable selon la démographie.

2) Objectifs du projet
Objectif 1 — Cartographier Carrefour et ses concurrents sur une carte France, à l'échelle des bassins de vie, avec des indicateurs calculés (heat map, lecture territoriale).

Objectif 2 — Prédire les meilleurs emplacements et, pour chaque emplacement, recommander le format adapté (proximité, supermarché, hypermarché) avec le contexte autour (population, socio-démo, concurrence) et le pourquoi.

Objectif 3 — Optimiser budgétairement : estimer le coût d'implantation, le CA potentiel et le ROI par emplacement et par format.

3) Résultats finaux attendus (ce qu'on veut à la fin)
Une cartographie professionnelle (pas Power BI) : Carrefour + concurrents + bassins de vie + indicateurs, avec une lecture type heat map.

Une prédiction ciblée : en cliquant sur un emplacement, on voit le format recommandé, le contexte du bassin de vie, les indicateurs, et la justification.

Une optimisation budgétaire : coût, CA potentiel, ROI par emplacement et par format, avec hypothèses.

C'est de là qu'on remonte.

4) Couche Gold — ce qu'il faut produire pour ces résultats
Une table de référence par bassin de vie contenant :

Identité géo : bassin de vie, communes rattachées, géométrie.

Démographie : population, structure d'âge, ménages seuls, familles.

Socio-économique : revenu médian, pauvreté, motorisation, ménages sans voiture.

Mobilité : taux de motorisation, flux pendulaires.

Concurrence : magasins par format et par taille, taux de concurrence pondéré, part de marché Carrefour locale (anti-cannibalisation).

Dynamique : variation de population.

Indicateurs projet : taux de concurrence pondéré, couverture population par format, score d'opportunité.

Sorties : format recommandé, CA potentiel, coût, ROI.

5) Indicateurs principaux
Taux de concurrence pondéré par format/taille.

Part de marché Carrefour locale.

Taux de couverture population par format.

Score d'opportunité (population captée × pouvoir d'achat / pression concurrentielle).

Coût d'implantation, CA potentiel, ROI.

6) Machine learning — ce qu'on veut y faire
Règle simple (population / nombre de magasins) = baseline.

Modèle supervisé (Random Forest) = prédire le format / le potentiel, doit battre la règle simple.

Modèle non supervisé (K-means) = zonar les bassins de vie en typologies.

Approche blind test : le modèle ne doit pas recopier les implantations Carrefour existantes ; il doit révéler le besoin, pas l'existant.

Comparaison des trois approches pour voir laquelle est la meilleure.

7) Couche Silver — ce qu'on veut y faire
Mettre en forme, nettoyer, structurer les tables intermédiaires nécessaires au Gold : bassins de vie et communes, données socio-démographiques (type Filosofi : pauvreté, ménages sans voiture, revenus), concurrence des enseignes de distribution, flux Carrefour. Chaque table Silver doit servir une colonne Gold.

8) Couche Bronze — ce qu'on veut y faire
Insérer des données de qualité, brutes et auditables, sans filtrage destructif, avec traçabilité. C'est la base de vérité à partir de laquelle Silver et Gold se construisent.

9) Stack
Microsoft Fabric : ingestion, Lakehouse Bronze/Silver/Gold, modèles, indicateurs.

VS Code + GitHub : notebooks exportés, versioning, diffusion.

Cartographie en code (pas Power BI) : rendu professionnel, diffusé via GitHub.

10) Points vigilants (grandes lignes)
Ne pas confondre prédire le besoin et recopier l'existant (blind test).

La règle simple doit être battue par le ML, sinon le ML n'apporte rien.

La concurrence doit être qualifiée (format + taille + pondération), pas juste comptée.

La carte doit rester lisible à l'échelle France (une map unique, bassins de vie).

Le ROI repose sur des hypothèses assumées (coût par format).

Échelle bassins de vie, pas carroyage 200 m.