# Progression du développement

## 2026-12-13
- Projet Studio publié (PlaceId 136341135822322).
- Structure créée : ServerScriptService/Services, ReplicatedStorage/Shared et Remotes, StarterPlayerScripts/Controllers, ServerStorage/Models (Buildings, Interiors, Vehicles, NPCs).
- Script Main créé (démarre les services dans l'ordre).
- DataService créé (chargement, sauvegarde, argent de départ 500, sauvegarde automatique).
- Fichiers de documentation remplis.
- **Étape 1 validée** : Money = 500 au premier lancement, passé à 750 via addMoney, conservé après arrêt et relance. Script de test temporaire supprimé.

## 2026-12-16 — Audit du dépôt GitHub
- Lecture de l'arborescence complète de la branche main.
- Le dépôt contient les documents Markdown de conception et de suivi.
- Aucun script Lua (.lua) ni fichier de place Roblox (.rbxl / .rbxlx) n'est actuellement présent dans le dépôt.
- Cela ne prouve pas que les scripts n'existent pas dans Roblox Studio : cela signifie uniquement qu'ils ne sont pas encore synchronisés dans GitHub.
- Le README a été complété et la liste des tâches clarifiée sur une branche de travail séparée.
- La prochaine action est de synchroniser les scripts Main et DataService depuis Studio, puis de les relire avant de développer EconomyService.

## À noter
- Le compte de test a maintenant 750 d'argent en sauvegarde (résultat du test). À remettre à 500 si besoin.
- Avertissement console sans gravité : un asset décoratif de la Baseplate (rbxassetid://81504106) est introuvable.
- Les éléments ci-dessus décrivent les tests rapportés dans Roblox Studio ; le contenu du dépôt GitHub ne permet pas encore de vérifier le code correspondant.
