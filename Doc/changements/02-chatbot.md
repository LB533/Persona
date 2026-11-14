# Le chatbot : de l'assistant IA au chatbot à commandes

Workflow concerné : `Persona - Chatbot and Authentication 2.json`.

## Le changement principal : plus d'IA dans le chat

| | Avant | Maintenant |
|---|---|---|
| Messages d'un utilisateur connecté | Envoyés à un **AI Agent** (modèle Ollama + mémoire) | Traités par des **commandes** (nœud Switch) ; inconnu → *Unknown Command* |
| Nœuds IA du chatbot | AI Agent, Ollama Chat Model, Simple Memory | Aucun |
| Risque d'injection de prompt par le chat | Possible (même si l'agent n'avait aucun outil) | **Supprimé** : aucun message n'atteint un modèle |
| Dépendance à Ollama pour le chat | Oui | Non : Ollama ne sert que pour la newsletter |

**Pourquoi.** Le sujet exige un chatbot sécurisé et un produit « facile à utiliser ». Un chat à
commandes est prévisible, testable cas par cas, ne coûte aucun appel de modèle, et ne peut pas être
détourné par un message. L'IA reste là où elle apporte quelque chose : la rédaction de la newsletter.

## Commandes ajoutées

| Commande | Rôle |
|---|---|
| `/profile` | Consulter ses données |
| `/change-topics` | Choisir ses sujets (validation : 2–30 caractères, 10 maximum) |
| `/change-hours` | Choisir son heure d'envoi (`HH:mm` strictement vérifié) |
| `/suscribe` + `/confirm-suscribe` | S'abonner, en deux temps, avec information sur l'usage des données |
| `/unsuscribe` + `/confirm-unsuscribe` | Se désabonner |
| `/newsletter` | Recevoir sa newsletter immédiatement (appel du workflow de newsletter) |
| `/logout` + `/confirm` / `/cancel` | Se déconnecter, avec confirmation |
| `/delete-account` + `/confirm-delete` | Supprimer son compte et sa session (droit à l'effacement) |
| `/help` | Liste des commandes |

Les actions destructrices (déconnexion, suppression) demandent toujours une **confirmation**.

## Lien avec le workflow de newsletter

Le nœud **Newsletter Sub - Workflow** (*Execute Workflow*) appelle le workflow de newsletter avec le
`userId` **issu de la session** (jamais saisi par l'utilisateur). Les deux workflows étaient auparavant
liés uniquement par la table `Users`.

> Après un import, ce nœud doit être reconnecté au workflow de newsletter de l'installation locale.

## Points à surveiller

- Le texte de `/help` affiche `/subscribe` alors que le workflow reconnaît `/suscribe` : à aligner.
- Le pied de page de la newsletter parle de la commande `unsubscribe` : la commande réelle est `/unsuscribe`.

Mode d'emploi pour l'utilisateur : [USER_GUIDE.md](../USER_GUIDE.md).
