# Business management system: restaurant and factory (website + Android)

This is a curated list of free, open-source systems for running a **restaurant**,
a **factory or workshop**, or a **small business office**. Each one has website
(server) code, and most also have Android code.

This repository holds no copies of the code. Each project below is linked at the
exact version that was reviewed (end of December 2026). Use **Browse** to read the code on GitHub, or **Zip** to download that version.

## Which one to use

| Need | System | Website code | Android code |
|---|---|---|---|
| **One system for a small restaurant + small workshop + office** (recommended start) | **Dolibarr** | Dolibarr | DoliDroid |
| Medium/large **factory**: BOM, work orders, job cards, quality, costing, HR, payroll | **ERPNext** (built on Frappe) | ERPNext v15 + Frappe v15 | TailPOS (point of sale only) |
| **Restaurant POS** with tables, kitchen order tickets, kitchen display and waiter app, on ERPNext | **URY** | URY (add-on to ERPNext v15) | runs in a browser on Android tablets |
| Restaurant **online ordering website** + table reservations | **TastyIgniter** | TastyIgniter app + core | uses the mobile website |
| Factory **parts, stock, build orders, suppliers** | **InvenTree** | InvenTree | InvenTree app (barcode scanning) |
| Native Android restaurant **kiosk + cash register + order-ready screen** | **ComposeXPOS** | web build in the same project | ComposeXPOS |

**Recommendation**

- **Small business, one Windows PC:** start with **Dolibarr + DoliDroid**. It needs only PHP and MySQL. One install covers:
  - **Restaurant:** TakePOS in restaurant mode (floors, tables, kitchen and bar tickets, split bills).
  - **Factory:** bills of materials (BOM) and manufacturing orders (MRP), stock, purchasing and suppliers.
  - **Office:** invoices, accounting, HR and leave, projects, CRM and quotes.
- **Growing factory, or more than about 20 users:** use **ERPNext v15**, plus **URY** if it also runs a restaurant. It needs Linux (Ubuntu, WSL2 on Windows, or Docker).
- **Add-ons:** **TastyIgniter** if customers should order online, and **InvenTree** for a parts store.

## Projects, grouped by system

### 1. Dolibarr: ERP + CRM, restaurant POS, manufacturing

| Part | Language | Licence | Version | Links |
|---|---|---|---|---|
| Website: Dolibarr | PHP | GPL-3.0 | `aa01b86` (2026-12-28) | [Browse](https://github.com/Dolibarr/dolibarr/tree/aa01b86e878a3f315d2a8a5f6a4baaa23a87e73e) · [Zip](https://github.com/Dolibarr/dolibarr/archive/aa01b86e878a3f315d2a8a5f6a4baaa23a87e73e.zip) |
| Android: DoliDroid | Java | GPL-3.0 | `985bacb` (2026-12-27) | [Browse](https://github.com/DoliCloud/DoliDroid/tree/985bacb9c1c175e6ad4859476b7131ef8d7b413f) · [Zip](https://github.com/DoliCloud/DoliDroid/archive/985bacb9c1c175e6ad4859476b7131ef8d7b413f.zip) |

Where the main features live in the website code:
- `htdocs/takepos`: point of sale.
- `htdocs/bom`: bills of materials.
- `htdocs/mrp`: manufacturing orders.

### 2. ERPNext: factory ERP

| Part | Language | Licence | Version | Links |
|---|---|---|---|---|
| Website: ERPNext v15 | Python | GPL-3.0 | 15.129.5, `208e9fd` | [Browse](https://github.com/frappe/erpnext/tree/208e9fd2b8e773413d5ff00c86dc39283496d8f7) · [Zip](https://github.com/frappe/erpnext/archive/208e9fd2b8e773413d5ff00c86dc39283496d8f7.zip) |
| Website: Frappe framework v15 (required) | Python | MIT | 15.132.1, `bbf0eab` | [Browse](https://github.com/frappe/frappe/tree/bbf0eab21ae92782fca79434a4aea45627759115) · [Zip](https://github.com/frappe/frappe/archive/bbf0eab21ae92782fca79434a4aea45627759115.zip) |
| Restaurant add-on: URY | Python / TypeScript | AGPL-3.0 | `79215b2` | [Browse](https://github.com/ury-erp/ury/tree/79215b29d2161675344c29810ebb8b6fe710f9b6) · [Zip](https://github.com/ury-erp/ury/archive/79215b29d2161675344c29810ebb8b6fe710f9b6.zip) |
| Android: TailPOS (offline POS, syncs with ERPNext) | React Native | GPL-3.0 | `ea4b2eb` | [Browse](https://github.com/bailabs/tailpos/tree/ea4b2eb691289bd0949726e2f8a14927827eab6a) · [Zip](https://github.com/bailabs/tailpos/archive/ea4b2eb691289bd0949726e2f8a14927827eab6a.zip) |

For a factory, the menus to use are **Manufacturing → BOM, Work Order, Job Card, Workstation, Routing**.

### 3. InvenTree: parts store, stock, build orders

| Part | Language | Licence | Version | Links |
|---|---|---|---|---|
| Website: InvenTree | Python | MIT | `8e5005a` (2026-12-28) | [Browse](https://github.com/inventree/InvenTree/tree/8e5005a7b0c3df83242c952f41f506e91ba2c0e5) · [Zip](https://github.com/inventree/InvenTree/archive/8e5005a7b0c3df83242c952f41f506e91ba2c0e5.zip) |
| Android: InvenTree app | Dart / Flutter | MIT | 1.2.0, `54f25d4` | [Browse](https://github.com/inventree/inventree-app/tree/54f25d46ad9554ba2676efd97bbe1bb718aaab32) · [Zip](https://github.com/inventree/inventree-app/archive/54f25d46ad9554ba2676efd97bbe1bb718aaab32.zip) |

### 4. TastyIgniter: restaurant online ordering and reservations (no Android app)

| Part | Language | Licence | Version | Links |
|---|---|---|---|---|
| Website: app shell | PHP (Laravel) | MIT | `4c88a56` | [Browse](https://github.com/tastyigniter/TastyIgniter/tree/4c88a566e619a385618532148a1cc55ccf2c696b) · [Zip](https://github.com/tastyigniter/TastyIgniter/archive/4c88a566e619a385618532148a1cc55ccf2c696b.zip) |
| Website: core (the ordering system itself) | PHP | MIT | `bcf4158` | [Browse](https://github.com/tastyigniter/core/tree/bcf4158dce86f8e3d3f73567863782c34997ddf5) · [Zip](https://github.com/tastyigniter/core/archive/bcf4158dce86f8e3d3f73567863782c34997ddf5.zip) |

### 5. ComposeXPOS: Android restaurant kiosk, cash register, order-ready screen

| Part | Language | Licence | Version | Links |
|---|---|---|---|---|
| Android + web (one project) | Kotlin Multiplatform | MIT | `75f5ae7` | [Browse](https://github.com/ShaoWenbinSaleh/ComposeXPOS/tree/75f5ae7c9abc42f64865de460ae6c02a3ab8a1e2) · [Zip](https://github.com/ShaoWenbinSaleh/ComposeXPOS/archive/75f5ae7c9abc42f64865de460ae6c02a3ab8a1e2.zip) |

## How to run each one

### Dolibarr (Windows, simplest)
1. Install **MySQL** (or MariaDB). Create a database `dolibarr` and a user for it.
2. Install **PHP 8**. In `php.ini`, enable `mysqli`, `gd`, `intl`, `mbstring`, `zip`, `curl` and `openssl`.
3. Unzip Dolibarr and start it: `php -S 0.0.0.0:8080 -t dolibarr/htdocs`.
4. Open `http://localhost:8080/install/` and follow the wizard. Afterwards, create an empty file `documents/install.lock`.
5. Go to **Home → Setup → Modules**. Enable *TakePOS*, *Products*, *Stock*, *BOM*, *Manufacturing Orders*, *Invoices*, *Suppliers* and *HRM*.
6. Open the **TakePOS setup**. On the **Bar/Restaurant** tab, switch restaurant mode on, then add your floors, tables and the kitchen printer.

Alternative: the ready-made **DoliWamp** Windows installer from [dolibarr.org](https://www.dolibarr.org).

### DoliDroid (Android)
1. Open the project in **Android Studio**.
2. Choose **Build → Build APK** and install the APK on the phone.
3. In the app, enter the server address, for example `http://192.168.1.10:8080`.

DoliDroid shows Dolibarr's mobile pages and adds phone features: file downloads and uploads, and saved logins.

### ERPNext v15 + URY (Linux / WSL2)
Full steps are in URY's `INSTALLATION.md`. In short:
```
bench init --frappe-branch version-15 frappe-bench
bench get-app --branch version-15 erpnext
bench get-app --branch version-15 hrms
bench get-app ury https://github.com/ury-erp/ury.git
bench new-site mysite.local && bench --site mysite.local install-app erpnext hrms ury
```
`bench` downloads the code itself. The links above are for reading the code or changing it.

### TastyIgniter (PHP 8.3+, Composer)
```
composer install
php artisan igniter:install
```
Run both commands inside the app shell folder. `composer install` also fetches the core package.

### InvenTree + app
- **Server:** run it with Docker. The recipe is in `contrib/container` in the InvenTree code.
- **App:** open the project in Android Studio with the Flutter plugin, then run `flutter build apk`.

### TailPOS
TailPOS is a React Native app. Run `npm install`, then `npx react-native run-android`. It works offline and syncs with ERPNext. Its code was last changed in 2020, so expect to update its dependencies before it builds.

### ComposeXPOS
Open the project in Android Studio. It contains three apps that talk to each other over the local network:
- `orderingMachine`: the customer self-order kiosk.
- `cashRegister`: the cash register.
- `callingMachine`: the order-ready screen.

It is a new project from 2026 with few users, so test it well before you rely on it.

## Connecting factory machines

Counters on production stations (PLCs, ESP32/ATmega boards and the like) can report finished quantities to these systems through their REST APIs:
- **ERPNext:** update `completed_qty` on a **Job Card** (`/api/resource/Job Card`).
- **Dolibarr:** `POST /api/index.php/mos/{id}/produceandconsume`. Enable the *API REST* module first.
- **InvenTree:** `POST /api/build/{id}/complete/`.

## Licences
- **GPL-3.0** (Dolibarr, ERPNext, DoliDroid, TailPOS): if you give or sell a changed copy, you must also give out its source code.
- **AGPL-3.0** (URY): the same rule applies even when people only use your changed version over the web.
- **MIT** (Frappe, InvenTree, InvenTree app, TastyIgniter, ComposeXPOS): free to change and sell, as long as you keep the copyright notice.

The licences cover the code, not the names and logos, so rebrand before you sell any of these.
