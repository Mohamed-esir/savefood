# SaveFood

Plateforme anti-gaspillage de quartier : les commerces publient leurs invendus en paniers surprise à prix réduit ou en dons, les particuliers réservent près de chez eux, et les associations sont prioritaires sur les dons.

## Le problème

En France, près de 10 millions de tonnes de nourriture sont gaspillées chaque année. Dans le même temps, des étudiants et des familles peinent à se nourrir correctement, et les associations d'aide alimentaire manquent d'approvisionnement régulier. Les invendus des commerces de proximité finissent le plus souvent à la poubelle, faute d'un canal simple et rapide pour les redistribuer le jour même.

## La solution

SaveFood connecte, à l'échelle du quartier, ceux qui ont des invendus et ceux qui en ont besoin :

- **Les commerces** (boulangeries, restaurants, supermarchés) publient en fin de journée leurs invendus en « paniers surprise » à prix cassé (par exemple 3,99 € pour environ 12 € de produits) ou en **don gratuit, prioritaire pour les associations**.
- **Les particuliers** voient les paniers disponibles autour d'eux, réservent en quelques secondes et récupèrent leur panier dans un créneau défini, avec un code de retrait.
- **Les associations** reçoivent des alertes prioritaires sur les dons et confirment leurs collectes.

**Règle métier centrale** : le stock d'un panier est limité et périssable. Deux personnes ne peuvent jamais réserver le même dernier panier, et un panier expiré disparaît automatiquement.

## Compteur d'impact

L'impact est mesuré en continu, pour chaque utilisateur, chaque commerce et sur la page d'accueil :

- kilogrammes de nourriture sauvée
- repas distribués
- CO₂ évité

## Architecture cible

```mermaid
flowchart LR
    U[Particulier · Commerçant · Association] --> F[Frontend React / TypeScript]
    F --> B[API Spring Boot]
    B --> P[(PostgreSQL)]
    B --> R[(Redis)]