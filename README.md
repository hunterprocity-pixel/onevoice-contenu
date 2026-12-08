# onevoice-contenu

Contenu en ligne de l'application OneVoice Advent : verset du jour, pensée du
jour et images d'arrière-plan. Ce dépôt est **public** : n'y mettre aucun mot de
passe, aucune clé, aucune donnée personnelle, et seulement des images dont on a
le droit de diffusion.

Seule exception : les coordonnées de l'éditeur dans les textes légaux.

## Organisation

    manifest.json              version et liste des fichiers
    data/versets_du_jour.json  [{ "jour": "MM-JJ", "reference": "Jean 3:16", "theme": "…" }]
    data/pensees_du_jour.json  [{ "jour": "MM-JJ", "texte": "…", "auteur": "…", "source": "…", "theme": "…" }]
    data/images.json           liste des images
    images/<categorie>/        fichiers des images
    legal/                     textes légaux publiés (GitHub Pages), générés depuis
                               le projet : python tool/legal/build_html.py

## manifest.json

    {
      "version": 1,
      "fichiers": ["data/versets_du_jour.json", "data/pensees_du_jour.json", "data/images.json"]
    }

## images.json

    [
      {
        "url": "images/verset/aube.webp",
        "categorie": "verset",
        "credit": "Photo : nom de l'auteur",
        "lien_credit": "https://…"
      }
    ]

`url` : chemin dans ce dépôt ou adresse complète `https://…`. `categorie` :
`verset`, `pensee`, `bible`, `ja`, `hymnes` ou `communaute`. `credit` et
`lien_credit` sont facultatifs.

## Règle

**Augmenter `version` dans `manifest.json` à chaque modification**, sinon
l'application ne relit rien.
