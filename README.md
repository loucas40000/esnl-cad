# ESNL-CAD
ESNL-CAD (Container Administration & Deployment) est une application web qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker.

Application web pédagogique qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker. Elle ne lance rien sur la machine de l'utilisateur : elle produit un texte (une commande, un diagnostic) que l'on copie ensuite pour l'utiliser avec Docker sur son poste.

L'application contient trois outils.

| Outil | Page | Rôle |
|---|---|---|
| Générateur de commande `docker run` | `docker-run.html` | Construit la commande en direct à partir des options choisies (image, ports, volumes, variables, redémarrage, réseau) et explique chaque élément. |
| Décodeur de nom d'image | `nom-image.html` | Décompose un nom d'image en registre, espace de noms, dépôt, étiquette et empreinte, en montrant les valeurs que Docker ajoute implicitement. |
| Vérificateur de Dockerfile | `dockerfile.html` | Signale les erreurs et les mauvaises pratiques courantes d'un Dockerfile, ligne par ligne. |

Les couleurs du bandeau et du pied de page (bleu `#254061`, orange `#eb6a07`) reprennent celles des modèles de présentation de l'ESNL. Elles sont définies au début de `src/css/style.css`.

C'est un site statique : du HTML, du CSS et du JavaScript, sans framework ni étape de compilation. En production, il est servi par un serveur Nginx dans un conteneur.

---
# Prérequis
---

| Outil | Version | Utilité |
|---|---|---|
| Docker (Docker Desktop sous Windows 11, ou Docker Engine sous WSL2/Ubuntu) | avec Docker Compose v2 (commande `docker compose`) | Construire l'image et lancer l'application. |
| Node.js | 22.13 ou plus récente (24 recommandée) | Lancer les tests automatisés. Facultatif : les tests peuvent aussi être lancés dans un conteneur (voir plus bas). |
| Un navigateur web | version récente | Utiliser l'application. |

---
# Structure du projet
---

```
esnl-cad/
├── src/                          code de l'application (seul dossier copié dans l'image)
│   ├── index.html                page d'accueil
│   ├── docker-run.html           page de l'outil 1
│   ├── nom-image.html            page de l'outil 2
│   ├── dockerfile.html           page de l'outil 3
│   ├── favicon.svg               icône de l'onglet
│   ├── img/
│   │   ├── logo-esnl.png         logo de l'école (bandeau)
│   │   └── logo-trentindev.png   logo trentinDev (pied de page)
│   ├── css/
│   │   └── style.css             mise en page commune
│   └── js/
│       ├── outils/               logique de chaque outil, sans affichage (testée automatiquement)
│       │   ├── docker-run.js
│       │   ├── nom-image.js
│       │   └── dockerfile.js
│       └── pages/                lien entre la logique et la page HTML (lecture des champs, affichage)
│           ├── docker-run-page.js
│           ├── nom-image-page.js
│           └── dockerfile-page.js
├── tests/                        tests automatisés, un fichier par outil
│   ├── docker-run.test.js
│   ├── nom-image.test.js
│   └── dockerfile.test.js
├── .github/
│   └── workflows/
│       └── ci-cd.yml             pipeline CI/CD (GitHub Actions) : intégration, image, déploiement
├── Dockerfile                    recette de l'image, en deux étapes : les tests, puis le serveur Nginx
├── compose.yaml                  lancement de l'application, avec des valeurs lues dans .env
├── .env.example                  modèle documenté du fichier .env (variables de lancement)
├── deploy.sh                     déploiement réel : connexion au registre, téléchargement de l'image, lancement, vérifications
├── eslint.config.js              règles d'analyse du code JavaScript (lint)
├── .dockerignore                 fichiers exclus de la construction de l'image
├── .gitignore                    fichiers exclus du dépôt Git (dont .env)
├── package.json                  nom, version, commandes de test et de lint, dépendances de développement
├── package-lock.json             versions exactes des dépendances, installées par npm ci
└── README.md
```

La séparation entre `js/outils/` et `js/pages/` est volontaire. Les fichiers de `js/outils/` ne contiennent que des calculs : ils reçoivent des données et renvoient un résultat, sans toucher à la page. C'est ce qui permet de les tester automatiquement, sans navigateur.

---
# Lancer l'application
---

## Avec Docker (méthode de production)

▶️ Se placer dans le dossier du projet, puis créer le fichier de configuration `.env` à partir du modèle (une seule fois) :

```bash
cp .env.example .env
```

Le fichier `.env` contient les valeurs propres à la machine. Il n'est jamais envoyé sur GitHub (il figure dans `.gitignore`) ni copié dans l'image (il figure dans `.dockerignore`). Compose le lit automatiquement :

| Variable | Valeur par défaut | Rôle |
|---|---|---|
| `ESNL_CAD_PORT` | `8080` | port de la machine sur lequel l'application est publiée |
| `ESNL_CAD_IMAGE` | `esnl-cad` | nom de l'image Docker |
| `ESNL_CAD_TAG` | `local` | étiquette (version) de l'image |

Sans fichier `.env`, `compose.yaml` utilise ces valeurs par défaut. Une variable définie dans le terminal l'emporte sur le fichier `.env` (par exemple `ESNL_CAD_PORT=8082 docker compose up -d`). La commande `docker compose config` affiche la configuration une fois les variables remplacées.

▶️ Construire l'image et démarrer le conteneur :

```bash
docker compose up -d --build
```

▶️ Vérifier l'état du conteneur :

```bash
docker compose ps
```

La colonne `STATUS` doit afficher `healthy` au bout de quelques secondes : cela signifie que le contrôle de santé défini dans le `Dockerfile` a vérifié que la page répond.

▶️ Ouvrir http://localhost:8080 dans un navigateur (ou le port choisi dans `ESNL_CAD_PORT`).

▶️ Arrêter et supprimer le conteneur :

```bash
docker compose down
```

## Sans Docker (pour un essai rapide)

▶️ Ouvrir le fichier `src/index.html` directement dans un navigateur, par un double-clic.

Toutes les fonctions sont disponibles, mais le bouton de copie utilise une méthode de repli, car les navigateurs limitent l'accès au presse-papiers pour les pages ouvertes depuis un fichier.

---
# Lancer les tests
---

Les tests vérifient la logique des trois outils (35 tests au total). Ils doivent tous réussir avant toute mise en production.

▶️ Avec Node.js installé sur la machine, installer les dépendances exactes, vérifier le code avec ESLint, puis lancer les tests :

```bash
npm ci
npm run lint
npm test
```

Le lint ne doit signaler aucune erreur.

▶️ Sans Node.js, dans un conteneur temporaire :

```bash
docker run --rm -v "$PWD":/app -w /app node:24-alpine npm test
```

Le résumé final contient notamment les lignes suivantes. Les tests ont réussi quand la ligne `fail` vaut 0 :

```
ℹ tests 35
ℹ pass 35
ℹ fail 0
```

Les tests sont aussi exécutés à chaque construction de l'image, dans l'étape `tests` du `Dockerfile` : une image ne peut pas être produite si un test échoue. Avec `docker compose build --progress=plain`, le journal affiche la sortie des tests ; on vérifie toujours la ligne `tests 35`, et pas seulement la réussite de la construction (un pipeline peut rester vert alors qu'aucun test n'a été exécuté).

Le fichier `tests/dockerfile.test.js` contient un test particulier : il applique le vérificateur au `Dockerfile` du projet lui-même. Si une modification du `Dockerfile` introduit une mauvaise pratique, ce test échoue.

---
# Image de production
---

Le `Dockerfile` est multistage : il contient deux étapes, et seule la dernière forme l'image finale.

| Étape | Image de départ | Ce qu'elle fait | Va en production |
|---|---|---|---|
| `tests` | `node:24-alpine` | installe les dépendances (`npm ci`), copie le projet et exécute les tests (`npm test`) | non |
| finale | `nginxinc/nginx-unprivileged:1.30-alpine` | reçoit le dossier `src/` depuis l'étape `tests` (`COPY --from=tests`) et le sert avec Nginx | oui |

L'instruction `COPY --from=tests` relie les deux étapes : sans elle, Docker n'exécuterait pas l'étape `tests`. L'image finale ne contient ni Node.js, ni `node_modules`, ni les tests : elle est environ trois fois plus légère que l'étape `tests` (90 Mo contre 274 Mo sur le disque), et chaque logiciel absent est une faille possible en moins.

Les points à retenir de l'image finale :

| Élément | Valeur | Raison |
|---|---|---|
| Image de base | `nginxinc/nginx-unprivileged:1.30-alpine` | Version précise de Nginx, variante légère (Alpine), qui fonctionne sans droits d'administrateur. |
| Contenu copié | dossier `src/` uniquement, depuis l'étape `tests` | Les tests, les outils de développement et la documentation ne vont pas en production. |
| Utilisateur | `101` (utilisateur `nginx`) | Le conteneur ne tourne pas en root. |
| Port exposé | `8080` | Port d'écoute configuré par l'image de base, à la place du port 80 habituel de Nginx. |
| Contrôle de santé | requête sur `http://127.0.0.1:8080/` toutes les 30 secondes | Docker sait si l'application répond, et pas seulement si le conteneur tourne. |

## Pourquoi `USER 101`

Sans instruction `USER`, les programmes d'un conteneur s'exécutent en root (identifiant 0), qui est aussi l'identifiant 0 de la machine hôte, seulement limité par l'isolement de Docker. Avec `USER 101`, le serveur tourne avec l'utilisateur `nginx`, sans privilèges. On l'a vérifié :

- `docker exec esnl-cad id` affiche `uid=101(nginx)`, et `docker exec esnl-cad ps -o user,pid,comm` montre que tous les processus, y compris le processus principal (numéro 1), appartiennent à `nginx` ;
- un attaquant qui prendrait la main sur le serveur ne pourrait pas modifier le site : `docker exec esnl-cad touch /usr/share/nginx/html/pirate.html` répond `Permission denied`, car les fichiers appartiennent à root et ne sont que lisibles par l'utilisateur 101 ;
- la même tentative dans un conteneur lancé en root (`docker run --rm --user 0 ...`) réussit : c'est exactement ce que `USER 101` empêche.

## Pourquoi `.dockerignore`

Le fichier `.dockerignore` exclut des fichiers du contexte de construction : un fichier exclu ne peut pas arriver dans l'image, même si une instruction `COPY` le désigne par erreur. Il est indispensable ici, car l'étape `tests` copie tout le projet (`COPY . .`). Il exclut :

| Entrée | Raison |
|---|---|
| `.git` | l'historique du dépôt, qui peut contenir d'anciennes versions de fichiers sensibles |
| `node_modules` | les dépendances de la machine, lourdes, qui écraseraient celles installées par `npm ci` |
| `*.md` | la documentation, inutile dans l'image |
| `.env` | la configuration de la machine, qui peut contenir des valeurs sensibles |

Il n'exclut pas le dossier `tests` : sinon l'étape `tests` n'aurait rien à exécuter, et `npm test` réussirait avec `tests 0`. Sans `.dockerignore`, Docker reçoit environ 12,75 Mo ; avec lui, environ 140 ko.

## Construire et lancer l'image

▶️ Construire l'image seule, sans la lancer :

```bash
docker build -t esnl-cad:1.0.0 .
```

Cette commande exécute aussi les tests (étape `tests`) : si l'un d'eux échoue, la construction s'arrête avec le message `failed to solve: process "/bin/sh -c npm test" did not complete successfully: exit code: 1` et aucune image n'est produite.

▶️ Lancer l'image sans Docker Compose :

```bash
docker run -d --name esnl-cad -p 8080:8080 esnl-cad:1.0.0
```

---
# Ajouter un outil
---

Chaque outil suit la même organisation en quatre fichiers. Pour ajouter un outil nommé par exemple `mon-outil` :

| Fichier | Rôle |
|---|---|
| `src/js/outils/mon-outil.js` | La logique, sur le modèle de `nom-image.js` : une fonction qui reçoit la saisie et renvoie un résultat. |
| `tests/mon-outil.test.js` | Les tests de cette logique, sur le modèle de `nom-image.test.js`. |
| `src/mon-outil.html` | La page, sur le modèle de `nom-image.html`, qui charge les deux scripts ci-dessous. |
| `src/js/pages/mon-outil-page.js` | La lecture des champs de la page et l'affichage du résultat. |

Il faut ensuite ajouter le lien vers la nouvelle page dans le menu de chaque fichier HTML, et une carte sur la page d'accueil `src/index.html`.

---
# Pipeline CI/CD
---

Le pipeline est décrit dans `.github/workflows/ci-cd.yml` et s'exécute avec GitHub Actions.

## Déclenchement

| Événement | Jobs exécutés |
|---|---|
| Push sur `main` | Intégration, Image (avec publication), Déploiement |
| Pull request vers `main` | Intégration, Image (sans publication) |

## Jobs

| Job | Étapes | Condition |
|---|---|---|
| Intégration | installation des dépendances (`npm ci`), lint (`npm run lint`), tests (`npm test`) | toujours |
| Image | construction de l'image multistage, analyse des vulnérabilités avec Trivy (rapport non bloquant sur les niveaux CRITICAL et HIGH), publication sur GitHub Container Registry | après la réussite d'Intégration ; publication sur push uniquement |
| Déploiement | exécution de `deploy.sh` : téléchargement de l'image, lancement du conteneur, attente de l'état `healthy`, vérification de la page d'accueil | après la réussite d'Image, sur push uniquement |

Chaque job ne démarre que si le précédent a réussi : une erreur de lint, un test en échec ou une image qui ne se construit pas empêchent la publication et le déploiement.

## Image publiée

L'image est publiée sous le nom `ghcr.io/loucas40000/esnl-cad`, avec l'étiquette `sha-` suivie des 7 premiers caractères du commit qui l'a produite. Les versions publiées sont visibles dans la rubrique « Packages » du dépôt.

## Secrets nécessaires

| Secret | Contenu | Utilisé par |
|---|---|---|
| `GHCR_TOKEN` | jeton personnel GitHub (classic) avec la seule portée `read:packages` | `deploy.sh`, pour télécharger l'image |

Le job Image publie avec le jeton automatique `GITHUB_TOKEN`, qui ne demande aucune configuration.

## Déployer à la main

▶️ Depuis le dossier du projet, avec Docker et le jeton :

```bash
export GHCR_USER=loucas40000
read -rs GHCR_TOKEN
export GHCR_TOKEN
bash deploy.sh ghcr.io/loucas40000/esnl-cad sha-d56b3a6
```

Le script s'arrête avec un code d'erreur si le conteneur n'atteint pas l'état `healthy` ou si la page d'accueil ne répond pas.

## Points de contrôle vérifiés

Le pipeline arrête réellement ce qui ne doit pas être déployé. Chaque cas a été provoqué puis corrigé sur `main` (voir l'onglet « Actions ») :

| Erreur provoquée | Job qui échoue | Étape | Image publiée | Déploiement |
|---|---|---|---|---|
| Un test échoue | Intégration | Tests | non | ignoré |
| Vulnérabilité critique (analyse rendue bloquante) | Image | Analyser les vulnérabilités | non | ignoré |
| Contrôle de santé faux (port 8081) | Déploiement | Déployer | oui | en échec |

L'analyse de Trivy reste informative (`exit-code: 0`) : les vulnérabilités signalées viennent de l'image de départ Nginx, que l'équipe ne peut pas corriger elle-même. Le rapport est affiché dans le résumé de chaque exécution.
