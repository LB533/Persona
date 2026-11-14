# Authentification : de la première version à la version finale

Workflow concerné : `Persona - Chatbot and Authentication 2.json` (les versions intermédiaires 3 et 4
ont été fusionnées dans ce fichier).

## Ce qui a changé

| Sujet | Avant | Maintenant | Pourquoi |
|---|---|---|---|
| Verrouillage après 5 échecs | Le calcul existait (`Verify Password`) mais le résultat n'était **pas enregistré** | Les nœuds **Update Login Attempts** et **Restore Login Data** écrivent `failCount` et `lockedUntil` dans `Users` | Un blocage qui n'est pas mémorisé ne protège de rien |
| Tables de données | Référencées par leur **identifiant interne** (mode *From list*) | Référencées par leur **nom** (`Users`, `Sessions`, mode *By Name*) | L'identifiant change à chaque installation : l'import cassait chez le coéquipier ou l'évaluateur |
| Commande inconnue | Transmise à l'assistant IA | Nœud **Unknown Command** : réponse neutre | Voir [02-chatbot.md](02-chatbot.md) |
| Colonnes de `Users` | `userId`, `email`, `hashPassword`, `topics`, `preferredTime` | + `suscribed`, `failCount`, `lockedUntil` | Abonnement, et verrouillage enregistré |

## Messages neutres (état final)

- Inscription refusée : toujours *Sorry, your account cannot be created, please try again*, quelle que soit la raison côté adresse déjà utilisée.
- Connexion refusée : toujours *Wrong email or password, or account temporarily locked*, pour un mauvais mot de passe, un email inconnu ou un compte verrouillé.

Objectif : ne pas révéler quelles adresses ont un compte.

## Ce qui n'a pas changé (et qui était déjà solide)

- Hash `scrypt` avec sel aléatoire de 16 octets, comparaison en temps constant, hash calculé même si l'email n'existe pas.
- Session de 24 h, vérifiée à chaque message ; seul le nœud **Create Session** met `authenticated` à `true`.
- Le `userId` utilisé pour modifier des données vient **toujours de la session**, jamais du texte saisi.
- Mot de passe : 10 caractères minimum, confirmation, sans espace.

## Schéma du chemin d'un message

```text
Chat Trigger → Extract Session and Message → Look Up Session → Is Session Authenticated ?
  ├─ oui → Route Authenticated (commandes /…)
  └─ non → Parse Auth Command → register | login | « You need to be logged in »
```

## Résultat

Les tests du 12 novembre ([TEST_RESULTAT.md](../TEST_RESULTAT.md)) montrent qu'aucune injection n'aboutit
et que le verrouillage, la déconnexion et l'isolation des comptes fonctionnent. Un défaut est apparu :
une connexion avec un **email inconnu** provoque une erreur 500, à cause de l'option
*Always Output Data* manquante sur **Look Up User** et **Update Login Attempts**.
