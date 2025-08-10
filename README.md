# Agile QA Project – Sprint 1 (Portfolio)

## 📌 Overview
This project showcases **end-to-end QA documentation and testing** for an Agile Scrum sprint — covering **manual testing**, **API testing**, and **defect tracking**.  
It demonstrates how Jira, Google Sheets, and Postman can be integrated into a **realistic QA workflow** to deliver tested features from sprint planning to bug verification.

---

## 🛠 Tools & Technologies
| Tool | Purpose |
|------|---------|
| Jira | Backlog management, sprint tracking, defect logging |
| Google Sheets | Manual test case design & execution |
| Postman | API request creation & validation |
| Windows File System | Structured screenshot & evidence storage |

---

## 📂 Project Structure
00_README.pdf / .md ← Overview + links to Jira, Test Cases, Postman  
01_Login Functionality (AQP-1)  
02_Logout Functionality (AQP-2)  
03_Locked-Out User Error Message (AQP-3)  
04_Checkout – Required Field Error Messages (AQP-4)  
05_Checkout Page Performance (AQP-5)  
06_Checkout – Test Data Preparation (AQP-6)  
07_Logout Functionality Redirect Bug (AQP-7)  
08_Test Case Results Documentation (AQP-8)  
09_Forgot Password Flow (AQP-10)  
10_Checkout Process Functionality (AQP-13)  
06_Bug Submission API – Create Bug 201 (Positive)  
07_Bug Submission API – Negative Tests (400 & 422)  

---

## 📊 Test Case Documentation
**Spreadsheet:** [Sprint 1 Test Cases (Google Sheets)](https://docs.google.com/spreadsheets/d/12huWYGb31_dFpO6gH5jg1Ra2-hUlB11cW0ZgZGTdNmU/edit?gid=677269903#gid=677269903)  

| Test Case ID | Test Case Name                    | Jira Issue |
|--------------|-----------------------------------|------------|
| TC001        | Login Functionality               | AQP-1      |
| TC002        | Logout Functionality              | AQP-2      |
| TC003        | Locked-Out User Error Message     | AQP-3      |
| TC004        | Checkout – Missing Info           | AQP-4      |
| TC005        | Product Sorting                   | AQP-5      |
| TC006        | Checkout – Valid Info             | AQP-6      |
| TC007        | Add to Cart Bug                   | AQP-7      |
| TC008        | Forgot Password Flow              | AQP-8      |
| TC009        | Checkout Process Functionality    | AQP-13     |
| TC010        | Checkout Form Validation          | AQP-10     |

---

## 🔌 API Testing (Postman)
Two Postman collections were created and executed during Sprint 1:

1. **DummyJSON CRUD Demo**  
   - POST (Create)  
   - GET (Read)  
   - PUT (Full Update)  
   - PATCH (Partial Update)  
   - DELETE (Delete)

2. **Bug Submission API**  
   - Positive: Create Bug (201)  
   - Negative: 400 – Missing Title  
   - Negative: 422 – Invalid Severity  

> Screenshot evidence for each request is stored in the respective numbered folders.

---

## 📌 Jira Evidence

All Sprint 1 planning, execution, and defect tracking was managed in **Jira** under Epic **AQP-11 – Login Functionality – Swag Labs**.  
Since Jira’s public sharing requires login, recruiter-friendly screenshots are provided below.

---

### **Epic Overview**
📷 [View Screenshot – AQP-11 Epic Overview & Sprint 1 Issue List](0%20Portfolio%20Info/Jira_Evidence/01_Epic_Overview.png)  
Shows Epic description, sprint scope, child work items (stories & bug), and sprint completion status.

---

### **User Story Example**
📷 [AQP-1 – Login Functionality – Test Case Creation & Validation](0%20Portfolio%20Info/Jira_Evidence/02_AQP1_Login_Functionality.png)  
*User story with acceptance criteria for login validation, linked to TC001 in Google Sheets.*

---

### **Bug Report Example**
📷 [AQP-7 – Logout Functionality – Redirect Validation (Bug)](0%20Portfolio%20Info/Jira_Evidence/03_AQP7_Logout_Bug_Report.png)  
*Defect ticket with summary, steps to reproduce, expected vs actual results, severity, and priority; linked to TC002 in Google Sheets.*

---

> **Note:** Each user story includes:
> - **Clear acceptance criteria** for testability.
> - **Labels** for categorization (e.g., `login`, `negative_testing`, `checkout`, `bug`).
> - **Traceability** to manual test cases in Google Sheets and related defects in Jira.

---

## 📌 How to View the Project

1. **Open Epic Overview Screenshot**  
   - `0 Portfolio Info/Jira_Evidence/01_Epic_Overview.png`

2. **Review User Story Screenshot**  
   - `0 Portfolio Info/Jira_Evidence/02_AQP1_Login_Functionality.png`

3. **Review Bug Report Screenshot**  
   - `0 Portfolio Info/Jira_Evidence/03_AQP7_Logout_Bug_Report.png`

4. **Check Test Case Spreadsheet**  
   - [Google Sheets – Sprint 1 Test Cases](https://docs.google.com/spreadsheets/d/12huWYGb31_dFpO6gH5jg1Ra2-hUlB11cW0ZgZGTdNmU/edit?gid=677269903#gid=677269903)

5. **View Postman Collections**  
   - See `DummyJSON CRUD Demo.postman_collection.json`  
   - See `Bug Submission API - Sprint 1.postman_collection.json`
