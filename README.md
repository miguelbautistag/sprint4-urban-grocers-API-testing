# Urban Grocers – API QA Testing (Sprint 4)

🗓️ Project Details  
- Type: QA Bootcamp Project (TripleTen LatAm)  
- Execution Date: March 2025  
- Status: Completed and Approved
- Testing Type: Manual API QA – Test Design & Execution

---

# 📌 Project Overview  
This project focuses on **manual API quality assurance testing** for new functionalities in the Urban Grocers application.

The objective was to validate **backend requirements** for kit management and delivery services using structured QA artifacts such as **checklists and defect reports**, following real-world API testing practices.

Testing covered two main areas:
- Adding groceries to kits (POST /api/v1/kits/{id}/products) with limits on product lists.
- Checking Order and Go delivery availability and pricing (POST /order-and-go/v1/delivery).

Analysis included studying **apiDoc documentation** and designing tests for authentication, payloads, status codes, schemas, and edge cases.

---

# 🛠️ Tools & QA Techniques  
Tools Used:

- **Postman** – API request execution and validation
- **Google Sheets** – Test case design, checklists, and execution tracking
- **Jira** – Defect reporting and lifecycle management
- **apiDoc** – API documentation reference

---

# QA Techniques Applied:
- Checklist-based testing
- Positive and Negative scenarios
- Equivalence Class Partitioning (ECP)
- Boundary Value Analysis (BVA)
- Response validation (status codes, JSON schemas, response times)

---

# 🌍Test Environment
- **Postman Collections** – Simulated API calls against provided backend endpoints

---

# 📋Test Artifacts
The following QA artifacts were created, executed, and documented:

- **API Checklist – Kits & Delivery Endpoints**  
  Comprehensive checklist covering requirements for POST /api/v1/kits/{id}/products (product limits, quantities) and POST /order-and-go/v1/delivery (availability, pricing calculations). Includes positive/negative tests and edge cases.  
  Google Sheets: [https://docs.google.com/spreadsheets/d/1n11sBmK7OeetIV-aEC_RdM-HubFiDsoh/edit?usp=sharing&ouid=110773353333564353107&rtpof=true&sd=true](https://docs.google.com/spreadsheets/d/1n11sBmK7OeetIV-aEC_RdM-HubFiDsoh/edit?usp=sharing&ouid=110773353333564353107&rtpof=true&sd=true)

---

# 🐞Bug Reporting

All failed test cases were logged in **Jira**, following industry-standard defect reporting practices.

Each failed test includes a **linked Jira ticket ID** directly referenced in the test documentation.

Reported issues include:
- Invalid quantity/symbol handling returning unexpected status codes (e.g., 500 instead of 400)
- Payload validation errors
- Schema inconsistencies
- Response time and authentication defects

---

# 📊Test Metrics

- **Total Test Cases Executed:** 48
- **Passed:** 40
- **Failed:** 8
- **Bugs Reported:** 8
- **Critical Issues:** Invalid input handling, status code mismatches

---

# 📸Visual Evidence

- Postman requests/responses
<img width="905" height="812" alt="image" src="https://github.com/user-attachments/assets/954e5ce6-65f4-4453-be94-2651aacd5d03" />

  
- Jira bugs (also embedded in the Google Sheets)
<img width="1355" height="462" alt="image" src="https://github.com/user-attachments/assets/86381cc0-06a5-4995-8e28-780a38931c16" />


---

# 🎯Key Takeaways

- Effective detection of backend logic issues in new features
- Thorough coverage of API endpoints with real defect identification
- Practical experience in API documentation analysis and Postman scripting
- Emphasis on data integrity and error handling in e-commerce flows

---

## 🌐 Language Note (Important)

> ⚠️ **Documentation Language Notice**  
All test cases and bug reports for this project were originally created and delivered in **Spanish**, as required by the project guidelines at the time of execution.

To preserve authenticity and avoid misinterpretation, the original documents have been kept in Spanish.  
This README provides a **clear English summary** of the scope, execution, and results for international reviewers.
