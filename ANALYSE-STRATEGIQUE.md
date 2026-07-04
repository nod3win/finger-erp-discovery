# FingerERP × IA — Analyse stratégique

*Préparé le 4 juillet 2026, avant l'appel avec Omer (samedi 8h, heure de Kinshasa).*

**Sources analysées** : 207 messages WhatsApp, guide d'utilisation FingerERP 10.2.4 (94 p., 2017), guide d'installation, activité LinkedIn d'Omer (19 posts), grille tarifaire (capture), transcriptions Whisper des 4 vidéos (~47 min, dans `Videos/transcripts/`).

---

## 1. Fiche produit — ce qu'est FingerERP

| | |
|---|---|
| **Éditeur** | Omer Pitou Ntumba Katuala (CMA, Oracle Certified Professional) — comptable **et** développeur, Kinshasa. Société Finger E-Solutions (LLC Delaware), distribution via Multivers Technologies |
| **Produit** | ERP conforme **SYSCOHADA révisé** (OHADA) pour entreprises en RDC |
| **Modules** | Stocks, Débiteurs, Créditeurs, Trésorerie, Comptabilité, Paie, Immobilisations, Admin + modules métiers (douane, hôtel, école, courrier « GDocs », RH) |
| **Versions** | v10.2.4 (2017, Java Swing desktop + MySQL 5.7) → Cloud20 (~2020) → Suite20 v11 → **e-Suite 12** (2026, en validation, 2 clients) |
| **Stack v12** | **Spring (Java) + Thymeleaf + htmx**, MySQL — **expose une API REST** ✅ |
| **Modèle éco** | Licences +10 k$ (tiers Free / Standard / Business) **ou location d'instance** (donc il héberge une partie des clients) |
| **Clients** | Gecamines, sociétés libanaises, agences en douane du Katanga, ambassades… |
| **Différenciateur** | Génération automatique des écritures comptables via mapping (catégories d'articles / classifications de tiers / registres / rubriques de paie), états OHADA en un clic, facturation en masse (250 contrats en <2 s), module « Équilibre Système » de réconciliation |

**Contexte marché** : la v12 inclut **Facno**, module de facture normalisée **homologué DGI**. C'est un moteur réglementaire — toutes les entreprises congolaises devront produire des factures normalisées. C'est SA fenêtre de croissance, et donc la nôtre.

---

## 2. Les 5 indices qui comptent vraiment

### 2.1 Il a déjà annoncé notre produit — sans jamais le livrer
Post LinkedIn ~2023 : *« très bientôt un gros événement pour présenter une autre innovation Finger dénommée **"finger e-accountant", le comptable virtuel** »*. Trois ans plus tard, rien n'est sorti.

→ **Angle d'attaque n°1** : on n'arrive pas avec une idée d'IA générique, on arrive pour **concrétiser SA vision, sous SA marque**. Vu sa fierté de marque (« développé par un Congolais pour le Congo », dans chaque vidéo), la surcouche doit être en **marque blanche Finger**, pas la nôtre.

### 2.2 Son vrai goulot d'étranglement, c'est lui-même
- « Trop busy » dans chaque conversation ; il développe quasi seul (cherchait un dev React sur LinkedIn) ; il fait dev + vente + formation + support.
- **Pas de manuel v12** (« je n'ai pas encore eu le temps d'écrire ça ») — le training se fait sur un vieux PDF.
- Son assistant **corrige à la main** les fichiers Excel des clients (« généralement ce sont des erreurs de format de dates »).

→ Tout ce qui lui rend des heures a une valeur immédiate **pour lui**, indépendamment de ses clients.

### 2.3 L'ERP est architecturalement parfait pour une surcouche externe
- **L'import Excel est LE mécanisme d'intégration universel du produit.** Chaque module a un bouton Importer, et chaque import a un « Exporter Format » qui génère le gabarit attendu. Ces gabarits existaient déjà en v10 (2017) : ce sont des contrats d'interface stables.
- **Tout repose sur MySQL**, et la v12 **expose une API REST** — deux voies d'accès aux données sans toucher son code.
- Le cœur métier est un **moteur de mapping comptable** : les données sont structurées et cohérentes par construction. Idéal pour du function calling fiable.

### 2.4 Ses demandes explicites (déjà validées sur WhatsApp)
1. **Agent IA de support client** — « l'objectif est d'avoir un agent IA qui servirait d'agent support pour les clients »
2. **Analyse des données clients** — orientée « santé financière »
3. Budget **5–15 k$** déjà qualifié de « reasonable »

### 2.5 Il est comptable, dev, et il adore le SQL
Il anime la chaîne WhatsApp **FingerSQLBank**, organise des concours SQL étudiants. L'argument déjà placé sur WhatsApp — *« le LLM appelle des fonctions prédéfinies + vérification mathématique des résultats »* — est exactement le bon registre.

→ Ne jamais vendre « l'IA lit ta base et répond ». Vendre : **« l'IA n'invente aucun chiffre ; chaque nombre sort d'une requête SQL/API vérifiée ; l'IA ne fait que raconter. »**

---

## 3. L'offre : un socle + 3 briques

### Socle — la base de connaissance v12 *(livrable n°0)*
Il n'a pas de doc v12 et pas le temps de l'écrire. On la construit pour lui : à partir de son draft, du vieux guide, de captures/enregistrements de la v12, on produit **à la fois** :
- le **corpus structuré** qui alimente l'IA,
- un **manuel d'utilisation humain** (PDF/site) qu'il peut distribuer à ses clients.

C'est le livrable qui débloque tout le reste, avec une valeur autonome même si le projet s'arrêtait là. Son point faible (pas de doc) devient la première victoire du projet.

### Brique 1 — L'assistant support *(sa demande explicite)*
Chatbot sur la base de connaissance, répond en français aux questions « comment faire X » avec les étapes exactes. Deux canaux :
- **Widget web** dans la v12 — une ligne de `<script>` dans son layout Thymeleaf, la seule modification qu'on lui demande (5 min de son temps) ;
- **WhatsApp Business** — LE canal naturel en RDC, qu'il utilise déjà lui-même (FingerSQLBank). Un support FingerERP 24/7 sur WhatsApp est un argument commercial en soi.

**Valeur clients** : réponses immédiates. **Valeur Omer** : le support scale sans embauche + chaque question loggée révèle ce qui bloque réellement ses utilisateurs.

### Brique 2 — Le « docteur d'imports » *(le quick win le plus démontrable)*
Le client dépose son fichier Excel avant import :
- validation contre le gabarit « Exporter Format » du module concerné,
- **correction automatique** : formats de dates (son pain point n°1 mot pour mot), signes débit/crédit, colonnes TauxOp/TauxRef, comptes inexistants…,
- rapport d'erreurs en français + fichier propre en sortie.

Zéro API nécessaire : on ne touche que des fichiers. Fonctionne pour **toutes les versions**, y compris les vieux clients desktop v10/v11 → **100 % de sa base installée**, pas juste les 2 clients v12.

### Brique 3 — L'analyste financier *(sa 2e demande : santé financière)*
Chat + rapports programmés où le dirigeant interroge ses propres données :
> « Quels clients ont plus de 90 jours de retard ? » · « Ma trésorerie tient combien de semaines ? » · « Compare mes charges télécom 2025 vs 2026 par centre de coûts. »

Techniquement : **function calling sur un catalogue de requêtes prédéfinies et testées** (balance âgée, résumés d'opérations, situation de trésorerie, balance générale — les rapports qui existent déjà dans son moteur d'éditions), calculs faits en code, le LLM sélectionne, paramètre et rédige. Plus des **alertes proactives** : stock sous seuil, créance qui passe 90 jours, déséquilibre détecté.

**C'est ça qu'on baptise « finger e-accountant ».**

### Plus tard *(à évoquer, pas à vendre maintenant)*
**Assistant de clôture** : la fin de période est la procédure la plus rituelle et anxiogène du logiciel (poster engagements → écritures récurrentes → clôturer trésorerie → commercial → écriture de résultat → clôturer compta, dans l'ordre, avec vérification d'équilibre). Un agent qui guide pas à pas et vérifie chaque étape — les comptables vont l'adorer.

---

## 4. Le modèle économique — le « plus pour lui »

Aujourd'hui : licences one-shot +10 k$. L'add-on IA se vend en **abonnement mensuel par entreprise cliente** (les coûts d'API récurrents justifient naturellement l'abonnement) — ordre de grandeur **50–150 $/mois** selon le tier Free/Standard/Business.

Structure possible :
- **Fee de développement par phases** : les 5–15 k$ déjà validés ;
- **Partage du revenu récurrent** : par ex. Omer 60–70 % / nous 30–40 % (couvre API + maintenance).

On ne lui vend pas un coût : on lui vend **sa première ligne de revenu récurrent** + un différenciateur commercial (« le seul ERP OHADA avec un comptable virtuel intégré ») au moment exact où le marché Facno s'ouvre.

---

## 5. Architecture de la surcouche indépendante

**Principe directeur : sidecar. Zéro modification de son code, zéro dépendance à sa roadmap.** C'est aussi l'argument de vente : « je n'ai besoin ni de ton code source, ni de ton temps de dev ».

```
┌──────────────────────────────────────────────────────────┐
│           SURCOUCHE IA  (notre stack, notre infra)        │
│   Base de connaissance (RAG) · Docteur d'imports          │
│   Analyste financier (function calling → requêtes         │
│   vérifiées) · Widget web · Canal WhatsApp                │
└──────┬──────────────┬──────────────────┬─────────────────┘
       │ (a) rien     │ (b) fichiers     │ (c) lecture seule
       ▼              ▼                  ▼
  Docs / vidéos   Gabarits Excel    API REST v12 (préféré)
  (aucun accès    « Exporter        et/ou MySQL read-only
  à ses systèmes)   Format »        (réplica) — jamais
                                    d'écriture
                    FINGER ERP  (intouché)
```

### Les trois coutures d'intégration (par intrusivité croissante)

**(a) La doc — aucune intégration.** Le support bot ne demande aucun accès à ses systèmes. Déployable dès que la base de connaissance existe. Phase 1 sans aucun risque perçu pour lui.

**(b) Les fichiers — contrats d'interface = gabarits Excel.** Le docteur d'imports ne connaît que les formats « Exporter Format », stables depuis 2017.

**(c) Les données — API REST en premier choix.** La v12 expose une API REST : c'est la voie royale pour l'analyste financier sur les clients v12, car elle respecte son modèle de sécurité (rôles/tâches par utilisateur) et le schéma peut évoluer sans nous casser. En complément ou repli : utilisateur MySQL **lecture seule** (ou réplica) — utile pour les agrégats lourds et pour les clients v10/v11 sans API.

À valider à l'appel : surface réelle de l'API (auth, couverture des modules, doc OpenAPI/Swagger ?).

### Déploiement et multi-tenant
- **Instances hébergées par Omer** (offre location v12) : intégration triviale, API accessible directement.
- **Clients on-premise** (desktop v10/v11, MySQL local, connectivité RDC variable) : petit **agent connecteur local** qui pousse des agrégats chiffrés vers le cloud, ou déploiement entièrement local pour les gros comptes sensibles (type Gecamines).

### Garde-fous (répondent au « ça me semble sensible »)
1. L'IA **n'écrit jamais** dans l'ERP (lecture seule, même via l'API).
2. Tout chiffre affiché provient d'une requête du catalogue, exécutée en code.
3. **Minimisation des données** : seuls les agrégats nécessaires transitent vers l'API LLM.
4. **Journal d'audit** de toutes les questions/réponses.
5. Bonus qui lui parlera : chaque réponse de l'analyste peut **afficher la requête SQL/l'appel API utilisé** — pour le fondateur de FingerSQLBank, c'est une feature.

### Avantage stratégique pour nous
La surcouche étant indépendante, le même produit (support bot + docteur d'imports + analyste OHADA) est **réplicable pour d'autres éditeurs d'ERP OHADA** de la région. FingerERP devient notre référence, pas notre plafond.

---

## 6. Checklist pour l'appel de samedi

**À obtenir :**
1. Le **draft du manuel v12** + le **PDF de training** (promis sur WhatsApp) ;
2. Un **accès à une instance de démo v12** ;
3. La **doc de l'API REST** (ou au minimum : auth, endpoints disponibles, Swagger ?) ;
4. **3–5 vrais fichiers d'import ratés** de clients (anonymisés) → matière première d'une démo « docteur d'imports » qui fera mouche ;
5. Les **20 questions de support les plus fréquentes** de son assistant.

**À cadrer :**
6. Répartition de sa base clients : combien d'instances hébergées vs on-premise, sur quelles versions ?
7. Sensibilité données / hébergement : des clients exigeront-ils du local (Gecamines, ambassades) ?
8. Valider le modèle : fee de dev par phases + abonnement récurrent partagé, **marque blanche « finger e-accountant »**.

**Phasage à proposer (aligné sur ce qui est déjà accepté sur WhatsApp) :**

| Phase | Contenu | Dépendances |
|---|---|---|
| 0 | Base de connaissance v12 + manuel | Draft + accès démo |
| 1 | Assistant support (widget + WhatsApp) + docteur d'imports | Phase 0 + gabarits + fichiers ratés |
| 2 | Analyste financier / e-accountant (API REST, function calling, alertes) | Doc API + accès données |
