<div align="center">

<img src="assets/esupport-banner-v2.svg" alt="eSupport — Oracle Database and APEX" width="100%">

**From service tickets to structured information.**

![Oracle](https://img.shields.io/badge/Oracle_Database-5B2A86?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-BB2879?style=for-the-badge)
![PLSQL](https://img.shields.io/badge/PL%2FSQL-5B2A86?style=for-the-badge)
![APEX](https://img.shields.io/badge/Oracle_APEX-BB2879?style=for-the-badge)

[Overview](#01--overview) · [Data model](#03--relational-data-model) · [PL/SQL](#04--business-logic) · [APEX](#05--application-layer) · [Setup](#06--database-setup)

</div>

---

## 01 / Overview

eSupport is a database coursework project for managing electronic-device service operations. It brings clients, devices, service centres, employees, service tickets, invoices and technical documentation into a relational Oracle schema, with an Oracle APEX application providing a browser-based interface.

| Tables | Functions | Procedures | Views |
| :---: | :---: | :---: | :---: |
| **13** | **3** | **9** | **3** |

## 02 / Service Management

| Module | Purpose |
| --- | --- |
| Clients | Store contact and membership information |
| Devices | Record device type, brand, serial/IMEI and warranty dates |
| Service points | Associate locations with available service types |
| Employees and roles | Model staff and check roles within selected procedures |
| Tickets | Record reported problems, priority, diagnosis, resolution and status |
| Billing | Store invoice headers, line items and calculated totals |
| Documentation | Organize technical knowledge by device type and brand |

### Application architecture

```mermaid
flowchart TD
 U[Application user] --> A[Oracle APEX]
 A --> R[Forms and reports]
 R --> D[Oracle relational schema]
 P[PL/SQL routines] --> D
 V[Reporting views] --> D
 D --> S[Tables and constraints]
 D --> Q[Sequences]
 classDef plum fill:#2A1235,stroke:#8B5CF6,color:#FBCFE8
 classDef pink fill:#5B2A86,stroke:#EC4899,color:#FBCFE8
 class U,A,R plum
 class P,V,D,S,Q pink
```

The diagram represents the application's layers and available database objects; it does not imply every APEX action invokes a custom PL/SQL routine.

## 03 / Relational Data Model

```mermaid
erDiagram
 KLIENTI ||--o{ PAJISJE : owns
 KLIENTI ||--o{ TICKET : requests
 LLOJ_PAJISJE ||--o{ PAJISJE : classifies
 MARKA ||--o{ PAJISJE : identifies
 PAJISJE ||--o{ TICKET : concerns
 PIKA_SHERBIMI ||--o{ TICKET : handles
 PIKA_SHERBIMI ||--o{ PERDORUES : employs
 ROL ||--o{ PERDORUES : assigns
 PERDORUES ||--o{ TICKET : opens
 PIKA_SHERBIMI ||--o{ PIKA_SHP_SHERBIM : offers
 LLOJ_SHERBIMI ||--o{ PIKA_SHP_SHERBIM : lists
 TICKET ||--o{ FATURA : references
 FATURA ||--o{ FATURA_DETAJE : contains
 LLOJ_SHERBIMI ||--o{ FATURA_DETAJE : describes
 PERDORUES ||--o{ DOKUMENTIM : creates
 LLOJ_PAJISJE ||--o{ DOKUMENTIM : categorizes
 MARKA ||--o{ DOKUMENTIM : categorizes
```

*Conceptual relationship diagram derived from the foreign keys in [01_tables.sql](sql/01_tables.sql). It omits column-level constraints and optionality details.*

The schema uses primary and foreign keys, unique and check constraints. Ticket statuses are OPEN and CLOSED; priority values are LOW, MED and HIGH. Invoice details enforce positive quantity and non-negative amounts.

## 04 / Business Logic

### PL/SQL functions

| Function | Responsibility |
| --- | --- |
| `kontrollo_garanci` | Compare warranty expiry against the current database date |
| `kontrollo_defekt_3muaj` | Check for another closed ticket on the same device within the implemented 90-day lower-bound condition |
| `llogarit_total_fature` | Sum invoice line subtotals |

### PL/SQL procedures

| Procedure | Responsibility |
| --- | --- |
| `regjistro_klient` | Register a client with a SPORTEL role check |
| `hap_ticket` | Create a service ticket with a SPORTEL role check |
| `kryej_sherbim` | Close a ticket and conditionally generate an invoice |
| `shto_perdorues` | Add a user with a MENAXHER role check |
| `shto_sherbim` | Add a service with a MENAXHER role check |
| `shto_pike_sherbimi` | Add a service point with a MENAXHER role check |
| `shfaq_ticket_info` | Display ticket information |
| `shto_dokumentim` | Add technical documentation |
| `kerkoni_ticketet_hapura` | Find open tickets |

### Reporting views

- `vw_ticket_status_klient` — client-facing ticket status and warranty information.
- `vw_ticket_sportel` — ticket information for service-desk workflows.
- `vw_ticket_menaxher` — ticket information including service point and repeat-defect flag.

These views provide different projections of ticket data; database grants and application authorization must be configured separately as appropriate.

## 05 / Application Layer

The Oracle APEX export includes a dashboard and report/form pages for clients, devices, tickets, services and invoices, plus a login page.

| Application component | Source |
| --- | --- |
| Application export | [apex/f13584.sql](apex/f13584.sql) |
| Application name | eSupport |
| Exported APEX release | 26.1.2 |
| Interface | Browser-based Oracle APEX |

The application export is included as source, not as a public hosted demo. Import into a compatible APEX environment with the schema available.

## 06 / Database Setup

Execute the SQL scripts in a dedicated Oracle coursework schema in the following order.

| Step | Script |
| --- | --- |
| 01 | [Create tables](sql/01_tables.sql) |
| 02 | [Create sequences](sql/02_sequences.sql) |
| 03 | [Create functions](sql/03_functions.sql) |
| 04 | [Create procedures](sql/04_procedures.sql) |
| 05 | [Create views](sql/05_views.sql) |
| 06 | [Insert sample data](sql/06_insert_data.sql) |

Use SQL Developer or another compatible Oracle SQL script runner. Review the statements before executing them against any existing schema.

Then import `apex/f13584.sql` through Oracle APEX App Builder and associate the application with the appropriate parsing schema. Verify compilation and application configuration in the target environment.

## 07 / Repository Structure

```text
esupport-oracle-apex/
├── assets/
│   └── esupport-banner-v2.svg
├── sql/
│   ├── 01_tables.sql
│   ├── 02_sequences.sql
│   ├── 03_functions.sql
│   ├── 04_procedures.sql
│   ├── 05_views.sql
│   └── 06_insert_data.sql
├── apex/
│   └── f13584.sql
├── README.md
└── .gitignore
```

## 08 / Engineering Notes

This academic implementation demonstrates relational modeling, SQL constraints, sequences, procedural logic, reporting views and low-code application development.

The existing `kryej_sherbim` procedure deserves review before production use: its current branch skips billing when the ticket is not CLOSED and evaluates the warranty/repeat-defect rules when it is already CLOSED. Its billed line also uses a fixed price and the first available service type. The repeat-defect function checks a lower date bound but does not explicitly enforce an upper date bound or match defect descriptions. The warranty function checks the current date, whereas the client view checks the ticket opening date.

The portfolio update documents these implementation details without changing the original coursework code. Database scripts and the APEX application have not been freshly executed for this README.

---

<div align="center">

## eSUPPORT

*Structured data. Connected services.*

**Portfolio by Sara Petro**

[GitHub profile](https://github.com/sarapetro)

</div>
