# ÉCONOMIE

## 1. Principes fondamentaux

L'économie doit être cohérente, compréhensible et sécurisée.

- Le serveur est l'unique autorité financière.
- Le client ne peut jamais décider du montant d'une transaction.
- Toute transaction est vérifiée côté serveur.
- Les données financières doivent être sauvegardées.
- Une mauvaise décision ne doit pas pouvoir détruire définitivement la progression.

## 2. Situation initiale

Le joueur commence avec :
- Argent disponible : 0 €.
- Maison de départ : maison délabrée attribuée gratuitement.
- Aucun véhicule.
- Aucune entreprise.
- Aucun employé.

La maison de départ constitue un logement initial et ne nécessite aucun achat. Elle ne doit pas être considérée automatiquement comme un actif revendable dans le calcul de la fortune.

Le premier emploi doit être accessible sans investissement préalable afin que le joueur ne soit jamais bloqué à 0 €.

## 3. Éléments financiers

Le système distingue :
- Argent disponible.
- Solde bancaire.
- Revenus.
- Dépenses.
- Bénéfice net.
- Dettes.
- Valeur des actifs.
- Fortune totale.

Les différentes catégories doivent être séparées pour permettre un historique financier précis.

## 4. Fortune

Formule de référence :

Fortune = argent disponible + solde bancaire + valeur des actifs − dettes.

Les actifs comprennent les biens et entreprises appartenant réellement au joueur. Les valeurs doivent être calculées côté serveur, sans possibilité de manipulation par le client.

Les règles de valorisation des actifs devront être définies avant leur implémentation. Il faut éviter de compter deux fois une même valeur, par exemple l'argent déjà inclus dans la trésorerie d'une entreprise.

## 5. Sources de revenus

Sources envisagées :
- Salaires des emplois.
- Revenus des entreprises.
- Loyers perçus.
- Revente de biens.
- Autres activités économiques futures.

## 6. Dépenses

Dépenses envisagées :
- Achats.
- Loyers.
- Salaires des employés.
- Entretien des propriétés.
- Factures.
- Remboursements de prêts.
- Achats professionnels.

## 7. Transactions

Chaque transaction doit vérifier :
- L'identité du joueur.
- Le chargement de ses données.
- La validité du montant.
- Le solde disponible.
- Les autorisations nécessaires.
- Les délais entre les appels.
- L'absence de duplication de transaction.

Les montants doivent être des valeurs numériques valides et respecter les règles définies par le serveur.

## 8. Banque

La banque permet au joueur :
- De consulter ses soldes.
- De consulter son historique.
- D'effectuer des transferts autorisés.
- De gérer ses futurs prêts.

Les transferts doivent être protégés contre les abus et les doubles exécutions.

## 9. Équilibrage

Les valeurs suivantes restent à définir :
- Salaires.
- Prix des logements.
- Prix des commerces.
- Coûts des employés.
- Revenus des entreprises.
- Frais d'entretien.
- Taux d'intérêt.
- Valeur des actifs.

Aucun équilibrage définitif ne sera adopté sans tests de gameplay. Les premières valeurs devront être testées avec plusieurs styles de progression.

## 10. Sauvegarde

Les données financières doivent être intégrées au système de sauvegarde général.

Les transactions importantes doivent être traitées de manière à éviter les pertes et duplications en cas d'erreur ou de déconnexion.