# Mes applis

La page d'accueil de toutes les applis pour réviser et jouer : **https://lechampdelaurore-boop.github.io/**

Une petite mascotte kawaii originale (Pompon, ou le compagnon choisi par l'enfant) dit bonjour à l'enfant par son prénom, puis chaque appli apparaît sous forme de grande carte à toucher.

## Profil : prénom et compagnon

À la première ouverture, une petite fenêtre demande le prénom de l'enfant, puis lui fait choisir son compagnon : Pompon ou une des 30 créatures des applis. L'accueil affiche ensuite « Coucou <prénom> ♥ » avec ce compagnon. Le bouton ⚙ permet de les changer. Tout reste dans le navigateur de l'appareil (clé `marc.profil`, partagée par toutes les applis du site) ; le prénom n'est jamais envoyé sur internet.

## Ajouter une appli : rien à faire ici

La liste se met à jour toute seule. À chaque ouverture, la page demande à GitHub les dépôts publics publiés sur GitHub Pages, puis garde ceux dont la page contient :

```html
<meta name="appli-marc" content="oui">
```

(ou qui portent le sujet GitHub `appli-marc`). Le nom, la description, l'icône et la couleur sont lus dans le `manifest.webmanifest` de l'appli. Une appli créée il y a moins de 7 jours porte un badge « Nouveau ! ». La dernière liste est gardée dans le navigateur pour fonctionner hors ligne.

### Ranger l'appli dans un thème

L'accueil range les applis par thème, dans des blocs fermés au départ qui s'ouvrent d'un toucher (un seul ouvert à la fois). Une appli choisit son thème avec une deuxième balise :

```html
<meta name="appli-theme" content="ecrire">
```

Thèmes possibles : `lire` (Lire et réciter), `ecrire` (Écrire sans fautes), `maths` (Maths), `monde` (Découvrir le monde), `anglais` (Anglais, pastille aux deux drapeaux dessinés). Sans balise ou avec un thème inconnu, l'appli va dans « Autres applis ». Pour les applis plus anciennes, le thème est donné dans `THEME_PAR_DEFAUT` (dans `index.html`) ; la balise de l'appli gagne toujours. Pour ajouter un thème, compléter `THEMES` dans `index.html` (un emoji, ou une pastille dessinée dans `PASTILLES`).

La bulle du compagnon propose la dernière appli ouverte depuis l'accueil (« On continue … ? »).

Pour qu'une nouvelle appli soit propre :

- `manifest.webmanifest` avec `id`, `name`, `short_name`, `description`, `start_url` et `scope` à `./`, `display: standalone`, icônes PNG 192 et 512 (`any`) et une icône `maskable` ;
- `sw.js` (hors ligne) et `<link rel="apple-touch-icon">` pour l'iPhone ;
- un bouton « 🏠 Mes applis » qui renvoie vers `/` (sur iPhone en plein écran, il n'y a pas de bouton retour).

## Installer sur un téléphone

Installer l'accueil une seule fois (Chrome sur Android : bouton « Mettre sur l'écran d'accueil » ou menu ⋮ puis « Installer l'application » ; Safari sur iPhone : Partager puis « Sur l'écran d'accueil »). Toutes les applis s'ouvrent ensuite en plein écran depuis l'accueil. Chaque appli peut aussi s'installer seule.

## Compteur de visites

Chaque page (l'accueil et chaque appli) envoie un signal anonyme à [GoatCounter](https://www.goatcounter.com) quand elle s'ouvre avec internet : l'adresse de la page, son titre, la page d'où l'on vient et la taille de l'écran. Pas de cookie, pas de prénom, rien sur les progrès. Hors connexion, rien n'est envoyé et l'appli marche pareil. Le tableau des visites (par appli, par jour, par heure) est sur lechampdelaurore.goatcounter.com, réservé au propriétaire du compte.

Pour qu'un appareil ne soit plus compté (celui des parents, par exemple), ouvrir une fois https://lechampdelaurore-boop.github.io/#sans-compteur : cela vaut pour toutes les applis de ce navigateur. `#avec-compteur` annule. Les tests automatiques ne sont pas comptés.

## Fichiers

- `index.html` : toute la page (HTML, CSS et JavaScript, sans bibliothèque). Rien n'est envoyé sur internet, à part la lecture de la liste publique des dépôts sur l'API GitHub et le compteur de visites anonyme (voir plus bas).
- `sw.js` et `manifest.webmanifest` : installation et hors ligne. Le service worker couvre tout le site mais ne s'occupe que des fichiers de l'accueil et des icônes affichées (`?hub=1`) ; chaque appli garde son propre `sw.js`. Après une modification, changer la valeur de `CACHE` dans `sw.js`.
- `icons/` : icônes de Pompon ; `fonts/` : polices Fredoka et Nunito (licence SIL Open Font License, voir `OFL-*.txt`).
- `tests/en-ligne.cjs` et `.github/workflows/test-en-ligne.yml` : après chaque mise en ligne, et chaque matin, GitHub ouvre le vrai site dans Chrome au format téléphone (5 tailles) et vérifie que l'accueil liste les applis, puis que l'accueil et chaque appli sont installables (avis de Chrome, manifeste, icônes, service worker), sans erreur console, et se rouvrent hors ligne. Résultat et captures dans l'onglet Actions. Lancement local : `npm install --no-save playwright && node tests/en-ligne.cjs`.
