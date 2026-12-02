# Procédure de déploiement – Bizerte Voyages
## 1. Prérequis
- Git installé et un compte GitHub.
- Le dossier du site contenant `index.html`, `style.css` et `images/`.
- Une connexion internet (Bootstrap est chargé par CDN).

## 2. Étapes de mise en ligne
1. Ouvrir un terminal dans le dossier du site.
2. Initialiser le dépôt (une seule fois) : `git init`
3. Ajouter et valider les fichiers : `git add .` puis `git commit -m "Site Bootstrap responsive"`
4. Nommer la branche : `git branch -M main`
5. Sur GitHub, créer un dépôt public nommé `bizerte-voyages`, sans README.
6. Relier le dépôt : `git remote add origin https://github.com/nourchakroun-boop/bizerte-voyages.git`
7. Envoyer le code : `git push -u origin main`
8. Sur GitHub : Settings, puis Pages. Source « Deploy from a branch », branche `main`, dossier `/ (root)`, puis Save.
9. Attendre la coche verte dans l'onglet Actions.
10. Ouvrir l'adresse publiée : https://nourchakroun-boop.github.io/bizerte-voyages/

## 3. Vérification finale
Sur l'adresse publique (pas sur Live Server) : liens sans erreur 404, images affichées, poids de la page inférieur à 2 Mo, aucun défilement horizontal à 375 px et 1440 px, aucune erreur dans la Console (voir la checklist).

## 4. Retour arrière en cas de problème
1. Trouver le commit fautif : `git log --oneline`
2. L'annuler : `git revert <identifiant du commit>`
3. Envoyer : `git push`
4. GitHub Pages republie l'ancienne version en quelques minutes.

## 5. Mises à jour futures
Modifier les fichiers, puis `git add .`, `git commit -m "message clair"` et `git push`.