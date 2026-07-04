# L'offre — 3 livrables concrets

> Principe directeur : **friction minimale pour Omer**. Chaque livrable est autonome, a de la valeur seul, et ne demande ni son code source, ni son temps de développement. L'intégration dans FingerERP est toujours optionnelle et se fait quand LUI le décide.

---

## Livrable 1 — Le manuel d'utilisation de la v12 *(le fondement)*

**Ce que c'est :** le manuel complet de FingerERP e-Suite 12, écrit par nous, à partir de :
- son draft + le PDF de training interne,
- le guide 10.2.4 (structure des modules identique : Paramétrage → Initialisation → Traitements → Données → Dashboard → Éditions),
- un accès à une instance de démo v12 (captures d'écran, parcours réels),
- ses réponses à nos questions (2-3 sessions courtes max).

**Ce qu'il reçoit :**
1. Un **manuel humain** (PDF + version web) qu'il distribue à ses clients et utilise pour le training — le document qu'il n'a « pas eu le temps d'écrire » ;
2. La même connaissance sous forme de **base structurée pour l'IA** (le cerveau des livrables 2 et 3).

**Pourquoi en premier :** valeur immédiate même si le projet s'arrêtait là ; il résout un problème qu'il a AUJOURD'HUI (formation, onboarding, support sur vieux PDF) ; et il débloque tout le reste. C'est aussi le livrable le moins risqué pour lui — parfait pour établir la confiance.

**Prérequis :** draft manuel, PDF training, accès démo v12.

---

## Livrable 2 — La plateforme support IA *(plateforme web à part + WhatsApp)*

**Ce que c'est :** une plateforme web **indépendante** (ex. `assistant.finger-e-solutions.com`, marque blanche Finger, ses couleurs, son logo) où les clients FingerERP posent leurs questions et obtiennent des réponses sourcées depuis le manuel, avec les étapes exactes.

**Les deux canaux :**
1. **Plateforme web autonome** — accessible immédiatement, sans toucher à la v12. Comptes clients gérés par nous (ou provisionnés par Omer). Le jour où il veut, l'assistant s'intègre dans la v12 via un simple lien ou un widget une-ligne — mais **rien ne dépend de ça**.
2. **Bot WhatsApp Business** — le canal le plus naturel pour ses clients en RDC (lui-même anime FingerSQLBank sur WhatsApp). Le client écrit au numéro Finger, l'IA répond 24/7, escalade à l'assistant humain d'Omer quand elle ne sait pas.

**Fonctionnalités v1 :**
- Q&A sur l'application (« comment clôturer la trésorerie ? », « comment importer mon inventaire physique ? ») avec réponses pas-à-pas sourcées du manuel ;
- **Docteur d'imports** : le client dépose son fichier Excel → validation contre le gabarit « Exporter Format » du module → correction automatique (formats de dates — son pain point n°1 —, signes débit/crédit, TauxOp/TauxRef) → rapport d'erreurs en français + fichier propre. Fonctionne pour TOUTES les versions de FingerERP, y compris les clients desktop v10/v11 ;
- Escalade humaine : si l'IA n'est pas sûre, ticket vers l'équipe d'Omer avec le contexte déjà résumé ;
- **Tableau de bord pour Omer** : toutes les questions posées, les sujets qui reviennent, les clients actifs — il découvre enfin ce qui bloque réellement ses utilisateurs.

**Valeur clients :** réponses immédiates 24/7, plus d'imports ratés.
**Valeur Omer :** son support scale sans embauche ; son assistant humain se concentre sur les cas complexes ; la donnée support alimente sa roadmap produit.

**Prérequis :** Livrable 1 + fichiers d'import ratés réels + numéro WhatsApp Business.

---

## Livrable 3 — L'analyste financier *(« finger e-accountant »)*

**Ce que c'est :** dans la même plateforme, un espace où le dirigeant interroge **ses propres données** en français :

> « Quels clients ont plus de 90 jours de retard ? » · « Ma trésorerie couvre combien de semaines de charges ? » · « Compare mes ventes S1 2025 vs S1 2026 par centre d'activité. » · « Résume ma santé financière ce mois-ci. »

**Comment (l'argument qui le rassure) :**
- Connexion en **lecture seule** à l'API REST de la v12 (et/ou MySQL read-only en complément) ;
- **Function calling sur un catalogue de requêtes prédéfinies et testées** — balance âgée, résumés d'opérations, situation de trésorerie, balance générale : les rapports que son moteur d'éditions produit déjà ;
- Les calculs sont faits **en code, jamais par le LLM** — l'IA sélectionne, paramètre et rédige ;
- Chaque réponse peut afficher **la requête utilisée** (pour le fondateur de FingerSQLBank, c'est une feature) ;
- Rapports programmés : synthèse hebdo/mensuelle envoyée par email ou WhatsApp + **alertes proactives** (créance qui passe 90 jours, stock sous seuil, trésorerie tendue).

**Valeur clients :** un directeur non-comptable comprend enfin ses états OHADA ; préparation banque/fisc facilitée (la raison d'être n°1 de FingerERP dans sa propre présentation : « l'incapacité des PME à produire des états financiers fiables auprès du fisc et des banques »).
**Valeur Omer :** LA fonctionnalité vitrine — « le seul ERP OHADA avec un comptable virtuel » — et le cœur de l'abonnement premium.

**Prérequis :** doc de l'API REST v12, accès à une instance avec données de démo, cadrage hébergé vs on-premise.

---

## Phasage et cadre financier

| Phase | Livrable | Durée indicative | Fee de dev |
|---|---|---|---|
| 1 | Manuel v12 + base de connaissance | 3-4 semaines | 2 000 – 3 000 $ |
| 2 | Plateforme support web + WhatsApp + docteur d'imports | 4-6 semaines | 4 000 – 6 000 $ |
| 3 | Analyste financier + alertes | 5-7 semaines | 5 000 – 7 000 $ |
| — | **Total** | ~3-4 mois | **11 000 – 16 000 $** (dans la fourchette actée « reasonable ») |

+ **Abonnement mensuel par entreprise cliente** (voir [03-ARGUMENTAIRE-ECONOMIQUE.md](03-ARGUMENTAIRE-ECONOMIQUE.md)) : couvre l'inférence IA, l'hébergement, la maintenance — et crée le revenu récurrent partagé.

**Jalon de décision après chaque phase** : il paye ce qui est livré, il décide de continuer ou pas. Zéro engagement tunnel — encore une fois, friction minimale.
