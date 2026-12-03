# CINEMA STUDIO AI — v0.3.0

Application web locale de gestion de projets audiovisuels.

## Architecture de navigation
- **Tableau de bord** : résultats calculés de chaque projet, progression des plans, productions terminées et en cours, statistiques globales.
- **Mes projets** : liste des projets uniquement. Ouvrir un projet donne accès à son espace indépendant.
- **Assistante** : prépare des prompts contextualisés avec les informations du projet sélectionné et permet de les copier vers ChatGPT.
- **Paramètres** : export/restauration des données, informations sur le stockage et la connexion IA.

## Dans chaque projet
- **Grande phase 1 — Recherche, conception et préparation** : dossiers/Bibles, fiches, personnages, décors, costumes, accessoires, univers, documentation, références et fichiers du projet. Des boutons rapides permettent de créer les catégories courantes.
- **Grande phase 2 — Découpage, production et réalisation** : actes, séquences, scènes, plans, suivi de statut des plans et progression.

Les données de chaque phase sont rattachées à l'identifiant du projet. La progression affichée est calculée à partir des plans marqués « Terminé ». Les projets sans plan affichent 0 % plutôt qu'une progression inventée.

## Démarrage
Ouvrir `index.html` dans un navigateur moderne ou déployer le dossier sur un hébergement statique. Aucune installation n'est nécessaire.

## Stockage et limites de l'assistante
Cette version conserve les données dans le stockage local du navigateur. Exportez régulièrement une sauvegarde depuis Paramètres. L'assistante prépare des prompts et ouvre ChatGPT pour un transfert manuel. Elle n'est pas encore connectée directement à l'API OpenAI : une intégration API réelle nécessite un backend sécurisé et une clé API conservée côté serveur.

## Publication
Le dossier contient `index.html`, `app.js`, `styles.css`, le manifeste PWA et le service worker. Pour GitHub/Vercel, conserver le dossier `cinema-studio-ai` et publier son contenu comme site statique.
