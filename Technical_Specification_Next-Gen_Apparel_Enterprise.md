# Technical Specification Document

## Next-Gen Apparel Enterprise
Platform E-Commerce Fashion ultra-kompleks dengan fokus ke performa sub-second latency, interaktivitas tinggi, dan pengalaman anti-mainstream.

---

## 1. ARSITEKTUR UI/UX & DESAIN DINAMIS (ANTI-MONOTON)

### 1.1 Visual Identity & Layout

- Identity: "Premium Editorial Luxury" bertemu "Neo-Brutalism Grid".
- Palet warna:
  - Primary: ivory, pearl white, matte black.
  - Accent: gold metalik, neon magenta, electric cyan.
  - Typografi: serif editorial untuk judul + sans-serif neo-industrial untuk body.

#### Layout Katalog: Bento Grid System Dinamis

- Struktur grid asimetris berbasis Bento Grid.
- Setiap baris dapat berisi blok muatan 1x1, 2x1, 1x2, 2x2.
- Produk unggulan / promosi mengisi blok 2x2 atau 2x1 secara dinamis.
- Logika alokasi blok ditangani di client-side render engine:
  - Metadata produk: `priority`, `discountScore`, `trendScore`, `stockVelocity`.
  - Algoritma menentukan heuristik ukuran blok berdasarkan skor, brand, dan rotasi konten.
- Template grid:
  - Desktop: 12 kolom dengan area moduler.
  - Tablet: 8 kolom.
  - Mobile: 4 kolom, fallback vertikal untuk menjaga readability.
- Komponen Card:
  - occupancy-aware card placement.
  - shadow layering dan border stroke yang irregular.
  - overlay label: `NEW`, `HOT`, `SALE`, `EXCLUSIVE`.

### 1.2 Immersive Micro-Interactions

#### Hover Effect
- Kartu produk merespons hover dengan:
  - autoplay video lookbook singkat 3 detik (looping preview), atau
  - model 3D 360° via GLTF viewer embedded.
- Implementasi:
  - preload video / 3D asset saat card masuk viewport.
  - gunakan Intersection Observer + `requestIdleCallback`.
  - CSS transform halus untuk zoom slight + color shift.
- Fallback:
  - mobile hover diganti dengan tap preview overlay.

#### Page Transitions
- Semua navigasi produk menggunakan transaksi halaman tanpa reload.
- Shared-element transition:
  - gambar produk meng-expand dari posisi card ke full-background.
  - animasi transformasi menggunakan Web Animations API.
- Router:
  - Next.js App Router dengan `useTransition` dan `layout-shift` kontrol.
  - state transition semantik di `routeChangeStart` / `routeChangeComplete`.

### 1.3 Immersive Mode

- Toggle dua mode:
  1. Clean Studio Mode
     - minimalis, white space luas, background putih.
     - aksen gold / abu-abu tipis.
     - fokus produk editorial.
  2. Runway Dark Mode
     - background hitam / deep purple gradient.
     - high-contrast neon outlines.
     - glow effect, noise texture, motion blur halus.
- Implementasi:
  - CSS Variables global.
  - Theme switch disimpan di localStorage + backend user preferences.
  - Mode berubah secara instan tanpa re-render berat.

### 1.4 Gamified Elements

- Daily Mystery Box di homepage.
- UI:
  - card animasi scratch-card berbasis Canvas API.
  - saat swipe / click, masker karet digosok dan rahasia voucher muncul.
- Integrasi:
  - voucher unik digenerate di backend sebagai coupon code.
  - claim disimpan di profil user.
- Teknis rendering:
  - `CanvasRenderingContext2D` + pointer events.
  - state retained saat navigasi partial.

---

## 2. ARSITEKTUR FITUR SISI PENGGUNA (CUSTOMER ADVANCED FEATURES)

### 2.1 Sistem Autentikasi Multi-Faktor (MFA)

- Pilihan login:
  - Passwordless Magic Link.
  - Google OAuth + Google Passkey (WebAuthn) untuk biometric.
  - OTP WhatsApp via Twilio / Fonoa.
- Alur autentikasi:
  - frontend menyajikan opsi login.
  - backend auth service menggunakan JWT akses singkat + refresh token.
  - Passkey disimpan sebagai `credentialId` di database.
- Security:
  - CSP, HSTS, secure cookie, SameSite.
  - brute-force protection dan rate limiting per IP/phone/email.

### 2.2 Advanced Smart Search & Filter

#### Pencarian AI Semantik
- Search engine menggunakan:
  - vector embeddings model (OpenAI, Hugging Face, atau Mistral) untuk matching konteks fashion.
  - datastore vector seperti Milvus / Pinecone / Redis Vector Index.
- Contoh:
  - query `baju santai buat liburan ke Bali` -> embeddings -> similarity terhadap produk `Resort Shirt`, `Linen Shorts`, `Breathable Sundress`.
- Arsitektur:
  - query frontend -> Search API -> embedding service -> vector search -> results + semantic score.
- Fallback keyword search untuk produk lama.

#### Filter Dinamis
- Filter adaptif berdasarkan kategori.
- Backend memberikan metadata filter pada setiap kategori.
- Contoh:
  - `Celana`: `Fit Type`, `Waist Size`, `Length`, `Material`, `Style`.
  - `Jaket`: `Weatherproofing`, `Insulation`, `Material`, `Hood Type`.
- UI:
  - filter chips, slider range, color swatch, multi-select.
  - refresh hasil secara incremental tanpa reload full page.

### 2.3 Virtual AI Fitting Room & Size Calculator

#### Input Biometrik & ML Size Recommendation
- Data yang dikumpulkan:
  - Tinggi Badan, Berat Badan, Bentuk Perut, Bentuk Dada, Lingkar Bahu, Lingkar Pinggang.
- Machine Learning:
  - model rekomendasi ukuran berbasis classification/regression.
  - dataset internal dikalibrasi dengan historical fit feedback.
- Output:
  - rekomendasi ukuran (S, M, L, XL) + persentase kecocokan.
  - per-item fit note (`Relaxed fit`, `True to size`, `Oversized`).

#### Upload Foto Diri & Virtual Try-On
- Fitur upload foto dan overlay semi-realistis.
- Pipeline:
  - upload image -> preprocess -> pose estimation -> overlay cloth pattern.
  - rendering awal di browser dengan WebGL / Canvas.
  - backend inference optional untuk kualitas lebih tinggi.
- Privacy:
  - foto terenkripsi saat transit, dihapus otomatis setelah sesi 24 jam.

### 2.4 Interactive Shopping Cart & Checkout

#### Cart Side-Drawer dengan Dynamic Cross-Selling
- Cart ditampilkan sebagai side-drawer interaktif.
- Rekomendasi cross-sell:
  - Engine memetakan item cart ke kategori aksesori.
  - Aturan: `Styling match`, `Complementary color`, `Trend affinity`.
  - ditampilkan real-time saat cart berubah.
- Side-drawer state:
  - persistent localStorage + sync backend.
  - update kuantitas dan variant tanpa refresh.

#### Multi-step Checkout State-Retained
- Checkout step:
  1. Review item
  2. Alamat & pengiriman
  3. Pembayaran
  4. Konfirmasi
- State retention:
  - data disimpan di session storage + server-side draft checkout data.
  - jika session terputus, user bisa melanjutkan dari draft.
- Ongkir real-time:
  - integrasi multi-kurir (JNE, J&T, Sicepat, GoSend).
  - kalkulasi berdasarkan koordinat Geolocation / Google Maps API.
  - realtime estimate dan opsi kurir per lokasi.

### 2.5 Payment Gateway & Split-Payment Matrix

- Gateway integrasi:
  - Midtrans, Xendit.
  - QRIS Dynamic, Virtual Account, E-Wallet, Retail Outlets, Credit Card with 3D Secure.
  - paylater: Kredivo, GoPayLater.
- Split Bill:
  - fitur mengizinkan satu invoice dibagi ke beberapa penerima atau partisipan.
  - checkout matrix menyimpan `split_payment_groups`.
  - backend membuat partial payment intents / split settlement.
- Security:
  - PCI DSS compliance pada kartu kredit.
  - tokenisasi data kartu, never store raw card info.

### 2.6 Hyper-Detailed Order History & Community Hub

#### Real-Time Tracking dan Visual Timeline
- Order status timeline dengan visual peta.
- Data tracking dari kurir ditampilkan pada map.
- Integrasi API kurir dan WebSocket streaming update status.

#### Return / Refund Automation
- Dashboard history menyediakan tombol `Request Return`.
- Upload bukti foto/video cacat produk.
- Workflow:
  - user submits proof -> QA admin review -> approval -> debit / refund.
- Otomatisasi kebijakan return: rule engine update status dan refund window.

#### Community Review dengan Body Info
- User dapat memberikan rating + review dan ukuran referensi.
- Data disimpan sebagai structured review:
  - `body_profile`: tinggi, berat, ukuran pakaian yang biasa dipakai.
- Review tampil sebagai social proof dengan filter `similar body type`.

---

## 3. ARSITEKTUR ADMIN, INVENTORY CONTROL, & MANAGEMENT DASHBOARD

### 3.1 Real-Time Analytics Command Center

- Dashboard enterprise berisi:
  - Live-counter transaksi, active sessions, pendapatan per menit.
  - Chart finansial: Gross Merchandise Value (GMV), Net Profit, Average Order Value (AOV).
  - Heatmap clicks & bounce rate tracking.
- Data pipeline:
  - event tracking via client-side telemetry.
  - ingest ke analytics service untuk realtime dashboard.
- Visualisasi:
  - charts update in near-real-time.
  - KPI panels dengan threshold alert.

### 3.2 Complex Inventory & Matrix Variant System

#### Matrix SKU Management
- Model produk dengan varian multi-dimensi.
- Contoh struktur:
  - Product: `Jaket Safari`.
  - Variants:
    - Colour: Hitam, Hijau.
    - Size: S, M, L, XL.
    - Material: Leather, Denim.
- SKU matrix:
  - setiap kombinasi `Color x Size x Material` punya SKU unik.
  - atribut SKU: `sku_code`, `stock`, `weight`, `dimensions`, `price`, `cost`, `warehouse_location`.
- UI admin:
  - matrix editor interaktif.
  - bulk update stok / harga.

#### Automated Stock Alert
- Threshold alert:
  - trigger ketika stok SKU di bawah safety stock.
  - kirim notifikasi ke Telegram / Slack admin.
- Implementasi:
  - event-driven stock watcher.
  - rules engine memonitor SKU low-stock.

### 3.3 Flash Sale & Campaign Engine

- Fitur schedule flash sale besar.
- Engine menyediakan:
  - scheduled start/end times.
  - limit pembelian per user.
  - harga coret / diskon dinamis.
- Performa tinggi:
  - use in-memory promotion cache.
  - write-through cache invalidation.
  - database optimized untuk read-heavy flash sale bursts.
  - support 10.000 requests per second dengan:
    - Redis caching, circuit breaker, rate limiting, dan pre-warming.
- Campaign preview dan A/B test.

### 3.4 Mass Order Fulfillment & Logistics

- Bulk AWB Printing:
  - generate PDF/CSV untuk banyak order sekaligus.
  - support printer thermal / label.
- Scan to Ship:
  - integrasi barcode scanner warehouse.
  - workflow `pick -> scan -> pack -> ship`.
  - status update otomatis ke sistem.
- Admin dapat memonitor fulfillment throughput.

---

## 4. SPESIFIKASI TEKNIS, ARSITEKTUR DATABASE, & KEAMANAN SYSTEM

### 4.1 Tech Stack

- Frontend:
  - Next.js 14 dengan App Router.
  - React 18, Tailwind CSS / Stitches, Framer Motion.
  - WebGL/three.js untuk 3D preview, Canvas API untuk gamified scratch.
- Backend:
  - Node.js / NestJS untuk core commerce services.
  - GoLang microservices untuk beban transaksi berat, stock allocation, fulfillment engine.
- Database:
  - PostgreSQL sebagai database relational utama.
  - Redis untuk caching, session store, distributed locking.
  - Vector store (Redis Vector / Milvus) untuk semantic search.
- Infrastructure:
  - Docker containers pada Kubernetes (EKS/GKE/AKS).
  - Ingress, autoscaling, observability.
- Messaging & Events:
  - RabbitMQ / Apache Kafka sebagai message broker.
- CDN & Edge:
  - Cloudflare untuk edge caching, CDN, WAF.

### 4.2 Database Schema (Relasional)

#### Tabel utama dan relasi

1. `users`
   - id: uuid PK
   - email: varchar
   - phone: varchar
   - password_hash: varchar nullable
   - is_active: boolean
   - role: enum(`customer`,`admin`,`merchant`)
   - auth_preferences: jsonb
   - created_at, updated_at

2. `products`
   - id: uuid PK
   - name: varchar
   - slug: varchar
   - description: text
   - category_id: uuid FK
   - brand_id: uuid FK
   - default_price: numeric
   - status: enum(`draft`,`active`,`archived`)
   - metadata: jsonb
   - created_at, updated_at

3. `product_variants`
   - id: uuid PK
   - product_id: uuid FK -> products.id
   - sku: varchar unique
   - color: varchar
   - size: varchar
   - material: varchar
   - stock: integer
   - price: numeric
   - weight_grams: integer
   - dimensions: jsonb
   - low_stock_threshold: integer
   - metadata: jsonb
   - created_at, updated_at

4. `carts`
   - id: uuid PK
   - user_id: uuid FK -> users.id
   - status: enum(`active`,`abandoned`,`ordered`)
   - meta: jsonb
   - updated_at

5. `cart_items`
   - id: uuid PK
   - cart_id: uuid FK -> carts.id
   - product_variant_id: uuid FK -> product_variants.id
   - quantity: integer
   - added_at

6. `orders`
   - id: uuid PK
   - user_id: uuid FK -> users.id
   - cart_id: uuid FK -> carts.id nullable
   - status: enum(`pending`,`paid`,`processing`,`shipped`,`delivered`,`returned`,`cancelled`)
   - total_amount: numeric
   - shipping_fee: numeric
   - discount_amount: numeric
   - address_id: uuid FK
   - payment_method: varchar
   - split_payment_group: uuid nullable
   - created_at, updated_at

7. `order_items`
   - id: uuid PK
   - order_id: uuid FK -> orders.id
   - product_variant_id: uuid FK -> product_variants.id
   - quantity: integer
   - unit_price: numeric
   - discount: numeric
   - total_price: numeric

8. `payments`
   - id: uuid PK
   - order_id: uuid FK -> orders.id
   - gateway: enum(`midtrans`,`xendit`,`kredivo`,`gopaylater`,`qris`,`va`,`credit_card`)
   - amount: numeric
   - status: enum(`pending`,`paid`,`failed`,`refunded`)
   - payment_payload: jsonb
   - external_payment_id: varchar
   - created_at, updated_at

9. `shipments`
   - id: uuid PK
   - order_id: uuid FK -> orders.id
   - courier: varchar
   - tracking_number: varchar
   - status: enum(`label_created`,`picked_up`,`in_transit`,`delivered`,`exception`)
   - route_history: jsonb
   - estimate_delivery_at: timestamptz
   - created_at, updated_at

10. `reviews`
    - id: uuid PK
    - product_id: uuid FK -> products.id
    - user_id: uuid FK -> users.id
    - rating: smallint
    - title: varchar
    - body: text
    - body_profile: jsonb
    - approved: boolean
    - created_at, updated_at

11. `coupons`
    - id: uuid PK
    - code: varchar unique
    - type: enum(`fixed`,`percentage`,`free_shipping`)
    - value: numeric
    - applies_to: jsonb
    - usage_limit: integer
    - used_count: integer
    - valid_from: timestamptz
    - valid_until: timestamptz
    - metadata: jsonb

#### Schema tambahan untuk fitur khusus

- `auth_passkeys`
  - id: uuid PK
  - user_id: uuid FK -> users.id
  - credential_id: varchar
  - public_key: text
  - transports: jsonb
  - created_at

- `checkout_drafts`
  - id: uuid PK
  - user_id: uuid FK -> users.id
  - cart_snapshot: jsonb
  - shipping_snapshot: jsonb
  - payment_snapshot: jsonb
  - expires_at: timestamptz
  - updated_at

- `inventory_alerts`
  - id: uuid PK
  - product_variant_id: uuid FK
  - threshold: integer
  - triggered_at: timestamptz
  - resolved_at: timestamptz nullable

### 4.3 Race Condition Handling

#### Pessimistic Locking & Distributed Lock
- Saat checkout, gunakan transaksi SQL untuk lock record stock:
  - `SELECT stock FROM product_variants WHERE id = $1 FOR UPDATE`.
  - validasi `stock >= quantity`.
  - kurangi stock, commit.
- Untuk microservices/distributed environment:
  - gunakan Redis Distributed Lock (`SET resource_lock value NX PX 10000`).
  - lock per `product_variant_id` atau `order_checkout:<cart_id>`.
  - fallback timeout dan deadlock detection.
- Pattern:
  1. acquire lock.
  2. read stock, cek kuantitas.
  3. update stock + write order.
  4. release lock.
- Gunakan `SERIALIZABLE` atau `REPEATABLE READ` untuk transaksi kritis bila perlu.

### 4.4 Webhook & Event-Driven Architecture

#### Webhook dari Payment Gateway
- Payment gateway mengirim event async ke endpoint webhook.
- Webhook service mencatat payload ke `payment_webhooks` queue.
- Consumer service memproses event:
  - verifikasi signature.
  - publish event internal ke message broker.
  - update `payments.status`, `orders.status`.

#### Arsitektur Message Broker
- Gunakan RabbitMQ atau Apache Kafka.
- Event types:
  - `payment.completed`
  - `payment.failed`
  - `order.created`
  - `order.shipped`
  - `inventory.low_stock`
- Alur:
  - Payment webhook -> `payment-events` queue.
  - Order service subscribe -> update order.
  - Inventory service subscribe -> adjust stock.
  - Notification service subscribe -> kirim email/SMS.
- Keandalan:
  - persistence queue, ack/nack, dead-letter queue.
  - retry policy untuk transient failure.
- Database consistency:
  - gunakan event sourcing atau transactional outbox pattern.
  - write event metadata ke tabel outbox dalam satu transaction.

### 4.5 SEO & Performance Optimization

#### Incremental Static Regeneration (ISR)
- Next.js App Router menggunakan `generateStaticParams` dan ISR untuk halaman katalog / product detail.
- Halaman berstatus sering berubah menggunakan `revalidate` interval singkat.
- Produk editorial dan landing pages di prerender.

#### Image Optimization
- Gunakan Next Image dengan format WebP / AVIF.
- Gunakan Cloudflare Image Resizing di edge untuk delivery responsif.
- Optimalkan lazy-load dan `priority` untuk hero assets.

#### Edge Caching
- Cloudflare sebagai CDN dan edge cache.
- Cache policy:
  - static static assets 1 year.
  - product pages 60s / 120s with stale-while-revalidate.
  - API responses cache dengan surrogate keys dan purge otomatis.
- Edge rules untuk AB test / personalization responsif.

#### Core Web Vitals Target
- Performance 95+.
- Fokus:
  - minimize JS bundle size.
  - server-side rendering untuk initial load.
  - preconnect/prefetch resource prioritas.
  - LCP: hero image dan content loaded under 1s.
  - FID: interactivity via `useDeferredValue`, event batching.
  - CLS: fixed dimensions for media, stable layout.

---

## ARSITEKTUR SISTEM & BLUEPRINT TEKNIS

### A. Layered Architecture Overview

1. Presentation Layer
   - Next.js App Router.
   - UI components: Catalog Grid, Product Card, Cart Drawer, Checkout Wizard.
   - Theme/toggle system, micro-interactions, immersive mode.

2. API Layer
   - API routes / edge functions untuk search, auth, cart, order.
   - API gateway dapat diimplementasikan di ingress atau Cloudflare Workers.

3. Application Services
   - Auth Service
   - Product Catalog Service
   - Search Service
   - Cart / Checkout Service
   - Payment Service
   - Inventory Service
   - Fulfillment Service
   - Analytics Service
   - Notification Service

4. Data Layer
   - PostgreSQL sebagai source of truth.
   - Redis cache + distributed locks.
   - Vector index store.
   - object storage untuk media / uploads.

5. Integration Layer
   - Payment gateways / courier APIs / WhatsApp OTP / social login.

### B. Deployment & Ops Blueprint

- Containerization:
  - setiap service Dockerized.
  - Dev/prod parity.
- Orchestration:
  - Kubernetes dengan HPA, VPA, node pools.
- Observability:
  - metrics: Prometheus, Grafana.
  - logging: ELK atau Loki.
  - tracing: OpenTelemetry.
- Security:
  - WAF di Cloudflare.
  - network policies, service accounts, secret management.
- CI/CD:
  - build pipeline lint/test.
  - deployment pipeline `canary` / `blue-green`.

### C. Data Flow Contoh Skenario Checkout

1. User menekan checkout di cart drawer.
2. Frontend kirim request ke Checkout Service.
3. Checkout Service menulis draft di `checkout_drafts` jika belum selesai.
4. Saat user konfirmasi, service acquire Redis lock.
5. Service lock SKU + deduce stock dalam PostgreSQL transaction.
6. Buat order, order_items, payment record.
7. Publish `order.created` event.
8. Payment gateway redirect / webhook.
9. Webhook service terima event -> publish `payment.completed`.
10. Order Service update status -> publish `order.paid`.
11. Fulfillment Service subscribe dan mulai pick/pack/ship.

### D. User Experience Enhancement

- UX non-linear browsing:
  - modul storytelling, editorial drops, curator picks.
  - immersive mode switching.
  - dynamic card sizes dan cinematic transitions.
- Engagement:
  - daily mystery box, interactive review, community data.
  - approvals dan gamified campaign.
- Conversion optimization:
  - intelligent cross-sell, fast checkout, local payment.

---

## RINGKASAN

Dokumen ini merinci blueprint UI/UX yang anti-monoton, fitur customer canggih, dashboard enterprise, dan arsitektur teknis kuat untuk platform fashion e-commerce generasi baru.

- Frontend: Next.js 14 + React + immersive animations.
- Backend: NestJS + Go services + PostgreSQL + Redis.
- Search: AI semantic vector search.
- Checkout: MFA, split-payments, multi-kurir realtime.
- Admin: real-time analytics, matrix SKU, flash sale engine.
- Sistem: event-driven, webhook-safe, edge caching, target performance 95+.

Sebagai CTO + Principal UI/UX Architect, platform ini dirancang untuk membuka pengalaman premium fashion digital yang kaya, responsif, dan scalable.

---

## 5. BLUEPRINT IMPLEMENTASI DETAIL

### 5.1 Service Responsibility Matrix

- Auth Service
  - user registration, magic links, passwordless login, WebAuthn passkey, OTP WhatsApp.
  - token issuance, refresh, session revocation.

- Catalog Service
  - product metadata, editorial collections, category taxonomy, trend scoring.
  - returns grid placement metadata, hero curated picks.

- Search Service
  - semantic embedding generation.
  - vector similarity search + fallback keyword search.
  - category-aware filters.

- Cart Service
  - cart state, cross-sell suggestions, cart persistence.
  - cart-to-order conversion.

- Checkout Service
  - checkout draft retention, shipping option calculation, payment orchestration.
  - split payment matrix.

- Inventory Service
  - SKU-level stock control, matrix variant stock allocation.
  - low-stock alerting and reserve stock.

- Payment Service
  - payment intent creation, gateway orchestration, webhook validation.
  - split settlement and payment reconciliation.

- Fulfillment Service
  - bulk AWB generation, warehouse scan-to-ship, shipping label management.
  - order routing and courier integration.

- Analytics Service
  - realtime KPI counters, click heatmaps, funnel analysis, session telemetry.

- Notification Service
  - transactional emails, SMS/WhatsApp OTP, admin Slack/Telegram alerts.

### 5.2 API Contract Examples

#### Auth API
- `POST /api/auth/magic-link` -> generate magic link.
- `POST /api/auth/verify-passkey` -> authenticate WebAuthn.
- `POST /api/auth/otp-whatsapp` -> request OTP.
- `POST /api/auth/verify-otp` -> validate OTP.

#### Search API
- `POST /api/search/semantic` -> request semantic match.
- `GET /api/search/filters?category={category}` -> dynamic filter metadata.

#### Cart API
- `GET /api/cart` -> fetch active cart.
- `POST /api/cart/items` -> add item.
- `PATCH /api/cart/items/:id` -> update quantity.
- `DELETE /api/cart/items/:id` -> remove item.

#### Checkout API
- `POST /api/checkout/draft` -> create / update draft.
- `POST /api/checkout/confirm` -> commit order.
- `GET /api/checkout/shipping-options` -> real-time courier rates.

#### Payment Webhook API
- `POST /api/webhooks/payment` -> receives gateway event.
- `POST /api/webhooks/courier` -> receives shipment update.

### 5.3 Caching & Performance Layers

- Edge Cache:
  - Cloudflare caches product pages.
  - stale-while-revalidate and cache tags untuk purge.
- App Cache:
  - Redis for session, draft checkout, early cross-sell results.
  - TTL-driven promo cache for flash sale pricing.
- Client Cache:
  - browser localStorage untuk theme mode, cart preview, checkout drafts.
  - service worker (PWA) caching for asset bundles and selected product pages.

### 5.4 Concurrency Patterns & Data Consistency

- `SELECT ... FOR UPDATE` plus distributed lock pada checkout.
- `FOR UPDATE SKIP LOCKED` untuk warehouse pick allocation.
- Optimistic concurrency for product metadata updates via `version` field.
- `transactional outbox` pattern untuk semua status-changing events.

### 5.5 Security Hardening & Compliance

- OWASP top 10 mitigations:
  - input validation, output encoding, CSRF token, secure headers.
  - API rate limiting, bot detection, reCAPTCHA at critical flows.
- Secure communications:
  - TLS 1.3 end-to-end.
  - mTLS antara internal services.
- Secret management:
  - use Vault / Kubernetes secrets / Cloud provider secret store.
- Payment & data compliance:
  - PCI DSS scope reduction by using gateway tokenization.
  - GDPR-like privacy controls for uploaded images and biometrics.
- Disaster recovery:
  - daily snapshot + point-in-time recovery for PostgreSQL.
  - Redis replication with persistence snapshots.

### 5.6 Operational Excellence

- Logging / Tracing:
  - structured logs (JSON), centralized index.
  - distributed trace for request flow across auth, checkout, payment, fulfillment.
- Alerting:
  - SLO-based alerts on request latency, error rate, queue backlog.
  - flash sale capacity alerts when QPS > 7k.
- Auto-scaling policies:
  - horizontal autoscaling for frontend, checkout, inventory.
  - burst handling via queue buffer.

### 5.7 UX Delivery & Non-monotone Interaction Patterns

- `BentoGridRenderer` component:
  - placement algorithm uses product scoring and editorial weight.
  - handles responsive layout with masonry-like reflow.
- Shared-element transitions built as reusable animation hooks.
- Immersive mode state:
  - stored as client preference, previewed in UI.
  - `Clean Studio` / `Runway Dark` mode toggles apply across all pages.
- Daily Mystery Box:
  - triggered once per 24h session.
  - progress bar, scratch reveal, reward claim.

### 5.8 Data Model Relationship Diagram (Textual)

- `users` 1--* `carts`
- `carts` 1--* `cart_items`
- `product_variants` *--1 `products`
- `orders` *--1 `users`
- `orders` 1--* `order_items`
- `order_items` *--1 `product_variants`
- `orders` 1--* `payments`
- `orders` 1--1 `shipments`
- `products` 1--* `reviews`
- `users` 1--* `reviews`
- `coupons` *--* `orders` via join table `order_coupons` (optional)

### 5.9 Roadmap Prioritas Teknis

1. Bangun MVP katalog, auth, cart, checkout, dan payments.
2. Implementasikan semantic search dengan vector store.
3. Tambahkan immersive UI dan shared-element transitions.
4. Bangun inventory matrix & flash sale campaign engine.
5. Integrasikan logistics / courier real-time tracking.
6. Optimasi performance: ISR, edge cache, Core Web Vitals.

---

## KESIMPULAN LANJUTAN

Blueprint ini melengkapi dokumen awal dengan service matrix, API contract, caching strategy, security hardening, dan UX delivery patterns. Semua elemen dirancang untuk memastikan platform Next-Gen Apparel Enterprise tidak hanya terlihat futuristik, tetapi juga tahan skala, dapat dioperasikan, dan siap untuk peluncuran global.
