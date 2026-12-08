# End-to-End Traceability Matrix (i* to Strategic & Operational BPMN)

**Module:** UFCFTR-30-3 Distributed and Enterprise Software Development  
**Use Case:** Use Case 1 - Producer Product Listing and Inventory Management  
**Author:** Muhammad Raza (Student ID: 25020179)  
**Sprint:** Sprint 3  

---

## 1. Purpose

This document checks that our **iStar 2.0 models** (`docs/i_star_models/`), **Strategic BPMN** (`strategic-bpmn.bpmn`), and **Camunda 8 executable BPMN processes** (`product-listing.bpmn`, `inventory-management.bpmn`, `Form_ProductDetails.form`) stay aligned from start to finish. It consolidates the earlier Sprint 2 traceability draft into the final Sprint 3 baseline using the exact IDs and expressions from the executable files.

---

## 2. Functionality 1: Product Listing & Data Validation (`product-listing.bpmn`)

| i* Element / Dependency | i* Type | Strategic BPMN (`strategic-bpmn.bpmn`) | Camunda 8 Element (`product-listing.bpmn` / Form) | Status & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Producer** (`Submit Product Listing`, `Set Price & Quantity`) | Role / Task | Pool: `Actors` (`Lane_1cnv7br`: Producer) -> `Manage Product Listings` (`Activity_03q34un`) | `StartEvent_1` (`Start Listing`) -> `Task_EnterDetails` (`Enter Product Details`) using `Form_ProductDetails` | Implemented. Form collects `productName`, `price`, `isOrganic`, `isAuthorized`. |
| **D1** (`Batch Listing Details`) | Resource | Message flow from Producer to `Listing Management` | `Form_ProductDetails.form` (`productName`, `price`, `isOrganic`, `isAuthorized`) | Core fields implemented for Sprint 3; `allergens`, `harvestDate`, and `bestBeforeDate` scheduled for Task 2 form extension. |
| **Marketplace** (Access Control) | Agent | `Listing Management` (`Lane_14yuztt`) | `Gateway_CheckAuth` (`Is Producer Authorized?`): `= isAuthorized = true` else `EndEvent_NotAuth` | Implemented. Rejects unauthorised submissions early. |
| **Validate Listing Data** & **Data Accuracy** | Task / Quality | `Validate Product Data` (`Activity_13jh9fk`) | `Gateway_CheckValid` (`Are mandatory fields valid?`): `= productName != null and price != null` | Core validation implemented; extended date and numeric checks planned for Task 2. |
| **D11** (`Licence Status Record`), **D15** (`Valid Organic Certificate`), **Query Certification Registry** | Resource / Task | Pool: `External Services` (`Lane_16d317j`: Certification Verifier) -> `Verify Organic Claim` (`Activity_17ebec9`) | `Gateway_IsOrganic` (`= isOrganic = true`) -> `Task_VerifyAPI` (`Verify Certification API`, `io.camunda:http-json:1`) | Implemented via REST connector. |
| **D12** (`Registry Availability`), **D13** (`Review Flagged Listing`), **D14** (`Audit Case File`), **Refer to Compliance Review**, **Fault Tolerance** | Quality / Task / Resource | Exception path in `Listing Management` | `BoundaryError_API` (`API Error`) and `BoundaryTimer_API` (`API Timeout`) -> `Task_ManualReview` (`Manual Certification Review`) | Implemented. Directly matches the SR fallback design when the external API fails. |
| **D2** (`Listing Published`), **D3** (`Fair Catalogue Visibility`), **D7** (`Trustworthy Organic Claims`) | Goal / Quality | Output of `Validate Product Data` | `EndEvent_Success` (`Listing Published`) | Implemented. Only reached after auth, validation, and organic checks pass. |

---

## 3. Functionality 2: Inventory & Availability Management (`inventory-management.bpmn`)

| i* Element / Dependency | i* Type | Strategic BPMN (`strategic-bpmn.bpmn`) | Camunda 8 Element (`inventory-management.bpmn`) | Status & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **D4** (`Current Stock Levels`), **D5** (`Order Placed`), **D6** (`Product Origin Details`) | Resource / Goal | `Order Processing` (`Lane_0xek04a`) -> `Process Checkout` (`Activity_06xtfel`) | `StartEvent_1` (`Start Inventory Check`) -> `Gateway_Stock` (`Stock > 0?`: `= stockLevel > 0`) | Implemented using the `stockLevel` process variable. |
| **Reserve Stock Atomically**, **No Overselling** | Task / Quality | `Process Checkout` (`Activity_06xtfel`) | `Task_UpdateStatus` (`Update Marketplace Database`, `taskDefinition type="update-db-service"`) | Implemented as a service task hook ready for the Task 2 database worker. |
| **Manage Stock Levels** | Task | `Manage Product Listings` (`Activity_03q34un`) | `Task_NotifyProducer` (`Notify Producer: Out of Stock`) -> `Gateway_Restock` (`Is Stock Replenished?`) | Implemented. Routes to `EndEvent_Available` or `EndEvent_Unavailable`. |

---

## 4. Elements Scoped for Task 2 Integration

The strategic models also include cross-use-case hooks so the project can scale cleanly into Task 2:

| i* Element / Dependency | Strategic BPMN Element | Role in Task 2 |
| :--- | :--- | :--- |
| **D8** (`Delivery & Payment Details`), **D9** (`Payment Authorised`), **D10** (`Secure Card Handling`), `Take Payment` | `Order Processing` (`Lane_0xek04a`) & `Payment Provider` (`Lane_0li14ex`) -> `Process Payment` (`Activity_17h49zr`) | Connects to Use Case 2 (checkout and payment) alongside `inventory-management.bpmn`. |
| `Run Nightly Seasonal Check` | `Listing Management` (`Lane_14yuztt`) | Runs as a scheduled backend job once `seasonStart` and `seasonEnd` database fields are added in Task 2. |
| `Handle Quality Reports` (`Activity_13efcj5`) | `Incident Management` (`Lane_0va1nn2`) | Connects to Use Case 3 (food quality incidents and traceability) in Task 2. |

---

## 5. Verification Notes

* **Full Alignment on Core Flows:** Every major goal and quality in `docs/i_star_models/`—especially the ethical fail-safe (`Query Certification Registry` + `Refer to Compliance Review` -> `Fault Tolerance`)—is present in `product-listing.bpmn` through `Task_VerifyAPI`, `BoundaryError_API`, `BoundaryTimer_API`, and `Task_ManualReview`.
* **Ready for Task 2:** Because `Task_VerifyAPI` (`io.camunda:http-json:1`) and `Task_UpdateStatus` (`update-db-service`) are already separated as service tasks, the Task 2 backend services and extended `Form_ProductDetails` fields can be plugged in without redesigning the BPMN flows.
