# Instructions pour Claude

Projet : Business Empire Tycoon (jeu Roblox de simulation économique, PC et mobile).
Documents de référence : Design/ (vision, économie, progression, plan) et Project/ (architecture, décisions, avancement, todo).

## Méthode de travail
1. Lire Project/ARCHITECTURE.md, Progress.md et Todo.md au début d'une session.
2. Travailler une seule étape à la fois, la tester avant de passer à la suivante.
3. Ne jamais supprimer de contenu existant sans l'accord de l'utilisateur.
4. Avant une grosse modification, rappeler à l'utilisateur de sauvegarder une copie du projet.
5. À la fin de chaque étape, mettre à jour Progress.md, Todo.md et decisions.md.

## Règles techniques
- Serveur autoritaire : argent, propriétés, entreprises et classement ne se modifient que côté serveur.
- Services modulaires dans ServerScriptService/Services, démarrés par Main.
- Remotes vérifiés (joueur, montant, cooldown).
- Définitions de données dans ReplicatedStorage/Shared.
- Optimisation mobile dès le départ.
- Consulter les bonnes pratiques Roblox actuelles avant d'écrire du code qui touche aux API du moteur.

## Langue
Répondre en français, avec des étapes précises et courtes.
