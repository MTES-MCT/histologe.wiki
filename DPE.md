## DPE
Le diagnostic de performance énergétique (DPE) renseigne sur la performance énergétique d’un logement ou d’un bâtiment, en évaluant sa consommation d’énergie et son impact en terme d’émissions de gaz à effet de serre.

Pour chaque signalement, le(s) DPE liés à l'adresse postale renseigné sont récupérés et affichés.
<br> Il s’agit donc des DPE du logement, dans le cas d’un logement individuel ou du bâtiment, dans le cas d’un immeuble ou logement collectif.

### API
Les DPE sont récupérés depuis [l'API de l'ADEME](https://api.gouv.fr/les-api/api_dpe_logements).
<br> La [documentation de l'API](https://data.ademe.fr/datasets/dpe-france) est dispo sur le site data.ademe.fr.

### Pistes d'amélioration
Pour améliorer les informations des diagnostics et ciblés précisément un logement dans le cas d'un immeuble, l'intégration du projet [Go Rénove](https://particulier.gorenove.fr/) est à étudier. 
<br> Ce projet se base sur les donnée de la [Base de Données Nationale des Bâtiments (BDNB)](https://gitlab.com/BDNB/base_nationale_batiment)

## Diagnostic plomb
A étudier : s'il existe une API concernant les CREP (constat de risque d'exposition au plomb) et s'il est possible de l'intégrer.