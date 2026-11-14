# Credentials de Persona

Aucun identifiant (clé, mot de passe, adresse personnelle) n'est inclus dans le dépôt. Chaque
installation crée les siens dans n8n. Ce document explique lesquels, où les créer et où les utiliser.

## Vue d'ensemble

| Credential | Type n8n | Utilisé par | Obligatoire |
|---|---|---|---|
| **Ollama** | *Ollama* | nœud **Ollama Model** (workflow newsletter) | Oui |
| **SMTP** | *SMTP* | nœuds **Send an Email** et **Send an Email1** (workflow newsletter) | Oui |

Le chatbot (authentification, commandes) n'utilise **aucun credential** : il ne contient pas d'IA
et n'envoie pas d'email.

## Où créer un credential dans n8n

**Overview** → onglet **Credentials** → **Create credential** → choisir le type → remplir → **Save**.
Un credential peut aussi être créé directement depuis le champ **Credential** d'un nœud
(**Create new credential**).

Après l'import du workflow newsletter, ouvrez chaque nœud concerné et **sélectionnez votre
credential** dans la liste : ceux du fichier d'origine n'existent pas chez vous.

---

## 1. Ollama (l'IA locale)

Prérequis : Ollama installé et le modèle téléchargé (`ollama pull mistral:7b`), voir le
[README](../README.md#1-installer-ollama-et-le-modèle).

| Champ | Valeur |
|---|---|
| **Base URL** | `http://host.docker.internal:11434` (n8n dans Docker, cas de la stack du dépôt) |
| **API Key** | Vide |

Autre cas : si n8n est lancé directement sur la machine (sans Docker), utilisez
`http://localhost:11434`.

**À utiliser dans :** le nœud **Ollama Model** du workflow newsletter, avec le modèle `mistral:7b`.

**Vérifier :** à l'enregistrement, n8n affiche « Connection tested successfully ». Si le modèle
n'apparaît pas dans la liste du nœud, il n'est pas téléchargé ou Ollama n'est pas joignable.

**Erreur fréquente : *Couldn't connect with these settings*.** Dans Docker, `localhost` désigne le
conteneur et non votre machine. Vérifiez :
- la Base URL (`host.docker.internal`) ;
- `extra_hosts: "host.docker.internal:host-gateway"` dans le service `n8n` (Linux) ;
- `OLLAMA_HOST=0.0.0.0:11434` côté Ollama (Linux), puis `sudo systemctl restart ollama`.

> Ne rendez pas le port `11434` accessible depuis un réseau public.

---

## 2. SMTP (l'envoi des newsletters)

Un **seul compte d'envoi** suffit : il envoie les newsletters vers les adresses de tous les
utilisateurs, quel que soit leur fournisseur d'email.

Deux options au choix.

### Option A : Brevo (recommandé, gratuit, 300 emails par jour)

1. Créez un compte sur [brevo.com](https://www.brevo.com).
2. Ouvrez **SMTP et API** : notez l'**identifiant SMTP** (de la forme `xxxx@smtp-brevo.com`) et
   créez une **clé SMTP** (copiez-la tout de suite : elle ne se réaffiche pas).
3. Ouvrez **Expéditeurs, domaine, IP** : ajoutez l'adresse qui enverra les emails et **vérifiez-la**
   (Brevo envoie un email de confirmation). Une adresse non vérifiée est refusée.
4. Dans n8n, créez un credential **SMTP** :

| Champ | Valeur |
|---|---|
| **User** | Identifiant SMTP Brevo (`xxxx@smtp-brevo.com`) |
| **Password** | Clé SMTP Brevo |
| **Host** | `smtp-relay.brevo.com` |
| **Port** | `587` |
| **SSL/TLS** | Désactivé (la connexion passe en TLS par STARTTLS) |
| **Disable STARTTLS** | Désactivé |

Remarques : ne bloquez pas les adresses IP non autorisées pour la clé SMTP ; une clé expire après
90 jours d'inactivité.

### Option B : Gmail

1. Activez la **validation en deux étapes** sur le compte Google.
2. Créez un **mot de passe d'application** sur
   [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) (16 lettres,
   à copier **sans espaces**). Google peut demander un numéro de téléphone.
3. Dans n8n, créez un credential **SMTP** :

| Champ | Valeur |
|---|---|
| **User** | Votre adresse Gmail |
| **Password** | Le mot de passe d'application (jamais le mot de passe habituel) |
| **Host** | `smtp.gmail.com` |
| **Port** | `587` |
| **SSL/TLS** | Désactivé |
| **Disable STARTTLS** | Désactivé |

Combinaison alternative : port `465` avec **SSL/TLS activé**. Ne mélangez pas les deux.

### Utiliser le credential SMTP dans le workflow

Dans les nœuds **Send an Email** et **Send an Email1** du workflow newsletter :

| Champ | Valeur |
|---|---|
| **Credential** | Votre credential SMTP |
| **From Email** | **Votre adresse d'expéditeur** (vérifiée chez Brevo, ou l'adresse Gmail) |
| **To Email** | Déjà configuré (adresse de l'utilisateur) : ne pas modifier |
| **Operation** | `Send` (pas *Send and Wait for Response*) |

> Remplacez **From Email** : l'adresse écrite dans le fichier d'origine n'est pas la vôtre.

### Erreurs fréquentes

| Message | Cause | Solution |
|---|---|---|
| `wrong version number` | Port et SSL/TLS incompatibles | `587` sans SSL/TLS, ou `465` avec SSL/TLS ; désactiver un VPN |
| `535 Authentication failed` / `Username and Password not accepted` | Mauvaise clé, ou mot de passe Gmail ordinaire | Clé SMTP Brevo, ou mot de passe d'application Gmail |
| Brevo refuse l'envoi | Adresse **From Email** non vérifiée | La vérifier dans **Expéditeurs, domaine, IP** |
| Gmail refuse l'adresse du champ **User** | Le compte doit exister sur le serveur du **Host** | Mettre l'adresse Gmail correspondant au mot de passe d'application |
| `No recipients defined` | Utilisateur sans email | Vérifier la table `Users` |
| L'email n'arrive pas | Spams, adresse fictive (`@example.com`) | Utiliser une adresse réelle, vérifier les spams |
| Le workflow reste bloqué sur *Send an Email* | Opération *Send and Wait for Response* | Choisir **Send** |

---

## 3. Ce qu'il ne faut jamais faire

- Ne commitez **ni** `n8n/.env`, **ni** une clé, **ni** un mot de passe.
- Avant d'exporter ou de pousser un workflow : vérifiez qu'il ne contient aucune adresse personnelle,
  aucun en-tête `Authorization`, et qu'aucune donnée n'est épinglée (`"pinData": {}`).
- Les exports contiennent le **nom** et l'identifiant des credentials, jamais leur contenu. Donnez-leur
  des noms génériques (par exemple `Ollama account`, `SMTP account`).
- Si une clé a été exposée par erreur, révoquez-la immédiatement (Brevo, Google) et créez-en une autre.

## 4. Variables de la stack Docker (fichier `.env`)

Ce ne sont pas des credentials n8n mais des secrets de la stack (jetons internes). Ils se génèrent
avec `openssl rand -hex 24` à partir de `n8n/.env.example`. Voir le
[README](../README.md#2-préparer-et-lancer-n8n).
