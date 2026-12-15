# Architecture technique

Principe : le serveur décide de tout. Le client affiche et envoie des demandes, le serveur valide, calcule et sauvegarde.

## Structure dans Roblox Studio
```
ServerScriptService
  Main (Script)             démarre les services dans l'ordre (liste START_ORDER)
  Services/
    DataService             sauvegarde et chargement (créé)
    EconomyService          argent, transactions, fortune
    JobService              emplois, salaires
    PropertyService         achat, location
    BusinessService         entreprises, employés, revenus
    VehicleService          véhicules
    NPCService              clients, employés NPC
    LeaderboardService      classement des fortunes
ReplicatedStorage
  Shared/                   constantes et définitions (métiers, bâtiments, prix)
  Remotes/                  RemoteEvents et RemoteFunctions
StarterPlayer/StarterPlayerScripts
  Controllers/              phone, HUD, minimap, caméra
StarterGui                  interfaces
ServerStorage/Models
  Buildings, Interiors, Vehicles, NPCs
```

## Convention des services
Chaque service est un ModuleScript qui retourne une table avec une fonction `start()`. Main les charge et les démarre dans l'ordre de `START_ORDER`.

## Règles
- Données = définitions : métiers, bâtiments, prix dans des tables (Shared), pas en dur dans les scripts.
- Intérieurs visitables construits dans la ville, chargés par streaming (StreamingEnabled est activé).
- Remotes sécurisés : chaque demande client est vérifiée (joueur, montant, cooldown).
- Sauvegarde : clé "User_" .. UserId, versionnage des données, retries avec pcall, sauvegarde automatique et à la fermeture.
- Mobile d'abord : interface adaptative, peu de NPC simultanés, limite de parts par zone.
- Pas de script monolithique.

## Systèmes dans l'ordre de dépendance
1. Données et sauvegarde 2. Économie 3. Emplois et progression 4. Interface et smartphone 5. Propriétés 6. Entreprises 7. NPC 8. Véhicules 9. Classement
