# Carnet du pêcheur — Vente directe

Application web (installable en PWA) pour vendre les poissons, crustacés et coquillages pêchés : plus de 100 espèces de France métropolitaine avec prix au kg modifiables, saisie taille/poids, promos, ticket de vente et journal de la marée du jour.

Toutes les données restent uniquement dans le navigateur (aucun serveur, aucune base de données).

## Déployer sur GitHub Pages

1. Crée un nouveau dépôt sur GitHub (public), par exemple `carnet-du-pecheur`.
2. Ajoute tous les fichiers de ce dossier à la racine du dépôt (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`) :
   - Depuis le site GitHub : **Add file → Upload files**, glisse les fichiers, puis **Commit changes**.
3. Va dans **Settings → Pages**.
4. Dans **Build and deployment**, choisis **Source : Deploy from a branch**, branche `main`, dossier `/ (root)`. Sauvegarde.
5. Après 1-2 minutes, le site est en ligne à l'adresse indiquée en haut de la page (du type `https://<ton-pseudo>.github.io/carnet-du-pecheur/`).

## Installer sur ton téléphone

Une fois le site en ligne, ouvre le lien sur ton téléphone puis :
- **Android (Chrome)** : menu ⋮ → « Ajouter à l'écran d'accueil ».
- **iPhone (Safari)** : bouton Partager → « Sur l'écran d'accueil ».

L'app s'ouvrira ensuite comme une vraie application, avec l'icône sur ton écran d'accueil, et fonctionnera même sans réseau une fois chargée une première fois.

## Modifier le carnet

Toutes les espèces et leurs prix par défaut sont dans `index.html`, dans le tableau JavaScript `let species = [...]` (recherche ce texte dans le fichier). Chaque ligne suit ce format :

```js
{id:'sar', name:'Sar commun', price:14, zone:'med', rock:true},
```

- `zone` : `'med'`, `'atl'`, `'douce'` ou `'both'`
- `rock: true` : classe l'espèce dans le filtre « Poissons de roche »
- `type: 'crustace'` : classe l'espèce dans le filtre « Crustacés »

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (HTML/CSS/JS en un seul fichier) |
| `manifest.json` | Déclaration PWA (nom, icône, couleurs) pour l'installation sur téléphone |
| `sw.js` | Service worker — met l'app en cache pour un fonctionnement hors-ligne |
| `icon.svg` | Icône de l'app |
