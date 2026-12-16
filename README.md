# Vérificateur de pneumatiques — Prévisualisation

Ce dépôt public sert uniquement à prévisualiser l'interface web du projet.

## Confidentialité

- Le dépôt source principal reste privé : [pneumatiques-verificateur](https://github.com/startupsdz-lab/pneumatiques-verificateur).
- Ne jamais ajouter ici le référentiel Type 2 - VF, des documents administratifs, des photos/scans réels, des exports contenant des données métier, des identifiants, jetons ou clés.
- Le site GitHub Pages est public. Les fichiers JavaScript et CSS servis par le navigateur sont accessibles et inspectables.
- Cette prévisualisation ne doit être utilisée qu'avec des données fictives.

## Publication

Le workflow GitHub Actions `.github/workflows/pages.yml` extrait le fichier `pneumatiques-verificateur-preview.zip` et le publie sur GitHub Pages.

Pour déclencher le déploiement :
1. Activer GitHub Pages dans **Settings → Pages**.
2. Choisir **GitHub Actions** comme source de publication.
3. Ajouter le fichier ZIP de prévisualisation à la racine de la branche `main`.

Le site prévu sera : https://startupsdz-lab.github.io/pneumatiques-verificateur-preview/
