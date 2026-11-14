# Problèmes fréquents

Erreurs rencontrées pendant l'installation et l'utilisation de Persona, avec leur cause et
leur solution. Pour les erreurs liées aux credentials (Ollama, SMTP), voir aussi
[CREDENTIALS.md](CREDENTIALS.md).

| Symptôme | Cause | Solution |
|---|---|---|
| `TLS handshake timeout` au `docker compose up` | Réseau, pull depuis `ghcr.io` | Relancer la commande |
| Credential Ollama : *Couldn't connect* | `localhost` désigne le conteneur | Base URL `http://host.docker.internal:11434`, ajouter `extra_hosts` |
| Le modèle n'apparaît pas | Non téléchargé, ou Ollama injoignable | `ollama pull mistral:7b`, vérifier `OLLAMA_HOST` |
| Inscription ou connexion en erreur dans un nœud Code | Module `crypto` non autorisé | `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (services `n8n` et `runners`), redémarrer |
| `Data table … could not be found` | Table absente, mal nommée, ou nœud en *From list* | Créer `Users` et `Sessions`, mettre les nœuds en **By Name** |
| `/newsletter` échoue ou ne fait rien | Lien du sous-workflow non refait | Re-sélectionner le workflow dans **Newsletter Sub - Workflow** |
| Le chat renvoie une erreur 404 | Workflow non publié, ou chat non public | **Publish** + **Make Chat Publicly Available** |
| Connexion avec un email inconnu : erreur | **Always Output Data** désactivé | L'activer sur **Look Up User** et **Update Login Attempts** (onglet *Settings*) |
| SMTP `wrong version number` | Port et SSL/TLS incompatibles | `587` sans SSL/TLS, ou `465` avec SSL/TLS |
| SMTP `535 Authentication failed` | Mauvaise clé, ou mot de passe Gmail ordinaire | Clé SMTP Brevo, ou mot de passe d'application Gmail |
| Email refusé par Brevo | Expéditeur non vérifié | Vérifier l'adresse dans **Expéditeurs, domaine, IP** |
| Aucun email à l'heure choisie | Mauvais fuseau (La Réunion), workflow non publié, adresse fictive | Voir [Tester un envoi](#tester-rapidement-un-envoi-planifié) |
| Génération très lente | Modèle 7B sur processeur | Prévoir quelques minutes, ou un modèle plus léger |
| Workflow bloqué sur *Send an Email* | Opération *Send and Wait* | Choisir **Send** |

## Si rien ne marche

1. Vérifiez l'état des services : `cd n8n && docker compose ps`.
2. Regardez les logs : `docker compose logs -f n8n`.
3. Ouvrez l'onglet **Executions** du workflow concerné : le dernier nœud en erreur indique l'origine du problème.
4. Vérifiez que les deux workflows sont **publiés** et que les Data tables `Users` et `Sessions` existent.
