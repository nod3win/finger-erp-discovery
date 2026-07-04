# Infrastructure IA : API des labs vs GPU loué — et choix de modèle par tâche

> Décision interne (pas à présenter à Omer en détail — lui ne voit que « quelques dollars par client par mois »).

---

## 1. Estimation de la charge réelle

Hypothèse : **20 entreprises clientes abonnées** (scénario réaliste an 1).

| Usage | Volume estimé | Tokens/unité (in / out) | Total mensuel (in / out) |
|---|---|---|---|
| Support Q&A (web + WhatsApp) | ~30 conversations/jour | 20k / 4k par conversation (RAG inclus) | 18M / 3,6M |
| Docteur d'imports | ~10 fichiers/jour | 20k / 5k | 6M / 1,5M |
| Analyste financier | ~15 requêtes/jour | 10k / 2k (function calling multi-appels) | 4,5M / 0,9M |
| Rapports programmés + alertes | ~100/mois | 15k / 3k | 1,5M / 0,3M |
| **Total** | | | **~30M in / ~6M out par mois** |

C'est un **très petit volume** à l'échelle des LLM. C'est le fait déterminant de toute la décision.

## 2. Coût via les API des labs (à ce volume)

Prix Anthropic vérifiés (juillet 2026) ; autres labs = ordres de grandeur à re-vérifier avant signature :

| Modèle | $/M in | $/M out | Coût mensuel (30M/6M) | Note |
|---|---|---|---|---|
| Claude Opus 4.8 | 5,00 | 25,00 | ~300 $ | Le plus intelligent nécessaire nulle part en v1 |
| **Claude Sonnet 5** | 3,00 (intro 2,00 → 31/08/26) | 15,00 (intro 10,00) | ~180 $ (intro ~120 $) | Excellent français + function calling — **le cheval de bataille** |
| Claude Haiku 4.5 | 1,00 | 5,00 | ~60 $ | Classification, routage, extraction simple |
| GPT (tier mini, OpenAI) | ~0,15-0,60 | ~0,60-2,40 | ~10-40 $ | Bon marché ; Whisper (transcription vocale WhatsApp) est chez OpenAI |
| DeepSeek V3.x | ~0,3 | ~1,1 | ~15 $ | Très bon rapport qualité/prix ; serveurs en Chine — à considérer pour les tâches non sensibles seulement |
| GLM (Z.ai) | ~0,6 | ~2,2 | ~30 $ | Idem — option de secours |

**Avec le prompt caching** (le manuel + le system prompt sont un préfixe stable : lectures à ~0,1× le prix d'input), le poste support baisse de ~40-50 %. **Réaliste blended : 80-250 $/mois à 20 clients, soit ~4-9 $/client/mois.** Face à un abonnement de 75-150 $/client : marge brute >90 %.

## 3. Coût via GPU loué (modèles open en local)

| Option | Prix location | Coût mensuel 24/7 | Ce que ça fait tourner |
|---|---|---|---|
| RTX 4090 24 GB (vast.ai/runpod) | ~0,30-0,40 $/h | ~250 $ | Modèles 7-32B quantisés |
| A100 80 GB | ~1,2-1,7 $/h | ~950-1 250 $ | Modèles ~70B |
| H100 80 GB | ~2-3 $/h | ~1 500-2 200 $ | Gros modèles / débit élevé |

Et ce n'est que le GPU : il faut ajouter la redondance (un seul nœud = panne totale du service), le monitoring, les mises à jour de modèles, le temps d'ops — **notre temps**, qui est la vraie ressource rare du projet.

## 4. Verdict : API, sans hésitation

| Critère | API labs | GPU loué |
|---|---|---|
| Coût à notre volume | **80-250 $/mois** | 250-1 250 $/mois + ops |
| Qualité (français comptable, function calling fiable) | **Frontier** | Nettement inférieure à taille égale de budget |
| Scaling | Automatique, à la demande | Manuel, par paliers de GPU |
| Charge d'ops | ~0 | Élevée (la nôtre) |
| Point de bascule | — | Rentable seulement au-delà de ~1 000-1 500 $/mois d'API soutenus, soit **100-200+ clients** |

**Réponse à la question « ça dépend du retainer ? »** — même pas : au retainer le plus bas imaginable, l'API reste moins chère ET meilleure. Le GPU loué est perdant sur les deux axes à notre échelle. La question du local ne redevient pertinente que dans UN cas : **la souveraineté des données** d'un très gros compte (Gecamines, ambassade) qui exigerait que rien ne sorte — et là, c'est un déploiement on-premise **facturé au client** (serveur + GPU chez lui, modèle open type Qwen/Llama), en tier « Enterprise » à part. Pas notre infra, pas notre coût.

## 5. Architecture de routage : le bon modèle par tâche

Construire dès le départ une **couche d'abstraction multi-fournisseurs** (routeur maison simple ou LiteLLM) : chaque tâche est routée vers le modèle le plus adapté, et on peut changer de fournisseur sans toucher au produit.

| Tâche | Modèle recommandé | Pourquoi |
|---|---|---|
| Support Q&A (RAG manuel) | **Claude Sonnet 5** | Meilleur français, réponses sourcées fiables, caching sur le préfixe manuel |
| Routage/classification des messages entrants | Haiku 4.5 ou GPT mini-tier | Trivial, le moins cher gagne |
| Docteur d'imports (analyse fichier) | Sonnet 5 (extraction) + **corrections en code pur** | Les dates/signes se corrigent par règles déterministes — le LLM ne fait que le diagnostic et les cas ambigus |
| Analyste financier (function calling + narration) | **Claude Sonnet 5**, escalade Opus 4.8 pour les synthèses complexes | La fiabilité du function calling est LE critère ici |
| Rapports narratifs mensuels | Opus 4.8 (volume faible, qualité visible par le client) | ~100/mois → surcoût négligeable, prose impeccable |
| Transcription vocaux WhatsApp | Whisper (OpenAI) | Les clients enverront des notes vocales, certain en RDC |
| OCR factures (vague 2) | Sonnet 5 / GPT-4o (vision) | À benchmarker sur de vraies factures congolaises |

**Règles de conception qui réduisent la facture de 5-10× :**
1. **Prompt caching agressif** — manuel + system prompt en préfixe stable (lectures à ~0,1×) ;
2. **Tout ce qui est déterministe se fait en code** — validation de gabarits, corrections de dates, calculs financiers : zéro token ;
3. **Quotas par client** dans l'abonnement (ex. 300 questions/mois en Standard, illimité « fair use » en Business) — protège la marge contre les gros consommateurs ;
4. **Suivi du coût par client** dès le jour 1 (dashboard interne) — pour ajuster les tiers avec des données réelles.

## 6. Articulation avec le retainer / l'abonnement

- L'abonnement par client final est calibré pour que l'inférence pèse **<10 % du prix** — c'est le cas avec les chiffres ci-dessus.
- Si Omer préfère un **retainer fixe mensuel** plutôt qu'un revenue share : y inclure un quota global d'usage (ex. « jusqu'à 30 clients actifs »), avec palier supérieur au-delà. Jamais de retainer sans plafond d'usage.
- Provision de sécurité : budgéter 2× l'estimation d'inférence la première année (comportements réels inconnus) — même doublée, la marge tient largement.
