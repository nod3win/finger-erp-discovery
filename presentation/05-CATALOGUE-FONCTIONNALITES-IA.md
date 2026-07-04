# Catalogue complet des fonctionnalités IA possibles

> Document de travail interne (ne pas montrer tel quel). Recensement systématique tiré de la lecture du guide d'utilisation 10.2.4, des vidéos et du LinkedIn. Colonnes : **Effort** (S = jours, M = 2-4 semaines, L = >1 mois), **Accès requis** (📄 = docs/fichiers seulement, 🔌 = API REST/DB lecture seule, ✍️ = écriture dans l'ERP — à éviter en v1).

## A. Support & onboarding

| # | Fonctionnalité | Détail | Effort | Accès |
|---|---|---|---|---|
| A1 | **Q&A sur l'application** (Livrable 2) | RAG sur le manuel v12 ; réponses pas-à-pas sourcées | M | 📄 |
| A2 | **Docteur d'imports** (Livrable 2) | Validation + correction auto des fichiers vs gabarits « Exporter Format » : dates, signes débit/crédit, TauxOp/TauxRef, colonnes, comptes inexistants | M | 📄 |
| A3 | Escalade intelligente | Résumé du problème + contexte transmis à l'assistant humain quand l'IA ne sait pas | S | 📄 |
| A4 | Assistant d'onboarding | Guide interactif du « Par Où Commencer ? » (15 étapes : rôles → utilisateurs → préalables → paramétrages → situation de départ) | M | 📄/🔌 |
| A5 | **Migration de données entrante** | Depuis l'Excel/Sage/QuickBooks de l'ancien système du client → fichiers de situation de départ au format Finger. Accélère les ventes d'Omer | M | 📄 |
| A6 | Formation & quiz certifiant | « Finger Certified User » — quiz générés depuis le manuel ; colle à son identité de formateur (e-trainee, cours Spring, SQLBank) | S | 📄 |

## B. Analyse & reporting (le cœur e-accountant)

| # | Fonctionnalité | Détail | Effort | Accès |
|---|---|---|---|---|
| B1 | **Q&A sur les données** (Livrable 3) | Function calling sur catalogue de requêtes (balance âgée, extraits, résumés d'opérations, balance générale, situation trésorerie) | L | 🔌 |
| B2 | Santé financière narrative | Ratios OHADA (liquidité, solvabilité, rotation), tendances, commentaire en français | M | 🔌 |
| B3 | Alertes proactives | Créance passant 90 j, stock sous seuil d'alerte, solde de trésorerie critique, écart Équilibre Système ≠ 0 | M | 🔌 |
| B4 | Rapport narratif programmé | Management letter hebdo/mensuelle par email/WhatsApp ; version « dossier banque » pour les demandes de crédit | M | 🔌 |
| B5 | Prévision de trésorerie 13 semaines | Engagements permanents (revenus contractuels prévisibles) + délais de paiement réels issus de la balance âgée | L | 🔌 |
| B6 | Prévision & réappro stock | Analyse des ventes + stock alerte → suggestions de commandes fournisseurs | L | 🔌 |
| B7 | Analyse comparative en langage naturel | « Compare mes charges télécom 2025 vs 2026 par centre de coûts » → son rapport d'analyse comparative existant, paramétré par l'IA | M | 🔌 |

## C. Automatisation comptable

| # | Fonctionnalité | Détail | Effort | Accès |
|---|---|---|---|---|
| C1 | **OCR factures fournisseurs** | Photo/PDF → extraction → fichier d'import ou écriture pré-remplie (validation humaine) — respecte le mapping catégories/classifications | L | 📄→✍️ |
| C2 | Réconciliation bancaire assistée | Parsing des relevés PDF/Excel des banques congolaises → rapprochement avec registres de trésorerie (module Réconciliation Comptes existant) | L | 🔌 |
| C3 | Lettrage intelligent | Suggestions de rapprochement paiements ↔ factures (références floues, paiements partiels) — le module Lettrage existe, l'IA propose | M | 🔌 |
| C4 | Suggestion de comptes à l'encodage | Prédiction de la catégorie/classification/compte depuis le libellé, basée sur l'historique | M | 🔌 |
| C5 | **Assistant de clôture** | Checklist guidée Fin de Période dans l'ordre + vérification Équilibre Système à chaque étape | M | 🔌 |
| C6 | Relances clients automatiques | Balance âgée → messages de relance personnalisés (email/WhatsApp) avec extrait de compte PDF joint, ton progressif | M | 🔌 |

## D. Conformité & audit

| # | Fonctionnalité | Détail | Effort | Accès |
|---|---|---|---|---|
| D1 | Pré-audit continu | Anomalies : doublons de factures, écritures week-end/heures atypiques, montants ronds suspects, TVA incohérente, séquences de pièces trouées | L | 🔌 |
| D2 | Préparation contrôle DGI | Dossier justificatif auto-assemblé par période (pièces, journaux, états) + points de vigilance | M | 🔌 |
| D3 | Assistant paie/obligations | Vérification CNSS, IPR, INPP, ONEM ; explication du bulletin à l'employé via WhatsApp | M | 🔌 |

## E. Pour Omer lui-même (interne Finger)

| # | Fonctionnalité | Détail | Effort | Accès |
|---|---|---|---|---|
| E1 | Dashboard support | Questions posées, sujets récurrents, clients actifs → sa roadmap produit s'écrit toute seule | S | 📄 |
| E2 | Santé de la base installée | Quels clients utilisent quoi, qui n'a pas clôturé depuis 2 mois (signal de churn/problème) | M | 🔌 |
| E3 | Génération de doc continue | À chaque release v12.x, mise à jour semi-automatique du manuel depuis ses notes de version | S | 📄 |

## Priorisation proposée

```
Phase 1-3 (l'offre actée)      : A1 A2 A3 E1 B1 B2 B3
Vague 2 (6-9 mois, upsell)     : C6 C5 B4 A5 B5
Vague 3 (an 2, tier premium)   : C1 C2 D1 D2 B6
Opportuniste (selon demande)   : A4 A6 C3 C4 B7 D3 E2 E3
```

**Critère de choix pour la vague 2** : ce qui est (a) visible par le DG (pas seulement le comptable), (b) monétisable en tier supérieur, (c) faisable sans écriture dans l'ERP. C6 (relances) et B5 (prévision tréso) cochent les trois cases.
