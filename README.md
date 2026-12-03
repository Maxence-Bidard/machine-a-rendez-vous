# Machine à rendez-vous : prospection B2B automatisée

Un système qui trouve des entreprises à prospecter, vérifie leurs coordonnées, les note avec l'IA, écrit un premier email personnalisé, l'envoie, lit les réponses et relance, pour que le commercial n'ait plus qu'à faire les rendez-vous.

**Outils :** n8n · Supabase (PostgreSQL) · SQL · JavaScript · API REST · IA (Claude) · RGPD
**Statut :** en cours de développement (décembre 2026). Les 6 workflows sont construits ; les 3 premiers ont tourné sur de vraies données.

> Ce dépôt est une **vitrine** : le code est privé, car il s'agit de mon offre commerciale. Les captures viennent du **mode démo** du portail, avec des entreprises fictives.

---

## Comment ça marche

```mermaid
flowchart LR
    A[API publique<br/>des entreprises] --> B[1. Trouver<br/>des PME]
    B --> C[2. Trouver le site<br/>et l'email]
    C --> D[3. Noter et écrire<br/>l'email avec l'IA]
    D --> E[(Supabase)]
    E --> F[Portail client :<br/>valider les emails]
    F --> G[4. Envoyer<br/>les emails validés]
    G --> H[5. Lire et classer<br/>les réponses]
    G --> I[6. Écrire les relances<br/>avec l'IA]
    I --> F
```

n8n et le portail ne se parlent jamais directement : ils lisent et écrivent tous les deux dans la base Supabase.

| Étape | Ce qu'elle fait | Données |
|---|---|---|
| **1. Trouver des PME** | Interroge l'API publique Recherche d'entreprises selon la cible du client (secteurs, département, effectif). Écarte les entreprises en liquidation, celles qui refusent la prospection et les entrepreneurs individuels. Retient le bon décideur (président, gérant…). | Données publiques de l'État (SIRENE) |
| **2. Trouver le site et l'email** | Cherche l'entreprise sur Google, ouvre les sites et ne garde un site que s'il **prouve** que c'est la bonne entreprise (SIREN dans les mentions légales, ou code postal et nom). Relève l'email publié sur ce site. | Recherche Google (Serper) |
| **3. Noter et écrire** | L'IA lit le site, donne une **note sur 10** avec sa raison, et écrit le premier email si la note est d'au moins 6. | API Claude, environ 0,02 $ par prospect |
| **4. Envoyer** | Envoie un email validé toutes les 15 minutes, en semaine de 9 h à 17 h, avec une montée progressive (5, puis 10, puis 20 par jour) pour ne pas finir en spam. | SMTP |
| **5. Lire les réponses** | À chaque email reçu, retrouve l'email envoyé auquel il répond, puis l'IA classe la réponse. La réponse est enregistrée, le prospect mis à jour et ses relances prévues annulées. | Boîte mail, API Claude |
| **6. Relancer** | Chaque matin en semaine, choisit les prospects à relancer et l'IA écrit la relance, qui passe elle aussi par la validation du client. | API Claude |

## Les workflows dans n8n

Les six workflows, tels qu'ils apparaissent dans n8n.

**1. Trouver des prospects** : lecture des réglages, recherche dans l'API publique, ajout des nouvelles PME. Le workflow retient la page de résultats où il s'est arrêté.

![Workflow 1 dans n8n : trouver des prospects](captures/n8n-1-trouver-des-prospects.png)

**2. Trouver le site et l'email** : recherche Google (Serper), vérification des sites, puis enregistrement ou suppression du prospect sans site.

![Workflow 2 dans n8n : trouver le site et l'email](captures/n8n-2-site-et-email.png)

**3. Noter et écrire** : demande à Claude, lecture de la réponse, puis email à valider ou simple enregistrement de la note.

![Workflow 3 dans n8n : noter et écrire les emails](captures/n8n-3-noter-et-ecrire.png)

**4. Envoyer les emails validés** : toutes les 15 minutes, choix de l'email à envoyer, réservation, envoi, puis enregistrement. Si l'adresse est refusée, l'email est annulé ; sinon il est remis en attente et l'erreur est signalée.

![Workflow 4 dans n8n : envoyer les emails validés](captures/n8n-4-envoyer-les-emails.png)

**5. Lire les réponses** : à chaque email reçu, association avec l'email envoyé, classement par Claude, puis enregistrement de la réponse et annulation des relances prévues.

![Workflow 5 dans n8n : lire les réponses](captures/n8n-5-lire-les-reponses.png)

**6. Relancer** : chaque matin, choix des prospects à relancer, rédaction par Claude, puis ajout de la relance aux emails à valider.

![Workflow 6 dans n8n : relancer](captures/n8n-6-relancer.png)

## Le portail client

4 écrans pour que le client suive tout et garde la main : aucun email ne part sans sa validation.

| | |
|---|---|
| ![Tableau de bord](captures/1-tableau-de-bord.png) | ![Emails à valider](captures/2-emails-a-valider.png) |
| ![Prospects intéressés](captures/3-prospects-interesses.png) | ![Réglages](captures/4-reglages.png) |

## La qualité des données

- **Jamais deux fois la même entreprise** : dédoublonnage par SIREN.
- **Un site n'est gardé que s'il est prouvé** : SIREN trouvé sur la page, ou code postal et nom de l'entreprise.
- **Mesuré sur de vraies PME** : sans moteur de recherche, 17 % des sites et 12 % des emails trouvés (42 PME). Avec la recherche Google : **50 % des sites et 37 % des emails** au premier lancement.
- **L'IA est contrôlée** : la note est bornée dans le code, le texte du site est donné à l'IA comme une information et jamais comme une consigne, et les faits cités dans les emails ont été vérifiés sur les sites.

## Sécurité et RGPD

- **Base de données** : sécurité au niveau des lignes (Row Level Security). Chaque client connecté ne voit que ses propres données, et le portail n'a le droit de modifier que certaines colonnes.
- **RGPD** : seuls les emails publiés par l'entreprise sur son propre site sont utilisés, et l'email indique où l'adresse a été trouvée. Chaque email propose « Répondez STOP » : le prospect passe alors en « Désinscrit » et n'est plus jamais contacté. Les prospects sans site sont supprimés. La base est hébergée en Europe.
- **Pas de double envoi** : l'email est marqué « Envoyé » avant l'envoi, avec une condition sur son statut.

## Les tests

Chaque étape est testée sans toucher aux vraies données :
- la base et ses règles de sécurité, sur un PostgreSQL local (PGlite) ;
- les workflows, dans une copie jetable de n8n, avec un faux Supabase, une fausse recherche Google, une fausse IA et un faux serveur mail ;
- la recherche de site et d'email, sur 42 vraies PME.

## Prochaines étapes

- Mettre le portail en ligne
- Mesurer les rendez-vous obtenus sur ma propre prospection

---

Démo du portail sur demande.
