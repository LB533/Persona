# Sécurité de Persona

Ce document décrit les mesures de sécurité présentes dans les workflows n8n, les menaces
visées, la façon de les tester et les limites connues.

Workflows de référence :
- `workflows/Persona - Chatbot and Authentication 4.json` : chatbot, authentification, préférences.
- `workflows/Persona-Wokflow-newsletter.json` : récupération des news, rédaction par l'IA, envoi.

Les tests détaillés de l'inscription et de la connexion sont dans [Doc/TESTS_AUTH.md](Doc/TESTS_AUTH.md).

## 1. Principe général

Le chatbot est **entièrement déterministe** : chaque message est traité par des nœuds n8n
classiques (Switch, Code, Data table). Aucune IA n'intervient dans le chat, donc aucun texte
saisi par l'utilisateur ne peut influencer un modèle. L'IA (Ollama) n'est utilisée que dans le
workflow de newsletter, pour résumer des articles, sans aucun outil ni accès aux données.

Chaque message suit ce chemin :

```
Chat Trigger → Extract Session and Message → Look Up Session → Is Session Authenticated?
   ├─ oui → Route Authenticated (commandes /…, sinon « Unknown Command »)
   └─ non → Parse Auth Command → seules « register » et « login » sont acceptées
```

## 2. Données à protéger

| Donnée | Où | Sensibilité |
|---|---|---|
| Email | Data table `Users` | Donnée personnelle |
| Mot de passe | jamais en clair, seulement `hashPassword` (`sel:hash`) | Critique |
| Sujets, heure d'envoi, état d'abonnement | Data table `Users` | Donnée personnelle |
| Session (`sessionId`, `userId`, `expiresAt`) | Data table `Sessions` | Donne accès au compte |
| Compteur d'échecs et verrou (`failCount`, `lockedUntil`) | Data table `Users` | Interne |
| Clés API, mot de passe SMTP | Credentials n8n | Critique |

## 3. Menaces visées et mesures

| Menace | Mesure | Nœud(s) |
|---|---|---|
| Vol des mots de passe si la base fuit | Hash `scrypt` avec sel aléatoire de 16 octets | `Validate and Hash` |
| Deviner un mot de passe par essais répétés | Verrouillage après 5 échecs pendant 15 minutes, enregistré en base | `Verify Password`, `Update Login Attempts` |
| Mesure du temps de réponse | `crypto.timingSafeEqual` ; un hash est calculé même si l'email n'existe pas | `Verify Password` |
| Savoir si un compte existe (connexion) | Message unique : « Wrong email or password, or account temporarily locked » | `Login Failed` |
| Savoir si un compte existe (inscription) | Message unique : « Sorry, your account cannot be created, please try again » | `Email Taken`, `Register Error` |
| Mots de passe faibles | 10 caractères minimum, confirmation obligatoire | `Validate and Hash` |
| Entrées invalides | Email vérifié par expression régulière ; nombre de mots imposé ; email mis en minuscules | `Validate and Hash`, `Parse Auth Command` |
| Utiliser le bot sans être connecté | Session vérifiée à chaque message ; sinon seules `register` et `login` fonctionnent | `Look Up Session`, `Is Session Authenticated?`, `Route Unauthenticated` |
| Session volée ou oubliée | Expiration à 24 h vérifiée à chaque message ; session supprimée à la déconnexion et à la suppression du compte | `Is Session Authenticated?`, `Delete Session`, `Delete Session1` |
| Seul le workflow peut ouvrir une session | Seul le nœud `Create Session` écrit `authenticated: true` | `Create Session` |
| Accès aux données d'un autre utilisateur | Toutes les opérations sur `Users` sont filtrées par le `userId` de la session, jamais par une valeur saisie | `Look Up Profile`, `Update Topics`, `Update Hours`, `Suscribing user`, `Delete User Account` |
| Action destructrice par erreur | Confirmation requise : `/confirm` (déconnexion), `/confirm-delete` (suppression), `/confirm-unsuscribe` | `Route Authenticated` |
| Commande inconnue ou forgée | Réponse neutre « Unknown Command », aucune exécution | `Unknown Command` |
| Sujets malveillants ou trop longs | 2 à 30 caractères, lettres/chiffres/quelques symboles, 4 mots maximum, 10 sujets maximum, doublons retirés | `Parse Topics` |
| Heure invalide | Format `HH:MM` vérifié strictement | `Parse Hour` |
| Prompt injection par un article RSS | Le prompt indique que les articles sont des données à ne pas suivre ; l'IA n'a aucun outil, le pire effet possible est un texte incorrect | `Basic LLM Chain` |
| Source RSS en panne | `Continue on error` sur chaque lecture ; filtre des 24 dernières heures | `RSS Read`, `Filter` |
| Fuite d'identifiants dans le dépôt | Les JSON ne contiennent que les noms de credentials (`ollamaApi`, `smtp`) ; `.env` ignoré par git | export, `.gitignore` |
| Fuite de contenu vers un tiers | L'IA tourne en local avec Ollama | `Ollama Model` |

## 4. Droits RGPD liés à la sécurité

| Droit | Commande |
|---|---|
| Effacement | `/delete-account` puis `/confirm-delete` : supprime le compte et la session |
| Arrêt des envois | `/unsuscribe` puis `/confirm-unsuscribe` (colonne `suscribed` = `false`) |
| Accès | `/profile` : affiche email, sujets et heure |
| Rectification | `/change-topics`, `/change-hours` |

## 5. Comment tester

- **Inscription et connexion** : suivre [Doc/TESTS_AUTH.md](Doc/TESTS_AUTH.md), cas par cas.
- **Verrouillage** : 5 mauvais mots de passe d'affilée, puis le bon : refus pendant 15 minutes.
- **Isolation entre comptes** : avec deux comptes A et B, modifier les sujets de A ; ceux de B ne changent pas.
- **Expiration** : mettre `expiresAt` dans le passé dans la table `Sessions` ; le message suivant est refusé.
- **Suppression** : `/delete-account` puis `/confirm-delete` ; la ligne disparaît de `Users` et `Sessions`.
- **Aucune fuite** : le chat n'affiche jamais de JSON brut, de `hashPassword`, de `userId` ni de `sessionId`.

## 6. Limites connues

À connaître et à citer à l'oral.

1. **Les abonnés désinscrits reçoivent encore la newsletter.** Le workflow de newsletter ne lit pas la colonne `suscribed` : son nœud Code ne filtre que `email`, `topics` et `preferredTime`. `/unsuscribe` n'arrête donc pas les envois. **À corriger en priorité** : ajouter `u.suscribed === true` au filtre.
2. **Mot de passe dans le chat.** Il est saisi dans un message (`register`, `login`). Il n'est ni stocké ni transmis à une IA, mais il apparaît dans l'historique d'exécutions de n8n. En production : désactiver la sauvegarde des exécutions, ou envoyer un lien de connexion par email.
3. **HTTP en local.** Le trafic entre le navigateur et n8n n'est pas chiffré sur `localhost`. En production, placer n8n derrière un proxy HTTPS.
4. **Identifiant de session fourni par le client.** Le `sessionId` est aléatoire mais vient du chat ; il ne doit jamais être partagé.
5. **Verrouillage par compte.** Un tiers peut bloquer un compte 15 minutes en échouant volontairement 5 fois. Il n'y a pas de limite globale de messages par session.
6. **Pas de longueur maximale sur le message de chat.** Seuls l'email, les sujets et l'heure sont bornés. Une borne (par exemple 1 000 caractères) est à ajouter dans `Extract Session and Message`.
7. **« Always Output Data » à activer à la main.** Les tests supposent cette option sur `Look Up User`, `Check Email Exists` et `Update Login Attempts`. Elle n'est pas activée dans le JSON exporté : vérifiez-la après l'import, sinon le verrouillage et le refus d'un email inconnu ne s'exécutent pas.
8. **Newsletter non rejouée.** Si n8n est arrêté à la minute du créneau, ou si l'envoi échoue, l'email du jour n'est pas renvoyé.
9. **Unicité de l'email** vérifiée par le workflow, pas par la base : deux inscriptions simultanées pourraient créer un doublon.
10. **Pas de preuve de consentement** enregistrée à l'inscription.
11. **Stack Docker.** `sandbox-runner-1` est en mode `privileged`. Les ports de `sandbox-api`, `runners` et `searxng` ne doivent jamais être exposés ; seul `5678` peut l'être.
12. **Clé de chiffrement n8n** (`N8N_ENCRYPTION_KEY`) : la perdre rend les credentials illisibles, la divulguer les expose.

## 7. Bonnes pratiques pour l'équipe

- Ne jamais commiter `n8n/.env` ni exporter un workflow contenant un en-tête `Authorization`.
- Après chaque export, rechercher `password`, `apikey`, `Bearer`, `token`.
- Toute nouvelle commande doit passer par la vérification de session et filtrer par le `userId` de la session.
- Toute nouvelle donnée envoyée à l'IA doit être traitée comme non fiable.
