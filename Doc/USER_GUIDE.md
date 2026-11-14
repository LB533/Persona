# Persona : guide du chatbot

Persona vous envoie une newsletter avec les actualités qui vous intéressent, à l'heure de votre
choix. **Tout se fait en discutant avec le chatbot** : il n'y a ni site ni application à installer.

> Ce guide s'adresse aux utilisateurs. Pour installer Persona, voir le [README](../README.md).
> Pour comprendre comment la newsletter est fabriquée, voir [NEWSLETTER.md](NEWSLETTER.md).

## Sommaire

1. [Comment le chatbot fonctionne](#1-comment-le-chatbot-fonctionne)
2. [Premiers pas : créer un compte et se connecter](#2-premiers-pas--créer-un-compte-et-se-connecter)
3. [Régler ses sujets et son heure](#3-régler-ses-sujets-et-son-heure)
4. [S'abonner et se désabonner](#4-sabonner-et-se-désabonner)
5. [Recevoir sa newsletter](#5-recevoir-sa-newsletter)
6. [Se déconnecter, supprimer son compte](#6-se-déconnecter-supprimer-son-compte)
7. [Toutes les commandes](#7-toutes-les-commandes)
8. [Messages d'erreur courants](#8-messages-derreur-courants)
9. [Questions fréquentes](#9-questions-fréquentes)

---

## 1. Comment le chatbot fonctionne

Persona est un **chatbot à commandes** : vous écrivez une commande précise, il répond.
Il ne tient pas de conversation libre. Ce choix est volontaire, pour la sécurité : aucun message
ne peut « tromper » une intelligence artificielle, car il n'y en a pas dans le chat.

Le fonctionnement, pour chaque message que vous envoyez :

```text
Votre message
   │
   ▼
Êtes-vous connecté ? (session de 24 h)
   ├─ Non → seules « register » et « login » sont acceptées
   │        (toute autre demande : « You need to be logged in to do that. »)
   └─ Oui → la commande est exécutée, uniquement sur VOS données
            (commande inconnue : « I'm sorry, i didn't get that… Type /help. »)
```

À retenir :
- **Sans connexion**, rien d'autre que `register` et `login` ne fonctionne.
- **Connecté**, une commande ne peut jamais lire ni modifier les données d'un autre utilisateur.
- Les commandes commençant par `/` s'écrivent exactement comme indiqué. Les réponses du bot sont en anglais.
- Votre connexion est liée à **la fenêtre de chat** : un nouveau chat vous déconnecte.

---

## 2. Premiers pas : créer un compte et se connecter

### Créer un compte

```text
register votre@email.com VotreMotDePasse VotreMotDePasse
```

Le mot de passe est écrit **deux fois**. Il doit faire **au moins 10 caractères, sans espace**.

Exemple :

```text
register marie.dupont@gmail.com Soleil2026Nuage Soleil2026Nuage
```

Réponse : `Account created ✅ Now log in with: login your@email.com password`.
L'inscription **ne vous connecte pas** : il faut ensuite utiliser `login`.

### Se connecter

```text
login votre@email.com VotreMotDePasse
```

Réponse : `You're logged in ✅ (session valid for 24h).` Tapez `/help` pour voir les commandes.

> **Sécurité :** après **5 mauvais mots de passe d'affilée**, le compte est bloqué **15 minutes**,
> même avec le bon mot de passe. Les majuscules comptent dans le mot de passe.

### Voir son profil

```text
/profile
```

Affiche votre email, vos sujets, votre heure d'envoi et l'état de votre abonnement.

---

## 3. Régler ses sujets et son heure

### Sujets

```text
/change-topics intelligence artificielle, espace, sport
```

- Séparez les sujets par des **virgules**.
- Un sujet fait **2 à 30 caractères** (lettres, chiffres, espaces et quelques symboles `. & + # ' -`),
  **4 mots maximum**.
- **10 sujets maximum** ; les doublons sont retirés ; les sujets invalides sont ignorés.
- Préférez des thèmes courants dans l'actualité : un sujet très précis donne souvent peu d'articles.

Réponse : `Your topics are now: …`

### Heure d'envoi

```text
/change-hours 08:30
```

Format `HH:mm` sur 24 heures (`8:30` est accepté et devient `08:30`). **L'heure est celle de
La Réunion** (UTC+4). Réponse : `Your preferred hour is now: 08:30`.

---

## 4. S'abonner et se désabonner

L'abonnement est **volontaire et se fait en deux temps**, pour que vous donniez votre accord en
connaissance de cause.

### S'abonner

```text
/suscribe
```

Persona explique l'usage de vos données : *« By suscribing, you acknowledge that your email and
your topics are used to send the newsletter. »* Pour confirmer :

```text
/confirm-suscribe
```

Réponse : `You are now subscribed to the newsletter.`
Il faut avoir réglé vos **sujets** et votre **heure** avant : sinon Persona vous indique quoi faire.

### Se désabonner

```text
/unsuscribe
/confirm-unsuscribe
```

Réponse : `You have been sucessfully unsubscribed.` Votre compte reste, mais vous ne recevez plus de newsletter.

> L'orthographe `suscribe` / `unsuscribe` (sans « b ») est celle reconnue par le chatbot.

---

## 5. Recevoir sa newsletter

### À l'heure choisie

Chaque jour, à l'heure de `/change-hours`, un email **« Ta newsletter Persona »** est envoyé à
l'adresse de votre compte. Il contient, pour chaque article :
- le **titre** ;
- un **résumé** de deux phrases, rédigé par une IA ;
- le **lien** vers l'article complet.

L'email peut arriver **quelques minutes après l'heure choisie** : l'IA doit lire et résumer les articles.
Vérifiez vos spams et votre dossier Promotions la première fois.

### Tout de suite

```text
/newsletter
```

Envoie immédiatement votre newsletter, sans attendre l'heure choisie. Il faut avoir réglé
vos sujets avec `/change-topics` (sinon : *« The newsletter cannot be sent as you have no topics
selected »*). Comptez une à plusieurs minutes pour la rédaction.

Si vos sujets ne correspondent à aucun article récent, Persona vous envoie les articles les plus
récents des médias suivis. Si un problème technique survient, vous recevez un email d'information
au lieu de la newsletter.

---

## 6. Se déconnecter, supprimer son compte

### Se déconnecter

```text
/logout          → Persona demande confirmation
/confirm         → vous êtes déconnecté
/cancel          → vous restez connecté
```

### Supprimer son compte (définitif)

```text
/delete-account  → Persona prévient : l'action n'est pas réversible
/confirm-delete  → votre compte et votre session sont supprimés
```

Réponse : `Your account has been terminated.` Vos données sont effacées. Vous pourrez vous
réinscrire plus tard avec la même adresse.

---

## 7. Toutes les commandes

| Commande | Connexion requise | Rôle |
|---|---|---|
| `register email mdp mdp` | Non | Créer un compte |
| `login email mdp` | Non | Se connecter |
| `/help` | Oui | Afficher la liste des commandes |
| `/profile` | Oui | Voir son profil |
| `/change-topics a, b, c` | Oui | Choisir ses sujets (10 maximum) |
| `/change-hours HH:mm` | Oui | Choisir son heure d'envoi (heure de La Réunion) |
| `/suscribe` puis `/confirm-suscribe` | Oui | S'abonner à la newsletter |
| `/unsuscribe` puis `/confirm-unsuscribe` | Oui | Se désabonner |
| `/newsletter` | Oui | Recevoir sa newsletter tout de suite |
| `/logout` puis `/confirm` ou `/cancel` | Oui | Se déconnecter, ou annuler |
| `/delete-account` puis `/confirm-delete` | Oui | Supprimer définitivement son compte |

---

## 8. Messages d'erreur courants

| Message | Signification | Que faire |
|---|---|---|
| `You need to be logged in to do that.` | Vous n'êtes pas connecté, ou la session a expiré | `login email mdp` |
| `Wrong email or password, or account temporarily locked.` | Identifiants faux, ou compte bloqué 15 min après 5 échecs | Vérifier, ou attendre |
| `Sorry, your account cannot be created, please try again` | Inscription impossible (adresse déjà utilisée, par exemple) | Essayer `login`, ou une autre adresse |
| `Please enter a valid email.` | Adresse invalide | Corriger l'email |
| `Password must be at least 10 characters (no spaces).` | Mot de passe trop court | Allonger, sans espace |
| `Passwords do not match.` | Les deux mots de passe diffèrent | Retaper le même deux fois |
| `Please send exactly an email, a password and the same password again…` | Mauvais nombre de mots | Respecter `register email mdp mdp` |
| `I'm sorry, i didn't get that, could you try using another command ?` | Commande inconnue | `/help` |
| `I am sorry, i cannot set up the newsletter…` | Sujets ou heure manquants pour s'abonner | `/change-topics` et `/change-hours` |
| `Please add your topics after the command…` | `/change-topics` sans sujet | Ajouter des sujets |
| `Please add your hour after the command…` | `/change-hours` sans heure | Ajouter `HH:mm` |

---

## 9. Questions fréquentes

**Je n'ai pas reçu ma newsletter.**
Vérifiez les spams, patientez quelques minutes, et contrôlez avec `/profile` que vos sujets, votre heure
et votre abonnement sont réglés. Pensez à l'heure de La Réunion : elle a 3 heures d'avance sur Paris en hiver.

**Je dois me reconnecter souvent.**
C'est normal : la connexion dure 24 heures dans une même fenêtre, pour votre sécurité.

**J'ai oublié mon mot de passe.**
La réinitialisation n'existe pas encore. Contactez l'administrateur de Persona.

**Mon mot de passe est-il en sécurité ?**
Il n'est jamais stocké en clair, seulement une empreinte chiffrée avec sel. Il n'est jamais transmis
à une IA. Utilisez un mot de passe que vous n'employez nulle part ailleurs.

**Puis-je recevoir plusieurs newsletters par jour ?**
Une newsletter est envoyée par jour à l'heure choisie, plus celles que vous demandez avec `/newsletter`.

**D'où viennent les articles ?**
De plusieurs médias français lus via leurs flux publics : France Info, Le Monde, Le Figaro,
L'Équipe, Journal du Geek. Chaque article contient le lien vers sa source.

**Comment supprimer toutes mes données ?**
`/delete-account` puis `/confirm-delete`. Détails : [RGPD.md](RGPD.md).
