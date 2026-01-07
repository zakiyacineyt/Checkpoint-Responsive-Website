# Checkpoint Responsive Website

Deux pages Bootstrap créées:

- `restaurant.html` — page responsive pour un restaurant (navbar, hero, menu, à propos, contact, footer).
- `travel.html` — page responsive pour une agence de voyage (landing page, hero, destinations, accordéon, contact, footer).

Pour visualiser localement :
- Ouvrir le fichier HTML dans un navigateur (double-clic) ou
- Utiliser l'extension Live Server dans VS Code pour servir le dossier et recharger automatiquement.

Assets : images chargées depuis Unsplash (`source.unsplash.com`) pour des placeholders.

---

## Checklist de test (responsivité)

1. Ouvrir chaque page (`restaurant.html` et `travel.html`) sur desktop et vérifier :
   - La barre de navigation est visible et se replie en hamburger sur les petites largeurs.
   - Le hero occupe une hauteur correcte (60vh desktop, ~40vh mobile).
   - Les grilles (`col-md-4`, `col-md-6`) se convertissent en une seule colonne sur mobile.
2. Tester les points de rupture : 1200px, 992px, 768px, 576px.
3. Vérifier les images : elles sont responsives et utilisent `object-fit: cover` pour conserver un rendu propre.
4. Formulaire : champs utilisables sur mobile (toucher et saisie), bouton visible.

Conseils : pour affiner le design, modifier les variables CSS dans `css/restaurant.css` et `css/travel.css` (couleurs, hauteur du hero, etc.).

---

## Exécuter localement (npm)

1. Installer les dépendances :

   ```bash
   npm install
   ```

2. Lancer le serveur de développement (prend en charge rechargement automatique) :

   ```bash
   npm start
   ```

3. Ouvrir `http://localhost:3000/restaurant.html` ou `http://localhost:3000/travel.html`.

---

## Images locales

J'ai ajouté des images de substitution dans `assets/img/` (`restaurant-placeholder.svg`, `travel-placeholder.svg`). Si vous préférez des images réelles, remplacez les fichiers et ajustez les `src` dans les fichiers HTML.

Si vous voulez, je peux aussi :
- Ajouter des validations JS côté client pour les formulaires et un modal de confirmation. 🔧
- Ajouter une action GitHub pour lint HTML et un workflow de déploiement GitHub Pages. 💡
