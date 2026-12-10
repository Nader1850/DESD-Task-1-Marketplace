# DESD Task 1 - Enterprise Marketplace

**Module:** UFCFTR-30-3 - Distributed and Enterprise Software Development
**Selected Use Case:** Use Case 1 - Producer Product Listing and Inventory Management

## Team & Roles
Our group has successfully coordinated and divided the tasks across the sprints:
*   **Nader Uddin (Student ID: 24061972)**: Technical Lead (Camunda Automation, Operational BPMN design, Strategic BPMN, Repository Management).
*   **Muhammad Raza (Student ID: 25020179)**: Socio-Technical Modelling (i* SD and SR models) and LESP Evaluation.
*   **Imed Adjeneg (Student ID: 25013991)**: Traceability verification and Task 2 Integration documentation (Located in `/sprint3`).

## Repository Structure & Artefacts
*   **`business_process_analysis.md`**: Detailed analysis of the enterprise business processes, organisational responsibilities, and functional scope.
*   **`strategic-bpmn.bpmn`**: Strategic enterprise architecture. Provides a bird's-eye view of the internal and external stakeholders, clearly mapping their responsibilities and interactions.
*   **`product-listing.bpmn`**: Executable operational process. Includes Sub-Processes, Parallel Gateways, a REST Service Task (external API), and Boundary Timer/Error Events for exception handling.
*   **`inventory-management.bpmn`**: Executable operational process. Handles stock logic, includes a Sub-Process for restocking, and uses a Boundary Timer Event.
*   **`Form_ProductDetails.form`**: Camunda Form linked to the Product Listing process (captures product name, price, organic claim, etc.).
*   **`Form_Restock.form`**: Camunda Form linked to the Inventory Management process (captures restock quantity and reason).
*   **`/docs`**: Sprint planning, communication logs, and the i* SD/SR models.
*   **`/sprint3`**: Final sprint documentation, including the Task 2 Integration Plan and LESP/Traceability checks.

## Advanced BPMN Features Implemented (Sprint 3)
To meet enterprise-level requirements, the operational models include:
*   **Exception Handling:** Boundary Timer and Error Events catch external API failures (e.g., timeouts) and route the process to a Manual Certification Review. This ensures the system is **fail-safe** and ethically compliant.
*   **Complex Routing:** Parallel Gateways split the data validation process to simultaneously check user authorization and terms acceptance.
*   **Service & Interface Integration:** The REST Service Task communicates with an external certification API, while Camunda Forms provide the user interface for data entry.

## Legal, Ethical, Social, and Professional (LESP) Considerations
*   **Ethical & Legal:** The system prevents food fraud by ensuring organic claims are only published if verified by the external API. If the API fails, the system does not bypass the check; it escalates to manual review.
*   **Social:** Accessible Camunda Forms ensure local producers can easily manage their listings and stock without technical barriers.
*   **Professional:** Data privacy is maintained by only capturing essential variables. The repository provides a clear, auditable history of iterative development and team collaboration.

## How to Run the Artefacts
1. Open the `.bpmn` and `.form` files in **Camunda Modeler**.
2. Deploy to a local **Camunda 8 Run** engine (ensure both the BPMN and linked `.form` files are deployed together).
3. Access the **Tasklist** or **Processes** tab in your browser to execute the forms and interact with the processes.
