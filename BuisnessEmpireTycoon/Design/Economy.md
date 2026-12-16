# Économie

## Principes fondamentaux
- Le serveur est l'unique autorité pour l'argent et les transactions.
- Le client peut demander une action, mais ne décide jamais du montant ni du résultat.
- Toute transaction est vérifiée côté serveur : données chargées, montant valide, solde suffisant, propriété de l'objet et règles applicables.
- Une transaction ne doit pas pouvoir être exécutée plusieurs fois à cause d'un spam ou d'une répétition de requête.
- Les erreurs ne doivent pas entraîner une perte injustifiée de progression.
- Les montants, récompenses et coûts doivent être équilibrés à partir de tests de jeu, pas choisis au hasard.

## Situation de départ
Le joueur commence avec **0 €**, sans véhicule, entreprise ni employé. Une petite maison délabrée lui est attribuée comme logement de départ.

Cette maison sert de point de départ et n'est pas automatiquement considérée comme un actif revendable dans le calcul de la fortune.

## Catégories financières
Le système doit distinguer clairement :
- argent disponible sur le joueur ;
- solde bancaire ;
- revenus ;
- dépenses ;
- dettes et remboursements ;
- valeur des propriétés et autres actifs ;
- revenus et coûts des entreprises.

L'argent disponible et l'argent en banque sont deux soldes distincts uniquement si le gameplay prévoit réellement un portefeuille et un compte bancaire séparés. Les interfaces et calculs ne doivent jamais compter deux fois la même somme.

## Calcul de la fortune
La fortune nette peut être calculée selon le principe :

**Fortune nette = argent détenu + solde bancaire + valeur estimée des actifs possédés − dettes restantes.**

La maison de départ attribuée gratuitement est exclue de la valeur des actifs tant qu'une règle de propriété et de revente n'a pas été explicitement définie.

La valeur d'un actif doit être déterminée par une règle cohérente et documentée. Ne pas confondre prix d'achat, valeur actuelle et bénéfice réellement réalisé.

## Sources de revenus possibles
- salaires des emplois ;
- bénéfices des entreprises ;
- loyers perçus ;
- revente d'actifs, en tenant compte des coûts et éventuelles pertes ;
- récompenses de missions ou d'événements prévus par le jeu.

## Dépenses possibles
- achats courants ;
- loyer et factures ;
- achat et entretien de véhicules ;
- achat, amélioration et entretien de propriétés ;
- salaires et coûts d'exploitation des entreprises ;
- remboursements de dettes.

## Banque et historique
Le téléphone doit permettre de consulter le solde bancaire et l'historique des opérations. Chaque opération doit avoir un motif, un montant, une date et un résultat compréhensible.

Les transferts entre joueurs, s'ils sont ajoutés, devront être protégés contre les montants invalides, les répétitions de requêtes et les abus.

## Équilibrage
Les montants de départ, salaires, prix, coûts, loyers, marges et récompenses restent à définir et à tester. Ils ne doivent pas être fixés définitivement avant d'avoir des données de jeu.

L'économie doit permettre une progression satisfaisante sans rendre les achats importants immédiats ni imposer des périodes d'attente artificielles.

## Règles techniques
- Toutes les modifications d'argent sont effectuées côté serveur.
- Les transactions importantes sont atomiques autant que possible : débiter et créditer doivent former une opération cohérente.
- Les données sauvegardées doivent être validées avant utilisation.
- Les erreurs de sauvegarde et de transaction doivent être journalisées et gérées proprement.
- Les règles de sécurité et de validation sont centralisées plutôt que dupliquées dans chaque interface.
