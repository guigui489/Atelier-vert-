# Atelier Vert — Vercel Ready

Projet corrigé pour GitHub + Vercel.

## Modifications effectuées
- Tous les chemins d’images sont maintenant relatifs au projet : `./images/nom-du-fichier`.
- Suppression/remplacement des chemins locaux Windows éventuels.
- Normalisation des noms d’images pour éviter les problèmes de majuscules/minuscules sur Vercel.
- Vérification des références dans `index.html`, `style.css` et `script.js`.
- Ajout d’un `vercel.json` minimal.

## Images renommées
{}

## Résultat de vérification
Références images manquantes après correction : 0

## Déploiement
1. Envoie tous les fichiers à la racine du dépôt GitHub.
2. Vérifie que le dossier `images` est bien présent.
3. Sur Vercel : Framework `Other`, Build Command vide, Output Directory vide ou `.`.
