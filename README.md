# CINEMA STUDIO AI — v0.2.0 (fondations réorganisées)

Application web progressive de préproduction audiovisuelle, en français, avec interface sombre anthracite et accent bleu.

## Organisation officielle
Tout le contenu est rattaché à un projet.

### Phase 1 — Les Bibles
- Création de plusieurs Bibles par projet (personnages, décors, costumes, accessoires ou catégories libres).
- Ajout de fiches et champs descriptifs personnalisés.
- Bibliothèque locale pour importer des images et documents de référence.

### Phase 2 — Découpage technique
- Hiérarchie Acte → Séquence → Scène → Plan.
- Ajout progressif des éléments dans leur parent.
- Zone storyboard prévue dans la structure de plan (à approfondir dans les prochaines versions).

## Autres fonctions de cette fondation
- Création et gestion de projets.
- Assistant de préparation de prompts pour ChatGPT (sans API payante obligatoire).
- Sauvegarde et restauration JSON.
- Stockage local dans le navigateur et base PWA minimale.

## Démarrage
Ouvrir `index.html` dans un navigateur moderne. Pour activer le service worker/PWA, lancer le dossier depuis un serveur local ou un hébergement HTTPS.

## Limites importantes de cette version
Ceci est une première fondation fonctionnelle, pas une version finale. Le stockage local dépend du navigateur et de l'appareil. Les storyboards avancés, les champs de formulaire entièrement typés, la synchronisation multi-appareils, les exports PDF/DOCX/ZIP de dossiers et l'APK Android restent à développer.

Aucune clé API ChatGPT n'est demandée ni intégrée. L'assistant prépare des demandes à copier dans ChatGPT.
