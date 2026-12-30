---
# 🗺️ Technical Implementation Plan: Enhancements Rollout

## 1. Executive Summary & Strategy
This plan delivers **Enhanced Product Discovery** for the JSP/Servlet shopping-cart app: **search**, **filtering (category + price range)**, **sorting**, **pagination**, and **deep-linkable URL state**.

Strategy:
- Introduce a single **ProductListingQuery** model (JSP → Servlet → DAO) that centralizes all parameter parsing/validation and SQL construction.
- Keep backward compatibility: when no query params exist, behavior remains “list all”.
- Enforce **whitelisted sort keys** to avoid SQL injection through `ORDER BY`.
- Make the **URL query string the source of truth** for state (bookmark/share/refresh persistence).

Scope (Jira):
- COSPACE-377 (workstream)
- COSPACE-378 Search
- COSPACE-379 Filter (category + price)
- COSPACE-380 Sort
- COSPACE-381 Pagination
- COSPACE-382 Deep linking

## 2. Phased Rollout & Sprint Sequencing

### Phase 1 / Sprint 1 (Foundation & Data Layer)
**Jira:** COSPACE-377, COSPACE-378, COSPACE-379, COSPACE-380, COSPACE-381, COSPACE-382

**Goal:** Add reusable query model + DAO support for search/filter/sort/pagination.

1) **Create query & result models**
- Add `ProductListingQuery`:
  - `String q`
  - `String category`
  - `BigDecimal minPrice, maxPrice`
  - `SortKey sort` (enum/whitelist)
  - `int page`, `int pageSize` (clamped)
  - `int offset()` computed.
- Add `PageResult<Product>` with:
  - `List<Product> items`
  - `int page, pageSize, totalCount, totalPages`.

2) **Sort whitelist (critical security guard)**
- Map `sort` param to fixed SQL fragments only:
  - `price_asc` → `ORDER BY price ASC`
  - `price_desc` → `ORDER BY price DESC`
  - `name_asc` → `ORDER BY name ASC`
  - `newest` → `ORDER BY id DESC` (or `created_at DESC` if present)
- Never interpolate user-provided sort directly into SQL.

3) **DAO updates (PreparedStatement)**
- Extend/add methods:
  - `List<Product> findProducts(ProductListingQuery q)`
  - `int countProducts(ProductListingQuery q)`
- SQL pattern:
  - Base: `SELECT ... FROM products WHERE 1=1`
  - Optional clauses:
    - keyword: `AND (name LIKE ? OR description LIKE ?)` with `%q%`
    - category: `AND category = ?`
    - minPrice: `AND price >= ?`
    - maxPrice: `AND price <= ?`
  - Apply whitelisted ORDER BY.
  - Apply pagination: `LIMIT ? OFFSET ?`.

4) **Servlet/controller parameter parsing & validation**
- Read and validate params: `q`, `category`, `minPrice`, `maxPrice`, `sort`, `page`.
- Validation rules:
  - `page >= 1` default 1
  - `pageSize` default 12 (optionally not user-exposed); clamp 1..100
  - if `minPrice > maxPrice` then swap or reset + add non-blocking message
  - invalid sort → default `newest`
- Populate request attributes for JSP:
  - `pageResult` and selected filter values (to prefill UI)

Deliverable: backend supports full query semantics even before UI changes.

---

### Phase 2 / Sprint 2 (Core UI/UX Wiring)
**Jira:** COSPACE-378, COSPACE-379, COSPACE-380, COSPACE-381, COSPACE-382

**Goal:** Implement UI controls on product listing pages and preserve state in URL.

1) **Search + Filter + Sort form (GET)**
- Update the product listing JSP(s) (typically `index.jsp` and/or `userHome.jsp`) to include a **GET** form:
  - search input: `name="q"`
  - category dropdown: `name="category"`
  - price range inputs: `name="minPrice"`, `name="maxPrice"`
  - sort dropdown: `name="sort"`
  - apply + clear buttons
- Prefill fields from request attributes/params.

2) **Pagination controls**
- Render Previous/Next + page numbers.
- Ensure all pagination links include current query params (except `page`).
- Display helper text: “Page X of Y” and/or “Showing N results”.

3) **Empty results state**
- If `totalCount == 0`, show: “No products found” + a “Clear filters” CTA.

Deliverable: end-to-end UX for search/filter/sort/paginate with state persistence.

---

### Phase 3 / Sprint 3 (Testing, Perf, Release Guards)
**Jira:** COSPACE-377..382

**Goal:** Add regression protection and document performance considerations.

1) **Testing**
- DAO tests (if test framework exists) to validate:
  - keyword only
  - filter combinations
  - sort variants (whitelist)
  - pagination boundaries (page 1, last page, invalid page)
- Manual test checklist (if automated tests are limited):
  - deep-link restore of all controls
  - pagination retains filters
  - special characters in search

2) **Performance & DB considerations**
- Document recommended indexes: `category`, `price`, `name`.
- If LIKE search becomes slow, consider full-text indexing as a follow-up.

3) **Rollout/rollback**
- Defaults preserve existing behavior.
- Optional config toggle/feature flag can disable pagination/filtering quickly if needed.

## 3. Technical Dependencies & Risk Management
Dependencies:
- DB schema: `products` table must include `name`, `description`, `category`, `price`, and a stable sort field (`id` or `created_at`).

Risks & mitigations:
- **SQL injection via ORDER BY** → mitigate with strict sort whitelist.
- **LIKE performance on large tables** → mitigate via pagination + indexing; consider full-text search later.
- **Inconsistent behavior across multiple listing JSPs** → mitigate by reusing same servlet + request attributes and shared JSP fragments where possible.
