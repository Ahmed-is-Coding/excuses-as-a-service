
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

---

# TP2 — Pipeline CI/CD

## Partie B — Sous le capot

### 1. actions/checkout et actions/setup-node

actions/checkout permet de récupérer les fichiers
du dépôt GitHub sur le runner.

actions/setup-node configure la version de Node.js
utilisée par le pipeline, dans notre cas Node.js 24.

Sans checkout, npm ci ne peut pas accéder aux
fichiers package.json et package-lock.json.

Sans setup-node, la version de Node.js disponible
sur le runner pourrait être différente de celle
attendue par le projet.

### 2. sha-... vs latest

Un tag basé sur le SHA permet d'associer une image
Docker à un commit précis du dépôt.

Le tag latest peut changer et ne permet pas
d'identifier facilement une version précédente.

Avec les tags sha-..., on peut retrouver une
ancienne image sur GHCR et la redéployer sur Render
sans reconstruire l'application.

### 3. GITHUB_TOKEN vs PAT

GITHUB_TOKEN est généré automatiquement par GitHub
Actions pour le job. Sa durée de vie est limitée
et ses permissions sont configurables.

Un PAT est créé manuellement par un utilisateur
et peut rester valide plus longtemps.

GITHUB_TOKEN évite de stocker un jeton personnel
dans les secrets du dépôt pour publier les images.

Dans notre pipeline, packages: write autorise
la publication sur GHCR. Le dépôt doit également
avoir accès au package concerné.

### 4. Secrets et variables

RENDER_DEPLOY_HOOK est un secret car son URL
permet de déclencher un déploiement sur Render.

APP_URL est une variable car l'adresse de
l'application est publique.

Si le deploy hook est exposé, une personne
pourrait déclencher des déploiements non autorisés.

Il faut alors régénérer le hook dans Render
et mettre à jour le secret dans GitHub.

Le webhook Discord est également un secret.

### 5. CI vs CD

La CI correspond au job test qui installe les
dépendances, vérifie le code, compile l'application
et exécute les tests unitaires et E2E.

La CD correspond à la construction et publication
de l'image, puis à son déploiement sur Render.

La livraison continue prépare une version
déployable, mais la mise en production nécessite
une décision ou une action manuelle.

Le déploiement continu met automatiquement
en production les modifications validées.

Notre pipeline utilise le déploiement continu,
car après un merge sur main et la réussite des
tests, le déploiement est automatique.

### 6. if: failure()

La condition failure() permet d'exécuter le job
notify-ko lorsqu'un job précédent échoue.

Sans cette condition au niveau du job, celui-ci
serait normalement ignoré en cas d'échec
d'une dépendance.

Si failure() était uniquement placé dans un step,
le job pourrait être ignoré avant même
l'exécution de ce step.

Le job notify-ok informe l'équipe lorsque
le déploiement réussit.

## Validation du pipeline

- Workflow GitHub Actions : opérationnel
- Tests unitaires et E2E : OK
- Service PostgreSQL temporaire : OK
- Échec volontaire et correction : testés
- Construction automatique de l'image : OK
- Publication sur GHCR : OK
- Déploiement automatique sur Render : OK
- Vérification du SHA avec /version : OK
- Retour arrière (rollback) : testé
- Notifications Discord : OK

## Problèmes rencontrés et solutions

### Synchronisation Git

Le push a été refusé car la branche distante
contenait des modifications absentes en local.

La commande git pull --rebase a permis
de synchroniser les modifications.

### Authentification PostgreSQL

Un mauvais mot de passe dans DATABASE_URL
provoque un échec des tests E2E.

La correction du mot de passe a permis
de rétablir le fonctionnement du pipeline.

### Permissions GHCR

Le login GHCR fonctionnait, mais la publication
échouait avec permission_denied: write_package.

Le problème a été corrigé en donnant au dépôt
les permissions Write dans Manage Actions access
des paramètres du package GHCR.

## Liens du projet

- Dépôt GitHub :
  https://github.com/Ahmed-is-Coding/excuses-as-a-service

- Application :
  https://excuses-as-a-service-t4i4.onrender.com

- Pipeline :
  https://github.com/Ahmed-is-Coding/excuses-as-a-service/actions

### Constat

- Pipeline : #23
- Pull request : #8
- Branche : sabotage-01
- Job en échec : test
- Code de sortie : 1
- Fichier fautif : src/excuses/excuses.service.ts
- Ligne : 35
- Durée du pipeline : 40 secondes

Le patch modifie l'incrémentation du nombre de votes.
Au lieu d'ajouter un vote, l'application en ajoute deux.

Code initial : excuse.votes += 1;
Code modifié : excuse.votes += 2;

Erreur exacte du test :
[Insérer ici le message du log GitHub Actions]

Le job security réussit car aucun secret n'a été
introduit dans le code.

Les jobs image-pr, image et deploy sont ignorés.
La notification d'échec est envoyée sur Discord.

### Comparaison avec la prédiction

Ma prédiction était correcte. Le job test a détecté
une régression fonctionnelle avant la construction
et le déploiement de l'image.

La modification est syntaxiquement valide.
Un lint ou un scanner de vulnérabilités ne suffit
donc pas à détecter cette erreur de logique métier.

### Résolution

La pull request est fermée sans être fusionnée.
La branche main et la production restent inchangées.

## A2.1 — Sabotage 02 : Dépendance vulnérable

### Prédiction

Je pense que les tests fonctionnels vont réussir,
car une dépendance vulnérable ne provoque pas
nécessairement une erreur de fonctionnement.

Gitleaks devrait également réussir.

Le job image-pr devrait échouer pendant le scan
Trivy si la dépendance introduite contient une
vulnérabilité HIGH ou CRITICAL détectable.

Aucune image ne devrait être publiée sur GHCR
et aucun déploiement ne devrait être effectué.

### Constat

À compléter après l'exécution du pipeline.

## A2.1 — Sabotage 03 : Secret exposé

### Prédiction

Je pense que le job security va échouer,
car Gitleaks devrait détecter un secret
présent dans les fichiers du dépôt.

Les tests fonctionnels devraient réussir,
car la présence d'un secret ne provoque pas
nécessairement une erreur applicative.

Les jobs image-pr, image et deploy devraient
être ignorés.

Une notification d'échec devrait être
envoyée sur Discord.

### Constat

À compléter après l'exécution du pipeline.
