# Le workflow de newsletter : de la V1 à la version actuelle

Workflow concerné : `Persona-Wokflow-newsletter.json`. Fonctionnement complet : [NEWSLETTER.md](../NEWSLETTER.md).

## V1 (7 novembre)

```text
Schedule Trigger → Get row(s) → Code (utilisateurs dont c'est l'heure) → Loop Over Items
  → 5 × RSS Read → Merge → Filter (24 h) → Sort → Limit → Aggregate
  → Basic LLM Chain (l'IA choisit ET résume) → Send an Email (texte)
```

## Version actuelle (refonte du 13 novembre)

| Sujet | V1 | Maintenant | Pourquoi |
|---|---|---|---|
| Choix des articles | **Par l'IA**, à partir d'une liste d'une vingtaine d'articles | **En code** (nœud *Select Articles*) : mots-clés des sujets, 6 articles au maximum, extraits de 150 caractères | Le prompt dépassait le contexte du modèle (4096 tokens) et la génération durait une dizaine de minutes ; le tri en code est fiable et instantané |
| Sujets de l'utilisateur | Insérés dans le prompt de l'IA | Utilisés **seulement** par le tri en code (nœud *Build Prompt*) | Un sujet piégé ne peut plus donner d'ordres au modèle |
| Format de l'email | Texte simple | **HTML** (bandeau, sujets, articles, pied de page) | Email plus lisible, liens cliquables |
| En cas d'échec de l'IA | Aucune gestion | 2 essais, puis **email d'information** à l'utilisateur (*Code in JavaScript2* et *Send an Email1*) | L'utilisateur n'est jamais sans nouvelles |
| Déclencheurs | Schedule Trigger seul | + **appel depuis le chatbot** (`/newsletter`, nœuds *When Executed by Another Workflow* et *Get User*) | Obtenir la newsletter sans attendre, et exigence du sujet : tout passe par le chat |
| Sans heure enregistrée | Utilisateur ignoré | Heure par défaut : **08:00** | Un compte sans heure reçoit tout de même sa newsletter |
| Sans sujets | Utilisateur ignoré | **Newsletter générale** (« l'essentiel du jour ») | Idem |
| Modèle | `mistral:7b` | `mistral:7b`, température 0,2, 600 tokens maximum, maintien en mémoire 30 min | Réponses plus stables et plus rapides |
| Fournisseur d'envoi | Gmail (mot de passe d'application) | Brevo ou Gmail, au choix (credential SMTP) | Gmail demandait un numéro de téléphone pour le mot de passe d'application |
| Flux en panne | Bloquait le workflow | **Continue on error** sur chaque lecture | Un média en panne ne bloque pas la newsletter |

## Points d'attention après cette refonte

- **Le filtre des utilisateurs du chemin planifié** ne vérifie plus ni les sujets ni l'état d'abonnement
  (`suscribed`) : un utilisateur désabonné peut donc encore recevoir un email à son heure. À corriger,
  voir [RGPD.md](../RGPD.md) (point bloquant n°1).
- L'adresse d'expéditeur est écrite dans les nœuds *Send an Email* : à remplacer par une adresse
  générique avant de publier le dépôt.
- Les valeurs réellement utilisées dans l'instance (réglages exacts, pied de page, échappement du texte
  dans l'email HTML) doivent être réexportées, pour que le fichier du dépôt corresponde à l'instance.
