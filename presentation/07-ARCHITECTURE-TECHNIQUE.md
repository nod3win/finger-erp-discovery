# Architecture technique — la surcouche indépendante

> Principe : **sidecar**. Zéro modification du code FingerERP, zéro dépendance à la roadmap d'Omer. C'est aussi l'argument de vente : « je n'ai besoin ni de ton code source, ni de ton temps de dev ».

---

## 1. Vue d'ensemble

```
                    ┌─────────────────────────────────────────────┐
   Clients Finger   │        PLATEFORME IA (notre stack)          │
  ┌──────────────┐  │  assistant.finger-e-solutions.com           │
  │ Navigateur ───┼─▶│  ┌─────────────┐  ┌──────────────────┐     │
  └──────────────┘  │  │ App web     │  │ Routeur LLM       │     │
  ┌──────────────┐  │  │ (chat, docs,│  │ (multi-fournisseur│     │
  │ WhatsApp ─────┼─▶│  │  imports)   │  │  par tâche)       │     │
  └──────────────┘  │  └──────┬──────┘  └──────────────────┘     │
                    │         │                                   │
                    │  ┌──────▼──────────────────────────────┐    │
                    │  │ Cœur : RAG manuel · Docteur imports │    │
                    │  │ Analyste (function calling → catalo-│    │
                    │  │ gue de requêtes vérifiées) · Alertes│    │
                    │  └──┬───────────┬──────────────┬───────┘    │
                    └─────┼───────────┼──────────────┼────────────┘
                     (a)  │      (b)  │         (c)  │  lecture seule
                          ▼           ▼              ▼
                    Manuel v12   Gabarits Excel   API REST v12 ──┐
                    (aucun accès («Exporter       (préféré)      │ FINGER ERP
                    aux systèmes  Format»)        MySQL read-only│ (intouché)
                    d'Omer)                       (complément/   │
                                                  clients v10-11)┘
```

## 2. Les trois coutures d'intégration (par intrusivité croissante)

**(a) La documentation — aucune intégration.** Le support bot ne touche à rien. Déployable dès que le manuel v12 existe. Phase 1 sans aucun risque perçu.

**(b) Les fichiers — contrat d'interface = gabarits Excel.** Le docteur d'imports ne connaît que les formats « Exporter Format », stables depuis la v10 (2017). Compatible avec 100 % de la base installée, desktop compris. Corrections déterministes en code (dates, signes, colonnes) ; le LLM ne fait que le diagnostic et les cas ambigus.

**(c) Les données — API REST v12 en premier choix.** Confirmé : la v12 expose une API REST. Avantages : respecte son modèle de sécurité (rôles/tâches par utilisateur), nous isole des évolutions du schéma, et permet à terme des actions (toujours validées par l'humain). En complément : utilisateur MySQL **lecture seule** pour les agrégats lourds et les clients v10/v11 sans API.
À vérifier à l'appel : auth (token ? session ?), couverture des modules, doc/Swagger, pagination.

## 3. L'intégration dans la v12 : optionnelle, une ligne

La plateforme vit **à part**. Le jour où Omer veut l'intégrer :
- un simple lien « Assistant » dans le menu de la v12, ou
- un widget `<script>` une-ligne dans son layout Thymeleaf (SSO simple par token signé pour que le client n'ait pas à se reconnecter).

Rien dans le produit ne dépend de cette intégration. **C'est lui qui choisit le moment.**

## 4. Le canal WhatsApp

- **WhatsApp Business API** (via Meta Cloud API ou un BSP type 360dialog/Twilio) sur un numéro Finger dédié ;
- Conversations de service : coût Meta quasi nul ; notifications sortantes (alertes, rapports) = templates payants à quelques centimes — inclus dans l'abonnement ;
- Support des **notes vocales** (transcription Whisper) — usage très courant en RDC ;
- Identification du client par numéro de téléphone enregistré → rattachement à son entreprise/instance.

## 5. Multi-tenant et déploiement

| Cas | Approche |
|---|---|
| Instances v12 **hébergées par Omer** (offre location) | Accès API direct depuis notre cloud ; un connecteur par instance ; config par tenant |
| Clients **on-premise** (v10/v11 desktop, MySQL local) | Phase 1-2 : rien à installer (docs + fichiers suffisent). Phase 3 : petit **agent connecteur local** qui pousse des agrégats chiffrés vers notre cloud (pull sortant uniquement, pas de port ouvert) |
| Très gros comptes sensibles (Gecamines, ambassades) | Déploiement entièrement local en tier Enterprise, facturé au client (voir doc 06 §4) |

Données par tenant strictement cloisonnées (une base/schéma par entreprise cliente), chiffrement au repos, clés API par tenant.

## 6. Garde-fous (à réciter à Omer)

1. **L'IA n'écrit jamais dans l'ERP** — lecture seule, même via l'API (v1) ;
2. **Aucun chiffre inventé** — tout passe par le catalogue de requêtes vérifiées, calculs en code ;
3. **Minimisation des données** — seuls les agrégats nécessaires à la question transitent vers l'API du modèle ; jamais de dump de base ;
4. **Journal d'audit** complet : qui a demandé quoi, quelle requête a été exécutée, quelle réponse a été donnée ;
5. **Transparence** : chaque réponse de l'analyste peut afficher la requête SQL/l'appel API utilisé ;
6. **Escalade humaine** : en dessous d'un seuil de confiance, l'IA transmet à l'équipe d'Omer au lieu de répondre.

## 7. Stack pressenti (notre choix, à affiner)

- **Backend plateforme** : Python (FastAPI) ou Node/TypeScript — notre vitesse de dev prime ;
- **Routeur LLM** : couche d'abstraction multi-fournisseurs (voir doc 06 §5) — aucun vendor lock-in ;
- **RAG** : base vectorielle managée simple (pgvector suffit largement à ce volume) ;
- **Front** : web app responsive (les clients sont souvent sur mobile) ;
- **Hébergement** : cloud EU/US standard ; latence acceptable depuis Kinshasa ; penser aux coupures — WhatsApp est aussi le canal le plus résilient à la connectivité.
