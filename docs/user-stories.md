# User stories — SaveFood v1

Format : En tant que [rôle], je veux [action], afin de [bénéfice].
Les critères d'acceptation définissent quand une story est considérée comme terminée.

## Particulier

### US-P1 — Découvrir les paniers autour de moi
En tant que particulier, je veux voir les paniers disponibles autour de ma position, afin de trouver de la nourriture à petit prix près de chez moi.
Critères d'acceptation :
- Les paniers sont triés par distance croissante.
- Seuls les paniers non expirés et avec du stock sont affichés.
- Chaque panier affiche : commerce, prix, quantité restante, heure limite de retrait.

### US-P2 — Réserver un panier
En tant que particulier, je veux réserver un panier en quelques secondes, afin d'être sûr de l'obtenir avant les autres.
Critères d'acceptation :
- La réservation décrémente immédiatement le stock du panier.
- Si le stock tombe à zéro pendant ma réservation, je suis informé que le panier n'est plus disponible — jamais de double réservation du dernier panier.
- Je reçois un code de retrait unique après confirmation.

### US-P3 — Retirer mon panier
En tant que particulier, je veux présenter mon code de retrait au commerce, afin de récupérer mon panier rapidement.
Critères d'acceptation :
- Le code n'est valable que pendant le créneau de retrait du panier.
- Une fois le retrait validé par le commerçant, la réservation passe au statut « récupérée ».

### US-P4 — Voir mon impact
En tant que particulier, je veux voir la quantité de nourriture que j'ai sauvée, afin de mesurer mon impact.
Critères d'acceptation :
- Mon espace affiche : kg sauvés, repas correspondants, CO₂ évité.

## Commerçant

### US-C1 — Publier un panier rapidement
En tant que commerçant, je veux publier un panier en moins de 30 secondes, afin de ne pas perdre de temps en fin de journée.
Critères d'acceptation :
- Le formulaire demande au minimum : description indicative, prix, quantité, créneau de retrait.
- Le panier est visible par les particuliers dès sa publication.

### US-C2 — Valider un retrait
En tant que commerçant, je veux valider le retrait d'un panier grâce au code du client, afin de m'assurer que la bonne personne repart avec le panier.
Critères d'acceptation :
- Un code valide marque la réservation « récupérée » et met à jour le compteur d'impact.
- Un code invalide ou expiré est refusé avec un message clair.

### US-C3 — Suivre mon activité
En tant que commerçant, je veux voir mes paniers vendus ou donnés et mon impact, afin de mesurer ce que SaveFood m'apporte.

## Association

### US-A1 — Être alertée en priorité des dons
En tant qu'association, je veux être alertée en priorité quand un commerce publie un don gratuit, afin de pouvoir organiser la collecte avant expiration.
Critères d'acceptation :
- Les dons sont visibles par les associations avant leur ouverture éventuelle aux particuliers.
- L'alerte précise : commerce, adresse, quantité, heure limite.

### US-A2 — Confirmer une collecte
En tant qu'association, je veux confirmer la collecte d'un don, afin que le commerce sache que nous passons le récupérer.

## Administrateur

### US-AD1 — Modérer les comptes
En tant qu'administrateur, je veux pouvoir suspendre un compte commerce ou utilisateur en cas d'abus, afin de garantir la confiance sur la plateforme.