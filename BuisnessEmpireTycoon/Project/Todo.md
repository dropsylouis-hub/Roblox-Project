# À faire

## État connu
- [x] Structure documentaire initiale créée.
- [x] DataService testé dans Roblox Studio selon le journal du 2026-12-13 : chargement, modification de la valeur de test et conservation après relance.
- [ ] Vérifier que les scripts présents dans Roblox Studio sont synchronisés avec les sources suivies dans GitHub. Le dépôt ne contient actuellement pas les scripts Lua du jeu.

## Priorité immédiate — fiabiliser la base
- [ ] Comparer la structure réelle de Roblox Studio avec Project/ARCHITECTURE.md.
- [ ] Identifier précisément les scripts existants, leurs emplacements et leurs responsabilités.
- [ ] Définir une méthode de synchronisation des scripts entre Studio et GitHub.
- [ ] Vérifier à nouveau le chargement et la sauvegarde du DataService dans l'environnement actuel.
- [ ] Documenter les résultats réels dans Project/Progress.md.

## Étape suivante — économie
- [ ] Définir clairement portefeuille et compte bancaire.
- [ ] Créer ou finaliser EconomyService après audit des scripts existants.
- [ ] Centraliser les opérations de crédit et de débit côté serveur.
- [ ] Ajouter validation des montants, soldes et contextes.
- [ ] Empêcher les doubles transactions et le spam de remotes.
- [ ] Tester les transactions valides et invalides.

## Monde de départ
- [ ] Construire une zone de départ compacte et soignée.
- [ ] Créer la maison délabrée attribuée au joueur.
- [ ] Prévoir les lieux essentiels et les chemins vers les premiers emplois.
- [ ] Tester navigation, lisibilité et performances.

## Emplois
- [ ] Définir les mécaniques des premiers métiers.
- [ ] Implémenter les emplois avec des expériences réellement différentes.
- [ ] Connecter les rémunérations à EconomyService.
- [ ] Tester les abus possibles et la cohérence des récompenses.

## Smartphone
- [ ] Créer une interface adaptative PC/mobile.
- [ ] Ajouter banque et historique.
- [ ] Ajouter emplois et informations de carrière.
- [ ] Ajouter carte et GPS.
- [ ] Préparer les futures applications immobilier et entreprises.

## Immobilier et entreprises
- [ ] Définir les règles de propriété, de location et de revente.
- [ ] Implémenter les transactions immobilières côté serveur.
- [ ] Construire une première entreprise jouable.
- [ ] Ajouter employés, coûts, clients et bénéfices progressivement.

## Variété et qualité du gameplay
- [ ] Concevoir des activités qui ne reposent pas toutes sur la même boucle.
- [ ] Prévoir des missions, événements et opportunités renouvelés.
- [ ] Donner des choix ayant des conséquences compréhensibles.
- [ ] Tester si les activités restent intéressantes après plusieurs sessions.
- [ ] Éviter les récompenses artificiellement frustrantes et l'obligation de connexion quotidienne.

## Plus tard
- [ ] Véhicules et déplacements.
- [ ] NPC avec routines et interactions.
- [ ] Activités sociales et événements de ville.
- [ ] Classements et fonctionnalités multijoueur sécurisées.
- [ ] Systèmes avancés de progression et de réputation.

## Règle de suivi
Ne cocher une tâche qu'après l'avoir réalisée et testée. Mettre à jour Progress.md avec la date, les changements réellement effectués, les tests et les problèmes connus.
