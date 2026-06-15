# SONASID Codebase Exploration Report

## 1. MOUVEMENT MODEL STRUCTURE

### Database Table Schema
**Table Name:** `mouvements`

| Field | Type | Description |
|-------|------|-------------|
| id | bigInteger (primary key) | Auto-increment |
| type_element | ENUM | 'ferraille' or 'coproduct' |
| element_id | foreignId | References lot_id or coproduct_id |
| type_mouvement | string | Movement type: 'entree', 'sortie', 'transfert', 'valorisation', 'perte' |
| quantite | decimal(12,2) | Quantity of movement |
| destination | string | Destination location |
| emplacement_origine | string | Source location |
| emplacement_destination | string | Target location |
| utilisateur_id | foreignId | References users table (required) |
| date_mouvement | dateTime | Date & time of movement |
| reference_document | string | Document reference (e.g., shipping slip) |
| observations | text | Additional notes |
| created_at | timestamp | Record creation timestamp |
| updated_at | timestamp | Record update timestamp |
| deleted_at | timestamp | Soft delete timestamp (SoftDeletes trait) |

**Indexes:**
- type_element
- type_mouvement
- date_mouvement

### Fillable Fields
```php
$fillable = [
    'type_element',
    'element_id',
    'type_mouvement',
    'quantite',
    'destination',
    'emplacement_origine',
    'emplacement_destination',
    'utilisateur_id',
    'date_mouvement',
    'reference_document',
    'observations'
]
```

### Mouvement Model Relationships

#### Belongs To
1. **utilisateur** (User model)
   - Foreign key: `utilisateur_id`
   - Relationship: Each movement belongs to one user who recorded it

#### Polymorphic Relationship
1. **element** - Dynamic relationship based on `type_element`
   - If `type_element === 'ferraille'` → BelongsTo `LotFerraille`
   - If `type_element === 'coproduct'` → BelongsTo `Coproduct`

### Mouvement Model Scopes
```php
scopeType($type)              // Filter by type_mouvement
scopeElement($typeElement)    // Filter by type_element
scopeEntreEntreeDates()       // Filter by date range
```

### Mouvement Model Methods
```php
getReferenceElement()         // Get reference number (reference_lot or reference_coproduit)
```

---

## 2. COPRODUCT MODEL STRUCTURE

### Database Table Schema
**Table Name:** `coproducts`

| Field | Type | Purpose |
|-------|------|---------|
| id | bigInteger (PK) | Auto-increment |
| article_id | foreignId | References articles table |
| reference_coproduit | string | Unique product reference |
| article | string | Article code |
| lot_id | foreignId | References lots_ferraille table |
| type_coproduit | string | Product type |
| type_co_produit | string | Product variant |
| quantite | decimal(12,2) | Initial quantity |
| unite | string | Unit of measurement |
| qualite | string | Quality specification |
| destination | string | Final destination |
| emplacement_stockage | string | Storage location |
| zone_ferraille | ENUM | 'MS30', 'MS40', 'MS50', 'MS70' |
| statut | string | Status (creation, stocke, transfert, valorise, sortie, perdu) |
| qr_code | string | QR code identifier |
| utilisateur_id | foreignId | User who created it |
| date_creation | dateTime | Creation date |
| quantite_restante | decimal(12,2) | Remaining quantity |
| quantite_perdue | decimal(12,2) | Lost quantity |
| is_active | boolean | Active status |
| notes | text | Additional notes |
| timestamps & soft deletes | | created_at, updated_at, deleted_at |

### Coproduct Model Relationships

1. **article** - BelongsTo Article
2. **lot** - BelongsTo LotFerraille
3. **utilisateur** - BelongsTo User
4. **mouvements** - HasMany Mouvement (where type_element = 'coproduct')
5. **stock** - HasOne Stock (where type_stock = 'coproduct')

### Coproduct Model Methods
```php
getQuantiteDisponible()       // Returns quantite_restante or quantite
getTauxPerte()                // Calculates loss rate as percentage
enregistrerMouvement(...)     // Records a movement and updates quantities
```

---

## 3. TRACABILITY/MOVEMENT VIEWS & CONTROLLERS

### MouvementController (`app/Http/Controllers/MouvementController.php`)

#### Available Routes/Actions

1. **index()** - List all movements
   - Route: `GET /mouvements`
   - View: `mouvements.index`
   - Features: Paginated list (20 per page), sorted by date descending
   - Loads: utilisateur relationship

2. **show($mouvement)** - Display single movement detail
   - Route: `GET /mouvements/{mouvement}`
   - View: `mouvements.show`
   - Loads: utilisateur relationship

3. **history($request)** - Filtered movement history
   - Route: `GET /mouvements/historique`
   - View: `mouvements.index`
   - Filters: type_element, type_mouvement, date_debut, date_fin
   - Returns: Paginated results (20 per page)

4. **timeline()** - Visual timeline of movements
   - Route: `GET /mouvements/timeline`
   - View: `mouvements.timeline`
   - Features: Complete movement history displayed chronologically
   - All movements sorted by date descending

5. **statistics()** - Movement statistics
   - Route: `GET /mouvements/statistiques`
   - View: `mouvements.statistics`
   - Data provided:
     - mouvementsParType: Count and total quantity by movement type
     - mouvementsParElement: Count by element type (ferraille/coproduct)
     - utilisatorsActivity: Top 10 users by movement count

### Mouvement Views (`resources/views/mouvements/`)

#### index.blade.php
- Table display of all movements
- Columns: Type Element, Type Mouvement, Quantity, Destination, User, Date, Actions
- Pagination with links
- Badges for type display

#### show.blade.php
- Detailed movement information
- Shows all fields: type, quantity, destination, user, date, observations, etc.

#### timeline.blade.php
- Visual timeline presentation
- Cards with timeline markers
- Displays: date/time, user, quantity, destination, observations
- Ordered chronologically

#### statistics.blade.php
- Two-column layout
- "Par Type de Mouvement" table: type, count, total quantity
- "Par Élément" table: element type, count
- User activity section (not fully shown)

---

## 4. MOVEMENT RECORDING WORKFLOWS

### From CoproductController

#### Transfer Movement
```php
coproducts.transfer()
- Validates: quantite (max available), destination, emplacement_destination, observations
- Creates: Mouvement record with type_mouvement = 'transfert'
- Updates: Coproduct emplacement_stockage, statut = 'transfert'
- Route: POST /coproducts/{coproduct}/transfer
```

#### Loss/Perte Movement
```php
coproducts.recordLoss()
- Validates: quantite_perdue, observations
- Creates: Mouvement record with type_mouvement = 'perte'
- Updates: quantite_perdue += value, quantite_restante recalculated
- Route: POST /coproducts/{coproduct}/loss
```

#### Output/Sortie Movement
```php
coproducts.recordOutput()
- Validates: quantite_sortie, destination, observations
- Creates: Mouvement record with type_mouvement = 'sortie'
- Updates: quantite_restante -= value, statut = 'sortie'
- Route: POST /coproducts/{coproduct}/output
```

### Coproduct Show Page
- Modal dialogs for recording movements
- Three movement types directly accessible:
  1. Enregistrer Transfert (Transfer)
  2. Enregistrer Perte (Loss)
  3. Enregistrer Sortie (Output)
- Each modal validates input before submission

---

## 5. RELATED MODELS STRUCTURE

### User Model
**Key Relationships:**
- `coproducts()` - HasMany Coproduct
- `mouvements()` - HasMany Mouvement
- `roles()` - BelongsToMany Role

**Key Methods:**
- `isAdmin()` - Check if admin role
- `isOperateur()` - Check if operator role
- `withRole($roleSlug)` - Scope to filter by role

**Fillable:**
- name, email, password, role, is_active

### LotFerraille Model
**Table:** `lots_ferraille`

| Field | Type |
|-------|------|
| reference_lot | string (unique identifier) |
| fournisseur_id | foreignId |
| type_ferraille | string |
| poids | decimal |
| date_entree | dateTime |
| qr_code | string |
| statut | string |
| notes | text |
| is_active | boolean |

**Relationships:**
- `fournisseur()` - BelongsTo Fournisseur
- `coproducts()` - HasMany Coproduct
- `mouvements()` - Polymorphic HasMany to Mouvement
- `stock()` - HasOne Stock

**Methods:**
- `getQuantiteDisponible()` - Returns available quantity from stock

### Article Model
**Key Fields:**
- code_article (unique identifier)
- designation_article
- stock_total
- division
- magasin
- uq, npf, groupe_fret
- notes
- is_active

**Relationships:**
- `coproducts()` - HasMany Coproduct

**Methods:**
- `getDivisions()` - Get distinct divisions
- `getByDivision($division)` - Filter articles by division

### Stock Model
**Table:** `stocks`

| Field | Type |
|-------|------|
| type_stock | ENUM ('ferraille', 'coproduct') |
| element_id | foreignId |
| quantite_disponible | decimal(12,2) |
| quantite_total | decimal(12,2) |
| emplacement | string |
| unite | string |
| is_active | boolean |
| unique constraint on (type_stock, element_id, emplacement) |

**Scopes:**
- `actif()` - Filter active stocks
- `type()` - Filter by type_stock
- `emplacement()` - Filter by location

### Fournisseur Model
**Fields:**
- nom
- telephone
- adresse
- email
- is_active

**Relationships:**
- `lotsFerraille()` - HasMany LotFerraille

### Role Model
**Fields:**
- name
- slug (unique identifier)
- description
- is_active

**Relationships:**
- `users()` - BelongsToMany User
- `permissions()` - BelongsToMany Permission

**Methods:**
- `hasPermission($permission)` - Check if role has permission
- `isAdmin()` - Check if admin role

### Permission Model
**Fields:**
- name
- slug
- module
- description
- is_active

**Relationships:**
- `roles()` - BelongsToMany Role

**Methods:**
- `getByModule($module)` - Get permissions for a module

---

## 6. AVAILABLE ROUTES FOR MOVEMENTS & TRACKING

### Public Routes
- `GET /login` - Login page
- `GET /register` - Registration page

### Protected Routes (Authenticated Users)

#### Movement/Tracability Routes
- `GET /mouvements` - List all movements
- `GET /mouvements/{mouvement}` - View movement detail
- `GET /mouvements/historique` - Filtered movement history
- `GET /mouvements/timeline` - Visual timeline
- `GET /mouvements/statistiques` - Movement statistics

#### Coproduct Routes (with movement actions)
- `GET /coproducts` - List coproducts
- `GET /coproducts/create` - Create form
- `POST /coproducts` - Store new coproduct
- `GET /coproducts/{coproduct}` - View coproduct (with movement history)
- `GET /coproducts/{coproduct}/edit` - Edit form
- `PUT /coproducts/{coproduct}` - Update coproduct
- `DELETE /coproducts/{coproduct}` - Delete coproduct
- `POST /coproducts/{coproduct}/transfer` - Record transfer
- `POST /coproducts/{coproduct}/loss` - Record loss
- `POST /coproducts/{coproduct}/output` - Record output
- `GET /coproducts/search/advanced` - Advanced search

#### Stock Routes
- `GET /stocks` - All stocks overview
- `GET /stocks/coproducts` - Coproduct stocks
- `GET /stocks/ferraille` - Ferraille stocks
- `GET /stocks/location` - Stocks by location
- `GET /stocks/statistiques` - Stock statistics

#### Admin Routes (role: admin)
- `GET /admin/dashboard` - Admin dashboard
- User management: create, edit, update, delete, toggle active, reset password
- `GET /admin/roles` - View roles
- `GET /admin/permissions` - View permissions

---

## 7. CURRENT TRACABILITY/HISTORY FEATURES

### Movement History Features
1. **Complete Movement Log**
   - Every action (transfer, loss, output, input) recorded in mouvements table
   - Includes user, timestamp, quantity, destination, observations
   - Soft deletes enabled for audit trail

2. **Coproduct Movement History**
   - Visible on coproduct detail page
   - Shows all movements for that specific coproduct
   - Displays: type, quantity, destination, user, date, observations

3. **Timeline View**
   - Chronological display of all movements
   - Visual timeline format with cards
   - Shows movement type, date, user, quantity, observations

4. **Statistics Dashboard**
   - Movements grouped by type (entree, sortie, transfert, valorisation, perte)
   - Count and total quantities per type
   - Element type distribution
   - User activity tracking

5. **Advanced Filtering**
   - Filter by type_element (ferraille/coproduct)
   - Filter by type_mouvement
   - Filter by date range (date_debut, date_fin)
   - Sortable by date (descending - most recent first)

### Quantity Tracking
- **Coproduct Level:**
  - quantite_restante: Tracks remaining quantity
  - quantite_perdue: Tracks lost/damaged quantity
  - getTauxPerte(): Calculates loss rate percentage
  - Movement quantities deducted from restante/added to perdue

- **Stock Level:**
  - quantite_disponible: Available quantity at location
  - quantite_total: Total quantity at location
  - Unique constraint on (type_stock, element_id, emplacement)

### User Tracking
- Every movement records utilisateur_id
- User name displayed in all views
- Activity tracking per user
- Access control via roles and permissions

---

## 8. DATA IMPORT/EXPORT FUNCTIONALITY

### Current Status
**No dedicated import/export functionality found in the main application code.**

### Observations
- File found in workspace: `fichier article MS70.xlsx` (Excel file with article data)
- DomPDF library available (vendor/dompdf) - could be used for PDF export
- No CSV/Excel export controllers or routes currently implemented
- No import functionality for bulk data loading

### Potential Implementation Areas
- Export mouvements as CSV/Excel
- Export stock reports
- Import articles from Excel
- Generate PDF movement reports/tracking documents

---

## 9. KEY WORKFLOWS

### Workflow 1: Creating a Coproduct with Movement Tracking
1. Navigate to `/coproducts/create`
2. Select lot (LotFerraille)
3. Choose article
4. Enter quantity, type, quality, destination, storage location
5. Coproduct created with initial quantity
6. QR code generated automatically (format: CPD-{id})

### Workflow 2: Recording a Transfer
1. View coproduct detail
2. Click "Enregistrer Transfert" button
3. Modal appears with fields: quantity, destination, destination location, observations
4. Submit form
5. Mouvement record created with type_mouvement = 'transfert'
6. Coproduct updated with new emplacement_stockage

### Workflow 3: Recording a Loss
1. View coproduct detail
2. Click "Enregistrer Perte" button
3. Modal with: quantity lost, reason for loss
4. Submit form
5. Mouvement record created with type_mouvement = 'perte'
6. Coproduct.quantite_perdue increased
7. Coproduct.quantite_restante recalculated

### Workflow 4: Recording Output
1. View coproduct detail
2. Click "Enregistrer Sortie" button
3. Modal with: quantity, destination, observations
4. Submit form
5. Mouvement record created with type_mouvement = 'sortie'
6. Coproduct.quantite_restante decreased

### Workflow 5: Viewing Movement Tracability
1. **Timeline View:** `/mouvements/timeline` - Visual chronological display
2. **Statistics:** `/mouvements/statistiques` - Aggregated data
3. **History:** `/mouvements/historique` - Filtered history
4. **On Coproduct:** View `/coproducts/{id}` - All movements for that item
5. **Movement Detail:** `/mouvements/{id}` - Full movement information

---

## 10. DATA STRUCTURE RELATIONSHIPS DIAGRAM

```
User (utilisateur)
├── hasMany: Coproduct
├── hasMany: Mouvement
└── belongsToMany: Role

Mouvement
├── belongsTo: User (utilisateur_id)
└── morphTo: 
    ├── LotFerraille (if type_element = 'ferraille')
    └── Coproduct (if type_element = 'coproduct')

Coproduct
├── belongsTo: Article
├── belongsTo: LotFerraille (lot_id)
├── belongsTo: User (utilisateur_id)
├── hasMany: Mouvement (filtered by type_element = 'coproduct')
└── hasOne: Stock

LotFerraille
├── belongsTo: Fournisseur
├── hasMany: Coproduct
├── hasMany: Mouvement (polymorphic, type_element = 'ferraille')
└── hasOne: Stock

Article
└── hasMany: Coproduct

Stock
└── (references Coproduct or LotFerraille via element_id & type_stock)

Fournisseur
└── hasMany: LotFerraille

Role
├── belongsToMany: User
└── belongsToMany: Permission

Permission
└── belongsToMany: Role
```

---

## 11. TECHNOLOGY STACK

### Backend
- **Framework:** Laravel
- **Language:** PHP
- **Database:** (MySQL/PostgreSQL - configured in .env)
- **ORM:** Eloquent

### Frontend
- **Build Tool:** Vite
- **Template Engine:** Blade
- **CSS Framework:** Tailwind CSS (TailAdmin theme used)
- **CSS/JS Assets:** Bootstrap 5, FontAwesome

### Additional Libraries
- **PDF Generation:** DomPDF
- **QR Code:** (referenced in code but generation method not shown)

### Authentication
- Laravel's built-in authentication
- Password hashing
- Session management

### Authorization
- Custom RBAC (Role-Based Access Control)
- Role and Permission models
- Admin check middleware

---

## 12. SUMMARY

The SONASID system is a comprehensive supply chain and inventory tracking application with strong focus on:

1. **Complete Tracability:** Every movement of items (both ferraille and coproducts) is logged
2. **Flexible Movement Types:** Supports entrada, sortie, transfert, valorisation, perte
3. **Real-time Quantity Tracking:** Maintains available, lost, and total quantities
4. **User Accountability:** All movements tied to user who recorded them
5. **Multi-dimensional Filtering:** Filter by element type, movement type, date range, user
6. **Visual Reports:** Timeline view, statistics, and detailed histories
7. **Role-Based Security:** Admin, operator, and other roles with permissions
8. **QR Code Support:** Automatic QR code generation for items

### Ready for Enhancement
- Export functionality (CSV/Excel/PDF)
- Bulk import features
- Advanced reporting/dashboards
- Movement reversal/corrections
- Automated notifications for movements
- API endpoints for mobile app integration
