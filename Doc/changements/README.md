# Changements majeurs du projet Persona

Ce dossier raconte comment le projet a évolué, sans détailler chaque modification. Pour chaque
grand chantier : **ce qu'il y avait avant, ce qui a changé, pourquoi**.

| Document | Sujet |
|---|---|
| [01-authentification.md](01-authentification.md) | Authentification et sécurité du chat : de la première version à la version finale |
| [02-chatbot.md](02-chatbot.md) | Le chatbot : de l'assistant IA au chatbot à commandes |
| [03-newsletter.md](03-newsletter.md) | Le workflow de newsletter : de la V1 à la version actuelle |
| [04-tests-et-documentation.md](04-tests-et-documentation.md) | Tests, sécurité, RGPD et documentation ajoutés |

## Chronologie (historique git)

| Date | Étape | Commit |
|---|---|---|
| 2 nov. | Mise en place de la stack n8n (Docker, SearXNG) | `bc08c34` |
| 5 nov. | Premier workflow de connexion et d'authentification | `27be788`, `1f8f680` |
| 7 nov. | Première version du workflow de newsletter (V1) et du README | `e55e29f` |
| 9–10 nov. | Corrections du chatbot, nouveau workflow | `fe78a9d`, `bf48adf`, `f601be8`, `88f808a` |
| 12 nov. | Correction du chatbot et du processus d'authentification | `538f5cc`, `dcdb287` |
| 12 nov. | Tests d'authentification exécutés ([TEST_RESULTAT.md](../TEST_RESULTAT.md)) | – |
| 13 nov. | Refonte du workflow de newsletter | `927da61` |
| 13 nov. | Envoi direct de la newsletter depuis le chat (`/newsletter`) | `c9c204c` |
| 14 nov. | README complété, RGPD, guides, `.env.example` | – |

## Les cinq changements qui comptent le plus

1. **Les mots de passe ne sont plus qu'une affaire de code déterministe** : hash `scrypt` avec sel,
   verrouillage enregistré en base, sessions à expiration.
2. **L'IA a été retirée du chat** : le chatbot est devenu un chatbot à commandes, ce qui supprime
   l'injection de prompt par les messages des utilisateurs.
3. **Les Data tables sont référencées par leur nom** et non par leur identifiant interne :
   les workflows s'importent sur n'importe quelle installation.
4. **Le tri des articles se fait en code** et non par l'IA, ce qui a ramené la génération d'une
   dizaine de minutes à quelques minutes sur processeur.
5. **La newsletter peut être demandée à la demande** (`/newsletter`), sans dépendre du minuteur.
