# Plan technique et étapes de développement

## Méthode
Développer une étape à la fois. Pour chaque étape :
1. vérifier les éléments déjà présents dans Roblox Studio ;
2. comprendre les scripts et dépendances existants ;
3. préparer une modification limitée ;
4. tester dans Studio ;
5. corriger les problèmes ;
6. mettre à jour Progress.md et Todo.md uniquement après validation.

Ne pas déclarer une étape terminée sur la seule base de la création d'un fichier : le système doit fonctionner en jeu.

## Étapes

| Étape | Contenu | Validation attendue |
|---|---|---|
| 0 — Préparation | Vision, architecture, organisation du projet et synchronisation des sources | Documentation cohérente et état réel du projet identifié |
| 1 — Données | DataService, chargement, sauvegarde, valeurs par défaut et gestion d'erreurs | Données conservées après relance et erreurs gérées |
| 2 — Économie | EconomyService, portefeuille/banque, transactions et historique | Transactions valides acceptées, demandes invalides refusées |
| 3 — Quartier de départ | Maison attribuée, rue, bâtiments essentiels et zone accessible | Zone jouable, navigation claire et performances acceptables |
| 4 — Emplois | Système de candidature/démarrage, tâches et rémunération ; premiers métiers | Plusieurs métiers fonctionnels avec des mécaniques distinctes |
| 5 — Smartphone | Interface et applications prioritaires : banque, emplois, GPS | Interface utilisable sur PC et mobile, données cohérentes |
| 6 — Immobilier | Propriétés, achat/vente/location et logement | Règles de propriété et transactions sécurisées |
| 7 — Première entreprise | Achat ou création d'un commerce, employés, coûts et revenus | Entreprise gérable et économie vérifiée côté serveur |
| 8 — Vie et contenu | NPC, véhicules, événements, activités et systèmes complémentaires | Contenu varié, stable et testé sur les plateformes visées |

## Priorité de la première version jouable
La première version doit rester limitée et solide : un quartier de départ, quelques métiers différents, les systèmes de données et d'économie, un téléphone avec les fonctions essentielles, puis une première activité commerciale.

Le périmètre exact doit être ajusté à l'état réel du projet et à la capacité de développement. Ne pas construire tous les systèmes en même temps.

## Critères transversaux
- Sécurité : le serveur valide les actions et les transactions.
- Sauvegarde : données robustes, versionnées et protégées contre les erreurs.
- Qualité : interfaces claires, feedback compréhensible et absence de blocages majeurs.
- Variété : les activités principales doivent offrir des expériences distinctes.
- Performance : tester régulièrement sur PC et mobile.
- Maintenabilité : services modulaires, responsabilités claires et dépendances documentées.

## Règle de validation
Une étape ne peut être marquée comme terminée que lorsque ses critères sont testés dans Roblox Studio. Consigner les tests réellement effectués, les résultats et les limites connues dans Project/Progress.md.
