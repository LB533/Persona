# Tests, sécurité, RGPD et documentation

## Ce qui a été ajouté

| Document | Contenu | Pourquoi |
|---|---|---|
| [SECURITY.md](../SECURITY.md) | Données à protéger, menaces et mesures par nœud, limites connues | Le sujet demande de se protéger des utilisateurs malveillants |
| [TESTS.md](../TESTS.md) | Tests manuels d'inscription, connexion, blocage, injections, expiration, déconnexion | Le sujet exige de tester l'authentification « thoroughly » |
| [TEST_RESULTAT.md](../TEST_RESULTAT.md) | Résultats d'une exécution réelle : 107 vérifications, 93 réussies, 14 échecs | Prouver le comportement et trouver les défauts |
| [RGPD.md](../RGPD.md) | Données, bases légales, droits par commande, conservation, sous-traitants, points restants | « Attempt to follow basic GDPR guidelines » |
| [USER_GUIDE.md](../USER_GUIDE.md) | Guide du chatbot : fonctionnement et commandes | Produit « facile à utiliser » |
| [NEWSLETTER.md](../NEWSLETTER.md) | Fonctionnement du workflow de newsletter | Comprendre et justifier l'architecture à la keynote |
| `README.md` (racine) | Installation complète, credentials, import, test d'un envoi à +3 minutes | L'évaluateur installe depuis ce seul document |
| `n8n/.env.example` | Modèle de configuration de la stack, sans secret | Sans lui, la stack ne démarre pas sur une autre machine |

## Ce que les tests ont révélé

| Résultat | Détail | Action |
|---|---|---|
| Défaut : erreur 500 pour un email inconnu | *Always Output Data* manquant sur **Look Up User** et **Update Login Attempts** | Activer l'option, réexporter, relancer les tests |
| Aucune injection ne réussit | SQL, modèles `{{ }}`, shell, XSS, instructions au bot : refusées ou traitées comme du texte | Rien à corriger |
| Verrouillage, déconnexion, isolation des comptes | Conformes | Rien à corriger |
| Test mal conçu | Cinq échecs d'affilée sur un compte l'ont verrouillé et faussé les tests suivants (comportement voulu) | Cas relancés avec des comptes neufs |

## Corrections de documentation faites au passage

- Les anciennes sections « À compléter » du README ont été remplacées (prérequis, sources RSS,
  commandes, sécurité, RGPD).
- L'installation décrit maintenant la stack réelle du dépôt (`n8n/compose.yml`) et non un exemple générique.
- Le credential d'envoi documente Brevo, en plus de Gmail.
- Les chemins des documents ont été alignés (`Doc/TESTS.md` remplace l'ancien nom `TESTS_AUTH.md`).

## Reste à faire

Voir la section « Ce qui reste à faire » de [RGPD.md](../RGPD.md) et les « Limites connues » de
[SECURITY.md](../SECURITY.md) : filtre d'abonnement du chemin planifié, consentement à l'inscription,
correction de la commande dans le pied de page de l'email, désactivation de la sauvegarde des exécutions.
