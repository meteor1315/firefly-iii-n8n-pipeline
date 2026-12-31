# Pipeline de Finances Personnelles Auto-Hébergé : Firefly III + Enable Banking (DSP2) + n8n 3.0 + IA

**[🇬🇧 Read in English](README.md)** | **🇫🇷 Français**

![Auto-Hébergé](https://img.shields.io/badge/Auto--H%C3%A9berg%C3%A9-100%25-059669?style=flat-square)
![Réseau](https://img.shields.io/badge/Sidecars_Tailscale-0_Port_Ouvert-0F172A?style=flat-square)
![Orchestration](https://img.shields.io/badge/n8n-3.0%2B-EA4B71?style=flat-square)
![Comptabilité](https://img.shields.io/badge/Firefly_III-Synchro_API-2563EB?style=flat-square)
![Open Banking](https://img.shields.io/badge/Enable_Banking-DSP2_RS256-4F46E5?style=flat-square)

Retour d'expérience et architecture d'un **pipeline de finances personnelles 100 % auto-hébergé et sans aucun port ouvert**, qui agrège plusieurs banques européennes via l'Open Banking (DSP2), fusionne les virements internes inter-banques sans doublon, catégorise uniquement les nouvelles dépenses avec de l'IA et maintient des soldes exacts au centime près dans **Firefly III** ainsi que dans une **Data Table native n8n 3.0**.

---

## Pourquoi cette architecture ?

Sur le papier, brancher ses banques à un outil comptable open source paraît simple. En pratique, dès qu'on combine une banque traditionnelle, des néobanques multi-devises et des virements entre ses propres comptes, l'approche classique (« tout importer en vrac puis nettoyer les doublons après coup ») finit toujours par dérailler :

- Les virements inter-banques (débit sur la banque A aujourd'hui, crédit sur la banque B de 1 à 4 jours plus tard) sont importés en double et faussent les soldes.
- Purger un dépôt miroir efface son identifiant externe et provoque sa réimportation le lendemain, tandis qu'un simple nettoyage après coup crée des effets de bord aux limites de la fenêtre glissante de 7 jours.
- Relancer l'IA chaque soir sur toutes les opérations gaspille des appels sur des dépenses déjà catégorisées la veille.

Plutôt que d'empiler les rustines post-import, ce pipeline calcule un **différentiel strict avant écriture** directement face à l'API de **Firefly III**.

---

## Schéma d'Architecture

```mermaid
flowchart TB
    subgraph S1["1. Collecte quotidienne (n8n 3.0 - 22h00)"]
        direction LR
        T["Planification 22:00\n+ création auto Data Table"] --> EB["API Enable Banking (DSP2 - JWT RS256)\nSoldes en direct + opérations récentes\n(comptes courants & néobanques multi-devises)"]
        EB --> FF_R["Lecture API Firefly III\nComptes d'actif + historique récent"]
    end

    subgraph S2["2. Synchronisation différentielle & IA ciblée (zéro doublon)"]
        direction LR
        D["Filtre différentiel\n• Ignore les références déjà importées\n• Fusionne les virements inter-banques (±4 j)\n• Rattache auto les virements vers l'épargne\n• Écarte les empreintes carte provisoires"] -->|"Nouveau ou sans catégorie"| AI["TypeSafe AI\nCatégorisation ciblée uniquement\nsur les dépenses neuves"]
        AI --> M["Fusion des opérations\nprêtes à synchroniser"]
        D -->|"Déjà catégorisé (0 appel IA)"| M
    end

    subgraph S3["3. Écriture incrémentale & Stack auto-hébergée (Proxmox LXC + Docker)"]
        direction LR
        OUT_START["Flux validé"] --> DT["Data Table n8n (Bank Expenses)\nAjout strictement incrémental + CSV / Excel"]
        OUT_START --> FF_W["Écriture API Firefly III\nPOST nouvelles ops / PUT catégories\n(0 appel si tout est déjà à jour)"]
        FF_W --> FF_DB[("Firefly III + MariaDB")]
        TS["Sidecars Tailscale\nHTTPS privé • 0 port ouvert"] -.-> FF_DB
    end

    S1 --> S2 --> S3

    classDef trigger fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A;
    classDef api fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#0F172A;
    classDef core fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#0F172A;
    classDef ai fill:#FAF5FF,stroke:#9333EA,stroke-width:2px,color:#0F172A;
    classDef out fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#0F172A;
    classDef infra fill:#F1F5F9,stroke:#0F172A,stroke-width:2px,color:#0F172A;

    class T trigger;
    class EB,FF_R api;
    class D,M core;
    class AI ai;
    class OUT_START,DT,FF_W out;
    class TS,FF_DB infra;
```

---

## Les 4 Briques du Pipeline

### 1. Hébergement privé à zéro port ouvert
- **Firefly III** et **MariaDB** tournent sous Docker Compose (dans un conteneur LXC Proxmox) derrière des **sidecars Tailscale** dédiés (`network_mode: service:ts-<nom>`).
- Le chiffrement HTTPS est servi uniquement sur le réseau privé Tailscale via `tailscale serve`. Aucun port n'est ouvert sur l'hôte ni exposé sur Internet.

### 2. Connexion bancaire en direct via Open Banking (DSP2)
- Chaque soir à `22:00`, un workflow unique sous **n8n 3.0** signe un jeton `JWT RS256` à durée limitée auprès d'**Enable Banking** pour interroger directement les comptes de paiement sur 3 établissements (banque traditionnelle et néobanques multi-devises).
- Récupère les soldes en direct et les opérations récentes sans passer par un agrégateur grand public dans le cloud.

### 3. Synchronisation différentielle pure par API (zéro doublon)
Avant toute écriture, n8n compare les opérations bancaires avec l'API REST de Firefly III :
- **Détection exacte par référence :** toute opération dont l'`entry_reference` existe déjà dans Firefly III est immédiatement ignorée.
- **Fusion des virements inter-banques :** les deux jambes d'un virement interne (débit sur la banque A, crédit sur la banque B jusqu'à 4 jours plus tard, y compris à cheval sur la fenêtre glissante de 7 jours) sont fusionnées en un seul `transfer` avant envoi.
- **Contournement de la limite DSP2 sur l'épargne :** la directive européenne DSP2 n'oblige les banques à exposer par API que les *comptes de paiement* (`CACC`), ce qui exclut les livrets d'épargne français de l'appel API Enable Banking. Comme tout mouvement vers ou depuis un livret transite obligatoirement par le compte courant, le filtre différentiel détecte la référence du livret sur la ligne du compte courant et met à jour automatiquement le compte d'épargne dans Firefly III.
- **Filtrage des pré-autorisations carte :** les empreintes carte temporaires (`PDNG`) sont écartées tant qu'elles ne sont pas définitivement comptabilisées (`BOOK`).
- **Extraction propre des tiers :** les libellés bruts SEPA et carte sont nettoyés dès la création pour afficher de vrais noms de commerçants et d'expéditeurs.

### 4. IA ciblée et historique incrémental
- **TypeSafe AI** n'est appelé **que** sur les nouvelles dépenses ou les lignes existantes sans catégorie. Quand tout est déjà à jour : **0 appel IA** et **0 écriture dans Firefly III**.
- Chaque nouvelle dépense comptabilisée s'ajoute dans l'ordre chronologique à la suite d'une **Data Table native n8n** créée automatiquement (`Bank Expenses`, vérifiée par `External_ID` sans jamais écraser ni dupliquer l'historique), en parallèle des exports `.csv` (UTF-8 BOM) et `.xlsx`.

---

## Comparatif des Approches

| Critère | Import en vrac + nettoyage | Pipeline API différentiel | App budget cloud grand public |
| --- | --- | --- | --- |
| **Zéro doublon sur les virements inter-banques décalés** | — | ✓ | — |
| **Zéro appel IA et zéro écriture API quand tout est à jour** | — | ✓ | — |
| **Historique cumulé en table sans écraser les fichiers** | — | ✓ | ✓ |
| **Données 100 % chez soi et zéro port ouvert sur Internet** | ✓ | ✓ | — |
| **Compatible n8n 3.0 (`binaryMode: separate` & SSRF)** | — | ✓ | — |

---

## 3 Détails Découverts au Débogage que les Tutos Oublient

1. **L'ordre intra-journée dans Firefly III exécute la priorité la plus haute en premier**  
   Sur une même journée, Firefly III applique la valeur `order` la plus élevée *en premier*. Sans ajustement, les achats carte du jour passent avant un virement entrant reçu le même jour et créent un faux découvert intermédiaire (`balance_after < 0`) dans l'historique.

2. **Vider le cache web ne recalcule pas les soldes intermédiaires en base**  
   Appeler `/flush` après la correction d'une opération ou d'un solde d'ouverture laisse d'anciens `balance_after` erronés dans MariaDB. Pour recalculer proprement toute la chaîne des soldes :
   ```bash
   php artisan firefly-iii:refresh-running-balance --force
   php artisan cache:clear
   ```

3. **La protection SSRF de n8n 3.0 bloque les conteneurs locaux par défaut**  
   Depuis **n8n 3.0**, les requêtes HTTP vers des noms d'hôtes privés Docker ou Tailscale sont bloquées par la protection réseau SSRF tant qu'ils ne sont pas explicitement autorisés dans l'environnement n8n :
   ```env
   N8N_SSRF_ALLOWED_HOSTNAMES=firefly-iii,ts-firefly
   ```
   *(n8n 3.0 impose également `binaryMode: "separate"` à la place de l'ancien stockage binaire en mémoire vive pour les exports CSV/Excel.)*

---

## Déployer la Stack & Template n8n 3.0

- **Stack Firefly III + MariaDB + sidecars Tailscale (installation en 1 commande, 0 port ouvert + guide Enable Banking) :**  
  👉 **[https://github.com/meteor1315/firefly-iii](https://github.com/meteor1315/firefly-iii)** *(dossier `deploy/tailscale-stack`)*
- **Template complet du workflow n8n 3.0 (Enable Banking + synchro différentielle Firefly III + Data Table + TypeSafe AI) :**  
  👉 **[Classify bank expenses from Enable Banking with TypeSafe AI and Firefly III sur n8n.io](https://n8n.io/workflows/26209-classify-bank-expenses-from-enable-banking-with-typesafe-ai-and-firefly-iii/)** *(template officiel n8n Creators `#26209`)*

---

## Licence

Publié sous [licence MIT](LICENSE).