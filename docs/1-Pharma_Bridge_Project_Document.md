# Pharma Bridge | Project Document

**Odoo 19 ERP for a Pharmaceutical Distribution Company**

Digital Egypt Pioneers Initiative (DEPI) | Odoo ERP Application Consultant Track

| Field | Detail |
| --- | --- |
| Document | Project Document |
| Project | Pharma Bridge, Odoo 19 ERP for a pharmaceutical distribution company |
| Track | Odoo ERP Application Consultant, Digital Egypt Pioneers Initiative (DEPI) |
| Version | 1.0 |
| Date | 3 December 2026 |
| Prepared by | Mahmoud Abdelhamid Elmetwally, team leader |
| Team | Ahmed Walid, Mazen Eldeeb, Abdelrahman Lotfy |
| Instructor | Ehab Mahmoud |
| Repository | github.com/Mahmoudwiw/odoo-pharma-system |
| Files | Pharma_Bridge_Project_Document.md (this document) and Pharma_Bridge_Project_Document.pdf |
| Status | Issued for submission |


# 1. Executive Summary

Pharma Bridge is an Egyptian pharmaceutical distribution company that buys medicines from manufacturers and supplies pharmacies, hospitals and sub-distributors across Egypt. The company ran on spreadsheets and paper: stock counts did not match, short-dated medicines were written off, recalls took days to trace, and receivables grew without control.

This project delivers a complete Odoo 19 ERP for that company, built with standard Odoo configuration and no custom code. Every medicine is tracked by lot with expiry, best-before, removal and alert dates. The First Expiry First Out (FEFO) strategy decides which batch leaves the warehouse first. Receipts pass a quality inspection before stock becomes available, failed batches move to quarantine, cold-chain products are routed to a 2 to 8 C storage location, and each customer carries a credit limit that blocks orders above it.

The scope covers purchase, receiving, inventory, sales, delivery, invoicing, accounting, quality and CRM, with master data for 30 medicines, 15 customers and 8 vendors. The system is validated with ten acceptance scenarios that follow one medicine from vendor receipt to customer delivery, including a recall trace.

# 2. Project Planning

## 2.1 The company

Pharma Bridge is a distributor, not a retailer. It buys from manufacturers such as Sanofi, GSK, Novartis, EVA Pharma, EIPICO, Pharco, Amoun and Hikma, and sells to three customer groups: pharmacy chains, hospitals and regional sub-distributors. The catalogue covers antibiotics, cardiovascular, diabetes, gastrointestinal, respiratory and vitamin products, plus a cold-chain line of insulin and vaccines.

The physical operation is three stock zones: the main warehouse, a cold storage room for products that must stay between 2 and 8 C, and a quarantine area for failed batches and returns.

## 2.2 Business problem

The company had no single source of truth. Four problems followed from that:

- **Expired stock.** Short-dated medicines sat unnoticed in the warehouse and were written off at expiry.
- **Slow recalls.** Tracing one batch across suppliers and customers took days on paper, and a recall could not be completed with confidence.
- **Late collections.** Sales had no credit control, so receivables grew beyond what the business could carry.
- **Cold-chain risk.** Insulin and vaccines were stored next to normal stock, where a temperature excursion could destroy potency without anyone noticing.

## 2.3 Objectives

1. One record for every box, batch and payment, from vendor to pharmacy.
2. Automatic expiry control: the nearest-expiry lot is picked first and expired stock is not delivered.
3. A quality gate on every receipt, with a quarantine path for failed batches.
4. A separate, enforced cold-chain location.
5. Credit limits per customer, checked at order confirmation.
6. Batch traceability that answers a recall in minutes.
7. Standard configuration only, so upgrades stay simple and the system stays supportable.

## 2.4 Scope

**In scope.** Company and master data, purchase to pay, order to cash, inventory with lots and FEFO, quality inspection on receipts, cold-chain storage and putaway, quarantine handling, credit control, pricelists for hospitals and distributors, inventory valuation with landed cost, lot traceability, role-based access and the acceptance test plan.

**Out of scope.** Custom development of any kind. Egyptian Tax Authority e-invoicing and the drug track-and-trace integration. Mobile barcode scanning. BI dashboards and demand forecasting. Payroll and HR. Hardware such as barcode scanners and temperature sensors.

The out-of-scope items are the roadmap, not gaps in the delivered system. Section 9.3 lists them in order.

## 2.5 Approach

The project followed six phases. Each phase produced something the next phase used, which kept the configuration traceable to a requirement.

| Phase | Main activity | Output |
| --- | --- | --- |
| 1. Analysis | Interviews and process mapping for receiving, storage, sales and collection | Problem statement, requirements list |
| 2. Design | Fit-gap analysis of Odoo 19 against the requirements | Solution design, data model |
| 3. Configuration | Apps, settings, product category, locations, putaway, quality point, pricelists | Working system |
| 4. Master data | Import of partners and products with expiry settings | 23 partners, 30 medicines |
| 5. Testing | Ten acceptance scenarios end to end | Test results, defect fixes |
| 6. Rollout | Role-based training, user guide, support plan | Go-live package |

# 3. Stakeholder Analysis

## 3.1 Stakeholder map

The stakeholders were placed on a power and interest grid. The groups with high power and high interest sit closest to the project and take part in design decisions and acceptance.

| Stakeholder | Power | Interest | Position on the grid | What they need from the system |
| --- | --- | --- | --- | --- |
| General Manager | High | High | Manage closely | One view of stock, sales and receivables |
| Warehouse Manager | High | High | Manage closely | Correct stock by lot and location, FEFO picking |
| Quality Officer | High | High | Manage closely | Pass or fail on every receipt, quarantine control |
| Sales Manager | High | High | Manage closely | Credit limits, pricelists, delivery status |
| Purchasing Manager | High | Medium | Keep satisfied | Reordering signals, vendor records, landed cost |
| Health authorities | High | Medium | Keep satisfied | Traceability and records of controlled handling |
| Medical reps | Low | High | Keep informed | Customer and product information, order status |
| Accountant | Low | High | Keep informed | Invoices, payments, valuation |
| Customers | Low | High | Keep informed | Correct delivery of the right batch |
| Suppliers | Low | High | Keep informed | Clear purchase orders and receipt confirmation |
| IT administrator | Low | Low | Monitor | Stable access, users and rights |

## 3.2 Engagement and training plan

Each group gets its own communication and training route, so nobody is trained on screens they will never open.

| Group | Communication | Training |
| --- | --- | --- |
| Management | Monthly summary of stock value, expiry exposure and receivables | Dashboard walkthrough, one session |
| Warehouse and quality | Weekly during rollout | Hands-on session on receipts, quality checks, FEFO picking and quarantine |
| Sales and accounting | Weekly during rollout | Hands-on session on orders, credit limits, pricelists and invoicing |
| Suppliers and customers | Announcement before go-live | No system training, they keep their current contact points |
| IT administrator | As needed | Users, rights and backup routine |

# 4. Requirements and Fit-Gap Analysis

## 4.1 Requirements catalogue

Ten business requirements were analysed against Odoo 19 Enterprise.

| ID | Requirement | Odoo 19 capability | How it is implemented |
| --- | --- | --- | --- |
| R1 | Control stock by batch and expiry | Lots and Expiration Dates | Lot tracking on every medicine, with expiration, best-before, removal and 90-day alert dates |
| R2 | Ship the nearest-expiry batch first | FEFO removal strategy | Forced on the Medicines category and on the main stock location |
| R3 | Keep cold-chain products separate | Storage locations and putaway rules | Cold Storage location at 2 to 8 C, putaway rules for the three insulin products |
| R4 | Inspect every receipt | Quality control point, Pass or Fail | Receiving Inspection control point on all receipt operations |
| R5 | Hold failed batches and returns | Quarantine location | Quarantine as a child of the warehouse, outside sellable stock |
| R6 | Stop sales above a customer's credit limit | Sales credit limit | Limit per customer, default 20,000 EGP, blocking at confirmation |
| R7 | Price hospitals and distributors differently | Pricelists | Hospitals and Distributors pricelist: 10% from 50 units, 15% from 200 units |
| R8 | Value stock and freight correctly | Inventory valuation and Landed Cost | Medicines category on average cost with automated valuation |
| R9 | Trace a batch for a recall | Lot traceability | Full movement history per lot, vendor receipt to customer delivery |
| R10 | Give each role the screens it needs | User groups and access rights | Warehouse user and sales rep see only their own menus and documents |

## 4.2 Fit-gap result

Of the ten requirements, one is met by standard Odoo without configuration, eight need minor configuration, and one is edition dependent. The edition-dependent item is R4: the Quality app is part of Odoo Enterprise, so the project runs on an Enterprise database.

No requirement needed custom code. Every gap was closed with a setting, a category, a location, a pricelist or master data.

## 4.3 Requirements moved to the roadmap

Three requirements were accepted as real but deferred, because they need an external integration or a device layer rather than configuration: e-invoicing with the Tax Authority, drug track-and-trace, and mobile barcode scanning. Section 9.3 places them in the roadmap.

# 5. Solution Design

## 5.1 End-to-end process

The system follows the physical flow of goods in one chain:

**Purchase → Receiving and quality check → Inventory with lots and FEFO → Sales → Delivery → Invoice and payment**

Four support areas sit around that chain: CRM for the sales pipeline and visits, Accounting for valuation and receivables, Quality for inspection, and Reporting for stock, expiry and collections.

## 5.2 Applications

| Application | Use in Pharma Bridge |
| --- | --- |
| Inventory | Lots, expiry, FEFO, locations, putaway, valuation, traceability |
| Purchase | Purchase orders, receipts, vendor bills, landed cost |
| Sales | Quotations, orders, credit limit check, pricelists |
| Invoicing and Accounting | Customer invoices, payments, receivables, stock valuation |
| Quality | Receiving inspection with Pass or Fail |
| CRM | Pipeline for medical reps and customer visits |
| Contacts | Customers, vendors, addresses, credit limits |

## 5.3 Key design decisions

| Decision | Choice | Reason |
| --- | --- | --- |
| Customisation | Standard configuration only, no custom code | Upgrades stay simple and the system can be supported by any Odoo partner |
| Rotation strategy | FEFO forced at category level | Every medicine follows the same rule, including new products added later |
| Cold chain | A separate location with putaway rules | The stock is physically separated and reported separately |
| Quarantine | A location under the warehouse, not a separate warehouse | Failed batches stay visible in stock but are not available to sell |
| Credit control | Per-customer limit, blocking at confirmation | Sales cannot confirm an order the customer cannot pay for |
| Expiry management | Four dates per lot: expiration, best before, removal, alert | Removal date protects delivery, alert date gives 90 days of warning |
| Lot tracking | On every medicine, not only cold-chain items | A recall can hit any batch, so traceability cannot be selective |

## 5.4 Configuration summary

| Area | Setting |
| --- | --- |
| Company | Pharma Bridge, Egypt |
| Installed apps | Inventory, Purchase, Sales, Invoicing, CRM, Quality, Contacts |
| Inventory | Lots and serial numbers, expiration dates, storage locations enabled |
| Product category | Medicines: FEFO removal, average cost, automated valuation |
| Locations | WH/Stock FEFO; Cold Storage (2 to 8 C) child of WH/Stock; Quarantine child of WH |
| Putaway | WH/Stock to Cold Storage for Lantus SoloStar, Humalog Mix 25, Mixtard 30 |
| Quality | Receiving Inspection control point, Pass or Fail, all products |
| Invoicing | Sales credit limit enabled, default 20,000 EGP, blocking |
| Sales | Pricelists enabled, Hospitals and Distributors pricelist |

# 6. Database Design

## 6.1 Data model

The data model follows the two document chains that every distributor runs.

| Entity | Odoo model | Purpose |
| --- | --- | --- |
| Vendor and customer | res.partner | Company records, addresses, credit limits, pricelist assignment |
| Purchase order | purchase.order | Order placed on a manufacturer |
| Receipt | stock.picking | Incoming shipment, carries the quality check |
| Lot | stock.lot | One batch, with expiry, best-before, removal and alert dates |
| Stock quant | stock.quant | Quantity of a lot in a location |
| Sale order | sale.order | Customer order, checks the credit limit at confirmation |
| Delivery | stock.picking | Outgoing shipment, reserves the earliest-expiry lot |
| Invoice | account.move | Customer invoice and vendor bill, linked to stock valuation |
| Quality control point | quality.point | Rule that puts an inspection on receipts |
| Quality check | quality.check | The Pass or Fail record on a specific receipt |

The links are: vendor to purchase order to receipt to lot; customer to sale order to delivery to invoice. A stock quant connects a lot to a location, which is how the same batch is found in the main warehouse, in cold storage or in quarantine. Quality checks attach to the receipt, so a batch cannot be released without a decision.

## 6.2 Locations and stock structure

```
WH (warehouse)
├── Stock                 removal strategy FEFO, sellable
│   └── Cold Storage      removal strategy FEFO, 2 to 8 C, insulin and vaccines
└── Quarantine            removal strategy FEFO, failed batches and returns
```

Cold Storage sits under Stock because putaway moves goods there on receipt. Quarantine sits directly under the warehouse, outside Stock, so a quarantined batch is not reserved by a sales order and does not appear as available stock.

## 6.3 Data dictionary

**Partners (data/partners.csv).** Name, Company Type, Street, City, Country, Phone, Credit Limit. Credit limit is empty for vendors. Customers carry limits from 7,000 to 100,000 EGP.

**Products (data/products.csv).** Name, Internal Reference, Barcode, Product Category, Product Type, Track Inventory, Tracking, use_expiration_date, Sales Price, Cost, expiration_time, use_time, removal_time, alert_time.

The last four columns are Odoo technical names and are set in days:

| Field | Meaning | Typical value |
| --- | --- | --- |
| expiration_time | Shelf life from receipt to expiry | 365, 540, 730 or 1095 days |
| use_time | Days after receipt before the product must be used | Shelf life minus 30 days |
| removal_time | Days after receipt before the product is removed from picking | Shelf life minus 15 days |
| alert_time | Days before expiry to raise an alert | 90 days |

## 6.4 Data volumes

| Master data | Count |
| --- | --- |
| Medicines, all lot tracked | 30 |
| Customers with credit limits | 15 |
| Vendors | 8 |
| Storage zones | 3 |
| Pricelists | 1 |
| Quality control points | 1 |
| Acceptance scenarios | 10 |

All company names, contacts, phone numbers and prices are sample data created for demonstration.

# 7. User Interface and User Experience

## 7.1 Design principles

The interface is the standard Odoo 19 web client. Nothing was rebuilt, so every screen behaves the way an Odoo user expects and upgrades do not break the layout.

- Role-based menus. Each user sees the applications and documents of their job, not the whole system.
- Status first. Every document shows its state (draft, waiting, ready, done) in colour, so a user knows what to do next without opening it.
- Few steps per task. A receipt is validated from one screen, a delivery is reserved by confirming the order, and the credit check happens at confirmation.
- Visible exceptions. Expired lots, credit limit warnings and failed quality checks are surfaced as blocking or warning messages, not hidden in a report.

## 7.2 Roles and navigation

| Role | Main screens |
| --- | --- |
| General Manager | Dashboards, sales analysis, stock and receivables |
| Warehouse Manager | Receipts, deliveries, locations, inventory adjustments, reordering |
| Quality Officer | Quality control points, quality checks, quarantine moves |
| Sales Manager | Quotations, orders, pricelists, credit limits on customer records |
| Accountant | Invoices, payments, vendor bills, stock valuation |
| IT administrator | Users, groups and access rights |

Access rights are tested in scenario T9: the warehouse user and the sales rep each see only the menus of their role.

## 7.3 Key screens

| Screen | What the user does there |
| --- | --- |
| Product form | Sets lot tracking, the four expiry dates and the price and cost |
| Receipt with quality check | Confirms quantities and passes or fails the inspection |
| Delivery with FEFO reservation | Shows which lot was reserved and why |
| Credit limit warning | Blocks an order above the customer's limit |
| Lot traceability | Lists every movement of a batch, from vendor to customer |
| Pricelist | Applies 10% from 50 units and 15% from 200 units |

The `screenshots/` folder in the repository holds screen captures of these areas for the discussion.

## 7.4 Training material

Training is per role and short: one hands-on session per group, a one-page user guide for daily tasks, and a two-week support window after go-live. The guide covers only the screens a role uses, which keeps it to a single page.

# 8. Validation and Test Plan

Acceptance is defined by ten scenarios. The system is accepted when every scenario produces its expected result on the project database.

| ID | Scenario | Expected result |
| --- | --- | --- |
| T1 | Receive 100 units split into two lots with different expiry dates | Two lots created with their expiry dates |
| T2 | Confirm a sale order for 30 units of the same product | The delivery reserves the lot that expires first |
| T3 | Try to deliver a lot past its expiry date | The system warns and the lot is not delivered |
| T4 | Confirm a 12,000 EGP order for a customer with a 10,000 EGP limit | A credit limit warning or block appears |
| T5 | Validate a receipt with a failed quality check | The check fails and the batch can move to quarantine |
| T6 | Receive an insulin product | Cold Storage is suggested by the putaway rule |
| T7 | Invoice a delivered order and register the payment | Invoice is paid and the customer balance is zero |
| T8 | Open a lot and view its traceability | Vendor receipt and customer deliveries are listed |
| T9 | Log in as the warehouse user and as a sales rep | Each user sees only the menus of their role |
| T10 | Lower stock under the minimum of a product with a reordering rule | A purchase quotation is proposed |

The live demo follows the same order, so the committee sees the test plan executed rather than described.

# 9. Implementation and Rollout

## 9.1 Build sequence

| Step | Activity | Result |
| --- | --- | --- |
| 1 | Create an Odoo 19 Enterprise database | Empty environment with Quality available |
| 2 | Install Inventory, Purchase, Sales, Invoicing, CRM, Quality, Contacts | Applications ready |
| 3 | Enable lots, expiration dates, storage locations, pricelists and credit limit | System settings in place |
| 4 | Create the Medicines category, the locations and the putaway rules | Stock structure in place |
| 5 | Create the Receiving Inspection control point | Quality gate active |
| 6 | Import partners and products | 23 partners, 30 medicines |
| 7 | Create the Hospitals and Distributors pricelist and assign it | Customer pricing in place |
| 8 | Run the ten acceptance scenarios | Validated system |
| 9 | Train each role and hand over the one-page guide | Trained users |
| 10 | Go live with a two-week support window | System in production |

The same sequence is written in the repository as `docs/configuration-guide.md`, so the system can be rebuilt from an empty database.

## 9.2 Go-live package

Training per role, a one-page user guide, and a first-two-weeks support plan are part of go-live. The guide lists the daily tasks for each role and the escalation contact.

## 9.3 Roadmap

| Stage | Content |
| --- | --- |
| Delivered | Core ERP: purchase, inventory with lots and FEFO, sales, accounting, quality, CRM |
| Next | Egyptian e-invoicing with the Tax Authority, and drug track-and-trace integration |
| Then | Barcode scanning on mobile devices for receipts and deliveries |
| Future | BI dashboards and demand forecasting to cut expiry losses |

# 10. Risks, Assumptions and Limitations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Quality app needs an Enterprise subscription | The receiving inspection cannot run on Community | Confirm the Enterprise subscription before go-live; on Community the check is manual |
| Master data arrives from spreadsheets | Wrong expiry dates or barcodes break FEFO and traceability | Staged import with a validation pass on the four expiry fields |
| Low user adoption after go-live | Staff return to spreadsheets and the data splits again | Role-based training, one-page guide, two-week support |
| Barcode hardware not available at go-live | Receipts and deliveries are keyed manually | Barcode scanning is on the roadmap, the system works without it |
| E-invoicing not covered | Invoices are not yet compliant with the Tax Authority | Plan the integration with an approved provider; it is the next roadmap item |
| Cold chain enforced by location only | A temperature excursion is not detected automatically | Storage is enforced by putaway; temperature monitoring needs sensors and is out of scope |

Assumptions: one company in Egypt, one currency (EGP), a single warehouse with three zones, and sample data only. The system is configured for these conditions and would need review before a multi-company or multi-warehouse rollout.

# 11. Team

| Name | Role |
| --- | --- |
| Mahmoud Abdelhamid Elmetwally | Team Leader |
| Ahmed Walid | Team Member |
| Mazen Eldeeb | Team Member |
| Abdelrahman Lotfy | Team Member |

Instructor: Ehab Mahmoud. Track: Odoo ERP Application Consultant, Digital Egypt Pioneers Initiative (DEPI).

Roles are recorded as they appear in the project repository.

# Appendix A. Product Master

Thirty medicines, all tracked by lot with expiry control. Prices and costs in EGP.

| Ref | Medicine | Shelf life | Price (EGP) | Cost (EGP) |
| --- | --- | --- | --- | --- |
| MED-001 | Lantus SoloStar Insulin 100 IU (Cold Chain) | 12 mo | 650 | 520 |
| MED-002 | Humalog Mix 25 KwikPen (Cold Chain) | 12 mo | 580 | 460 |
| MED-003 | Mixtard 30 Penfill 100 IU (Cold Chain) | 12 mo | 310 | 245 |
| MED-004 | Hepatitis B Vaccine Vial (Cold Chain) | 18 mo | 190 | 150 |
| MED-005 | Augmentin 1g Tablets 14 Tabs | 24 mo | 180 | 140 |
| MED-006 | Augmentin 625mg Tablets 14 Tabs | 24 mo | 135 | 105 |
| MED-007 | Zithromax 500mg Tablets 3 Tabs | 24 mo | 120 | 92 |
| MED-008 | Ciprofar 500mg Tablets 10 Tabs | 24 mo | 75 | 57 |
| MED-009 | Flagyl 500mg Tablets 20 Tabs | 36 mo | 42 | 31 |
| MED-010 | Panadol Extra 24 Tabs | 24 mo | 65 | 48 |
| MED-011 | Cataflam 50mg 20 Tabs | 24 mo | 72 | 55 |
| MED-012 | Brufen 400mg 30 Tabs | 36 mo | 58 | 44 |
| MED-013 | Voltaren Emulgel 50g | 24 mo | 88 | 68 |
| MED-014 | Concor 5mg 30 Tabs | 24 mo | 95 | 72 |
| MED-015 | Norvasc 5mg 30 Tabs | 36 mo | 110 | 85 |
| MED-016 | Lipitor 20mg 30 Tabs | 36 mo | 185 | 145 |
| MED-017 | Plavix 75mg 28 Tabs | 24 mo | 260 | 205 |
| MED-018 | Clexane 40mg Syringe | 18 mo | 420 | 340 |
| MED-019 | Glucophage 500mg 50 Tabs | 36 mo | 48 | 36 |
| MED-020 | Januvia 100mg 28 Tabs | 24 mo | 395 | 315 |
| MED-021 | Amaryl 3mg 30 Tabs | 36 mo | 78 | 60 |
| MED-022 | Nexium 40mg 14 Tabs | 24 mo | 210 | 165 |
| MED-023 | Controloc 40mg 14 Tabs | 24 mo | 160 | 125 |
| MED-024 | Antodine 20mg Ampoules 6 Amp | 24 mo | 55 | 41 |
| MED-025 | Ventolin Inhaler 100mcg | 24 mo | 62 | 47 |
| MED-026 | Zyrtec 10mg 10 Tabs | 36 mo | 45 | 34 |
| MED-027 | Mucosolvan Syrup 100ml | 24 mo | 52 | 39 |
| MED-028 | Neurobion Forte 30 Tabs | 24 mo | 78 | 59 |
| MED-029 | Vitamin D3 50000 IU 4 Caps | 24 mo | 85 | 62 |
| MED-030 | Ferrous Sulfate Iron Syrup 120ml | 24 mo | 36 | 27 |

# Appendix B. Partner Master

Fifteen customers with credit limits and eight vendors. Credit limits in EGP.

| Customer | City | Credit limit (EGP) |
| --- | --- | --- |
| El-Ezaby Pharmacy | Cairo | 10,000 |
| Seif Pharmacies | Giza | 25,000 |
| Misr Pharmacies | Cairo | 30,000 |
| Al-Amal Pharmacy | Tanta | 8,000 |
| Al-Fath Pharmacy | Zagazig | 7,000 |
| Dr. Mona Pharmacy | Alexandria | 12,000 |
| Al-Hayat Pharmacy | El-Mahalla El-Kubra | 9,000 |
| Al-Noor Pharmacy | Mansoura | 15,000 |
| Dar Al-Fouad Hospital | 6th of October | 100,000 |
| Cleopatra Hospital | Heliopolis | 80,000 |
| Andalusia Hospital | Maadi | 90,000 |
| Mansoura International Hospital | Mansoura | 60,000 |
| Delta Sub-Distributor | Mansoura | 50,000 |
| Upper Egypt Medical Distribution | Assiut | 70,000 |
| Canal Pharma Distribution | Ismailia | 45,000 |
| **Vendors** | | |
| EVA Pharma | Giza | |
| EIPICO Pharmaceuticals | 10th of Ramadan | |
| Pharco Corporation | Alexandria | |
| Amoun Pharmaceutical | Obour | |
| Sanofi Egypt | Cairo | |
| GSK Egypt | Cairo | |
| Novartis Egypt | Giza | |
| Hikma Pharma Egypt | 6th of October | |

# Appendix C. Repository Structure

```
.
├── README.md
├── data/
│   ├── partners.csv        # 15 customers and 8 vendors, with credit limits
│   └── products.csv        # 30 medicines, lot tracking and expiry settings
├── docs/
│   ├── configuration-guide.md
│   └── test-plan.md
├── presentation/
│   ├── Pharma_Bridge_Presentation.pdf
│   ├── Pharma_Bridge_Presentation.pptx
│   ├── Pharma_Bridge_DEPI_Infographic.png
│   └── phase2-roadmap.png
└── screenshots/            # system screenshots
```

# Appendix D. Demo Scenarios

1. Purchase 100 units of one medicine and receive them in two lots with different expiry dates.
2. Pass the receiving quality check and validate the receipt.
3. Receive an insulin product and see it routed to Cold Storage.
4. Sell to a pharmacy and see FEFO reserve the lot that expires first.
5. Try a sale above the customer's credit limit and see the warning.
6. Open the lot traceability report for a recall scenario.

# Appendix E. Glossary

| Term | Meaning |
| --- | --- |
| AVCO | Average cost valuation: stock value follows the average cost of received units |
| FEFO | First Expiry First Out: the batch with the nearest expiry leaves first |
| Fit-gap | Comparison of a business requirement with what the software does, and the work needed to close the difference |
| Landed cost | Freight and other costs added to the stock value of a receipt |
| Lot | A batch of a product with its own expiry dates, tracked through every movement |
| Putaway rule | A rule that sends a product to a specific location when it is received |
| Quarantine | A location for failed batches and returns, outside sellable stock |
| UAT | User acceptance testing: the scenarios that decide whether the system is accepted |
