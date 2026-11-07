# Persona : guide d'utilisation

Persona vous envoie chaque jour, à l'heure de votre choix, une newsletter avec les actualités
qui vous intéressent. Les articles viennent de plusieurs médias, sont choisis selon vos sujets
et résumés par une intelligence artificielle.

Tout se fait **en discutant avec le chatbot Persona** : il n'y a ni site ni application à installer.

> Ce guide s'adresse aux utilisateurs de Persona. Pour installer Persona, consultez le `README.md`.

---

## Sommaire

1. [Ouvrir le chat](#1-ouvrir-le-chat)
2. [Créer un compte](#2-créer-un-compte)
3. [Se connecter](#3-se-connecter)
4. [Choisir ses sujets et son heure d'envoi](#4-choisir-ses-sujets-et-son-heure-denvoi)
5. [Recevoir et lire sa newsletter](#5-recevoir-et-lire-sa-newsletter)
6. [Discuter avec l'assistant](#6-discuter-avec-lassistant)
7. [Se désabonner et supprimer ses données](#7-se-désabonner-et-supprimer-ses-données)
8. [Vos données](#8-vos-données)
9. [Questions fréquentes](#9-questions-fréquentes)
10. [Récapitulatif des commandes](#10-récapitulatif-des-commandes)

---

## 1. Ouvrir le chat

Ouvrez le lien du chatbot Persona qui vous a été communiqué. Une fenêtre de discussion s'affiche.

Si vous n'êtes pas connecté, Persona vous indique comment créer un compte ou vous connecter.

---

## 2. Créer un compte

Écrivez dans le chat, sur une seule ligne :

```text
register votre@email.com VotreMotDePasse VotreMotDePasse
```

Le mot de passe est écrit **deux fois** pour vérifier qu'il n'y a pas de faute de frappe.

**Règles du mot de passe :**
- au moins **10 caractères** ;
- **aucun espace**.

**Exemple :**

```text
register marie.dupont@gmail.com Soleil2026Nuage Soleil2026Nuage
```

Si tout est correct, Persona répond : *Account created ✅*.
Vous pouvez ensuite vous connecter.

| Message reçu | Ce qu'il faut faire |
|---|---|
| *Please enter a valid email* | Vérifiez l'adresse email |
| *Password must be at least 10 characters* | Choisissez un mot de passe plus long, sans espace |
| *Passwords do not match* | Retapez le même mot de passe deux fois |
| *Sorry, your account cannot be created* | Cette adresse ne peut pas être utilisée ; essayez de vous connecter si vous avez déjà un compte |

---

## 3. Se connecter

Écrivez :

```text
login votre@email.com VotreMotDePasse
```

Persona répond : *You're logged in ✅*.

- Votre connexion reste valable **24 heures** dans cette fenêtre de chat.
- Après 24 heures, ou si vous ouvrez un nouveau chat, reconnectez-vous avec la même commande.

Si Persona répond *Wrong email or password*, vérifiez votre adresse et votre mot de passe,
en respectant les majuscules.

---

## 4. Choisir ses sujets et son heure d'envoi

> **Disponible prochainement.** La commande `preferences` permettra de choisir vos sujets
> et votre heure d'envoi directement dans le chat. En attendant, contactez l'administrateur
> de Persona pour qu'il les enregistre.

Deux réglages déterminent votre newsletter :

| Réglage | Exemple | Conseil |
|---|---|---|
| **Sujets** | `intelligence artificielle, espace, sport` | Séparez-les par des virgules et écrivez-les en français, comme les articles |
| **Heure d'envoi** | `08:30` | Format heures:minutes sur 24 h ; heure de La Réunion |

**Bien choisir ses sujets :** préférez des thèmes assez courants dans l'actualité.
Un sujet trop précis peut donner une newsletter vide certains jours.

---

## 5. Recevoir et lire sa newsletter

Chaque jour, à l'heure choisie, vous recevez un email intitulé **Ta newsletter Persona**.

Il contient les articles des dernières 24 heures liés à vos sujets. Pour chacun :
- le **titre** ;
- un **résumé de deux phrases** ;
- le **lien** vers l'article complet.

**Exemple :**

```text
1. Une nouvelle mission vers la Lune annoncée
L'agence spatiale a présenté le calendrier de sa prochaine mission.
Le lancement est prévu pour l'année prochaine.
https://www.exemple-media.fr/...
```

Si aucun article ne correspond à vos sujets ce jour-là, l'email contient seulement :
*Aucun article pertinent aujourd'hui.*

**L'email peut arriver quelques minutes après l'heure choisie** : le temps que l'IA
lise et résume les articles.

Les résumés sont rédigés automatiquement par une IA. Ils peuvent contenir des imprécisions :
consultez l'article complet pour les informations importantes.

---

## 6. Discuter avec l'assistant

Une fois connecté, vous pouvez poser des questions à l'assistant Persona sur votre newsletter
ou son fonctionnement.

L'assistant **n'a pas accès** à vos données personnelles et **ne peut pas** modifier
vos réglages lui-même. Ne lui communiquez jamais votre mot de passe.

---

## 7. Se désabonner et supprimer ses données

> **Disponible prochainement.** Les commandes `unsubscribe` (arrêter la newsletter)
> et de suppression du compte seront utilisables directement dans le chat.
> En attendant, contactez l'administrateur de Persona pour arrêter les envois
> ou supprimer votre compte.

---

## 8. Vos données

| Donnée | Pourquoi | Protection |
|---|---|---|
| Adresse email | Vous identifier et vous envoyer la newsletter | Utilisée uniquement par Persona |
| Mot de passe | Sécuriser votre compte | Jamais stocké en clair : seule une empreinte chiffrée (hash) est conservée |
| Sujets | Choisir vos articles | – |
| Heure d'envoi | Envoyer la newsletter au bon moment | – |
| Session de connexion | Vous garder connecté 24 h | Expire automatiquement |

Votre mot de passe n'est jamais transmis à l'intelligence artificielle.

---

## 9. Questions fréquentes

**Je n'ai pas reçu ma newsletter.**
- Vérifiez vos **spams** et votre dossier **Promotions**.
- Attendez quelques minutes après l'heure choisie.
- Vérifiez auprès de l'administrateur que vos sujets et votre heure d'envoi sont bien enregistrés.

**Ma newsletter dit « Aucun article pertinent aujourd'hui ».**
Aucun article des dernières 24 heures ne correspondait à vos sujets. Ajoutez des sujets
plus larges ou plus fréquents dans l'actualité.

**Je dois me reconnecter souvent.**
C'est normal : la connexion expire au bout de 24 heures, pour votre sécurité.

**J'ai oublié mon mot de passe.**
La réinitialisation n'est pas encore disponible. Contactez l'administrateur de Persona.

**Puis-je recevoir la newsletter plusieurs fois par jour ?**
Non, Persona envoie une newsletter par jour, à l'heure choisie.

**De quels médias viennent les articles ?**
De plusieurs médias reconnus, lus via leurs flux d'actualité publics. Chaque article
contient le lien vers sa source.

---

## 10. Récapitulatif des commandes

| Commande | Rôle | Disponible |
|---|---|---|
| `register email motdepasse motdepasse` | Créer un compte | Oui |
| `login email motdepasse` | Se connecter | Oui |
| `preferences` | Choisir ses sujets et son heure d'envoi | Prochainement |
| `unsubscribe` | Arrêter la newsletter | Prochainement |
| Suppression du compte | Effacer toutes ses données | Prochainement |
