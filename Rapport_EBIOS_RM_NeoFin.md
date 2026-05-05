# RAPPORT D'ANALYSE DE RISQUES EBIOS RM

## Projet NeoFin — Néo-banque

|                    |                                                    |
| ------------------ | -------------------------------------------------- |
| **Classification** | Confidentiel                                       |
| **Version**        | 1.0                                                |
| **Date**           | Mai 2026                                           |
| **Méthode**        | EBIOS Risk Manager (ANSSI, 2018)                   |
| **Périmètre**      | SI de Production AWS — Application bancaire NeoFin |

---

## TABLE DES MATIÈRES

1. [Atelier 1 — Cadrage & Socle de Sécurité](#atelier-1)
2. [Atelier 2 — Sources de Risque](#atelier-2)
3. [Atelier 3 — Scénarios Stratégiques](#atelier-3)
4. [Atelier 4 — Scénarios Opérationnels](#atelier-4)
5. [Atelier 5 — Traitement du Risque](#atelier-5)
6. [Conclusion & Décision](#conclusion)

---

## ATELIER 1 — Cadrage & Socle de Sécurité {#atelier-1}

### 1.1 Objet de l'étude

Sécuriser l'infrastructure de production et l'application bancaire NeoFin face aux menaces ciblant les transactions financières et les données clients.

### 1.2 Valeurs Métiers

| ID  | Valeur Métier                                | Critères de sécurité       | Impact en cas d'atteinte                           |
| --- | -------------------------------------------- | -------------------------- | -------------------------------------------------- |
| VM1 | Données personnelles & bancaires clients     | Confidentialité, Intégrité | Sanctions RGPD/DSP2, perte de confiance            |
| VM2 | Service de transfert de fonds & consultation | Disponibilité, Intégrité   | Perte financière directe, interruption de service  |
| VM3 | Image & confiance de l'établissement         | Réputation                 | Fuite de clientèle, couverture médiatique négative |

### 1.3 Cartographie des Biens Supports

```
┌─────────────────────────────────────────────────────────────────────────┐
│ BLOC A — SI Corporate NeoFin (hors périmètre, zone de rebond)         │
│  • Postes de travail (MDM/EDR)                                         │
│  • Pare-feu / Passerelle VPN                                           │
│  • Azure AD (Identité & MFA)                                           │
└─────────────────────────────────────────────────────────────────────────┘
         │ VPN + SSH
         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ BLOC B — SI Production AWS (PÉRIMÈTRE D'AUDIT)                         │
│                                                                         │
│  ┌─ Zone Publique / DMZ ─────────────────────────────────────────────┐ │
│  │  AWS WAF + ALB          │  Serveur Bastion SSH                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│  ┌─ Zone Applicative / Privée ───────────────────────────────────────┐ │
│  │  Cluster EKS : auth-service │ ledger-service │ transfer-service   │ │
│  │  ECR (Registre Container)   │ NAT Gateway                        │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│  ┌─ Zone Données / Isolée ──────────────────────────────────────────┐  │
│  │  Amazon RDS PostgreSQL (VM1)  │  ElastiCache Redis (sessions)    │  │
│  │  Secrets Manager + KMS                                            │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│  ┌─ Gouvernance & Supervision ──────────────────────────────────────┐  │
│  │  CloudTrail + CloudWatch  │  GuardDuty / Security Hub            │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│  AWS IAM + SSO (Fédération Identité)                                   │
└─────────────────────────────────────────────────────────────────────────┘
         │ NAT / API
         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ BLOC C — Écosystème Externe                                            │
│  • Postes Prestataires TechOps (MCO)                                   │
│  • Pipeline CI/CD (GitHub Actions)                                     │
│  • SOC / SIEM Externalisé                                              │
│  • API VerifID (KYC)                                                   │
│  • Banque de France / Réseau SEPA                                      │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.4 Événements Redoutés

| ID  | Événement                                          | VM impactée | Gravité       |
| --- | -------------------------------------------------- | ----------- | ------------- |
| ER1 | Exfiltration massive de données clients            | VM1         | G4 — Critique |
| ER2 | Détournement de fonds par altération des virements | VM2         | G4 — Critique |
| ER3 | Indisponibilité prolongée du service               | VM2         | G3 — Élevée   |
| ER4 | Atteinte publique à l'image (fuite, défacement)    | VM3         | G3 — Élevée   |

---

## ATELIER 2 — Sources de Risque {#atelier-2}

### 2.1 Sources identifiées

| ID  | Source de Risque               | Type       | Motivation             | Capacité |
| --- | ------------------------------ | ---------- | ---------------------- | -------- |
| SR1 | Groupe cybercriminel organisé  | Externe    | Gain financier         | Élevée   |
| SR2 | Prestataire TechOps compromis  | Écosystème | Accès opportuniste     | Moyenne  |
| SR3 | Employé malveillant/négligent  | Interne    | Vengeance, négligence  | Moyenne  |
| SR4 | Attaquant supply chain (CI/CD) | Externe    | Compromission de masse | Élevée   |

### 2.2 Couples SR/OV retenus

| Couple      | Source            | Objectif Visé                        | Pertinence |
| ----------- | ----------------- | ------------------------------------ | ---------- |
| **SR1/OV1** | Cybercriminel     | Exfiltrer les données clients        | Élevée     |
| **SR2/OV1** | TechOps compromis | Exfiltrer via rebond                 | Élevée     |
| **SR4/OV2** | Supply chain      | Détourner des fonds via code injecté | Élevée     |
| **SR1/OV2** | Cybercriminel     | Fraude par compromission auth        | Élevée     |

---

## ATELIER 3 — Scénarios Stratégiques {#atelier-3}

### SS1 — Rebond prestataire → Exfiltration

```
Poste TechOps ──[phishing]──► VPN/SSH ──► Bastion ──► EKS ──► RDS (VM1)
     (Bloc C)                                    (Bloc B)
```

**Chemin :** Compromission du prestataire → utilisation de ses accès légitimes VPN/SSH → rebond via le Bastion → mouvement latéral vers la zone données → extraction de VM1.

**Gravité : G4** — Atteinte directe à VM1, notification CNIL, impact réglementaire et réputationnel.

---

### SS2 — Exploitation applicative → Exfiltration

```
Internet ──[exploit SSRF]──► WAF/ALB ──► auth-service ──► IMDS ──► IAM ──► RDS (VM1)
```

**Chemin :** Exploitation d'une vulnérabilité applicative (SSRF) → accès aux métadonnées AWS → récupération d'un rôle IAM → accès aux secrets → dump de la base de données.

**Gravité : G4** — Même impact que SS1, aggravé par le potentiel de double extorsion.

---

### SS3 — Supply Chain CI/CD → Fraude

```
Pipeline GitHub ──[token volé/dépendance malveillante]──► ECR ──► EKS (transfer-service) ──► SEPA
```

**Chemin :** Compromission du pipeline → injection de code frauduleux dans transfer-service → déploiement légitime → altération silencieuse des ordres de virement vers des comptes mules.

**Gravité : G4** — Impact financier cumulatif, détection tardive, atteinte réputationnelle majeure.

---

### SS4 — Credential Stuffing → Virements frauduleux

```
Internet ──[credential stuffing]──► auth-service ──► session Redis ──► transfer-service ──► SEPA
```

**Chemin :** Tentatives massives avec credentials fuités → obtention de sessions valides → émission de virements frauduleux vers comptes mules.

**Gravité : G3** — Pertes financières directes, détectables par monitoring transactionnel.

---

## ATELIER 4 — Scénarios Opérationnels {#atelier-4}

### SO1 — Rebond TechOps (V3 — Élevée)

| Phase                      | Technique MITRE ATT&CK         | Donnée factuelle                                                          |
| -------------------------- | ------------------------------ | ------------------------------------------------------------------------- |
| Compromission poste presta | T1566.001 Spearphishing        | 62% des breaches impliquent un tiers (Verizon DBIR 2024)                  |
| Vol credentials VPN/SSH    | T1555 Credential Stores        | 80% des compromissions d'accès distants liées à l'absence de MFA (CISA)   |
| Accès Bastion              | T1078 Valid Accounts           | Délai moyen détection accès tiers : 233 jours (IBM 2023)                  |
| Mouvement latéral → EKS    | T1021.004 Remote Services      | 45% des orgs ont des kubeconfig admin sur machines d'accès (Red Hat 2024) |
| Exfiltration via NAT       | T1048 Exfil Over Alt. Protocol | 91% des APT exfiltrent via HTTPS/DNS sortant (Mandiant 2024)              |

**Vraisemblance : V3** — Incidents de référence : Okta/Lapsus$ (2022), MOVEit (2023)

---

### SO2 — Exploitation SSRF (V2 — Moyenne)

| Phase                 | Technique MITRE ATT&CK            | Donnée factuelle                                                         |
| --------------------- | --------------------------------- | ------------------------------------------------------------------------ |
| Exploitation SSRF     | T1190 Exploit Public-Facing App   | SSRF = OWASP Top 10 A10 (2021). Breach Capital One : 106M clients (2019) |
| Accès IMDS → IAM role | T1552.005 Cloud Instance Metadata | 30% des instances EC2 encore en IMDSv1 (AWS 2024)                        |
| Escalade via IAM      | T1078 Valid Accounts              | 65% des incidents cloud liés à un excès de permissions (Unit 42, 2024)   |
| Exfiltration          | T1048.001 Encrypted Channel       | Idem SO1                                                                 |

**Vraisemblance : V2** — Requiert une vulnérabilité exploitable (non garanti), mais chaîne documentée et outillée.

---

### SO3 — Supply Chain CI/CD (V3 — Élevée)

| Phase                        | Technique MITRE ATT&CK      | Donnée factuelle                                                   |
| ---------------------------- | --------------------------- | ------------------------------------------------------------------ |
| Compromission token/pipeline | T1195.002 Supply Chain      | 12,8M de secrets détectés sur GitHub en 2023 (GitGuardian)         |
| Dépendance malveillante      | T1059 Scripting             | +245% d'attaques supply chain OSS 2022→2023 (Sonatype)             |
| Image non signée déployée    | T1525 Implant Image         | 34% seulement vérifient les signatures avant deploy (Red Hat 2024) |
| Code frauduleux en prod      | T1565.001 Data Manipulation | Détection moyenne : 292 jours (IBM 2023)                           |

**Vraisemblance : V3** — Incidents de référence : Codecov (2021), SolarWinds (2020)

---

### SO4 — Credential Stuffing (V3 — Élevée)

| Phase                      | Technique MITRE ATT&CK  | Donnée factuelle                                                 |
| -------------------------- | ----------------------- | ---------------------------------------------------------------- |
| Credential stuffing massif | T1110.004               | 193 Mrd de tentatives/an dans le secteur financier (Akamai 2023) |
| Contournement MFA SMS      | T1111 MFA Interception  | $72M de pertes SIM swap aux USA (FBI IC3, 2023)                  |
| Virement frauduleux        | T1565 Data Manipulation | £1,2 Mrd de fraude APP au UK (UK Finance 2023)                   |

**Vraisemblance : V3** — Incidents de référence : Revolut (2022), fraude APP UK

---

### Matrice des Risques — Positionnement

```
              V1 Minime    V2 Moyenne    V3 Élevée     V4 Quasi-certaine
           ┌────────────┬────────────┬─────────────┬────────────────────┐
G4 Critique│            │   ●SO2     │ ●SO1  ●SO3  │                    │
           │   R2       │    R3      │     R4      │       R4+          │
           ├────────────┼────────────┼─────────────┼────────────────────┤
G3 Élevée  │            │            │    ●SO4     │                    │
           │   R2       │    R2      │     R3      │       R4           │
           ├────────────┼────────────┼─────────────┼────────────────────┤
G2 Modérée │            │            │             │                    │
           │   R1       │    R2      │     R2      │       R3           │
           ├────────────┼────────────┼─────────────┼────────────────────┤
G1 Faible  │            │            │             │                    │
           │   R1       │    R1      │     R2      │       R2           │
           └────────────┴────────────┴─────────────┴────────────────────┘
```

| Niveau | Signification                     |
| ------ | --------------------------------- |
| R1     | Acceptable — pas d'action requise |
| R2     | Tolérable — surveillance continue |
| R3     | Élevé — réduction nécessaire      |
| R4     | Critique — traitement immédiat    |

---

## ATELIER 5 — Traitement du Risque {#atelier-5}

### 5.1 Plan de traitement

#### SO1 — Rebond TechOps (R4 → R2)

| #    | Mesure                                                                 | Type      | Effet                                |
| ---- | ---------------------------------------------------------------------- | --------- | ------------------------------------ |
| M1.1 | PAM (accès JIT, session enregistrée, approbation)                      | Préventif | Credential volé inutile hors créneau |
| M1.2 | Suppression kubeconfig du Bastion, accès EKS via IAM/RBAC              | Préventif | Bloque mouvement latéral             |
| M1.3 | Security Groups : Bastion → port 22 EKS uniquement, 0 accès RDS        | Préventif | Coupe le chemin vers zone données    |
| M1.4 | Analyse comportementale sessions Bastion                               | Détectif  | Détection en heures au lieu de mois  |
| M1.5 | Clause contractuelle : audit presta, EDR obligatoire, notification 24h | Préventif | Réduit compromission initiale        |

#### SO2 — SSRF → RDS (R3 → R2)

| #    | Mesure                                               | Type      | Effet                                        |
| ---- | ---------------------------------------------------- | --------- | -------------------------------------------- |
| M2.1 | IMDSv2 forcé sur toutes instances/pods               | Préventif | Neutralise SSRF → metadata                   |
| M2.2 | Moindre privilège IAM par pod (IRSA)                 | Préventif | Pod compromis = accès limité à son périmètre |
| M2.3 | Règles WAF anti-SSRF (blocage 169.254.x.x, file://)  | Préventif | Bloque au périmètre                          |
| M2.4 | Filtrage egress + DNS filtering                      | Préventif | Bloque exfiltration                          |
| M2.5 | Alertes CloudTrail sur AssumeRole/GetSecret anormaux | Détectif  | Détection phase escalade                     |

#### SO3 — Supply Chain CI/CD (R4 → R2)

| #    | Mesure                                                                | Type      | Effet                                |
| ---- | --------------------------------------------------------------------- | --------- | ------------------------------------ |
| M3.1 | Signature obligatoire des images (Cosign) + admission controller K8s  | Préventif | Image altérée rejetée au déploiement |
| M3.2 | Tokens CI/CD éphémères, branch protection, revue obligatoire          | Préventif | Pipeline durci                       |
| M3.3 | Scan dépendances + SBOM à chaque build (Trivy/Snyk)                   | Préventif | Dépendance malveillante détectée     |
| M3.4 | Contrôle d'intégrité transactionnelle (double vérif IBAN côté ledger) | Détectif  | Fraude détectée en temps réel        |
| M3.5 | Staging + tests de non-régression financière avant prod               | Préventif | Code frauduleux échoue aux tests     |

#### SO4 — Credential Stuffing (R3 → R1)

| #    | Mesure                                                            | Type      | Effet                          |
| ---- | ----------------------------------------------------------------- | --------- | ------------------------------ |
| M4.1 | MFA FIDO2/WebAuthn (remplace SMS)                                 | Préventif | SIM swap neutralisé            |
| M4.2 | Détection credential stuffing (rate limiting, device fingerprint) | Préventif | Tentatives massives bloquées   |
| M4.3 | Scoring comportemental transactionnel temps réel                  | Détectif  | Virement anormal bloqué        |
| M4.4 | Session 15 min inactivité, re-auth pour virements                 | Préventif | Fenêtre d'exploitation réduite |
| M4.5 | Assurance cyber                                                   | Transfert | Pertes résiduelles couvertes   |

---

### 5.2 Synthèse Avant/Après

```
AVANT TRAITEMENT                          APRÈS TRAITEMENT

SO1 ████████████████ R4 Critique    →     SO1 ████████░░░░░░░░ R2 Tolérable
SO2 ████████████░░░░ R3 Élevé      →     SO2 ████████░░░░░░░░ R2 Tolérable
SO3 ████████████████ R4 Critique    →     SO3 ████████░░░░░░░░ R2 Tolérable
SO4 ████████████░░░░ R3 Élevé      →     SO4 ████░░░░░░░░░░░░ R1 Acceptable
```

### 5.3 Risques résiduels acceptés

| Scénario | Risque résiduel | Condition d'acceptation                                    |
| -------- | --------------- | ---------------------------------------------------------- |
| SO1      | R2              | PAM opérationnel + monitoring actif                        |
| SO2      | R2              | IMDSv2 vérifié + IAM audité trimestriellement              |
| SO3      | R2              | Signature d'images appliquée + tests staging systématiques |
| SO4      | R1              | MFA FIDO2 déployé + assurance souscrite                    |

---

## CONCLUSION & DÉCISION {#conclusion}

### Constats principaux

1. **Deux risques critiques (R4)** identifiés : le rebond prestataire (SO1) et la supply chain CI/CD (SO3). Ces deux vecteurs permettent d'atteindre les valeurs métiers avec un impact maximal et une vraisemblance élevée.

2. **Deux risques élevés (R3)** : l'exploitation applicative (SO2) et la fraude par credential stuffing (SO4). Moins probables ou moins graves, ils restent au-dessus du seuil d'acceptation.

3. **Aucun risque n'est à un niveau acceptable** sans traitement. Les 4 scénarios nécessitent des mesures de réduction.

### Décision

Tous les risques sont traités par **réduction**. Aucun risque n'est refusé (pas de remise en cause de l'architecture). Le risque résiduel de SO4 fait l'objet d'un **transfert partiel** (assurance cyber).

### Prochaines étapes

| Action                                            | Responsable      | Échéance |
| ------------------------------------------------- | ---------------- | -------- |
| Déploiement PAM + segmentation réseau (M1.1–M1.3) | Équipe Infra     | T3 2026  |
| Hardening IMDSv2 + IAM (M2.1–M2.2)                | Équipe Cloud     | T3 2026  |
| Signature images + pipeline CI/CD (M3.1–M3.2)     | Équipe DevSecOps | T3 2026  |
| MFA FIDO2 + scoring transactionnel (M4.1, M4.3)   | Équipe Produit   | T4 2026  |
| Audit de suivi                                    | Auditeur         | T1 2027  |

---

_Fin du rapport._
