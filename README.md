# onevoice-contenu

Contenu en ligne de l'application OneVoice Advent : verset du jour, pensée du
jour et images d'arrière-plan. Ce dépôt est **public** : n'y mettre aucun mot de
passe, aucune clé, aucune donnée personnelle, et seulement des images dont on a
le droit de diffusion.

Seule exception : les coordonnées de l'éditeur dans les textes légaux.

## Organisation

    manifest.json                    version + chemin, taille et SHA-256 de chaque fichier
    manifest.sig                     signature Ed25519 de manifest.json
    data/versets_du_jour_360.json    { meta, categories, versets: [360 entrées, jour 1 à 360] }
    data/pensees_du_jour_360.json    { meta, categories, pensees: [360 entrées, jour 1 à 360] }
    data/images.json                 liste des images
    images/<categorie>/              fichiers des images
    legal/                           textes légaux publiés (GitHub Pages)

**Ne rien modifier à la main sans re-signer** : l'application refuse un contenu dont la
signature ou les empreintes ne correspondent pas. Procédure complète (en français) :
`docs/procedure_contenu.md` du projet de l'application. La clé privée n'est jamais dans ce dépôt.

## images.json

    [
      {
        "url": "images/verset/aube.webp",
        "categorie": "verset",
        "credit": "Photo : nom de l'auteur",
        "lien_credit": "https://…"
      }
    ]

`url` : chemin dans ce dépôt (jamais l'adresse d'un autre site). `categorie` :
`verset`, `pensee`, `bible`, `ja`, `hymnes`, `communaute` ou `media`. `credit` et
`lien_credit` sont facultatifs.

## Règle

À chaque modification : `dart run tool/contenu/contenu.dart signer --depot .` depuis le projet
de l'application (augmente la version et signe), puis commit et push.
