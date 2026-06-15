# SYSTÈME DE TRAÇABILITÉ COMPLET - SONASID

## 📋 Vue d'ensemble

Système complet de traçabilité industrielle pour la gestion du stock de **Co Produits** et **Ferraille** avec séparation stricte par module et flux (entrée/sortie).

**Date de création**: 2 Juin 2026  
**Version**: 1.0  
**Status**: ✅ Déployé et actif

---

## 🏗️ Architecture du Système

### Tables de Traceabilité

#### 1. **traceability_entries** - Flux d'Entrée
Enregistre tous les entrées de stock pour Co Produits et Ferraille.

**Champs principaux:**
- `sequence_number` - N° séquence unique (format: CP-ENTRY-YYYYMMDD-XXXXX ou FR-ENTRY-YYYYMMDD-XXXXX)
- `module` - Type de module ('coproduct' ou 'ferraille')
- `article_id`, `article_code`, `designation_article` - Données article
- `quantite` - Quantité entrée (kg)
- **Co Produit spécifique:**
  - `type_coproduit` - Type de co produit
  - `matricule_camion` - Matricule du camion
  - `nom_client` - Nom du client
  - `division` - Division (MS30/MS40/MS50/MS70)
- **Ferraille spécifique:**
  - `type_ferraille` - 'Locale' ou 'Importé'
  - `qualite` - A, B, C, Rejet
  - `cin_fournisseur` - CIN du fournisseur
  - `fournisseur_id` - Référence au fournisseur
  - `division` - Division
- `utilisateur_id` - Utilisateur qui a enregistré
- `entry_datetime` - Date et heure précise de l'entrée

#### 2. **traceability_exits** - Flux de Sortie
Enregistre tous les sorties de stock (transferts, sorties, pertes).

**Champs principaux:**
- `sequence_number` - N° séquence unique
- `module` - Type de module
- `article_id`, `article_code`, `designation_article` - Données article
- `quantite` - Quantité sortie
- **Co Produit spécifique:**
  - `division` - Division source
  - `client` - Client destinataire
  - `camion` - Camion utilisé
  - `destination` - Destination ou transfert
- **Ferraille spécifique:**
  - `type_ferraille` - Type de ferraille
  - `division_source` - Division d'origine
  - `division_destination` - Division de destination
  - `exit_reason` - Motif de sortie/transfert
- `utilisateur_id` - Utilisateur qui a enregistré
- `exit_datetime` - Date et heure précise de la sortie

#### 3. **traceability_movements** - Historique des Mouvements
Enregistre TOUS les mouvements: création, entrée, sortie, transfert, modification, suppression.

**Types d'opérations:**
- `creation` - Création du contenu
- `entree` - Entrée en stock
- `sortie` - Sortie du stock
- `transfert` - Transfert entre divisions
- `modification` - Modification des données
- `suppression` - Suppression du contenu

**Champs:**
- `operation_type` - Type d'opération (voir liste ci-dessus)
- `element_id` - ID du coproduct ou ferraille
- `element_type` - Type d'élément ('coproduct' ou 'ferraille')
- `quantite` - Quantité impliquée
- `quantite_before` - Quantité avant l'opération
- `quantite_after` - Quantité après l'opération
- `division`, `division_source`, `division_destination` - Divisions impliquées
- `utilisateur_id` - Utilisateur qui a effectué l'opération
- `movement_datetime` - Date et heure de l'opération
- `description` - Description de l'opération

#### 4. **traceability_stocks** - Historique du Stock
Enregistre chaque changement de stock avec avant/après.

**Champs:**
- `element_id`, `element_type`, `article_id` - Identification
- `stock_before` - Stock avant le mouvement
- `stock_after` - Stock après le mouvement
- `stock_movement` - Différence (négatif = sortie, positif = entrée)
- `division` - Division affectée
- `operation_type` - Type d'opération (entree, sortie, transfert, etc.)
- `operation_id` - Lien vers l'opération ayant causé le changement
- `utilisateur_id` - Utilisateur responsable
- `stock_datetime` - Date et heure du changement

---

## 🔧 Service de Traçabilité

### Classe: `App\Services\TraceabilityService`

Service centralisé gérant l'enregistrement automatique de tous les mouvements.

#### Méthodes Principales

**Génération de N° Séquence:**
```php
TraceabilityService::generateSequenceNumber(string $module, string $type): string
// Format: CP-ENTRY-20260602-00001
```

**Enregistrement Automatique - Co Produit:**
```php
// Entrée
TraceabilityService::logCoproductEntry(Coproduct $coproduct);

// Sortie (transfert ou sortie)
TraceabilityService::logCoproductExit(
    Coproduct $coproduct,
    string $exitType, // 'transfert' ou 'sortie'
    float $quantity,
    ?string $destination,
    ?string $reason
);
```

**Enregistrement Automatique - Ferraille:**
```php
// Entrée
TraceabilityService::logFerrailleEntry(LotFerraille $ferraille);

// Sortie
TraceabilityService::logFerrailleExit(
    LotFerraille $ferraille,
    string $exitType,
    float $quantity,
    ?string $divisionDestination,
    ?string $reason
);
```

**Enregistrement des Modifications:**
```php
TraceabilityService::logModification(
    string $module,
    int $elementId,
    string $elementType,
    array $changes // ['before' => [], 'after' => []]
);
```

**Enregistrement des Suppressions:**
```php
TraceabilityService::logDeletion(
    string $module,
    int $elementId,
    string $elementType,
    ?float $quantity,
    ?string $division
);
```

---

## 🌐 Routes de Traçabilité

### Préfixe: `/traceability`

| Route | Méthode | Description |
|-------|---------|-------------|
| `/` | GET | Dashboard complet de traçabilité |
| `/coproduct/entries` | GET | Flux d'entrée Co Produit |
| `/coproduct/exits` | GET | Flux de sortie Co Produit |
| `/ferraille/entries` | GET | Flux d'entrée Ferraille |
| `/ferraille/exits` | GET | Flux de sortie Ferraille |
| `/movements` | GET | Historique complet des mouvements |
| `/stock` | GET | Historique du stock |

### Filtres Disponibles

**Tous les endpoints supportent:**
- `date_debut` - Date de début (YYYY-MM-DD)
- `date_fin` - Date de fin (YYYY-MM-DD)
- `article` - Code article
- `division` - Division (MS30/MS40/MS50/MS70)
- `user` - ID utilisateur
- `module` - Module ('coproduct' ou 'ferraille')

**Filtres supplémentaires:**
- `/coproduct/entries` et `/ferraille/entries` & `/exits`:
  - `type_ferraille` - Type de ferraille (Locale/Importé) - Ferraille uniquement

---

## 📊 Vues de Traçabilité

### 1. Dashboard Traçabilité (`traceability.index`)
- **Affichage:** Vue générale de tous les mouvements
- **Cartes de statistiques:** Total entrées, sorties, mouvements
- **Lien rapide vers:** Tous les flux spécifiques
- **Table récentes:** 10 dernières entrées et mouvements
- **URL:** `/traceability`

### 2. Flux Entrée Co Produit (`traceability.coproduct-entries`)
**Colonnes affichées:**
- N° Séquence
- Article (code + désignation)
- Quantité (kg)
- Division
- Matricule Camion
- Nom Client
- Date/Heure précise
- Utilisateur

**URL:** `/traceability/coproduct/entries`

### 3. Flux Sortie Co Produit (`traceability.coproduct-exits`)
**Colonnes affichées:**
- N° Séquence
- Article (code + désignation)
- Quantité sortie
- Division
- Client
- Camion
- Destination/Transfert
- Date/Heure
- Utilisateur

**URL:** `/traceability/coproduct/exits`

### 4. Flux Entrée Ferraille (`traceability.ferraille-entries`)
**Colonnes affichées:**
- N° Séquence
- Article
- Quantité (kg)
- Type (Locale/Importé)
- Qualité (A/B/C/Rejet)
- Division
- CIN Fournisseur
- Matricule Camion
- Date/Heure
- Utilisateur

**URL:** `/traceability/ferraille/entries`

### 5. Flux Sortie Ferraille (`traceability.ferraille-exits`)
**Colonnes affichées:**
- N° Séquence
- Article
- Quantité
- Type Ferraille
- Division Source
- Division Destination
- Motif Sortie
- Date/Heure
- Utilisateur

**URL:** `/traceability/ferraille/exits`

### 6. Historique Mouvements (`traceability.movements`)
**Colonnes affichées:**
- Module (CP/FR)
- Type Opération (Entrée, Sortie, Transfert, Modification, Suppression, Création)
- Article
- Quantité
- Quantité Avant
- Quantité Après
- Division
- Date/Heure
- Utilisateur
- Description

**URL:** `/traceability/movements`

### 7. Historique Stock (`traceability.stock`)
**Colonnes affichées:**
- Module
- Article
- Stock Avant (kg)
- Stock Après (kg)
- Mouvement (kg) - couleur codifiée (vert = +, rouge = -)
- Division
- Type Opération
- Date/Heure
- Notes

**URL:** `/traceability/stock`

---

## 🔌 Intégration Automatique

### Co Produits (`CoproductController`)

**À la création (store):**
```php
TraceabilityService::logCoproductEntry($coproduct);
```
Enregistre automatiquement:
- Entrée dans `traceability_entries`
- Mouvement type "entree" dans `traceability_movements`
- Changement de stock dans `traceability_stocks`

**Lors d'une sortie (recordOutput):**
```php
TraceabilityService::logCoproductExit($coproduct, 'sortie', $quantity, $destination, null);
```

**Lors d'un transfert (transfer):**
```php
TraceabilityService::logCoproductExit($coproduct, 'transfert', $quantity, $destination, null);
```

**Lors d'une perte (recordLoss):**
```php
TraceabilityService::logCoproductExit($coproduct, 'perte', $quantity, 'Perte', null);
```

**À la suppression (destroy):**
```php
TraceabilityService::logDeletion('coproduct', $coproduct->id, 'coproduct', $coproduct->quantite_restante, $coproduct->division);
```

### Ferraille (`LotFerrailleController`)

**À la création (store):**
```php
TraceabilityService::logFerrailleEntry($ferraille);
```

**À la suppression (destroy):**
```php
TraceabilityService::logDeletion('ferraille', $ferraille->id, 'ferraille', $ferraille->poids, $ferraille->division);
```

---

## 📈 Avantages du Système

✅ **Traçabilité Complète**: Toutes les opérations enregistrées automatiquement  
✅ **Séparation par Module**: Données Co Produit et Ferraille complètement séparées  
✅ **Flux Clairement Définis**: Entrée et sortie dans des tables dédiées  
✅ **Numérotation Séquentielle**: N° uniques pour chaque entrée/sortie  
✅ **Historique Détaillé**: Avant/Après pour chaque mouvement  
✅ **Traçabilité Stock**: Suivi complet des niveaux de stock  
✅ **Workflow Industriel**: Réflète les processus réels d'une usine  
✅ **Pas de Saisie Manuelle**: Remplissage 100% automatique  
✅ **Filtrage Avancé**: Recherche par date, module, article, division, utilisateur  
✅ **Pagination**: Gestion de grandes données en toute sécurité  

---

## 🚀 Utilisation

### Accès à la Traçabilité

1. **Navigation**: Menu principal → Traçabilité
2. **Dashboard**: Aperçu général à `/traceability`
3. **Flux Spécifiques**: 
   - Co Produit Entrées: `/traceability/coproduct/entries`
   - Co Produit Sorties: `/traceability/coproduct/exits`
   - Ferraille Entrées: `/traceability/ferraille/entries`
   - Ferraille Sorties: `/traceability/ferraille/exits`
4. **Historique**: 
   - Mouvements: `/traceability/movements`
   - Stock: `/traceability/stock`

### Filtrage des Données

1. **Sélectionner** les critères (date, module, article, etc.)
2. **Cliquer** "Actualiser"
3. **Réinitialiser** pour voir tous les enregistrements

### Export et Impression

- **Impression**: Utiliser la fonction d'impression du navigateur (Ctrl+P)
- **Export**: Intégration future (PDF, Excel)

---

## 🔐 Permissions

- **Lecture**: Tous les utilisateurs authentifiés
- **Écriture**: Automatique via les opérations (transfert, sortie, etc.)
- **Suppression**: Non permise - données conservées à titre historique

---

## 📋 Champs de Sequence Number

### Format: `PREFIX-TYPE-DATE-SEQUENCE`

**Exemples:**
- `CP-ENTRY-20260602-00001` - 1ère entrée Co Produit du 2/6/2026
- `CP-EXIT-20260602-00001` - 1ère sortie Co Produit du 2/6/2026
- `FR-ENTRY-20260602-00001` - 1ère entrée Ferraille du 2/6/2026
- `FR-EXIT-20260602-00001` - 1ère sortie Ferraille du 2/6/2026

---

## 🔍 Requêtes Utiles

### Top 10 Mouvements Récents
```php
TraceabilityMovement::orderBy('movement_datetime', 'desc')->limit(10)->get();
```

### Entrées d'une Division
```php
TraceabilityEntry::where('division', 'MS30')->paginate(50);
```

### Stock Total par Article
```php
TraceabilityStock::selectRaw('article_code, SUM(stock_after) as total')
    ->groupBy('article_code')
    ->get();
```

### Mouvements d'un Utilisateur
```php
TraceabilityMovement::where('utilisateur_id', $userId)
    ->orderBy('movement_datetime', 'desc')
    ->paginate(50);
```

---

## ⚙️ Configuration Future

Les éléments suivants peuvent être ajoutés:
- 📊 Rapports avancés avec graphiques
- 📤 Export PDF et Excel
- 🔔 Alertes de stock bas
- 📝 Annotations utilisateur sur mouvements
- 🔄 Rétroconversion de mouvements
- 🏷️ Codes-barres EAN
- 📱 Interface mobile

---

## 📞 Support

Pour toute question ou problème avec la traçabilité:
1. Vérifier les filtres appliqués
2. Réinitialiser les filtres et rechercher à nouveau
3. Contacter l'administrateur système

---

**Système de Traçabilité - SONASID v1.0**  
*Déployé avec succès le 2 Juin 2026*
