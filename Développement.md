
# Ressources à installer
- [Git](https://git-scm.com/downloads)
- [Docker](https://docs.docker.com/get-docker/)


# Lancer le projet en local

## Cloner le repo git

- Ouvrir le terminal dans le dossier où vous voulez stocker les fichiers du site (maj+clic droit -> ouvrir dans un terminal)
- `git clone https://github.com/insa-sh/insash_website.git` pour récupérer les fichiers

> Vous pouvez maintenant explorer l'arborescence du site

## Copier les fichiers de développement pour simuler une connexion à la base de données

- Pour lancer le docker, vous aurez besoin de copier des fichiers `.env` et d'un fichier de développement de la `base de données`. Ces fichiers ne sont pas dispos en ligne. Demandez-les nous, on vous les enverra ;) .


## Lancer Docker
- `git pull` pour récupérer la dernière version du site
- `docker compose build` pour construire l'image Docker du projet
- lancer `docker run -ti website-insash /bin/bash` pour ouvrir le terminal propre au projet sur Docker
- Exécuter  `npm install --legacy-peer-deps` puis `exit` (C'est pour installer les modules qui traitent la conversion du markdown en html)
- `docker compose up` pour lancer le projet

Si vous avez une erreur lors du lancement du site tentez de supprimer tous les containers de Docker (c'est facile via l'interface de docker) et relancez `docker compose up` 


## Visualiser le site

- Une fois le Docker lancé, vous pourrez voir le site ./insa.sh à l'adresse [http://localhost:4200](http://localhost:4200). Les modifications effectuées se mettent à jours en temps réel.