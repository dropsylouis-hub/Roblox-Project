# Business Empire Tycoon

Jeu Roblox de simulation de vie et de gestion économique. Le joueur commence avec peu de moyens dans une vieille maison délabrée, puis développe progressivement sa vie, ses propriétés et ses entreprises.

- **Plateformes :** PC et mobile
- **Direction artistique :** cartoon 3D soigné
- **Multijoueur :** ville partagée
- **Objectif :** une expérience de simulation progressive, avec des bâtiments visitables et une économie cohérente.

## Vision du jeu

Le joueur démarre sans véhicule ni entreprise, avec un logement modeste et un téléphone basique. Il découvre la ville, trouve un premier emploi, gagne son premier salaire, puis développe ses activités jusqu'à bâtir un empire.

La priorité est de créer une petite zone de jeu dense et bien finie plutôt qu'une grande ville vide.

## Version 1

La première version vise un périmètre réalisable en solo :

- Un quartier de départ avec la maison délabrée, quelques commerces et un petit centre.
- Trois petits emplois : caissier, livreur et serveur.
- Argent, salaires et sauvegarde persistante.
- Smartphone avec banque, emplois et GPS simple.
- Achat et location d'un logement.
- Un premier commerce gérable : le café.
- Un véhicule de base et un classement des fortunes.

Les systèmes plus avancés seront ajoutés progressivement après validation de cette base.

## État du développement

- L'étape 1 (chargement et sauvegarde des données) est indiquée comme validée dans le journal de développement après des tests effectués dans Roblox Studio.
- La prochaine étape prévue est le système économique (EconomyService).
- **État de ce dépôt GitHub au 16 décembre 2026 :** il contient les documents de conception et de suivi, mais pas encore les scripts Lua ni le fichier de place Roblox. Les scripts présents dans Roblox Studio doivent être synchronisés ici avant qu'une revue ou une modification directe du code puisse être faite depuis ce dépôt.

## Organisation du dépôt

- BuisnessEmpireTycoon/Design/ : vision, économie, progression et plan technique.
- BuisnessEmpireTycoon/Project/ : architecture, décisions, avancement et tâches.
- BuisnessEmpireTycoon/CLAUDE_INSTRUCTIONS.md : règles de travail pour les assistants de développement.

## Documents de référence

- [Game Design](BuisnessEmpireTycoon/Design/GameDesign.md)
- [Économie](BuisnessEmpireTycoon/Design/Economy.md)
- [Progression](BuisnessEmpireTycoon/Design/Progression.md)
- [Plan technique](BuisnessEmpireTycoon/Design/TechnicalPlan.md)
- [Architecture](BuisnessEmpireTycoon/Project/ARCHITECTURE.md)
- [Avancement](BuisnessEmpireTycoon/Project/Progress.md)
- [Tâches](BuisnessEmpireTycoon/Project/Todo.md)
- [Décisions](BuisnessEmpireTycoon/Project/decisions.md)

## Principes techniques

- Le serveur Roblox est l'autorité pour l'argent, les achats, les propriétés, les entreprises et les sauvegardes.
- Le client demande des actions et affiche les résultats ; il ne décide jamais d'une transaction.
- Les systèmes sont séparés en services modulaires.
- Les RemoteEvents et RemoteFunctions sont validés côté serveur.
- Les interfaces et les performances sont pensées pour PC et mobile dès le départ.
- Chaque étape doit être testée avant de commencer la suivante.

## Contribution et modifications

Conserver les décisions documentées et éviter les changements destructifs. Avant une grosse modification du projet Roblox Studio, créer une copie de sauvegarde. Mettre à jour Progress.md, Todo.md et decisions.md à la fin de chaque étape validée.
