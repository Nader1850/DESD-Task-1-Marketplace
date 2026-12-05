# Legal, Ethical, Social and Professional (LESP) Evaluation

**Module:** UFCFTR-30-3 Distributed and Enterprise Software Development  
**Use Case:** Use Case 1 - Producer Product Listing and Inventory Management  
**Author:** Muhammad Raza (Student ID: 25020179)  
**Sprint:** Sprint 3  

---

## 1. Overview

This document covers the Legal, Ethical, Social and Professional (LESP) considerations for Use Case 1. Every point below is linked directly to our group's **iStar 2.0 models** (`docs/i_star_models/`) and our executable **Camunda 8 BPMN workflows** (`product-listing.bpmn`, `inventory-management.bpmn`, and `Form_ProductDetails.form`).

---

## 2. Legal Considerations

### 2.1 UK GDPR and Data Protection Act 2018
Under the UK GDPR (Article 5(1)(c)) and the Data Protection Act 2018, a system should only collect personal or business data that it actually needs (ICO, 2024). Producers on our platform share farm details, pricing, and organic licence references.

* **i* link:** `D1 (Batch Listing Details)`, `D8 (Delivery & Payment Details)`, `D14 (Audit Case File)`.
* **How our BPMN handles it:**
  * `Form_ProductDetails.form` only asks for the fields needed to list an item (`productName`, `price`, `isOrganic`, `isAuthorized`).
  * In `product-listing.bpmn`, `Gateway_CheckAuth` checks `isAuthorized = true` before anything else runs. If a user is not authorised, the process ends immediately at `EndEvent_NotAuth` (`Rejected: Unauthorized`).
  * When a listing goes to manual review (`D14`), the Compliance Officer only sees the relevant listing details and the API response.

### 2.2 Food Information Regulations 2014 (Allergens and Product Info)
In the UK, the Food Information Regulations 2014 require food sellers to declare the 14 major allergens clearly (Food Standards Agency, 2023). Missing allergen info or wrong dates can put buyers at serious health risk.

* **i* link:** `D1 (Batch Listing Details)`, `D6 (Product Origin Details)`, `Validate Listing Data`, `Data Accuracy`.
* **How our BPMN handles it:**
  * In `product-listing.bpmn`, `Gateway_CheckValid` (`Are mandatory fields valid?`) currently checks `productName != null and price != null` to demonstrate the core validation path in Camunda.
  * For the full Task 2 system, the same gateway and `Form_ProductDetails.form` will be extended with the allergen flags and best-before date fields already defined in `docs/business_process_analysis.md`.

### 2.3 Organic Products Regulations 2009 and Consumer Rights Act 2015
A seller cannot legally label food as "organic" unless an approved UK control body has certified it (DEFRA, 2024). Under the Consumer Rights Act 2015, items shown as available must also match actual stock.

* **i* link:** `D7 (Trustworthy Organic Claims)`, `D11 (Licence Status Record)`, `D15 (Valid Organic Certificate)`, `Licence Verified`, `No Overselling`.
* **How our BPMN handles it:**
  * In `product-listing.bpmn`, `Gateway_IsOrganic` (`isOrganic = true`) sends organic claims to `Task_VerifyAPI` (`Verify Certification API` using `io.camunda:http-json:1`). Listings cannot reach `EndEvent_Success` without passing this check or going through manual review.
  * In `inventory-management.bpmn`, `Gateway_Stock` checks `stockLevel > 0` and runs `Task_UpdateStatus` (`update-db-service`) so out-of-stock items are marked `EndEvent_Unavailable` and cannot be ordered.

---

## 3. Ethical Considerations

### 3.1 Fail-Closed Organic Verification (API Outage Handling)
When we modelled the system in our SR diagram, we noticed a clear risk: relying on an external certification API (`Query Certification Registry`) reduces `Fault Tolerance` (`D12`). If that external API goes down or times out, auto-approving the organic badge would mislead buyers, while crashing the process would waste the producer's time.

* **i* link:** `Refer to Compliance Review` (`D13`), `Fault Tolerance`, `Buyer Trust`.
* **How our BPMN handles it:**
  * `product-listing.bpmn` uses two boundary events on `Task_VerifyAPI`: `BoundaryError_API` (`API Error`) and `BoundaryTimer_API` (`API Timeout`).
  * If either fires, the listing is routed to `Task_ManualReview` (`Manual Certification Review`) so a Compliance Officer can check it manually (`D13`). An unverified organic claim is never published automatically.

### 3.2 Fair Treatment of Small Producers
Small local farms may not have technical staff. If a system permanently blocks a producer over a temporary API issue or an empty stock count, it treats smaller sellers unfairly.

* **i* link:** `D3 (Fair Catalogue Visibility)`, `Low Admin Effort`, `Manage Stock Levels`.
* **How our BPMN handles it:**
  * In `inventory-management.bpmn`, when stock hits zero, `Task_NotifyProducer` alerts the producer and `Gateway_Restock` (`Is Stock Replenished?`) gives them a straightforward way to bring the product back to `EndEvent_Available`.
  * Keeping `Form_ProductDetails.form` short and simple also avoids putting unnecessary admin work on producers.

---

## 4. Social Considerations

* **Supporting Local Growers:** Treating `D3 (Fair Catalogue Visibility)` as a core quality helps smaller local farms reach customers without being buried by larger suppliers.
* **Cutting Food Waste:** Tracking stock levels (`inventory-management.bpmn`) and planning seasonal/best-before checks (`Run Nightly Seasonal Check` in the SR model) helps ensure fresh food is sold while in season rather than going to waste.

---

## 5. Professional Considerations

Following the **BCS Code of Conduct** (BCS, 2022), our group focused on honesty, competence, and clear documentation:

* **No Faked Verification:** Instead of bypassing the external organic check during testing, `product-listing.bpmn` models real error and timeout boundary events (`BoundaryError_API`, `BoundaryTimer_API`) leading to manual review.
* **Clear Scope for Task 2:** Rather than claiming everything is finished, we have documented which parts are already running in Camunda 8 (authorisation, core field validation, REST API check, boundary fallback, stock check) and which parts extend into Task 2 (full allergen/date form fields, seasonal batch scheduler, and payment integration).
* **Version Control:** All models, BPMN files, forms, and docs are tracked in GitHub with commit history and pull requests.

---

## 6. Summary Table

| ID | Area | Issue | i* Model Link | BPMN / Form Implementation |
| :--- | :--- | :--- | :--- | :--- |
| **L1** | Legal | UK GDPR data minimisation & auth | `D1`, `D8`, `D14` | `Form_ProductDetails.form` (4 core fields); `Gateway_CheckAuth` -> `EndEvent_NotAuth` |
| **L2** | Legal | Food Information Regs 2014 (allergens & dates) | `Validate Listing Data`, `Data Accuracy` | `Gateway_CheckValid` (core validation live; allergen/date fields planned for Task 2) |
| **L3** | Legal | Organic Products Regs 2009 | `D7`, `D11`, `D15`, `Licence Verified` | `Gateway_IsOrganic` -> `Task_VerifyAPI` (`io.camunda:http-json:1`) |
| **L4** | Legal | Consumer Rights Act 2015 (stock accuracy) | `D4`, `Reserve Stock Atomically`, `No Overselling` | `inventory-management.bpmn`: `Gateway_Stock` (`stockLevel > 0`) -> `Task_UpdateStatus` |
| **E1** | Ethical | Fail-closed API outage handling | `D12`, `D13`, `Refer to Compliance Review`, `Fault Tolerance` | `BoundaryError_API` & `BoundaryTimer_API` -> `Task_ManualReview` |
| **E2** | Ethical | Fairness to small producers | `D3`, `Low Admin Effort`, `Manage Stock Levels` | `Task_NotifyProducer` -> `Gateway_Restock` -> `EndEvent_Available` |
| **S1** | Social | Fair market access & less food waste | `D3`, `D6`, `Run Nightly Seasonal Check` | Origin/stock visibility and seasonal check design |
| **P1** | Professional | BCS Code of Conduct & honest scoping | `docs/i_star_models/` | GitHub PR workflow, consistent IDs, clear Task 2 roadmap |

---

## 7. References

BCS (2022) *Code of Conduct for BCS Members*. Swindon: BCS. Available at: https://www.bcs.org/membership-and-registrations/become-a-member/bcs-code-of-conduct/

DEFRA (2024) *Organic food: labelling and advertising rules*. London: DEFRA. Available at: https://www.gov.uk/guidance/organic-food-labelling-rules

Food Standards Agency (2023) *Allergen guidance for food businesses*. London: FSA. Available at: https://www.food.gov.uk/business-guidance/allergen-guidance-for-food-businesses

ICO (2024) *Guide to the UK General Data Protection Regulation (UK GDPR)*. Wilmslow: ICO. Available at: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/
