# GUIDE RAPIDE - SYSTÈME DE TRAÇABILITÉ

## 🎯 Accès Rapide

| Fonction | URL | Icône |
|----------|-----|-------|
| **Dashboard Traçabilité** | `/traceability` | 🔍 |
| **Entrées Co Produit** | `/traceability/coproduct/entries` | 📥 |
| **Sorties Co Produit** | `/traceability/coproduct/exits` | 📤 |
| **Entrées Ferraille** | `/traceability/ferraille/entries` | ♻️📥 |
| **Sorties Ferraille** | `/traceability/ferraille/exits` | ♻️📤 |
| **Historique Mouvements** | `/traceability/movements` | 🔄 |
| **Historique Stock** | `/traceability/stock` | 📊 |

---

## 📋 Qu'enregistre chaque opération?

### ✏️ Créer Co Produit
```
→ TraceabilityEntry (entrée)
→ TraceabilityMovement (entree)
→ TraceabilityStock (+quantité)
```

### ✏️ Enregistrer Sortie Co Produit
```
→ TraceabilityExit (sortie)
→ TraceabilityMovement (sortie)
→ TraceabilityStock (-quantité)
→ ✓ Quantité restante mise à jour
```

### ✏️ Enregistrer Transfert Co Produit
```
→ TraceabilityExit (transfert)
→ TraceabilityMovement (transfert)
→ TraceabilityStock (-quantité)
→ ✓ Quantité restante mise à jour
```

### ✏️ Enregistrer Perte Co Produit
```
→ TraceabilityExit (perte)
→ TraceabilityMovement (perte)
→ TraceabilityStock (-quantité)
→ ✓ Quantité restante mise à jour
```

### ✏️ Créer Lot Ferraille
```
→ TraceabilityEntry (entrée)
→ TraceabilityMovement (entree)
→ TraceabilityStock (+poids)
```

### ✏️ Supprimer Enregistrement
```
→ TraceabilityMovement (suppression)
→ ✓ Historique préservé
```

---

## 🔍 Filtres Disponibles

### Tous les Écrans
| Filtre | Format | Exemple |
|--------|--------|---------|
| **Date Début** | YYYY-MM-DD | 2026-06-01 |
| **Date Fin** | YYYY-MM-DD | 2026-06-02 |

### Écrans Entrées & Sorties
| Filtre | Valeurs | |
|--------|---------|---|
| **Article** | Code article | CP-001 |
| **Division** | MS30, MS40, MS50, MS70 | MS30 |
| **Utilisateur** | Nom utilisateur | Ahmed |
| **Type Ferraille** | Locale, Importé | Locale |

### Écran Mouvements
| Filtre | Valeurs | |
|--------|---------|---|
| **Module** | coproduct, ferraille | coproduct |
| **Type Opération** | entree, sortie, transfert, modification, suppression, creation | sortie |
| **Article** | Code article | CP-001 |
| **Division** | Divisions | MS40 |
| **Utilisateur** | Utilisateurs | Ahmed |

### Écran Stock
| Filtre | Valeurs | |
|--------|---------|---|
| **Module** | coproduct, ferraille | ferraille |
| **Article** | Code article | FR-002 |
| **Division** | Divisions | MS50 |

---

## 📊 Colonnes Affichées

### Entrées Co Produit
```
N° Séquence | Article | Désignation | Quantité | Division | 
Matricule | Client | Date/Heure | Utilisateur
```

### Sorties Co Produit
```
N° Séquence | Article | Désignation | Quantité | Division |
Client | Camion | Destination | Date/Heure | Utilisateur
```

### Entrées Ferraille
```
N° Séquence | Article | Quantité | Type | Qualité | Division |
CIN Fournisseur | Matricule | Date/Heure | Utilisateur
```

### Sorties Ferraille
```
N° Séquence | Article | Quantité | Type | Div. Source | 
Div. Destination | Motif | Date/Heure | Utilisateur
```

### Mouvements
```
Module | Type Opération | Article | Quantité | Avant | Après |
Division | Date/Heure | Utilisateur | Description
```

### Stock
```
Module | Article | Stock Avant | Stock Après | Mouvement |
Division | Type Opération | Date/Heure | Notes
```

---

## 🔢 N° Séquence

**Format:**
```
PREFIX-TYPE-DATE-SEQUENCE
CP-ENTRY-20260602-00001
```

| Part | Signification | Exemple |
|------|---------------|---------|
| **CP** | Co Produit | CP, FR |
| **ENTRY** | Type | ENTRY, EXIT |
| **20260602** | Date (YYYYMMDD) | 20260602 |
| **00001** | Séquence du jour | 00001 |

---

## 🎨 Codes Couleur

### Modules
- 🔵 Co Produit = Bleu
- 🟢 Ferraille = Vert

### Type Ferraille
- 🟢 Locale = Vert/Teal
- 🟣 Importé = Violet/Purple

### Qualité Ferraille
- Gris = A, B, C, Rejet

### Opérations
- 📥 Entrée = Bleu
- 📤 Sortie = Orange
- ↔️ Transfert = Teal
- ✏️ Modification = Jaune
- 🗑️ Suppression = Rouge
- ✨ Création = Vert

### Stock (Mouvement)
- 🟢 Positif (+) = Vert
- 🔴 Négatif (-) = Rouge

---

## 💡 Cas d'Usage Courants

### "Je veux voir tous les Co Produits entrés en Juin"
1. Aller à `/traceability/coproduct/entries`
2. Sélectionner Date Début: 2026-06-01
3. Sélectionner Date Fin: 2026-06-30
4. Cliquer "Actualiser"

### "Je veux voir les sorties de la Division MS30"
1. Aller à `/traceability/coproduct/exits`
2. Sélectionner Division: MS30
3. Cliquer "Actualiser"

### "Je veux voir tous les mouvements d'Ahmed"
1. Aller à `/traceability/movements`
2. Sélectionner Utilisateur: Ahmed
3. Cliquer "Actualiser"

### "Je veux l'historique stock d'un article"
1. Aller à `/traceability/stock`
2. Sélectionner Article: (code article)
3. Cliquer "Actualiser"

### "Je veux voir la ferraille Locale vs Importée"
1. Aller à `/traceability/ferraille/entries`
2. Pour Locale: sélectionner Type: Locale
3. Pour Importée: sélectionner Type: Importé
4. Cliquer "Actualiser"

---

## ❌ Limitations (Intentionnelles)

❌ **Pas de modification manuelle** des enregistrements traçabilité  
❌ **Pas de suppression** manuelle des enregistrements traçabilité  
❌ **Pas d'export** direct depuis interface (futur)  

**Raison:** Préserver intégrité historique

---

## ✅ Best Practices

1. **Filtrez avant de chercher**
   - Utilisez date pour réduire résultats
   - Puis article/division si besoin

2. **Vérifiez la pagination**
   - Si résultats incomplets, aller page suivante
   - Utiliser premiers/derniers pour chronologie

3. **Consultez le mouvement complet**
   - Voir entry + exit + mouvement = vue 360°
   - Vérifier que avant/après sont logiques

4. **Exportez avant impression**
   - Utiliser Ctrl+P pour imprimer depuis navigateur
   - Ou Excel export (futur)

5. **Archivez périodiquement**
   - Garder trace de vos requêtes importantes
   - Générer rapports mensuels

---

## 🔧 Raccourcis Clavier

| Action | Raccourci |
|--------|-----------|
| Aller Dashboard | `G` (à implémenter) |
| Filtrer | `Enter` |
| Réinitialiser | `Ctrl+R` |
| Imprimer | `Ctrl+P` |
| Retour | `Alt+←` |

---

## 📱 Responsivité

✅ **Mobile**: Tables scrollables horizontal  
✅ **Tablette**: Layout adapté  
✅ **Desktop**: Vue optimale  

---

## ⏱️ Timings

| Action | Temps |
|--------|-------|
| Charger dashboard | < 1s |
| Charger listing | < 2s |
| Filtrer données | < 1s |
| Paginer | < 500ms |

---

## 🆘 Dépannage

### "Je ne vois pas mes données"
- ✓ Vérifier date début/fin
- ✓ Vérifier filtres appliqués
- ✓ Cliquer "Réinitialiser"

### "Les N° séquence ne sont pas logiques"
- ✓ Ils sont uniques par jour et type
- ✓ Réinitialisés chaque minuit

### "Une sortie n'apparaît pas"
- ✓ Vérifier que entrée existe d'abord
- ✓ Vérifier quantité disponible

### "Le stock ne correspond pas"
- ✓ Consulter historique stock
- ✓ Vérifier avant/après

---

## 📞 Récapitulatif Données

- **Total Tables**: 4
- **Total Routes**: 7
- **Total Vues**: 7
- **Total Filtres**: 30+
- **Champs de Traçage**: 50+

---

**Guide Rapide Système Traçabilité SONASID**  
*Mise à jour: 2 Juin 2026*
