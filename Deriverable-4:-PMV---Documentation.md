🚗 Car2Data – Deliverable 4: PMV & Documentation

---

🧩 1. Project Requirements
ID	Requirement Description	Developed	Sprint
FR01	The system MUST allow authenticated users to upload vehicle ownership PDF documents (max 10 MB for citizens, 50 MB for processors).	✅ Yes	1
FR02	The system MUST automatically process uploaded PDFs using AI to extract relevant data (plate, VIN, owner, model, year, etc.).	✅ Yes	2
FR03	The system MUST show a preview interface for users to review, edit, and validate extracted data.	✅ Yes	2
FR04	The system MUST auto‑fill official documents using validated data for the selected procedure.	✅ Yes	3
FR05	The system MUST generate downloadable and printable documents that meet government standards.	✅ Yes	2–3
FR06	The system MUST detect and correct common errors in extracted PDF data.	❌ No	–
FR07	The system MUST manage users securely (login, password recovery, profile updates).	✅ Yes	2
FR08	The system MUST classify users (citizen or admin) and adapt the interface accordingly.	✅ Yes	2
FR09	The system MUST maintain a searchable document history per user for 2 years.	✅ Yes	3
FR10	The system MUST display non‑intrusive notifications for process updates.	✅ Yes	2
FR11	Administrators MUST manage users, logs, and system settings.	❌ No	–
FR12	The system MUST validate PDF authenticity and structure.	✅ Yes	2
FR13	The system MUST generate multiple administrative document types (mandate, forms, contracts).	✅ Yes	3
FR14	The system MUST restrict permissions by role.	❌ No	–
FR15	The system MUST support PDF and DOCX downloads maintaining official structure.	❌ No	–
FR16	The system MUST ensure data security and privacy (encryption, access control, auditing).	✅ Yes	4
FR17	The system MUST maintain document version history for 7 years.	✅ Yes	4

---

🏗️ 2. System Design
⚙️ 2.1 Deployment View


🧩 2.2 Implementation View


🗄️ 2.3 Data Model

---

👥 3. Usability Analysis
Observation	Suggested Improvement	Implemented
The Auction Data field appears unnecessarily.	Remove that field and exclude it from extraction.	✅ Yes
Manual buyer info lacks validation.	Add mandatory field validation.	✅ Yes
Serial number not transferred to form.	Ensure data consistency across forms.	✅ Yes
Cannot edit generated documents.	Add Edit button linking back to generator.	✅ Yes
City/series errors in sales contract.	Fix template data mapping.	✅ Yes
Landing page lacks user trust.	Redesign with clearer and friendlier layout.	✅ Yes
Upload field label unclear (“name”).	Change to “License Plate Number.”	✅ Yes

---

💻 4. Repository
Platform: GitHub

---

🎥 5. Demonstration Video




🗂️ 6. Project Management
📝 6.1 Backlog


📅 6.2 Weekly Meetings


🔄 6.3 Retrospective