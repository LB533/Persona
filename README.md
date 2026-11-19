# Persona

**Persona** est un produit conçu avec **n8n** qui propose à chaque utilisateur une
**newsletter personnalisée** : il choisit ses sujets et l'heure qui lui convient, puis reçoit
par email une sélection d'actualités récentes, avec un résumé et un lien pour chaque article.

Tout se pilote depuis un **chatbot**.

## Sommaire

1. [Architecture](#architecture)
2. [Prérequis](#prérequis)
3. [Installation](#installation)
4. [Data tables](#data-tables)
5. [Credentials](#credentials)
6. [Importer et configurer les workflows](#importer-et-configurer-les-workflows)
7. [Utiliser le chatbot](#utiliser-le-chatbot)
8. [Tester rapidement un envoi planifié](#tester-rapidement-un-envoi-planifié)
9. [Sécurité](#sécurité)
10. [RGPD](#rgpd)
11. [Documentation du projet](#documentation-du-projet)
12. [Problèmes fréquents](#problèmes-fréquents)
13. [Limites connues](#limites-connues)

---

## Architecture

Deux workflows, qui communiquent par la Data table `Users` et par un appel direct pour l'envoi
à la demande.

```text
┌───────────────────────────────┐            ┌──────────────────────────────────────┐
│ Workflow 1 : Chatbot          │            │ Workflow 2 : Newsletter              │
│ « Persona - Chatbot and       │            │ « Persona-Wokflow-newsletter »       │
│   Authentication 2 »          │            │                                      │
│                               │            │ Déclencheur A : Schedule Trigger     │
│ Chat Trigger                  │  écrit     │   (chaque minute) → utilisateurs     │
│  - inscription / connexion    │ ─────────► │   dont c'est l'heure                 │
│  - sujets, heure, abonnement  │  Users     │ Déclencheur B : appel du workflow 1  │
│  - suppression du compte      │            │   (commande /newsletter)             │
│  - /newsletter ───────────────┼──────────► │                                      │
└───────────────────────────────┘  appel     │ RSS → tri → IA → email               │
                                             └──────────────────────────────────────┘
```

**Pourquoi un Schedule Trigger en plus du Chat Trigger ?** Toutes les fonctionnalités
utilisateur passent par le **Chat Trigger**. Le Schedule Trigger est un simple minuteur interne,
indispensable parce que personne n'écrit au chatbot à l'heure d'envoi. Le produit reste
entièrement utilisable sans lui : `/newsletter` envoie la newsletter immédiatement.

Détails : [Doc/NEWSLETTER.md](Doc/NEWSLETTER.md) et [Doc/USER_GUIDE.md](Doc/USER_GUIDE.md).

---

## Prérequis

| Outil | Version testée | Rôle |
|---|---|---|
| Docker et Docker Compose | Docker Compose v2 | Lancer n8n |
| n8n | 2.45.7 | Moteur des workflows (image officielle, lancée par la stack du dépôt) |
| Ollama | dernière version | Faire tourner l'IA en local |
| Modèle `mistral:7b` | – | Résumé des articles |
| Un compte SMTP | Brevo (gratuit) ou Gmail | Envoi des newsletters |

**Matériel :** `mistral:7b` demande environ 8 Go de RAM libre. Sans carte graphique, la rédaction
d'une newsletter prend de une à plusieurs minutes. Aucun nœud communautaire n'est nécessaire :
tout repose sur les nœuds officiels de n8n.

---

## Installation

### 1. Installer Ollama et le modèle

Installez Ollama depuis [ollama.com](https://ollama.com), puis :

```bash
ollama pull mistral:7b
ollama list        # mistral:7b doit apparaître
```

**Linux uniquement.** n8n tourne dans Docker : Ollama doit écouter sur toutes les interfaces.

```bash
sudo systemctl edit ollama
```

Ajoutez :

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

Puis `sudo systemctl restart ollama`. Ne laissez pas le port `11434` accessible depuis un réseau public.

### 2. Préparer et lancer n8n

Le dossier [n8n/](n8n/) contient la stack Docker (n8n, runners pour les nœuds Code, SearXNG).

```bash
cd n8n
cp .env.example .env
```

Dans `.env`, remplacez chaque valeur `CHANGE_ME_x` par un secret aléatoire. Les variables d'un même
groupe (A, B, C) doivent avoir **la même valeur** :

```bash
openssl rand -hex 24      # à lancer une fois par CHANGE_ME_1 … CHANGE_ME_5
```

Le fichier `.env` est ignoré par git : ne le commitez jamais.

**Deux réglages à ajouter au service `n8n` de `n8n/compose.yml`** (ils ne sont pas dans la
version du dépôt) :

```yaml
  n8n:
    environment:
      - NODE_FUNCTION_ALLOW_BUILTIN=crypto     # hachage scrypt des mots de passe
    extra_hosts:
      - "host.docker.internal:host-gateway"    # joindre Ollama depuis le conteneur (Linux)
```

Si votre `compose.yml` contient déjà un bloc `environment` ou `extra_hosts` pour `n8n`, ajoutez
simplement ces lignes à l'intérieur. Les nœuds Code s'exécutent aussi dans le service `runners` :
si l'inscription échoue avec une erreur sur `crypto`, ajoutez la même variable
`NODE_FUNCTION_ALLOW_BUILTIN=crypto` au service `runners`.

Lancez la stack :

```bash
docker compose up -d
docker compose ps       # tous les services « Up » ; sandbox-certs « Exited » est normal
```

Ouvrez <http://localhost:5678> et créez le compte propriétaire n8n (le prénom et le nom ne servent
qu'à l'affichage). Si le premier lancement échoue avec `TLS handshake timeout` sur `ghcr.io`,
c'est un problème réseau : relancez `docker compose up -d`.

> Les workflows et les Data tables sont stockés dans le volume Docker `n8n-data`.
> N'utilisez pas `docker compose down -v` : l'option `-v` supprime ce volume.

---

## Data tables

Les Data tables **ne font pas partie de l'export des workflows**. Créez-les dans n8n
(onglet **Data tables** → **Create Data table**) **avant** d'importer les workflows, avec
exactement ces noms (majuscule initiale) et ces colonnes.

### `Users`

| Colonne | Type | Rôle |
|---|---|---|
| `userId` | string | Identifiant unique (UUID) |
| `email` | string | Identifiant de connexion et adresse d'envoi |
| `hashPassword` | string | `sel:hash` du mot de passe (`scrypt`), jamais en clair |
| `topics` | string | Sujets, séparés par des virgules (ex. `ia,espace`) |
| `preferredTime` | string | Heure d'envoi `HH:mm`, heure de La Réunion |
| `suscribed` | boolean | Abonnement à la newsletter (orthographe du workflow, à conserver) |
| `failCount` | number | Échecs de connexion consécutifs |
| `lockedUntil` | date | Fin du verrouillage après 5 échecs |

### `Sessions`

| Colonne | Type | Rôle |
|---|---|---|
| `sessionId` | string | Identifiant de session du Chat Trigger |
| `userId` | string | Utilisateur connecté |
| `authenticated` | boolean | `true` après une connexion réussie |
| `expiresAt` | date | Fin de validité (24 h après la connexion) |

> **Important : les noms de colonnes doivent être identiques**, y compris `suscribed`.
> Les nœuds Data table des workflows référencent les tables **par leur nom** (`Users`,
> `Sessions`). Ne créez qu'une seule table de chaque nom.

---

## Credentials

Aucun identifiant n'est inclus dans le dépôt : chaque installation crée les siens dans n8n.
Deux credentials sont nécessaires, **Ollama** (IA locale) et **SMTP** (envoi des emails).

Marche à suivre complète, étape par étape : **[Doc/CREDENTIALS.md](Doc/CREDENTIALS.md)**.

---

## Importer et configurer les workflows

Les fichiers sont dans [workflows/](workflows/). Pour chacun :

1. **Create workflow** → menu **⋯** → **Import from File**.
2. Ouvrez chaque nœud **Data table** et vérifiez qu'il pointe sur `Users` ou `Sessions` (mode **By Name**).
3. Workflow newsletter : sélectionnez vos credentials dans **Ollama Model**, **Send an Email** et
   **Send an Email1**, et remplacez **From Email** par **votre adresse d'expéditeur vérifiée**.
4. Workflow newsletter : vérifiez que **Ollama Model** utilise `mistral:7b`.

Ordre recommandé : importez et **publiez d'abord le workflow newsletter**, puis le chatbot.

**Lien entre les deux workflows (indispensable).** Dans le chatbot, ouvrez le nœud
**Newsletter Sub - Workflow** (*Execute Workflow*) et **re-sélectionnez le workflow
« Persona-Wokflow-newsletter »** de votre installation : l'identifiant enregistré dans le fichier est
celui du workflow d'origine et n'existe pas chez vous.

Terminez en cliquant sur **Publish** pour les deux workflows. Dans le nœud **Chat Trigger** du
chatbot, activez **Make Chat Publicly Available** pour obtenir l'adresse du chat
(`http://localhost:5678/webhook/…/chat`), ou utilisez **Open chat** dans l'éditeur.

---

## Utiliser le chatbot

Toutes les fonctionnalités passent par le chat. Mini-parcours :

```text
register vous@exemple.com MotDePasse123 MotDePasse123
login vous@exemple.com MotDePasse123
/change-topics ia, espace, sport
/change-hours 08:30
/suscribe
/confirm-suscribe
/newsletter
```

| Commande | Rôle |
|---|---|
| `register email mdp mdp` | Créer un compte (mot de passe ≥ 10 caractères, sans espace) |
| `login email mdp` | Se connecter (session de 24 h) |
| `/profile` | Voir son email, ses sujets, son heure, son abonnement |
| `/change-topics a, b, c` | Choisir ses sujets (10 maximum) |
| `/change-hours HH:mm` | Choisir son heure d'envoi |
| `/suscribe`, `/confirm-suscribe` | S'abonner (nécessite sujets et heure) |
| `/unsuscribe`, `/confirm-unsuscribe` | Se désabonner |
| `/newsletter` | Recevoir sa newsletter immédiatement |
| `/logout`, `/confirm`, `/cancel` | Se déconnecter |
| `/delete-account`, `/confirm-delete` | Supprimer son compte définitivement |
| `/help` | Liste des commandes |

> L'orthographe `suscribe` / `unsuscribe` est celle reconnue par le workflow.

Guide complet avec les réponses du bot : [Doc/USER_GUIDE.md](Doc/USER_GUIDE.md).

---

## Tester rapidement un envoi planifié

1. Vérifiez que le workflow newsletter est **publié** et que le SMTP est configuré.
2. Dans le chat, connectez-vous avec un compte dont l'email est une **adresse réelle**.
3. Réglez les sujets : `/change-topics intelligence artificielle, espace`.
4. Regardez l'heure actuelle **à La Réunion** (UTC+4, soit 3 heures de plus que Paris en hiver),
   ajoutez **3 minutes**, et envoyez par exemple `/change-hours 15:42`.
5. Attendez cette minute. Le workflow s'exécute chaque minute et envoie l'email à la minute exacte.
6. Consultez la boîte de réception (et les spams). Comptez **de une à plusieurs minutes de plus**
   pour la rédaction par l'IA.

Pour suivre l'exécution : onglet **Executions** du workflow newsletter.
Test immédiat, sans attendre : `/newsletter`.

---

## Sécurité

Résumé des mesures (détail, menaces et limites : [Doc/SECURITY.md](Doc/SECURITY.md)) :

| Mesure | Détail |
|---|---|
| Mots de passe hachés | `scrypt` avec sel aléatoire, comparaison en temps constant |
| Verrouillage | 5 échecs de connexion → compte bloqué 15 minutes |
| Messages neutres | Même réponse pour un mauvais mot de passe, un email inconnu ou un compte déjà existant |
| Sessions | Expiration à 24 h, vérifiée à chaque message ; suppression à la déconnexion |
| Isolation | Toutes les opérations filtrent par le `userId` de la session, jamais par le texte saisi |
| Pas d'IA dans le chat | Aucun message d'utilisateur n'atteint un modèle : pas d'injection de prompt par le chat |
| Entrées validées | Email, mot de passe, sujets (2–30 caractères, 10 maximum), heure `HH:mm` |
| Articles = données | Le prompt de la newsletter ordonne d'ignorer toute instruction contenue dans un article |
| Aucun secret dans le dépôt | `.env` ignoré, identifiants dans n8n uniquement |

Tests : [Doc/TESTS.md](Doc/TESTS.md) (cas à exécuter) et [Doc/TEST_RESULTAT.md](Doc/TEST_RESULTAT.md) (résultats).

---

## RGPD

Persona ne stocke que l'email, l'empreinte du mot de passe, les sujets, l'heure d'envoi et
l'état d'abonnement. L'utilisateur peut tout consulter (`/profile`), corriger
(`/change-topics`, `/change-hours`), arrêter les envois (`/unsuscribe`) et **supprimer son compte
et ses sessions** (`/delete-account`). L'IA tourne en local : aucune donnée personnelle n'est
envoyée à un fournisseur d'IA. Détail complet, bases légales, durées et points restant à
traiter : [Doc/RGPD.md](Doc/RGPD.md).

---

## Documentation du projet

| Document | Contenu |
|---|---|
| [Doc/CREDENTIALS.md](Doc/CREDENTIALS.md) | Créer les credentials Ollama et SMTP (Brevo ou Gmail) |
| [Doc/PROBLEMES.md](Doc/PROBLEMES.md) | Erreurs fréquentes et solutions |
| [Doc/USER_GUIDE.md](Doc/USER_GUIDE.md) | Guide utilisateur du chatbot : commandes et fonctionnement |
| [Doc/NEWSLETTER.md](Doc/NEWSLETTER.md) | Fonctionnement du workflow de newsletter, expliqué simplement |
| [Doc/RGPD.md](Doc/RGPD.md) | Données, droits, conservation, conformité |
| [Doc/SECURITY.md](Doc/SECURITY.md) | Menaces, mesures, limites |
| [Doc/TESTS.md](Doc/TESTS.md) | Tests manuels d'authentification et de sécurité |
| [Doc/TEST_RESULTAT.md](Doc/TEST_RESULTAT.md) | Résultats des tests exécutés |
| [Doc/changements/](Doc/changements/) | Principaux changements apportés au projet |

---

## Problèmes fréquents

Erreurs d'installation et d'utilisation (Docker, Ollama, Data tables, chat, SMTP) :
**[Doc/PROBLEMES.md](Doc/PROBLEMES.md)**.

---

## Limites connues

- **Fuseau horaire unique :** les heures sont interprétées à l'heure de La Réunion (`Indian/Reunion`).
- **Envoi planifié :** il est comparé à la minute exacte. Si n8n est arrêté à cette minute, ou si
  l'envoi échoue, la newsletter du jour est perdue (pas de nouvel essai).
- **Abonnement et envoi planifié :** le déclencheur planifié filtre sur l'heure et l'email ; la prise
  en compte de l'état d'abonnement (`suscribed`) y est à vérifier avant la démo (voir
  [Doc/RGPD.md](Doc/RGPD.md)).
- **Mot de passe dans le chat :** il apparaît dans l'historique d'exécutions de n8n.
  Désactivez la sauvegarde des exécutions du workflow chatbot en production.
- **Pas de vérification de l'adresse email** à l'inscription, et pas de réinitialisation de mot de passe.
- **Sélection des articles par mots-clés exacts** ; les mots de 3 lettres ou moins sont ignorés.
- **Résumés par IA :** ils peuvent contenir des imprécisions ; chaque article renvoie à sa source.
- **Data tables :** adaptées à un prototype (unicité de l'email vérifiée par le workflow, pas par
  la base). Une version de production utiliserait PostgreSQL.
- **Quota SMTP :** 300 emails par jour avec l'offre gratuite de Brevo.

---

## Refaire le setup après un `docker compose down -v`

L'option `-v` supprime le volume `n8n-data` : compte n8n, workflows, Data tables et credentials
disparaissent. Le fichier `n8n/.env` et le modèle Ollama ne sont pas touchés.

1. `cd n8n && docker compose up -d`, puis ouvrez <http://localhost:5678> et recréez le compte propriétaire.
2. Importez [workflows/SetUp-DataTable-WorkFlow.json](workflows/SetUp-DataTable-WorkFlow.json) et
   exécutez-le une fois (**Execute workflow**) : il crée les tables `Users` et `Sessions`.
3. Recréez les credentials (**Overview** → **Credentials** → **Create credential**) :
   - **Ollama** : Base URL `http://host.docker.internal:11434`, API Key vide.
   - **SMTP** : celui de Brevo (`smtp-relay.brevo.com`, port `587`, SSL/TLS désactivé, identifiant et
     clé SMTP Brevo) ou de Gmail (`smtp.gmail.com`, port `587`, mot de passe d'application).
   Détail champ par champ et erreurs fréquentes : [Doc/CREDENTIALS.md](Doc/CREDENTIALS.md).
4. Importez les workflows newsletter puis chatbot, puis :
   - workflow newsletter : dans le nœud **Ollama Model**, choisissez votre credential Ollama et le
     modèle `mistral:7b` ;
   - workflow newsletter : dans **Send an Email** et **Send an Email1**, choisissez votre credential
     SMTP et mettez votre adresse d'expéditeur vérifiée dans **From Email** ;
   - chatbot : dans **Newsletter Sub - Workflow**, re-sélectionnez le workflow newsletter ;
   - nœuds **Data table** : vérifiez qu'ils pointent sur `Users` ou `Sessions` (mode **By Name**).
5. Cliquez sur **Publish** pour les deux workflows.
