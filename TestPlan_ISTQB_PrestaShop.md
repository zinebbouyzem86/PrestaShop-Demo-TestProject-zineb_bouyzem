# Plan de Test (ISTQB) – Demo PrestaShop

**Projet :** LabPhase – PrestaShop  
**Système sous test (SUT) :** Demo PrestaShop (Front Office & Back Office)  
**Version :** v1.0  
**Date :** 2025-08-09  
**Auteur :** Zineb Bouyzem

---

## 1. Introduction
### 1.1 Objectif
Définir l’approche, la portée, les ressources et le planning des tests fonctionnels de la plateforme Demo PrestaShop. Les tests couvrent le cycle client (FO) et la gestion catalogue (BO), afin de vérifier l’adéquation aux exigences du lab.

### 1.2 Références
- Spécification de la LabPhase (consignes fournies)
- Bonnes pratiques ISTQB (Test Planning, Test Design, Test Execution, Defect Management)
- Documentation PrestaShop (générique)

### 1.3 Définitions & acronymes
- **FO** : Front Office (vitrine)
- **BO** : Back Office (administration)
- **P0/P1/P2** : Priorité des tests (P0 critique, P1 important, P2 mineur)

---

## 2. Portée du test
### 2.1 Éléments à tester (In-scope)
- Enregistrement & connexion utilisateur **(FO)**
- Ajout de produit avec informations complètes **(BO)**
- Recherche produit **(FO)**
- Panier (ajout, suppression, total TTC) **(FO)**
- Passage de commande / checkout **(FO)**
- Gestion du profil utilisateur **(FO)**
- Compatibilité navigateurs & responsive **(FO)**

### 2.2 Éléments hors-scope (Out-of-scope)
- Tests de charge/performance avancés
- Tests de sécurité approfondis (Pentest)
- Intégrations externes (paiement réel, ERP)
- Tests API et base de données

### 2.3 Hypothèses & contraintes
- L’environnement Demo PrestaShop est disponible et stable.
- Les e-mails de confirmation peuvent être simulés par message de succès si l’environnement n’envoie pas réellement d’e-mails.
- Taxes activées et règles de taxe configurées pour valider le total TTC.

---

## 3. Approche de test
### 3.1 Niveaux & types de test
- **Niveau** : Test système (fonctionnel) sur FO/BO
- **Types** : Smoke (P0), Test fonctionnel positif/négatif, Exploratoire (P2), Compatibilité & responsive

### 3.2 Techniques de conception
- Boîte noire (cas positifs/négatifs)
- Partition d’équivalence & analyse des valeurs limites (ex. champs formulaire)
- Tests orientés scénario (end-to-end panier → commande)

### 3.3 Priorisation
- **P0** : critique/bloquant (connexion valide, panier, total TTC, checkout)
- **P1** : important (enregistrement, ajout produit BO, recherche)
- **P2** : complément/UI (messages d’erreur, responsive, navigateurs)

### 3.4 Données de test
- Compte client test (e-mail valide) et variantes invalides
- Produits à créer : Nom, Description, Prix (HT/TTC), Stock (>0), Image(s), Catégorie, SKU
- Adresses de livraison/facturation (raisonnables)

---

## 4. Critères
### 4.1 Critères d’entrée
- URL FO/BO accessibles
- Données de test disponibles
- Navigateur(s) installés et versions notées

### 4.2 Critères de sortie
- 100% des cas **P0/P1** exécutés, **PASS** ou défauts critiques corrigés/contournés
- Rapport d’exécution finalisé et RTM mise à jour
- Zéro défaut bloquant ouvert

### 4.3 Suspension & reprise
- **Suspension** : indisponibilité environnement, défaut bloquant empêchant la progression (P0 non passable)
- **Reprise** : environnement rétabli, correctifs déployés, validation de reprise (smoke)

---

## 5. Livrables
- Plan de test (ce document)
- Jeu de **cas de test** priorisés (tableur)
- **Résultats d’exécution** + captures d’écran
- **Rapports d’anomalies**
- **Matrice de traçabilité** (RTM) exigences ↔ cas de test

---

## 6. Tâches & responsabilités
- **Test Lead** : planification, priorisation, suivi, validation de sortie
- **Test Analyst** : conception cas de test, exécution, evidences, rapports de bugs
- **Reviewer** : relecture et qualité des livrables

---

## 7. Environnement
- **FO/BO** : Demo PrestaShop
- **Navigateurs** : Chrome, Edge, Firefox (versions à préciser)
- **OS** : Windows 10/11
- **Outils** : DevTools navigateur (responsive, console), outil de capture

---

## 8. Planification & jalons (indicatif)
- **Conception des tests** : J0–J1
- **Exécution P0/P1** : J1–J2
- **Exécution P2 & exploratoire** : J2
- **Consolidation livrables (résultats, RTM)** : J2

---

## 9. Gestion des risques
- **R-01** : Environnement unstable → *Mitigation* : plan de reprise + captures
- **R-02** : Données incohérentes → *Mitigation* : réinitialiser données produits/tests
- **R-03** : Problèmes de taxe/total → *Mitigation* : vérifier configuration taxes

---

## 10. Stratégie de test détaillée par exigence (extraits)
- **Enregistrement utilisateur (FO)** : cas positifs/invalides, e-mail de confirmation (message de succès si pas de mail réel)
- **Connexion utilisateur (FO)** : valide (P0), invalide (P1), messages d’erreur
- **Ajout produit complet (BO)** : création produit avec nom, description, prix HT/TTC, stock, image, catégorie, SKU; activation produit; vérification FO
- **Panier (FO)** : ajout multi-produits, mise à jour quantités, suppression, **total TTC** (taxes/remises si applicables)
- **Commande (FO)** : adresse, livraison, paiement simulé, confirmation + visibilité dans compte & BO
- **Recherche (FO)** : par nom/catégorie/SKU, pertinence et stabilité
- **Profil (FO)** : mise à jour informations, persistance
- **Compatibilité & responsive (FO)** : navigateurs et vues mobiles

---

## 11. Traçabilité (exemple)
| Exigence | Cas de test |
|---|---|
| REG-01 Enregistrement valide | TC-REG-001, TC-REG-003 |
| LOGIN-01 Connexion valide | TC-LOGIN-001 |
| LOGIN-02 Connexion invalide | TC-LOGIN-002 |
| PROD-01 Création produit BO | TC-PROD-001 |
| SRCH-01 Recherche produit FO | TC-PROD-002, TC-SRCH-001 |
| CART-01 Panier multi-produits | TC-CART-001 |
| CART-02 Total TTC correct | TC-CART-002 |
| CART-03 Suppression article | TC-CART-003 |
| CHK-01 Passage de commande | TC-CHK-001 |
| PROF-01 Mise à jour profil | TC-PROF-001 |
| COMP-01 Navigateurs/Responsive | TC-COMP-001, TC-RESP-001 |

---

## 12. Processus de gestion des défauts
- Création d’un ticket avec : Titre, Environnement, Pré-requis, Étapes, Résultat réel vs attendu, Sévérité (S1–S3), Priorité (P0–P2), Preuves (captures/HAR).
- Suivi jusqu’à résolution/validation (retests, régression si nécessaire).

---

## 13. Approbations
- Test Lead : ____________________  Date : ____/____/______  
- Responsable Projet : ____________ Date : ____/____/______

