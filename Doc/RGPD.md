# Persona et le RGPD

Persona est un prototype destiné à un client américain qui pourrait ouvrir son service à l'Europe.
Ce document explique quelles données sont traitées, pourquoi, quels droits l'utilisateur peut
exercer **depuis le chat**, et ce qui reste à faire. Il décrit l'état réel du projet, y compris
ses lacunes.

> Ce document est une analyse technique de conformité faite par l'équipe projet. Il ne remplace
> pas l'avis d'un juriste ni un registre de traitement officiel.

## 1. Peut-on stocker des adresses email ?

**Oui, à condition de respecter le RGPD.** Une adresse email est une **donnée personnelle**.
Elle peut être conservée si le traitement a une **finalité claire**, une **base légale**, une
**durée limitée**, et si la personne peut exercer ses droits. Persona stocke l'email pour deux
raisons précises : identifier l'utilisateur et lui envoyer la newsletter qu'il a demandée.

## 2. Données traitées

| Donnée | Où | Pourquoi | Obligatoire ? |
|---|---|---|---|
| Adresse email | Table `Users` | Connexion et envoi de la newsletter | Oui |
| Empreinte du mot de passe (`hashPassword`) | Table `Users` | Authentification | Oui |
| Sujets (`topics`) | Table `Users` | Choisir les articles | Non (newsletter générale sans sujets) |
| Heure d'envoi (`preferredTime`) | Table `Users` | Envoyer au bon moment | Non (08:00 par défaut) |
| État d'abonnement (`suscribed`) | Table `Users` | Respecter le choix de l'utilisateur | Oui |
| Compteur d'échecs, verrou (`failCount`, `lockedUntil`) | Table `Users` | Se protéger du brute-force | Oui (sécurité) |
| Session (`sessionId`, `userId`, `expiresAt`) | Table `Sessions` | Garder l'utilisateur connecté 24 h | Oui |
| Identifiant interne (`userId`) | Tables `Users`, `Sessions` | Relier les données d'un même utilisateur | Oui |

**Minimisation :** aucun nom, prénom, téléphone, adresse postale ni donnée de paiement n'est demandé.
Le mot de passe n'est **jamais** stocké en clair : seul un hash `scrypt` avec sel aléatoire est conservé.

**Pas de profilage invasif :** les sujets sont déclarés par l'utilisateur lui-même. Persona ne les
déduit pas de son comportement.

## 3. Bases légales et finalités

| Traitement | Finalité | Base légale (art. 6 RGPD) |
|---|---|---|
| Création et sécurité du compte | Permettre la connexion | Exécution du service demandé (contrat) |
| Envoi de la newsletter | Fournir le service choisi | **Consentement** : abonnement explicite en deux temps (`/suscribe`, puis `/confirm-suscribe`) |
| Verrouillage après 5 échecs | Protéger les comptes | Intérêt légitime (sécurité) |

Les données ne sont **ni vendues, ni utilisées à des fins publicitaires, ni réutilisées** pour un autre usage.

## 4. Consentement

L'abonnement est **actif et explicite**, jamais coché par défaut :

1. `/suscribe` affiche : *« By suscribing, you acknowledge that your email and your topics are used to send the newsletter. »*
2. Il faut taper `/confirm-suscribe` pour valider.

L'état est enregistré dans `suscribed`. Le consentement peut être **retiré aussi simplement qu'il est
donné** : `/unsuscribe` puis `/confirm-unsuscribe`.

**Limite :** l'inscription (`register`) ne montre pas encore de texte d'information sur l'usage des
données ; l'information est donnée à l'abonnement. Une phrase d'information à l'inscription est à ajouter.

## 5. Droits des utilisateurs

| Droit | Comment l'exercer | État |
|---|---|---|
| **Accès** (art. 15) | `/profile` : email, sujets, heure, abonnement | Fait |
| **Rectification** (art. 16) | `/change-topics`, `/change-hours` | Fait pour sujets et heure ; l'adresse email ne se modifie pas (supprimer le compte puis se réinscrire) |
| **Effacement** (art. 17) | `/delete-account` puis `/confirm-delete` : supprime le compte **et la session** | Fait |
| **Retrait du consentement** (art. 7) | `/unsuscribe` puis `/confirm-unsuscribe` | Fait |
| **Portabilité** (art. 20) | Export des données sur demande à l'administrateur (une ligne de la table `Users`, sans le hash) | Manuel |
| **Opposition, limitation** | `/unsuscribe` arrête les envois | Fait pour la newsletter |

Une demande doit être traitée sous **un mois** (art. 12). Les commandes du chat sont immédiates.

## 6. Durée de conservation

| Donnée | Durée |
|---|---|
| Compte (`Users`) | Jusqu'à la suppression par l'utilisateur (`/delete-account`) |
| Session (`Sessions`) | 24 h, supprimée à la déconnexion ou à la suppression du compte |
| Articles | Jamais stockés : lus à la volée dans les flux RSS, traités puis oubliés |
| Historique d'exécutions n8n | Peut contenir des emails et des mots de passe saisis dans le chat (voir §8) |

**À définir :** une durée d'inactivité au-delà de laquelle un compte est supprimé automatiquement
(par exemple 24 mois sans connexion), comme le recommande le principe de limitation de la conservation.

## 7. Sous-traitants et transferts

| Acteur | Rôle | Données reçues | Remarque |
|---|---|---|---|
| **Ollama (IA locale)** | Résumer les articles | Uniquement des articles publics ; **aucune donnée personnelle** | Tourne sur la machine : pas de fournisseur tiers |
| **Brevo (SMTP)** | Envoyer les emails | Adresse email du destinataire, contenu de la newsletter | Prestataire français, soumis au RGPD ; contrat de sous-traitance à signer en production |
| **Médias (flux RSS)** | Source des articles | Aucune | Flux publics |
| **n8n (auto-hébergé)** | Exécuter les workflows | Toutes | Hébergé en local ; en production, choisir un hébergement dans l'UE |

Le choix d'une **IA locale** est un atout RGPD : le contenu du compte ne quitte jamais l'infrastructure.
Pour un déploiement américain puis européen, il faudra encadrer l'hébergement (région UE pour les
utilisateurs européens) et documenter les éventuels transferts hors UE.

## 8. Mesures de sécurité (art. 32)

Voir [SECURITY.md](SECURITY.md). En résumé : hash `scrypt` avec sel, verrouillage anti brute-force,
sessions à expiration, isolation stricte des données par `userId`, messages neutres (pas de fuite sur
l'existence d'un compte), aucune IA dans le chat, aucun secret dans le dépôt.

**Point de vigilance :** le mot de passe est saisi dans un message de chat et apparaît donc dans
l'**historique d'exécutions** de n8n. En production, désactivez l'enregistrement des données
d'exécution du workflow chatbot (réglage du workflow : *Save successful production executions* → ne pas enregistrer).

