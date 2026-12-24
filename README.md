# Loyers à Montréal, 1992-2026

**La question : à Montréal, qui paie vraiment la hausse des loyers ?**
Réponse courte : ceux qui déménagent. Au 2ᵉ trimestre 2026, un 2 chambres affiché coûte 460 $ de plus par mois que le loyer payé par les locataires déjà en place.

**Site :** [montreal-rent-gap.pages.dev](https://montreal-rent-gap.pages.dev) · **Rapport Power BI :** [PDF, 5 pages](powerbi/montreal-rent-gap-powerbi.pdf) · Projet personnel d'intelligence d'affaires, réalisé avec l'aide d'un assistant IA.

## Rapport Power BI

Mon premier rapport Power BI (Power BI Service, décembre 2026), en anglais : 5 pages interactives construites sur les mêmes données publiques.

![Page 1 du rapport Power BI](powerbi/1-who-pays.png)

| Page | Ce qu'elle montre |
|---|---|
| [1. Who pays](powerbi/1-who-pays.png) | Un nouveau bail coûte 460 $ de plus par mois (+33,8 %) que le loyer des locataires en place |
| [2. Is the gap closing?](powerbi/2-gap-closing.png) | L'écart a baissé de 58,7 % à 33,8 % en un an ; cliquer une ville met à jour la courbe |
| [3. Move or stay?](powerbi/3-move-or-stay.png) | Calculateur : coût annuel d'un déménagement selon son loyer actuel |
| [4. 34 years](powerbi/4-34-years.png) | Loyer nominal et loyer réel depuis 1992, par type de logement |
| [5. Cities & provinces](powerbi/5-cities-provinces.png) | Montréal face aux autres grandes villes ; loyers et inflation par province |

Ce que j'y ai pratiqué : nettoyage dans Power Query, modèle de données en étoile (tables de faits et de dimensions), mesures DAX, segments et interactions entre visuels.

## Constats

1. **Depuis 2019, la hausse a changé de régime.** Après inflation, le loyer moyen d'un 2 chambres a monté de 27 % de 2019 à 2025, contre 14 % de 1992 à 2019. Un test de Chow, calculé pour chaque année de 1997 à 2021, place la rupture en 2019. La p-value classique vaut 6 × 10⁻¹⁰. Corrigée par 20 000 simulations, qui tiennent compte de l'autocorrélation et de la recherche de l'année, elle vaut 0,037.
2. **Montréal a connu la plus forte hausse des six grandes villes depuis 2019** (+57 %). Elle n'est plus la moins chère : Québec l'est depuis 2022 (et l'était déjà en 2020).
3. **Déménager coûte cher.** En 2025, la SCHL mesure une hausse de 17,2 % pour un logement reloué, contre 6,0 % pour un locataire en place. Au 2ᵉ trimestre 2026, l'écart entre le loyer affiché et le loyer payé atteint 460 $ par mois à Montréal (+34 %). C'est le 4ᵉ plus fort en pourcentage des 16 régions où les deux loyers sont publiés (5ᵉ en dollars).
4. **La moitié de la hausse brute de 2025 (14,5 %) vient de la composition du parc.** Sur les mêmes logements, la hausse est de 7,2 %.
5. **Le Québec est la province où l'IPC du loyer a le plus monté en 2025** (+7,8 %). Sur 2019-2025, il n'est que 4ᵉ.

## Outils et ce qu'ils démontrent

| Couche | Outil | Fichiers |
|---|---|---|
| Acquisition et préparation | Chaîne de construction automatisée : extraction des tableaux officiels (API WDS), contrôles qualité, tables propres | `src/fetch_statcan.py`, `src/pipeline.py` |
| Modélisation | MCD (Merise) confronté à la base, MLD généré depuis la base | `src/modeles.py`, `docs/assets/sql/` |
| Base de données | SQL : 12 tables (6 faits, 6 dimensions, 3ᵉ forme normale), clés primaires composées, clés étrangères, contraintes CHECK, 5 vues, dictionnaire contrôlé. Trois moteurs : SQLite (source), SQL Server et PostgreSQL (dérivés automatiquement, validés par les parseurs de chaque moteur) | `sql/schema/`, `sql/sqlserver/`, `sql/postgres/`, `data/ref/dictionnaire.csv` |
| Requêtes analytiques | SQL : 12 requêtes classées par niveau (3 débutant, 6 intermédiaire, 3 avancé) : contrôle qualité, LAG, ROW_NUMBER, RANK, PARTITION BY, moyennes mobiles, CTE, requêtes sur des vues. Écrites pour SQLite, déclinées automatiquement pour SQL Server (T-SQL) et PostgreSQL ; les trois versions ont été exécutées sur SQL Server 2022, PostgreSQL 16 et SQLite 3 | `sql/*.sql`, `sql/sqlserver/`, `sql/postgres/`, `src/build_db.py`, `src/sqlserver.py`, `src/postgres.py` |
| Statistique | Test de Chow avec recherche de la rupture et p-value corrigée par 20 000 simulations (résidus AR(1)) ; calculé par la chaîne de construction | `src/rupture.py` |
| Classeur | Excel sans macro : carte du Canada et carte des villes en graphiques Excel, tableau de bord, scénarios (NPM), simulateur, feuille « Mode d'emploi » (16 fonctions et outils classés par niveau : 4 débutant, 8 intermédiaire, 4 avancé, de SI aux séries à NA() et aux fonctions dynamiques d'Excel 365). Aucune cellule vide ni erreur visible | `docs/assets/modele_loyers_montreal.xlsx`, `src/build_excel.py`, `src/geo.py` |
| Visualisation et diffusion | Site de 4 pages (HTML, CSS, JavaScript, D3.js, sql.js) : carte animée, console SQL, animations au défilement. Accessibilité vérifiée (axe-core : 0 violation WCAG 2.1 AA sur les 4 pages, clair et sombre), navigation clavier, animations coupées avec `prefers-reduced-motion` | `src/index.template.html`, `src/pages/` → `docs/` |

## Contrôles automatiques

La construction s'arrête dans chacun des cas suivants :
- une table contient des doublons, des valeurs hors bornes ou une province inattendue ;
- une clé étrangère est orpheline ;
- le dictionnaire ne décrit pas exactement chaque colonne de la base (nom et type) ;
- le MCD ne correspond plus aux tables ;
- une des 12 requêtes SQL ne redonne pas le chiffre de référence du projet, ou deux requêtes se contredisent ;
- un tableau source du classeur Excel contient une cellule vide.

## Structure

```
data/raw/        extractions officielles (Statistique Canada, SCHL) et coordonnées des villes
data/ref/        contours des provinces (Natural Earth, via sane-topojson, MIT), dictionnaire de données
data/clean/      tables propres et statistiques calculées (stats.json : test de Chow, effet de composition)
sql/schema/      création des tables et des vues (SQLite, source)
sql/             12 requêtes commentées (SQLite) ; sql/en/ : la version anglaise, générée
sql/sqlserver/   rents_database_sqlserver.sql puis rents_queries_sqlserver.sql (T-SQL) · sql/postgres/ : les deux mêmes fichiers pour PostgreSQL
src/             fetch_statcan · pipeline · build_db · sqlserver · postgres · modeles · build_excel (+ geo) · render_excel · build_site (+ rupture)
src/pages/       pages Carte, Excel, SQL ; code commun et animations
powerbi/         rapport Power BI : PDF de 5 pages et captures
docs/            site publié ; assets/ contient les fichiers téléchargeables (classeurs Excel, scripts SQL et requêtes par moteur) et loyers.sqlite, lue par la console SQL de la page
```

## Reproduire

```bash
pip install pandas numpy scipy openpyxl matplotlib playwright pglast sqlglot sqlfluff
python src/fetch_statcan.py   # vérifie data/raw contre les tableaux officiels (--mettre-a-jour pour les remplacer)
python src/pipeline.py
python src/build_db.py
python src/sqlserver.py       # version SQL Server (T-SQL) de la base et des 12 requêtes (validée par sqlglot et sqlfluff)
python src/postgres.py        # version PostgreSQL de la base et des 12 requêtes (validée par pglast)
python src/english.py         # version anglaise de la base, des requêtes et des fichiers, dérivée de la française et comparée à elle
python src/modeles.py         # MCD, MLD et fichiers téléchargeables de la base
python src/build_excel.py
python src/render_excel.py    # captures des feuilles (LibreOffice requis)
python src/build_site.py https://montreal-rent-gap.pages.dev
```

## Sources

- Statistique Canada, [34-10-0133-01](https://www150.statcan.gc.ca/t1/tbl1/fr/tv.action?pid=3410013301) : loyers moyens de la SCHL (immeubles de 3 logements et plus). Montréal 2 chambres : vecteur v3824161.
- Statistique Canada, [34-10-0127-01](https://www150.statcan.gc.ca/t1/tbl1/fr/tv.action?pid=3410012701) : taux d'inoccupation.
- Statistique Canada, [18-10-0005-01](https://www150.statcan.gc.ca/t1/tbl1/fr/tv.action?pid=1810000501) : IPC (Montréal ; loyer et ensemble par province).
- Statistique Canada, [46-10-0092-01](https://www150.statcan.gc.ca/t1/tbl1/fr/tv.action?pid=4610009201) : loyers demandés et payés (estimations expérimentales).
- SCHL, [Rapport sur le marché locatif 2025](https://www.cmhc-schl.gc.ca/fr/professionals/housing-markets-data-and-research/market-reports/rental-market-reports-major-centres) : logements reloués, hausse à échantillon constant.
- Contexte réglementaire : [Gouvernement du Québec, calcul de l'ajustement des loyers en 2026](https://www.quebec.ca/nouvelles/actualites/details/le-calcul-de-lajustement-des-loyers-en-2026-68053).

Données sous Licence du gouvernement ouvert – Canada. Extraction : 4 novembre 2026.

## Limites

- Champ de la SCHL : immeubles locatifs privés de 3 logements et plus. Le logement social et les condos loués sont exclus.
- L'effet de composition est déduit, il n'est pas mesuré directement.
- Les loyers demandés et payés sont des estimations expérimentales. Le loyer payé n'est publié que pour 17 régions sur 42, et les deux loyers pour 16.
- Le test de Chow confirme une cassure, pas sa cause. Son seuil simulé dépend du modèle AR(1).
- « Grande ville » et « Région métropolitaine » viennent de deux référentiels aux identifiants différents. Une table de correspondance reste à faire.
- Les scénarios servent à raisonner ; ce ne sont pas des prévisions.

## Licence

Code : MIT. Données : Licence du gouvernement ouvert – Canada.
