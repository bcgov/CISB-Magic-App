# Backpack Item Inventory Solution v1.0 Scope & Requirements  
**Document Version:** 2.5  
**Last Updated:** Aug 25, 2025  

---

## Introduction  
The Backpack and Fire Item Inventory Form is submitted by Community Integration Services Branch (CISB) staff to report on items added or removed from the inventory. Currently, updates are submitted via CHEFS Form (version 13) and data is collected in the backend through Microsoft Excel.  

---

## Purpose  
This project will modernize and replace the current CHEFS system with a centralized solution, delivering several key improvements:  

- **Inventory visibility and budget management** – Users will be able to view stock levels in real time, identify low inventory at a glance, and make redistribution or ordering decisions. Privileged users such as supervisors and assistant supervisors will also have direct access to their team’s data, enabling them to track system usage, exercise expense authority, and make informed budget decisions.  
- **Cross-platform data entry** – A mobile app and website accessible on iPhones, Surface Pros, and Windows laptops will enable both field and office staff to interact with the system seamlessly across devices.  
- **Role-based access and accountability** – Tailored permissions and enhanced data capture will ensure the right people can perform the right actions, while enabling traceability and accountability across all inventory transactions.  
- **Long-term data integration** – The solution is designed to integrate seamlessly with the future Data Tool, contributing to CISB’s broader centralized data management goals.  

---

## Platforms and Supported Devices  
The solution will comprise three core elements, each designed to work on devices currently used by CISB staff:  

- **Mobile app** – iPhone  
- **Website** – Laptops (Windows devices), Tablets (Surface Pro)  
- **Reporting Suite** – Laptops (Windows devices), Tablets (Surface Pro)  

The mobile app and website will be used exclusively for data entry, while the reporting suite will be used exclusively for data visualization and reporting.  

---

## End Users  
The solution will be used by the following CISB user groups, with each group having access only to the components relevant to their role:  

- **Community Integration Specialists (CI Specialists)** – *Mobile app and website*  
  CI Specialists work in locations around the province. In more rural regions (i.e., North, Interior and Northern Vancouver Island) many work alone or long distances away from their supervisor or assistant supervisor.  

- **Supervisors and Assistant Supervisors** – *Mobile app, website and reporting suite*  
  Oversee CI Specialists and hold expense authority for their team.  

- **Admin and Asset Administrators (AAA’s)** – *Mobile app, website and reporting suite*  
  Three AAA’s providing administrative support to the regions that the corresponding manager oversees.  

- **Managers of Service Delivery** – *Mobile app, website and reporting suite*  
  Three managers responsible for regional management of CISB and provide support to supervisors.  

- **Executive Director, Directors, Performance, Partnerships, Practice (3P) team** – *Reporting suite*  
  Responsible for program oversight and providing written reports/updates as needed.  

---

## Supported Functionality  
The first six listed below are only available via the mobile app and website for applicable user groups.  
The final one, **View Reports and Dashboards**, is only available via the Reporting Suite.  

1. **Add Items**  
   - *Description*: Records when an order/shipment arrives from a supplier, another office, or when previously removed items are returned to storage.  
   Users will be able to upload a shipping receipt when receiving orders from OSB.  
   - *Inventory Impact*: Increases product inventory at that office.  

2. **Remove Items**  
   - *Description*: Records when products are taken out of an office’s inventory for distribution in the field or redistribution to another office.  
   - *Inventory Impact*: Decreases product inventory at that office.  

3. **Record on Behalf of Others**  
   - *Description*: Allows authorised users to log Add or Remove actions in the system under another staff member’s name (e.g., recording on behalf of a CI Specialist).  
   - *Note*: This action cannot be used for Add Items when receiving an order from OSB or another office.  
   - *Inventory Impact*: Adds or subtracts from inventory depending on the action recorded.  

4. **Record an Inventory Count**  
   - *Description*: Records a physical count of products in office storage for later reconciliation.  
   - *Inventory Impact*: None. Recording a count does not change system inventory levels.  

5. **Reconcile Inventory Count**  
   - *Description*: Compares system inventory with the latest recorded physical count. Authorized users can accept or reject the count.  
   - *Inventory Impact*: If accepted, updates system inventory to match the recorded count. If rejected, no change.  

6. **View Audit Logs**  
   - *Description*: Provides authorized users with a chronological record of all 5 inventory actions above (e.g., which user performed an action, when it occurred, and what values were recorded).  
   - *Inventory Impact*: None.  

7. **View Reports and Dashboards**  
   - *Description*: Provides authorized users with access to interactive dashboards for monitoring inventory trends and levels across offices.  
   - *Inventory Impact*: None.  

---

## Role-Based Access  
Each user type will have a customized interface and a subset of the above functionality based on the following table:  

| Action / Permission         | CI Specialist | Supervisor, Assistant Supervisor | AAA | Manager of Service Delivery | Executive Director, Director, 3P Team |
|-----------------------------|---------------|----------------------------------|-----|-----------------------------|---------------------------------------|
| **Add Items**               | ✅            | ✅                               | ✅  | ✅                          | ❌                                    |
| **Remove Items**            | ✅            | ✅                               | ✅  | ✅                          | ❌                                    |
| **Record on Behalf of Others** | ❌         | ✅                               | ✅  | ✅                          | ❌                                    |
| **Record an Inventory Count** | ✅          | ✅                               | ✅  | ✅                          | ❌                                    |
| **Reconcile Inventory Count** | ❌          | ✅                               | ❌  | ✅                          | ❌                                    |
| **View Audit Logs**         | ❌            | ✅                               | ✅  | ✅                          | ❌                                    |
| **View Reports and Dashboards** | ❌        | ✅                               | ✅  | ✅                          | ✅                                    |

---

## Location-Based Access  
Alongside role-based access, users will also be restricted by location scope. Locations in the system are structured as **regions → teams → offices**. There are 5 regions, which are divided into 11 teams, containing 89 offices in total.  

- **CI Specialists, Supervisors, Assistant Supervisors** – limited to offices within their team. They can only perform allowed actions for those offices.  
- **Managers of Service Delivery and AAAs** – limited to offices within their region. They can only perform allowed actions for those offices.  

---

## Reporting Suite  
Interactive dashboards (e.g., on Power BI) will enable monitoring of real-time inventory levels for each product and category across all offices in the province. These visualizations will help leadership and the administrative support team to quickly assess stock availability, identify low inventory, understand who is using the system and make informed redistribution or ordering decisions.  

Dashboard development, planning, and design will occur in parallel with the software development process.  

---

## Data Points  
These are the main data fields we expect to capture for each transaction. The exact list may be refined during development:  

- **Transaction details** – type of action (Receive, Remove, Return, Redistribute, Inventory Reconciliation), date/time, quantity, product, and category.  
- **User details** – role (e.g., CI Specialist, AAA, Supervisor, Manager), the user recording the action, and the person who physically performed it (if different).  
- **Location details** – office number and team associated with the transaction.  
- **Additional reconciliation data** – for inventory reconciliation action, physical count, reason code, and optional notes.  

*Note: Certain fields will be filled automatically based on the logged-in user’s profile to reduce manual data entry.*  

---

## Timelines  
Development will begin in **September 2025** and the estimated completion timeline for this solution (v1.0) is between **Mar 2 – Jun 1, 2026 (6–9 months)**.  

*Note: This estimate covers development work only. Additional time will be required for testing and releasing the mobile app and website.*  

Communications and end-user training (e.g., for CI Specialists) fall under the responsibility of CISB and are outside the scope and timeline of the application build.  

---

## Ideas for Future Iterations (Beyond v1.0)  
The following is outside the scope and timeline of v1.0 and is provided for future planning purposes only:  

- Low stock alert notifications to select users.  
- Extend this same solution to onboard OSB staff as well so that they can track inventory through this one tool while sending/fulfilling orders for every office.  
- Automated ordering as soon as inventory levels fall below a pre-configured threshold.  