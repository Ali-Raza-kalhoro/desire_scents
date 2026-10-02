# DESIRE Scents — Perfume E-Commerce Platform

# SPRINT 2 — Catalog Data Foundation

**Course:** E-Commerce  
**Project:** **DESIRE Scents — Perfume E-Commerce Platform**  
**Repository:** `docs/SPRINT_2.md`  
**Sprint:** Sprint 2  
**Sprint Theme:** Catalog Data Foundation  
**Duration:** 15 calendar days

---

## 1. Sprint Goal and Scope Boundary

### 1.1 Goal

Sprint 2 turns the architecture and MVP decisions established in Sprint 1 into a reliable catalog data foundation.

Sprint 1 defined DESIRE Scents as a **single-brand perfume e-commerce platform** and selected:

- **Frontend:** Next.js / React
- **Backend:** Django REST Framework / Python
- **Database:** PostgreSQL
- **Caching / asynchronous processing:** Redis, optional for the earliest MVP
- **Authentication:** JWT-based authentication
- **Payment:** Stripe Test Mode or a mock gateway
- **Image storage:** Cloudinary, with PostgreSQL storing image metadata and references

Sprint 2 extends the original catalog model so that the system can distinguish:

- Categories
- Products
- Variants
- SKUs
- Prices
- Stock
- Product/variant assets
- Product specifications

The main outcome is a database and authenticated administration foundation that Sprint 3 can safely consume.

### 1.2 Sprint 2 In Scope

The following capabilities are included:

1. Category tree management with stable IDs and unique slugs.
2. Product creation and editing with name, slug, description, status, and category.
3. Product variants.
4. Sellable SKU records.
5. Unique SKU codes.
6. SKU-level price and stock quantity.
7. Active/inactive status for SKUs.
8. Database-level uniqueness and foreign-key constraints.
9. Non-negative stock validation.
10. Authenticated administrator CRUD operations.
11. Database migrations.
12. Reproducible seed/fixture data.
13. Model, validation, and authorization tests.
14. Documentation of administration routes.
15. Planned relationships to Sprint 1 cart and order entities.

### 1.3 Sprint 2 Out of Scope

The following are **not claimed as Sprint 2 functionality**:

- Dynamic specification management UI
- Product/image asset upload implementation
- Public catalog search
- Public catalog publication workflow
- Payment gateway integration
- Order placement
- Shipping integration
- Complete shopper checkout
- Product reviews
- Wishlist
- Coupons
- Loyalty system
- AI perfume recommendations
- Advanced analytics
- Multi-vendor commerce

These features can be handled in Sprint 3 or later.

---

## 2. Relationship to Sprint 1

Sprint 2 is an extension of Sprint 1, not a replacement.

### 2.1 Sprint 1 Decisions Reused

Sprint 2 keeps the following decisions from Sprint 1:

| Sprint 1 Decision | Sprint 2 Treatment |
|---|---|
| Single-brand DESIRE Scents platform | Reused |
| Customer and administrator roles | Reused |
| Next.js / React frontend | Reused |
| Django REST Framework backend | Reused |
| PostgreSQL database | Reused |
| JWT authentication | Reused |
| Cloudinary for binary image storage | Reused as future asset storage |
| Categories and products | Extended |
| Carts and Cart Items | Preserved and connected to SKUs |
| Orders and Order Items | Preserved and connected to SKUs |
| Historical order price | Preserved |
| MVP-first approach | Reused |

Sprint 1 originally represented a product as a directly sellable catalog item with a `price` and `stock_quantity`. Sprint 2 introduces **variants and SKUs** so that a product can represent different sellable combinations without duplicating the product itself.

### 2.2 Important Catalog Model Change

Sprint 1:

```text
CATEGORY -> PRODUCT -> CART_ITEM / ORDER_ITEM
                    -> PRODUCT_IMAGES
```

Sprint 2:

```text
CATEGORY
   |
   v
PRODUCT
   |
   +----> VARIANT ----> SKU ----> ORDER_ITEM
   |                    |
   |                    +----> price
   |                    +----> stock_quantity
   |
   +----> ASSET
   |
   +----> specifications
   |
   +----> CART_ITEM ----> SKU
```

The Sprint 2 design therefore makes the SKU the sellable inventory identity while the Product remains the customer-facing product identity.

### 2.3 Why This Change Is Necessary

A perfume may be sold in more than one valid configuration, for example:

```text
Product: Desire Noir

Variant dimensions:
- Size: 50ml
- Size: 100ml

Sellable SKUs:
- DES-NOIR-50  -> 50ml
- DES-NOIR-100 -> 100ml
```

The database must not create an artificial SKU for a combination that the product does not actually sell.

---

# 3. Updated ERD

The following ERD extends the Sprint 1 model and keeps the original cart/order domain.

```mermaid
erDiagram

    USERS ||--o| CARTS : owns
    USERS ||--o{ ORDERS : places

    CATEGORIES ||--o{ CATEGORIES : parent_of
    CATEGORIES ||--o{ PRODUCTS : contains

    PRODUCTS ||--o{ VARIANTS : has
    VARIANTS ||--o{ SKUS : materializes

    PRODUCTS ||--o{ ASSETS : displays
    PRODUCTS ||--o{ CART_ITEMS : selected_product
    SKUS ||--o{ CART_ITEMS : selected_as

    ORDERS ||--o{ ORDER_ITEMS : contains
    SKUS ||--o{ ORDER_ITEMS : sold_as

    CATEGORIES {
        bigint id PK
        bigint parent_id FK
        varchar name
        varchar slug UK
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    PRODUCTS {
        bigint id PK
        bigint category_id FK
        varchar name
        varchar slug UK
        text description
        varchar status
        jsonb specifications
        timestamp created_at
        timestamp updated_at
    }

    VARIANTS {
        bigint id PK
        bigint product_id FK
        jsonb option_values
        timestamp created_at
        timestamp updated_at
    }

    SKUS {
        bigint id PK
        bigint variant_id FK
        varchar sku_code UK
        decimal price
        integer stock_quantity
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    ASSETS {
        bigint id PK
        bigint product_id FK
        bigint variant_id FK
        varchar storage_key
        varchar asset_url
        varchar role
        varchar alt_text
        integer sort_order
        timestamp created_at
        timestamp updated_at
    }

    USERS {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar role
        timestamp created_at
    }

    CARTS {
        bigint id PK
        bigint user_id FK
        timestamp updated_at
    }

    CART_ITEMS {
        bigint id PK
        bigint cart_id FK
        bigint sku_id FK
        integer quantity
    }

    ORDERS {
        bigint id PK
        bigint user_id FK
        decimal total_amount
        varchar status
        text shipping_address
        timestamp created_at
    }

    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint sku_id FK
        integer quantity
        decimal unit_price
    }
```

### 3.1 Cardinality

- One category can have zero or many child categories.
- One category can contain zero or many products.
- One product belongs to one canonical category in the Sprint 2 MVP.
- One product can have zero or many variants.
- One variant belongs to exactly one product.
- One variant can have zero or many SKU records.
- A product must have at least one sellable SKU before it can be treated as published.
- One product can have zero or many assets.
- One cart belongs to at most one customer.
- One cart contains zero or many cart items.
- One SKU can appear in many cart items over time.
- One order belongs to one customer.
- One order contains one or many order items.
- One SKU can be referenced by many order items.

---

# 4. Data Dictionary

## 4.1 CATEGORIES

| Field | Type | Rules |
|---|---|---|
| `id` | BIGINT | Primary key |
| `parent_id` | BIGINT | Nullable FK to `categories.id` |
| `name` | VARCHAR(150) | Required |
| `slug` | VARCHAR(180) | Required, unique |
| `is_active` | BOOLEAN | Default `true` |
| `created_at` | TIMESTAMP | Required |
| `updated_at` | TIMESTAMP | Required |

### Rules

- A category slug must be unique.
- `parent_id` may be null for a root category.
- A category cannot be its own parent.
- A category cannot become a descendant of itself.
- Category hierarchy cycles must be rejected.
- Deactivation does not delete historical references.

---

## 4.2 PRODUCTS

| Field | Type | Rules |
|---|---|---|
| `id` | BIGINT | Primary key |
| `category_id` | BIGINT | Required FK |
| `name` | VARCHAR(200) | Required |
| `slug` | VARCHAR(220) | Required, unique |
| `description` | TEXT | Required |
| `status` | VARCHAR(30) | `DRAFT`, `PUBLISHED`, `ARCHIVED` |
| `specifications` | JSONB | Optional in Sprint 2 foundation |
| `created_at` | TIMESTAMP | Required |
| `updated_at` | TIMESTAMP | Required |

### Product rules

- Product slug is unique.
- Product must reference an existing category.
- A product can exist as `DRAFT` without a SKU.
- A `PUBLISHED` product must have at least one active, sellable SKU.
- A product can be archived instead of physically deleted when historical records exist.

---

## 4.3 VARIANTS

| Field | Type | Rules |
|---|---|---|
| `id` | BIGINT | Primary key |
| `product_id` | BIGINT | Required FK |
| `option_values` | JSONB | Required for variant combinations |
| `created_at` | TIMESTAMP | Required |
| `updated_at` | TIMESTAMP | Required |

Example:

```json
{
  "size": "100ml"
}
```

A product with multiple variant dimensions may use:

```json
{
  "size": "100ml",
  "concentration": "EDP"
}
```

Only real combinations are stored.

---

## 4.4 SKUS

| Field | Type | Rules |
|---|---|---|
| `id` | BIGINT | Primary key |
| `variant_id` | BIGINT | Required FK |
| `sku_code` | VARCHAR(80) | Required, unique |
| `price` | DECIMAL(12,2) | Required, non-negative |
| `stock_quantity` | INTEGER | Required, minimum 0 |
| `is_active` | BOOLEAN | Default `true` |
| `created_at` | TIMESTAMP | Required |
| `updated_at` | TIMESTAMP | Required |

### SKU rules

- SKU code is globally unique.
- Price uses decimal money representation.
- Floating-point money is not used.
- Stock cannot become negative.
- An inactive SKU cannot be selected as a new sellable item.
- Two different SKUs may have the same price.
- A SKU can have its own price because price belongs to the SKU.

---

## 4.5 ASSETS

The Sprint 1 `PRODUCT_IMAGES` concept is generalized as `ASSETS`.

| Field | Type | Rules |
|---|---|---|
| `id` | BIGINT | Primary key |
| `product_id` | BIGINT | Nullable FK |
| `variant_id` | BIGINT | Nullable FK |
| `storage_key` | VARCHAR(255) | Cloudinary/public storage identifier |
| `asset_url` | TEXT | Storage URL |
| `role` | VARCHAR(50) | Example: `PRIMARY`, `GALLERY`, `PACKAGING` |
| `alt_text` | VARCHAR(255) | Optional |
| `sort_order` | INTEGER | Default 0 |
| `created_at` | TIMESTAMP | Required |
| `updated_at` | TIMESTAMP | Required |

**Sprint 2 boundary:** the asset data model is prepared, but full upload/update/delete media functionality belongs to Sprint 3.

---

## 4.6 SPECIFICATIONS

Sprint 2 uses validated PostgreSQL `JSONB` on `PRODUCTS` as the specification foundation.

Example:

```json
{
  "fragrance_family": "Woody",
  "concentration": "Eau de Parfum",
  "gender": "Unisex",
  "top_notes": ["Bergamot"],
  "middle_notes": ["Rose"],
  "base_notes": ["Oud", "Amber"]
}
```

### Validation rule

- The value must be a JSON object.
- Reserved keys must use approved names.
- Values must have expected types.
- Arrays such as scent notes must contain strings.
- Invalid structures are rejected by backend validation.
- PostgreSQL JSONB is used instead of an unvalidated text field.

Full dynamic specification management remains a Sprint 3 feature.

---

# 5. Foreign-Key Delete and Update Policies

| Relationship | Delete Policy | Update Policy | Reason |
|---|---|---|---|
| Category → child Category | `PROTECT` / application validation | `CASCADE` on PK update where supported | Prevent hierarchy corruption |
| Category → Product | `PROTECT` | `CASCADE` | Product must retain a valid category |
| Product → Variant | `CASCADE` only when no historical SKU/order dependency exists | `CASCADE` | Variants belong to product |
| Variant → SKU | `CASCADE` only when safe | `CASCADE` | SKU belongs to variant |
| Product → Asset | `CASCADE` | `CASCADE` | Assets belong to product |
| Cart → Cart Item | `CASCADE` | `CASCADE` | Cart items have no meaning outside cart |
| SKU → Cart Item | `PROTECT` for historical safety or deactivate SKU | `CASCADE` | Preserve product identity |
| User → Cart | `CASCADE` only according to account deletion policy | `CASCADE` | Cart ownership |
| User → Order | `PROTECT` | `CASCADE` | Preserve order history |
| Order → Order Item | `CASCADE` | `CASCADE` | Items belong to order |
| SKU → Order Item | `PROTECT` | `CASCADE` | Historical order records must remain auditable |

**Important:** Deactivation is preferred over destructive deletion for products/SKUs referenced by future cart or historical order records.

---

# 6. Business Rules and Edge Cases

## 6.1 Can a draft product have no SKU?

**Yes.**

A draft product may be created before any sellable SKU exists. This supports staged catalog administration.

Example:

```text
Product: Desire Rose
Status: DRAFT
SKUs: 0
```

The product cannot become `PUBLISHED` until it has at least one active sellable SKU.

---

## 6.2 Can a published product have no sellable SKU?

**No.**

The backend validation must reject publication when:

```text
active SKU count = 0
```

This prevents a customer-facing product from being published without a purchasable inventory identity.

---

## 6.3 Product category strategy

Sprint 1 used one `category_id` on `PRODUCTS`.

Sprint 2 keeps this as the **canonical category** for the MVP.

Reason:

- It preserves Sprint 1 compatibility.
- It keeps catalog filtering simple.
- It avoids introducing an unnecessary many-to-many table before it is required.
- Additional categorization can be added later if the business scope changes.

---

## 6.4 What happens when a parent category is deactivated?

Deactivating a parent category does not physically delete child categories or products.

The administration layer should:

1. Mark the selected category inactive.
2. Prevent new public use of the inactive category.
3. Keep existing database relationships intact.
4. Require an explicit administrator decision before publishing products under an inactive category.

The exact propagation policy for child categories should be implemented consistently. The recommended MVP rule is that child categories remain stored but cannot be used for newly published catalog content until their category path is active.

---

## 6.5 Out-of-stock SKU

An out-of-stock SKU remains a valid SKU:

```json
{
  "sku_code": "DES-NOIR-100",
  "stock_quantity": 0,
  "is_active": true
}
```

It is not deleted.

For future public catalog responses, the SKU can be represented as:

```json
{
  "available": false,
  "stock_quantity": 0
}
```

A new cart addition must reject an unavailable SKU.

---

## 6.6 Can two SKUs share a price?

**Yes.**

Price uniqueness is not required.

Example:

```text
DES-ROSE-50   -> Rs. 4500
DES-NOIR-50   -> Rs. 4500
```

The SKU code remains unique even when prices are equal.

---

## 6.7 What prevents negative stock?

Both application validation and database constraints should be used.

Application validation:

```text
stock_quantity >= 0
```

Database protection:

```sql
CHECK (stock_quantity >= 0)
```

API validation alone is not considered sufficient.

---

## 6.8 What prevents duplicate SKU codes?

The database defines:

```text
UNIQUE(sku_code)
```

The API should also catch the database validation error and return a clear client error instead of exposing a server traceback.

---

## 6.9 What happens to a product referenced by a future cart or order?

The product/SKU should normally be **deactivated**, not physically deleted.

This preserves:

- Cart integrity
- Order history
- Historical pricing
- Auditability

An archived product should not appear as a new sellable catalog item.

---

# 7. Administration API Contract

The following routes follow the Sprint 2 baseline while using Django REST Framework conventions.

## 7.1 Route Table

| Method | Route | Purpose | Access |
|---|---|---|---|
| POST | `/api/v1/admin/products` | Create draft product | Admin |
| PATCH | `/api/v1/admin/products/:id` | Update product content/status | Admin |
| GET | `/api/v1/admin/products` | List administrative products | Admin |
| POST | `/api/v1/admin/products/:id/skus` | Add SKU | Admin |
| PATCH | `/api/v1/admin/skus/:id` | Update price/stock/status | Admin |
| POST | `/api/v1/admin/categories` | Create category | Admin |
| GET | `/api/v1/admin/categories` | Return category tree | Admin |

### Optional supporting routes

The implementation may also expose:

```text
GET    /api/v1/admin/products/:id
DELETE /api/v1/admin/products/:id
PATCH  /api/v1/admin/categories/:id
POST   /api/v1/admin/products/:id/variants
PATCH  /api/v1/admin/variants/:id
```

These are supporting routes and do not replace the required baseline routes.

---

# 8. API Request and Response Examples

## 8.1 Create Category

### Request

```http
POST /api/v1/admin/categories
Authorization: Bearer <ADMIN_TOKEN>
Content-Type: application/json
```

```json
{
  "name": "Perfumes",
  "slug": "perfumes",
  "parent_id": null,
  "is_active": true
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "name": "Perfumes",
  "slug": "perfumes",
  "parent_id": null,
  "is_active": true
}
```

---

## 8.2 Create Child Category

```json
{
  "name": "Woody",
  "slug": "woody",
  "parent_id": 1,
  "is_active": true
}
```

This demonstrates the required two-level category tree.

---

## 8.3 Create Draft Product

### Request

```http
POST /api/v1/admin/products
Authorization: Bearer <ADMIN_TOKEN>
Content-Type: application/json
```

```json
{
  "name": "Desire Noir",
  "slug": "desire-noir",
  "description": "A deep woody fragrance from DESIRE Scents.",
  "category_id": 2,
  "status": "DRAFT"
}
```

### Response

```json
{
  "id": 1,
  "name": "Desire Noir",
  "slug": "desire-noir",
  "description": "A deep woody fragrance from DESIRE Scents.",
  "category_id": 2,
  "status": "DRAFT"
}
```

---

## 8.4 Add SKU

### Request

```http
POST /api/v1/admin/products/1/skus
Authorization: Bearer <ADMIN_TOKEN>
Content-Type: application/json
```

```json
{
  "variant": {
    "size": "100ml"
  },
  "sku_code": "DES-NOIR-100",
  "price": "6500.00",
  "stock_quantity": 20,
  "is_active": true
}
```

### Response

```json
{
  "id": 1,
  "variant_id": 1,
  "sku_code": "DES-NOIR-100",
  "price": "6500.00",
  "stock_quantity": 20,
  "is_active": true
}
```

---

## 8.5 Update SKU

```http
PATCH /api/v1/admin/skus/1
Authorization: Bearer <ADMIN_TOKEN>
Content-Type: application/json
```

```json
{
  "price": "6800.00",
  "stock_quantity": 15,
  "is_active": true
}
```

---

## 8.6 Duplicate SKU Error

Requesting an existing SKU code must not produce a server traceback.

Example:

```json
{
  "error": "validation_error",
  "message": "SKU code already exists.",
  "field": "sku_code"
}
```

Recommended HTTP status:

```text
400 Bad Request
```

or an equivalent conflict response such as:

```text
409 Conflict
```

provided the implementation uses it consistently.

---

## 8.7 Unauthorized Request

Without a valid administrator token:

```json
{
  "error": "authentication_required",
  "message": "Administrator authentication is required."
}
```

Recommended status:

```text
401 Unauthorized
```

For an authenticated customer attempting an admin operation:

```json
{
  "error": "permission_denied",
  "message": "Administrator permission is required."
}
```

Recommended status:

```text
403 Forbidden
```

---

# 9. Authentication and Authorization

Sprint 1 established JWT-based authentication and separate customer/administrator responsibilities.

Sprint 2 uses the administrator role to protect catalog write operations.

### Required behavior

```text
Unauthenticated user
        |
        v
   Admin endpoint
        |
        v
   401 Unauthorized
```

```text
Authenticated customer
        |
        v
   Admin endpoint
        |
        v
    403 Forbidden
```

```text
Authenticated administrator
        |
        v
   Admin endpoint
        |
        v
    Operation allowed
```

Authorization must be enforced by the backend. A frontend-only check is not sufficient.

---

# 10. Database Integrity

The database is responsible for enforcing critical invariants.

## Required constraints

### Unique constraints

```text
CATEGORIES.slug
PRODUCTS.slug
SKUS.sku_code
USERS.email
```

### Composite uniqueness

Where required for variant combinations:

```text
PRODUCT + normalized option combination
```

The implementation must ensure that the same valid combination is not accidentally represented by duplicate SKU/variant records.

### Check constraints

```sql
CHECK (price >= 0)
CHECK (stock_quantity >= 0)
```

### Foreign keys

All relationships use explicit foreign keys.

### Money

Use:

```text
DECIMAL(12,2)
```

or an equivalent integer minor-unit representation.

Do **not** use floating-point types for money.

---

# 11. Variant Combination Rules

The catalog must represent only valid combinations.

Example:

```text
Product: Desire Noir

Valid:
- 50ml + EDP
- 100ml + EDP

Not sold:
- 50ml + EDT
```

The unavailable combination must **not** be represented as:

```text
SKU:
DES-NOIR-50-EDT
stock = 0
```

unless the business actually sells that SKU and it is temporarily out of stock.

A missing product combination means that the combination does not exist.

---

# 12. Seed Data and Demonstration

The repository must contain reproducible seed/fixture data.

## 12.1 Required minimum

- At least 2 categories
- At least 2 levels in the category tree
- At least 3 products
- At least 1 product with multiple variants
- At least 4 valid SKUs
- At least 1 intentionally unavailable combination

## 12.2 Proposed Seed Categories

```text
Perfumes
├── Woody
└── Floral
```

## 12.3 Proposed Products

### Product 1

```text
Name: Desire Noir
Slug: desire-noir
Category: Woody
Status: PUBLISHED
```

Variants:

```text
50ml
100ml
```

SKUs:

```text
DES-NOIR-50
DES-NOIR-100
```

### Product 2

```text
Name: Desire Rose
Slug: desire-rose
Category: Floral
Status: PUBLISHED
```

SKU:

```text
DES-ROSE-50
```

### Product 3

```text
Name: Desire Oud
Slug: desire-oud
Category: Woody
Status: DRAFT
```

SKU:

```text
DES-OUD-100
```

## 12.4 Example Seed Table

| Product | Variant | SKU | Price | Stock | Active |
|---|---|---|---:|---:|---|
| Desire Noir | 50ml | DES-NOIR-50 | 4500.00 | 25 | Yes |
| Desire Noir | 100ml | DES-NOIR-100 | 6500.00 | 20 | Yes |
| Desire Rose | 50ml | DES-ROSE-50 | 4800.00 | 15 | Yes |
| Desire Oud | 100ml | DES-OUD-100 | 7200.00 | 0 | No |

The fourth record demonstrates an unavailable SKU.

An intentionally unavailable **combination** should be demonstrated by the absence of a SKU for that combination, rather than creating a fake zero-stock SKU.

---

# 13. Seed/Demo Procedure

The intended demonstration sequence is:

```text
1. Create administrator
2. Authenticate administrator
3. Create root category
4. Create child category
5. Create product
6. Create variant
7. Create SKU
8. Retrieve products
9. Retrieve category tree
10. Verify SKU data
11. Attempt duplicate SKU
12. Attempt negative stock
13. Attempt unauthorized administration request
14. Attempt category cycle
```

### Evidence

The final repository should include request/response evidence in this document or linked screenshots.

**Security rule:** redact JWT tokens, passwords, Cloudinary credentials, database passwords, and private URLs.

---

# 14. Migration Plan

Sprint 2 extends the Sprint 1 schema.

Recommended migration sequence:

```text
Migration 0001
  Existing Sprint 1 schema

Migration 0002
  Add category parent_id
  Add category active status

Migration 0003
  Add product slug
  Add product description/status
  Add product specifications JSONB

Migration 0004
  Create variants table

Migration 0005
  Create SKUs table
  Add SKU uniqueness
  Add price and stock constraints

Migration 0006
  Generalize product images into assets
  Preserve existing image relationships where applicable

Migration 0007
  Update cart items to reference SKU
  Update order items to reference SKU

Migration 0008
  Add indexes and final integrity constraints
```

The exact migration filenames may differ according to Django migration generation.

---

# 15. Testing Strategy

Automated tests are required for both successful and rejection paths.

## 15.1 Product Tests

Test:

- Product creation with required fields.
- Product slug uniqueness.
- Product category foreign key.
- Draft product without SKU.
- Published product without SKU rejection.
- Product status updates.

## 15.2 Category Tests

Test:

- Root category creation.
- Child category creation.
- Unique slug.
- Invalid parent.
- Category cannot be its own parent.
- Category cycle prevention.
- Deactivation behavior.

## 15.3 SKU Tests

Test:

- SKU creation.
- Unique SKU code.
- Duplicate SKU rejection.
- Decimal price validation.
- Negative price rejection.
- Zero stock accepted.
- Negative stock rejected.
- SKU activation/deactivation.

## 15.4 Variant Tests

Test:

- Variant belongs to a product.
- Valid option combination.
- Duplicate combination rejection.
- Missing combination is not automatically created.
- SKU references the correct variant.

## 15.5 Authorization Tests

Test:

- Unauthenticated request returns 401.
- Customer request to admin endpoint returns 403.
- Administrator request succeeds.

## 15.6 Suggested Django Test Command

```bash
python manage.py test
```

For a project using a dedicated test module:

```bash
python manage.py test catalog
```

### Test result record

The final submission should record the actual command result, for example:

```text
Command:
python manage.py test

Result:
[REPLACE WITH ACTUAL TEST RESULT FROM THE PROJECT]
```

Do not claim a passing test result until the command has actually been run.

---

# 16. Suggested Test Matrix

| Test | Expected |
|---|---|
| Create valid category | Pass |
| Duplicate category slug | Reject |
| Create child category | Pass |
| Category cycle | Reject |
| Create draft product | Pass |
| Duplicate product slug | Reject |
| Create variant | Pass |
| Create valid SKU | Pass |
| Duplicate SKU code | Reject |
| Negative stock | Reject |
| Negative price | Reject |
| Publish product with active SKU | Pass |
| Publish product without active SKU | Reject |
| Unauthenticated admin request | 401 |
| Customer admin request | 403 |
| Administrator admin request | Pass |

---

# 17. 15-Day Work Plan

| Days | Focus | Expected Checkpoint |
|---|---|---|
| 1–3 | Repository setup and migrations | Core catalog tables migrate successfully |
| 4–6 | Categories and products | Category tree and product CRUD work |
| 7–9 | Variants and SKUs | SKU uniqueness, price, stock and combinations enforced |
| 10–12 | Administration and seed data | Protected admin routes and reproducible data |
| 13–14 | Tests and documentation | Model, validation, authorization tests and ERD complete |
| 15 | Sprint review | Demo, peer review, backlog refinement and Sprint 3 hand-off |

---

# 18. Repository Structure

Recommended structure:

```text
desire_scents/
│
├── frontend/
│   └── ...
│
├── backend/
│   ├── manage.py
│   ├── config/
│   ├── accounts/
│   ├── catalog/
│   └── ...
│
├── docs/
│   ├── SPRINT_1.md
│   └── SPRINT_2.md
│
├── assets/
│   └── ...
│
├── README.md
└── .gitignore
```

Secrets must not be committed.

Example environment variables:

```text
DJANGO_SECRET_KEY=
DATABASE_URL=
JWT_SIGNING_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
REDIS_URL=
```

The actual values belong in a local `.env` file or deployment secret manager, not in Git.

---

# 19. README Setup Section

The repository README should contain a short Sprint 2 setup section similar to:

```text
## Sprint 2 Local Setup

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install backend dependencies.
4. Configure the local environment variables.
5. Create the PostgreSQL database.
6. Run Django migrations.
7. Load the catalog seed data.
8. Create/login as an administrator.
9. Run the backend server.
10. Run the automated tests.

Example commands:

python -m venv .venv

# Windows
.venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate

python manage.py loaddata catalog_seed.json

python manage.py test

python manage.py runserver
```

The exact seed command may be replaced with the project's implemented Django management command.

---

# 20. Sprint 3 Hand-off

Sprint 3 must consume the catalog foundation created in Sprint 2.

Sprint 3 should **not create a second product or pricing model**.

The following Sprint 2 identities become the foundation:

```text
Category ID
Product ID
Variant ID
SKU ID
SKU code
SKU price
SKU stock
```

### Sprint 3 Backlog

The Sprint 2 PDF identifies the next catalog capabilities as:

1. Dynamic specifications.
2. Asset upload and management.
3. Public catalog reads.
4. Publication rules.
5. Catalog-to-cart readiness.

The future storefront should retrieve the same products and SKUs rather than duplicating catalog data.

---

# 21. Known Limitations

The following limitations are intentional Sprint 2 boundaries:

- Public catalog search is not implemented in Sprint 2.
- Full asset upload/update/delete is not implemented in Sprint 2.
- Dynamic specification administration is not the main Sprint 2 feature.
- Payment is not implemented.
- Order placement is not implemented.
- Shipping integration is not implemented.
- Shopper checkout is not implemented.
- Advanced recommendations are not implemented.
- Multi-vendor functionality is not supported.
- Production Cloudinary configuration is deployment-specific.
- Actual test results must be generated from the team's current codebase.

---

# 22. Sprint 1 → Sprint 2 Traceability

| Sprint 1 Requirement/Decision | Sprint 2 Implementation Direction |
|---|---|
| Single-brand perfume catalog | Product/category model remains single-brand |
| Categories | Extended with parent category and active status |
| Products | Extended with slug, description and status |
| Product price | Moved to sellable SKU level |
| Product stock | Moved to sellable SKU level |
| Product images | Generalized into future-ready assets |
| Cart Items | Planned to select SKU |
| Order Items | Planned to record sold SKU |
| Historical order price | Preserved through `unit_price` |
| PostgreSQL | Remains the source of truth |
| Django REST Framework | Remains the API framework |
| JWT | Protects administration |
| Cloudinary | Remains planned binary media storage |
| MVP-first scope | Sprint 2 focuses only on catalog foundation |

---

# 23. Sprint 2 Acceptance Checklist

Before submission, verify:

- [ ] `docs/SPRINT_2.md` committed.
- [ ] Sprint 1 relationship is documented.
- [ ] Category tree is supported.
- [ ] Category slugs are unique.
- [ ] Category cycle prevention is implemented.
- [ ] Product name, slug, description, status and category are supported.
- [ ] Product slugs are unique.
- [ ] Variants are represented.
- [ ] SKUs are represented.
- [ ] SKU codes are unique.
- [ ] SKU price uses decimal or integer minor units.
- [ ] Stock cannot become negative.
- [ ] Valid combinations only are represented.
- [ ] Administrative routes are protected.
- [ ] Duplicate slug errors are handled.
- [ ] Duplicate SKU errors are handled.
- [ ] At least 2 categories exist in seed data.
- [ ] At least 3 products exist in seed data.
- [ ] At least 4 SKUs exist in seed data.
- [ ] At least one product has multiple variants.
- [ ] An unavailable combination is demonstrated by its absence.
- [ ] Model tests exist.
- [ ] Validation tests exist.
- [ ] Authorization tests exist.
- [ ] Test command is documented.
- [ ] Actual test result is recorded.
- [ ] No secrets are committed.
- [ ] Sprint 3 hand-off is documented.

---

# 24. Final Sprint Review Evidence

The final submission should provide evidence for:

### A. Database

```text
Migration completed successfully
```

### B. Category

```text
Parent category
    └── Child category
```

### C. Product

```text
Product
 └── Variant
      └── SKU
```

### D. Administration API

```text
Administrator
    |
    +--> Create Category
    +--> Create Product
    +--> Create Variant
    +--> Create SKU
    +--> Update SKU
    +--> Retrieve Catalog Records
```

### E. Validation

```text
Duplicate slug      -> rejected
Duplicate SKU       -> rejected
Negative stock      -> rejected
Category cycle      -> rejected
Unauthorized admin  -> rejected
```

### F. Seed Data

```text
2+ categories
3+ products
4+ SKUs
1+ multi-variant product
1 unavailable combination
```

### G. Testing

Record the actual output of:

```bash
python manage.py test
```

Example format:

```text
Tests run:
[ACTUAL NUMBER]

Failures:
[ACTUAL NUMBER]

Errors:
[ACTUAL NUMBER]

Status:
[PASS/FAIL — RECORD ONLY AFTER RUNNING THE COMMAND]
```

---

# 25. Conclusion

Sprint 2 establishes the reliable catalog foundation required by DESIRE Scents.

The design preserves the original Sprint 1 architecture while introducing the missing distinction between a customer-facing **Product**, its **Variants**, and its sellable **SKUs**. Price and inventory are therefore maintained at the SKU level, while product identity and descriptive content remain at the Product level.

The database enforces important integrity rules such as unique slugs, unique SKU codes, valid foreign-key relationships, decimal monetary values, and non-negative stock. Administrator operations are protected through backend authentication and authorization.

The resulting foundation allows Sprint 3 to build public catalog reads, dynamic specifications, asset management, publication behavior, and catalog-to-cart integration without duplicating product or pricing logic.

**Sprint 2 deliverable:** a coherent catalog database foundation, protected administration API, reproducible seed data, automated validation/authorization tests, and documentation that can be reviewed and extended by the next sprint.
