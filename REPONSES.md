
# TP1 — Containerize Excuses-as-a-Service

## 1. Couches et cache

Les instructions FROM, WORKDIR, COPY package*.json
et RUN npm ci changent rarement.

COPY . . et RUN npm run build changent quand
le code source est modifié.

On copie package*.json avant le code source
pour éviter de réinstaller les dépendances
à chaque modification du code.

## 2. .dockerignore

Sans .dockerignore, Docker peut copier des
fichiers inutiles comme node_modules, dist,
.git et .env.

Cela augmente la taille du contexte de build
et peut exposer des informations sensibles.

## 3. Image vs conteneur

Une image est un modèle qui contient
l'application et ses dépendances.

Un conteneur est une instance de cette image.

Un conteneur arrêté reste sur la machine,
sauf si on utilise l'option --rm.

## 4. npm ci vs npm install

npm ci installe les versions exactes des
dépendances définies dans package-lock.json.

Cela permet d'avoir la même installation
dans différents environnements.

## 5. La taille

Une image de 400 Mo prend plus de place
et nécessite plus de bande passante.

Une image plus légère permet de réduire
le temps de transfert vers GHCR et Render.

## 6. Localhost

Dans un conteneur, localhost désigne
le conteneur lui-même.

PostgreSQL se trouve dans un autre conteneur.

On utilise donc db:5432 grâce au DNS
interne du réseau Docker excuses-net.

## Validation du déploiement

URL : https://excuses-as-a-service-t4i4.onrender.com

- /health : HTTP 200 OK
- /version : HTTP 200 OK
- /excuses/random : HTTP 200 OK
- Git SHA : ca0a8f9
- Base de données : Neon PostgreSQL
- Hébergement : Render
- Région de la base de données : Frankfurt

Tests réalisés le 08/12/2026.

## Partie C — Exercices facultatifs

### Docker Compose

Le fichier compose.yaml permet de gérer les deux
services app et db automatiquement.

Les services communiquent sur un réseau Docker.
Un volume assure la persistance des données PostgreSQL.

Le healthcheck permet de vérifier que PostgreSQL
est disponible avant de démarrer l'application.

### Optimisation des images

| Image | Taille disque | Taille du contenu |
|---|---:|---:|
| Initiale | 639 MB | 141 MB |
| Optimisée | 412 MB | 93.6 MB |

Réduction de la taille disque : 35,5 % (227 MB).

### Docker history

- Node.js : 167 MB
- Dépendances de production : 137 MB
- Application compilée : 160 KB

Le build multi-stage permet de conserver uniquement
les fichiers et les dépendances nécessaires.

### Sécurité

- L'application fonctionne avec l'utilisateur node.
- Le mot de passe est stocké dans un fichier .env.
- Le fichier .env est exclu de Git.
- Les permissions du fichier .env sont limitées à 600.

### Problème rencontré

Après la reconstruction du conteneur, l'application
ne pouvait plus se connecter à PostgreSQL.

Le mot de passe configuré était différent de celui
enregistré dans la base de données persistante.

Le problème a été corrigé sans supprimer les données.

### Validation finale

- Docker Compose : OK
- PostgreSQL : Healthy
- /health : OK
- /version : OK
- /excuses/random : OK
- Utilisateur : node
