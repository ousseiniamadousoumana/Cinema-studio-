# CINEMA STUDIO AI — v0.1.0 Fondations

Première base fonctionnelle d'un espace local de préproduction audiovisuelle.

## Démarrage rapide

Cette version est une PWA légère sans dépendance à installer.

- Ouvrir `index.html` dans un navigateur pour un aperçu local.
- Pour installer la PWA et activer le service worker hors connexion, servir le dossier en HTTPS ou sur localhost (ex. `python -m http.server 8000`), puis ouvrir `http://localhost:8000`.

## Fonctionnalités présentes

- Tableau de bord et navigation responsive.
- Création de projets avec type, statut et synopsis.
- Bibles personnalisables et fiches de base.
- Hiérarchie de découpage Acte → Séquence → Scène → Plan.
- Assistant ChatGPT en mode externe : prépare un prompt contextualisé, copie manuelle, ouverture de ChatGPT. Pas d'API ni de connexion automatique.
- Bibliothèque locale pour importer des fichiers.
- Export et restauration des données JSON.
- Stockage navigateur via localStorage et cache PWA.

## Limites connues de cette première fondation

- Les données restent dans le navigateur de l'appareil ; elles ne sont pas synchronisées entre appareils.
- Le stockage localStorage a une capacité limitée. Les prochaines versions devront migrer les données et pièces jointes vers IndexedDB.
- Les images et fichiers importés sont conservés dans le stockage local navigateur et peuvent rapidement consommer l'espace disponible.
- L'Assistant ChatGPT ne lit pas automatiquement votre compte ni ses conversations : l'envoi et le retour des réponses se font manuellement.
- La gestion avancée des champs personnalisés, les storyboards, les relations entre éléments, les exports PDF/DOCX/ZIP, l'APK Android et les tests automatisés restent à développer.
- L'importation de fichiers en base64 dans le JSON peut produire des sauvegardes volumineuses.

## Sécurité et sauvegardes

Les données ne sont envoyées à aucun serveur par cette application. Faites régulièrement une sauvegarde JSON depuis Paramètres. Ne supprimez pas les données du navigateur sans avoir exporté une sauvegarde.

## Prochaine phase

Migrer le stockage vers IndexedDB, concevoir le modèle de données complet, puis implémenter les champs personnalisés, les images liées aux fiches et le storyboard par plan.
