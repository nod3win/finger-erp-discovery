# Déroulé de la présentation (appel Teams, ~30-40 min)

## 0. Avant l'appel — checklist matérielle
- [ ] Relire [03-ARGUMENTAIRE-ECONOMIQUE.md](03-ARGUMENTAIRE-ECONOMIQUE.md) (les chiffres doivent sortir naturellement)
- [ ] Avoir sous les yeux : le sommaire du guide v10, la liste des questions à lui poser (§6)
- [ ] Si possible : une mini-démo d'un chatbot RAG sur le guide 10.2.4 (même moche) — 10 min de préparation qui valent 1000 mots
- [ ] Démo de tes intégrations IA passées (tu lui as promis sur WhatsApp de « montrer les intégrations IA que j'ai eu à faire »)

## 1. Ouverture (2 min) — l'accroche e-accountant
Ne pas ouvrir sur « je te propose de l'IA ». Ouvrir sur **lui** :

> « En 2023 tu as annoncé sur LinkedIn *finger e-accountant, le comptable virtuel*. C'est exactement ça qu'on va construire ensemble — et aujourd'hui la technologie est enfin au niveau de ta vision. »

Effet : ce n'est pas ton projet qu'il évalue, c'est le sien qu'il retrouve. Marque blanche Finger, évidemment.

## 2. Montrer qu'on a fait ses devoirs (3 min)
Citer 2-3 détails précis qui prouvent la compréhension du produit :
- La génération automatique des écritures via le mapping (catégories d'articles, classifications de tiers, registres de trésorerie)
- La démo des 250 contrats facturés en 2 secondes (module engagements permanents)
- Le module Facno homologué DGI comme moteur de croissance actuel
- Les imports Excel avec « Exporter Format » comme colonne vertébrale du produit

> « J'ai passé du temps sur ton guide et tes vidéos. Ton produit a une particularité rare : tout est structuré autour d'un moteur comptable cohérent. C'est exactement le genre de système sur lequel une IA devient fiable. »

## 3. L'offre en 3 livrables (10 min) — voir doc 02
Présenter dans cet ordre, chacun avec sa **valeur pour lui** d'abord :

1. **Le manuel v12** — « Tu n'as pas eu le temps de l'écrire ; c'est mon premier livrable. Tu repars avec un manuel complet même si on s'arrêtait là. Et c'est le cerveau de l'IA. »
2. **La plateforme support** — « Une plateforme web à part, `assistant.finger-e-solutions.com`, zéro modification de ton code. Tes clients y accèdent directement, et surtout : **sur WhatsApp**, là où ils sont déjà. Tu l'intègres dans la v12 quand TU veux, en une ligne. »
3. **L'analyste financier** — « Tes clients posent des questions en français sur leurs propres chiffres. Chaque chiffre sort d'une requête vérifiée sur ton API REST — l'IA ne calcule jamais, elle raconte. » (Il adore le SQL : proposer d'afficher la requête sous chaque réponse.)

## 4. L'argument économique (8 min) — LE moment clé
Voir doc 03. Le pitch en une phrase :

> « Aujourd'hui tu vends une licence à +10 000 $ une fois. L'add-on IA, tu le vends 50 à 150 $/mois **par client, pour toujours**. À 25 clients c'est 1 500 à 3 000 $/mois de revenu récurrent qui n'existe pas aujourd'hui — et c'est toi qui gardes la majorité. »

Points à marteler :
- Ce n'est pas une dépense, c'est une **nouvelle ligne de revenu** sur sa base installée existante.
- Différenciation commerciale : « le seul ERP OHADA avec un comptable virtuel intégré » — au moment exact où la vague Facno amène tous les prospects vers lui.
- L'abonnement se justifie naturellement (l'IA a des coûts d'inférence récurrents) — ses clients le comprendront.

## 5. « Et ce n'est que le début » (5 min) — la roadmap wow
Voir doc 04. En montrer 3-4 max, pas tout :
- Relances clients automatiques (balance âgée → messages WhatsApp/email personnalisés)
- Saisie de factures fournisseurs par photo (OCR → écriture pré-remplie)
- Prévision de trésorerie (ses engagements permanents rendent ça très fiable)
- L'assistant de clôture de fin de période

> « Chaque brique enrichit l'abonnement — et donc ton revenu récurrent. »

## 6. Closing (5 min) — ce qu'on lui demande
1. Le **draft du manuel v12** + le PDF de training (déjà promis)
2. Un **accès à une instance de démo v12** + la **doc de son API REST** (auth, endpoints, Swagger ?)
3. **3-5 vrais fichiers d'import ratés** (anonymisés) + les 20 questions support les plus fréquentes
4. Valider le principe : fee de dev par phases (fourchette 5-15 k$ déjà actée) + abonnement récurrent partagé
5. Fixer la date de la démo de la Phase 1

## Objections probables et réponses
| Objection | Réponse |
|---|---|
| « Les données de mes clients sont sensibles » | Lecture seule, minimisation (seuls les agrégats nécessaires transitent), journal d'audit, et chaque chiffre est traçable à sa requête. Déploiement local possible pour les très gros comptes. |
| « Je n'ai pas le temps de m'en occuper » | C'est le principe : plateforme à part, zéro modification de ton code, zéro dépendance à ta roadmap. Je n'ai besoin que de documents et d'accès en lecture. |
| « Et si l'IA dit des bêtises comptables ? » | Elle ne calcule jamais : function calling sur des requêtes prédéfinies + vérification mathématique en code. Sur le support, elle ne répond que depuis le manuel — si elle ne sait pas, elle escalade à ton équipe. |
| « Ça coûte combien à faire tourner ? » | Quelques dollars par client par mois (voir doc 06) — l'abonnement couvre tout avec une marge >90 %. |
| « Pourquoi pas mon assistant/équipe qui le fait ? » | Justement : l'IA rend ton assistant plus efficace, elle ne le remplace pas. Il valide, l'IA fait le volume. Et ton équipe reste focus sur la v12. |
