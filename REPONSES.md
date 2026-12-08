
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
