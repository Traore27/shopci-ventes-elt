# ShopCI : pipeline ELT des ventes

Pipeline de données qui centralise les ventes de trois canaux (site web, magasins, réseaux sociaux) dans un entrepôt PostgreSQL, les transforme avec dbt et alimente un tableau de bord pour la direction commerciale.

> Projet d'apprentissage : l'entreprise ShopCI et son besoin sont fictifs. Le catalogue de produits vient d'une vraie API publique (FakeStoreAPI) ; la base de caisse et les fichiers de ventes sont des données simulées, livrées prêtes à l'emploi.

## Technologies

- Python 3.12 (requests, pandas, SQLAlchemy)
- PostgreSQL 16 dans Docker
- dbt Core
- Git et GitHub

## Avancement

- [x] Préparation du projet
- [x] Réception des sources
- [ ] Exploration des données
- [ ] Extract + Load
- [ ] Transformation dbt
- [ ] Tableau de bord