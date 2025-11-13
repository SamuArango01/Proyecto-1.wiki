# 🚗 Car2Data – Deliverable 4: PMV & Documentation

---

## 📋 Table of Contents
1. [[Project Requirements](https://claude.ai/chat/6a2dd25d-c495-40e3-8739-7bce03812c48#1-project-requirements)](#1-project-requirements)
2. [[System Design](https://claude.ai/chat/6a2dd25d-c495-40e3-8739-7bce03812c48#2-system-design)](#2-system-design)
3. [[Usability Analysis](https://claude.ai/chat/6a2dd25d-c495-40e3-8739-7bce03812c48#3-usability-analysis)](#3-usability-analysis)
4. [[Repository](https://claude.ai/chat/6a2dd25d-c495-40e3-8739-7bce03812c48#4-repository)](#4-repository)
5. [[Demonstration Video](https://claude.ai/chat/6a2dd25d-c495-40e3-8739-7bce03812c48#5-demonstration-video)](#5-demonstration-video)
6. [[Project Management](https://claude.ai/chat/6a2dd25d-c495-40e3-8739-7bce03812c48#6-project-management)](#6-project-management)

---

## 🧩 1. Project Requirements

### Functional Requirements

| ID | Requirement Description | Developed | Sprint |
|---|---|---|---|
| FR01 | The system MUST allow authenticated users to upload vehicle ownership PDF documents (max 10 MB for citizens, 50 MB for processors). | ✅ Yes | 1 |
| FR02 | The system MUST automatically process uploaded PDFs using AI to extract relevant data (plate, VIN, owner, model, year, etc.). | ✅ Yes | 2 |
| FR03 | The system MUST show a preview interface for users to review, edit, and validate extracted data. | ✅ Yes | 2 |
| FR04 | The system MUST auto‑fill official documents using validated data for the selected procedure. | ✅ Yes | 3 |
| FR05 | The system MUST generate downloadable and printable documents that meet government standards. | ✅ Yes | 2–3 |
| FR06 | The system MUST detect and correct common errors in extracted PDF data. | ❌ No | – |
| FR07 | The system MUST manage users securely (login, password recovery, profile updates). | ✅ Yes | 2 |
| FR08 | The system MUST classify users (citizen or admin) and adapt the interface accordingly. | ✅ Yes | 2 |
| FR09 | The system MUST maintain a searchable document history per user for 2 years. | ✅ Yes | 3 |
| FR10 | The system MUST display non‑intrusive notifications for process updates. | ✅ Yes | 2 |
| FR11 | Administrators MUST manage users, logs, and system settings. | ❌ No | – |
| FR12 | The system MUST validate PDF authenticity and structure. | ✅ Yes | 2 |
| FR13 | The system MUST generate multiple administrative document types (mandate, forms, contracts). | ✅ Yes | 3 |
| FR14 | The system MUST restrict permissions by role. | ❌ No | – |
| FR15 | The system MUST support PDF and DOCX downloads maintaining official structure. | ❌ No | – |
| FR16 | The system MUST ensure data security and privacy (encryption, access control, auditing). | ✅ Yes | 4 |
| FR17 | The system MUST maintain document version history for 7 years. | ✅ Yes | 4 |

### Requirements Summary
- **Total Requirements:** 17
- **Implemented:** 13 (76.5%)
- **Pending:** 4 (23.5%)

---

## 🏗️ 2. System Design

### ⚙️ 2.1 Deployment View
<img width="1600" height="723" alt="image" src="https://github.com/user-attachments/assets/7d9642c0-f77e-4e46-87d0-1574d375f9fb" />


### 🧩 2.2 Implementation View
<img width="884" height="507" alt="image" src="https://github.com/user-attachments/assets/a973d4f5-6248-4a7d-9124-77e3b8253989" />

### 🗄️ 2.3 Data Model
<img width="658" height="650" alt="image" src="https://github.com/user-attachments/assets/814ca475-2877-46e8-ad20-003fab3b010d" />

---

## 👥 3. Usability Analysis

### Improvements Based on User Feedback

| Observation | Suggested Improvement | Implemented |
|---|---|---|
| The Auction Data field when you are viewing the information that was extracted on the ownership card. It doesn't really exist on a property card  | Remove that field and exclude it from extraction. | ✅ Yes |
| When the buyer's data is being filled in manually, it must be validated that all the fields are filled in | Add mandatory field validation. | ✅ Yes |
| The serial number that was previously extracted is not being carried. At the time of filling out the form  | Ensure data consistency across forms. | ✅ Yes |
| Cannot edit generated documents. | Add Edit button linking back to generator. | ✅ Yes |
| City/series errors in sales contract. | Fix template data mapping. | ✅ Yes |
| Landing page lacks user trust. | Redesign with clearer and friendlier layout. | ✅ Yes |
| There is a field on the page where the document is uploaded that is called name, the idea is that it stops being called that and tells the user that there they must put the license plate number of the vehicle for which they are generating the documents  | Update the name of that field and Change to "License Plate Number." | ✅ Yes |


### Summary
- **Total Issues Identified:** 7
- **Resolved:** 7 (100%)

---

## 💻 4. Repository

**Platform:** GitHub

**Repository URL:**https://github.com/SamuArango01/Proyecto-1**

**Deployment:** AWS
<img width="1918" height="1033" alt="image" src="https://github.com/user-attachments/assets/d5e65c02-16a4-4a77-8683-af39e5da0c73" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a3f868f2-e323-4cc2-8f89-c2828522147a" />


---

## 🎥 5. Demonstration Video

**Video URL:**https://eafit-my.sharepoint.com/:v:/g/personal/efcortesr_eafit_edu_co/ETl23dZMHWpLunccNplEKCsBEciFcqysFxozeX8cWspaNg?e=aPfhk7*


---

## 🗂️ 6. Project Management

### 📝 6.1 Backlog
*(https://github.com/users/SamuArango01/projects/5)*





