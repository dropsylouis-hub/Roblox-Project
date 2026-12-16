# Architecture technique

## Principe général
Le serveur décide de l'état réel du jeu. Le client affiche les informations et envoie des demandes ; le serveur vérifie les demandes, applique les règles, met à jour les données et déclenche les sauvegardes nécessaires.

Aucune donnée envoyée par le client — montant, prix, récompense, propriété ou résultat — ne doit être considérée comme fiable sans validation serveur.

## Organisation cible dans Roblox Studio

```text
ReplicatedStorage
  Shared/
    Config/
    Types/
  Remotes/

ServerScriptService
  Main
  Services/
    DataService
    EconomyService
    JobService
    PropertyService
    BusinessService
    VehicleService
    NPCService
    LeaderboardService

StarterPlayer
  StarterPlayerScripts/
    Controllers/

ServerStorage
  Models/
  Assets/
```

Cette structure est une cible d'organisation. Avant de créer ou déplacer des éléments, vérifier la structure réelle du projet dans Roblox Studio et préserver les scripts existants.

## Responsabilités

### Serveur
- **Main :** initialise les services dans un ordre défini et gère leur cycle de vie.
- **DataService :** charge, valide et sauvegarde les données du joueur.
- **EconomyService :** gère les soldes, revenus, dépenses et transactions.
- **JobService :** gère les emplois, tâches, progression et salaires.
- **PropertyService :** gère la propriété, l'achat, la vente et la location.
- **BusinessService :** gère les commerces, employés, coûts et revenus.
- **VehicleService :** gère les véhicules possédés et leurs règles d'utilisation.
- **NPCService :** gère les comportements et interactions des NPC.
- **LeaderboardService :** prépare les classements à partir de données validées.

Un service ne doit pas prendre en charge les responsabilités d'un autre sans raison documentée.

### Client
Les contrôleurs client gèrent l'interface, les interactions locales, les animations et l'affichage. Ils ne calculent pas les récompenses définitives et ne sauvegardent pas directement les données économiques.

## Remotes et validation
- Définir les RemoteEvents et RemoteFunctions de manière centralisée.
- Valider côté serveur le type, la taille et la cohérence des paramètres.
- Vérifier les permissions, la distance et le contexte lorsque c'est pertinent.
- Limiter la fréquence des demandes pour réduire le spam.
- Ne jamais faire confiance au prix, au solde ou à la récompense annoncés par le client.
- Retourner des résultats explicites afin que l'interface puisse afficher succès ou erreur.

## Données et sauvegarde
Les données doivent avoir une structure documentée et une version de schéma. Les changements de structure nécessitent une stratégie de migration.

La clé de données actuellement documentée est `User_` suivi du UserId. La conserver tant qu'une décision explicite ne prévoit pas une migration.

Prévoir :
- validation des données chargées ;
- valeurs par défaut sûres ;
- gestion des erreurs et nouvelles tentatives raisonnables ;
- sauvegardes périodiques et lors des événements de fermeture pertinents ;
- protection contre les écritures concurrentes et les doubles transactions ;
- journalisation des erreurs sans exposer de données sensibles.

## Performance et plateformes
- Concevoir les interfaces pour PC et mobile.
- Utiliser StreamingEnabled si cela convient à la structure du monde.
- Limiter les objets et calculs inutiles.
- Éviter les boucles coûteuses et les mises à jour permanentes non nécessaires.
- Tester les performances sur des appareils moins puissants.

## Tests
Tester chaque service séparément puis les interactions entre services. Vérifier notamment les données après reconnexion, les transactions invalides, les erreurs réseau, les interactions simultanées et l'affichage mobile.

## Évolution
Ajouter un service uniquement lorsqu'une responsabilité réelle le justifie. Garder l'architecture assez modulaire pour évoluer sans créer une complexité prématurée.
