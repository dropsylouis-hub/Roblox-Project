# Décisions du projet

## Vision et gameplay
- Le jeu est une simulation de vie et de gestion économique Roblox : « De rien à un empire ».
- Le joueur commence avec 0 €, dans une petite maison délabrée qui lui est attribuée comme logement de départ.
- Au départ, le joueur ne possède ni véhicule, ni entreprise, ni employé.
- Le logement attribué n'est pas automatiquement compté comme actif revendable.
- Le jeu vise PC et mobile avec une direction artistique cartoon 3D soignée.
- Le monde est partagé, mais la progression personnelle ne doit pas dépendre des autres joueurs.
- Le gameplay doit être varié et captivant : éviter la répétition permanente d'une même boucle travail/récompense/achat.
- La première version doit être limitée, jouable et bien finie avant d'ajouter de nombreux systèmes.

## Économie et technique
- Le serveur est l'autorité pour les données, l'argent et les transactions.
- Les systèmes sont organisés en services modulaires avec des responsabilités distinctes.
- La clé de sauvegarde documentée est `User_` suivi du UserId ; toute migration doit être planifiée.
- Les montants et paramètres d'équilibrage restent à tester avant validation définitive.

## Progression et monétisation
- La progression va du premier emploi à la stabilité, l'indépendance, l'entrepreneuriat et l'expansion.
- Les compétences et la réputation doivent avoir des effets compréhensibles.
- La monétisation envisagée repose sur des Game Passes et des éléments cosmétiques.
- Aucun achat ne doit être indispensable à la progression normale.

## Méthode de développement
- Avancer une étape à la fois et tester dans Roblox Studio.
- Vérifier l'état réel des scripts avant de les modifier ou de créer des doublons.
- Mettre à jour les documents d'avancement uniquement après validation des changements.

## Autorisation du propriétaire
**Ne jamais modifier un fichier, un script, une configuration ou un élément du projet sans demander et obtenir au préalable l'autorisation explicite de l'utilisateur.**

Cette règle inclut notamment :
- modifier ou remplacer du contenu existant ;
- créer ou supprimer des fichiers ;
- modifier des scripts dans Roblox Studio ;
- créer une branche ou un commit ;
- fusionner une branche ou une Pull Request ;
- changer une configuration ou une structure de projet.

Présenter les changements prévus et attendre l'accord avant toute opération de modification. La lecture et l'audit sans modification sont autorisés.
