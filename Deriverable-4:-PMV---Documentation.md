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


### 🧩 2.2 Implementation View


### 🗄️ 2.3 Data Model
<img width="658" height="650" alt="image" src="https://github.com/user-attachments/assets/814ca475-2877-46e8-ad20-003fab3b010d" />


---

<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">👥 3. Usability Analysis</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Improvements Based on User Feedback</h3>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
# | Observation | Suggested Improvement | Priority | Implemented | Sprint | Impact
-- | -- | -- | -- | -- | -- | --
1 | The Auction Data field appears unnecessarily in the extraction form | Remove that field and exclude it from AI extraction process | High | ✅ Yes | 3 | Reduced user confusion and simplified data entry
2 | Manual buyer info lacks validation, allowing incomplete or incorrect data | Add mandatory field validation with proper format checks (email, phone, ID) | High | ✅ Yes | 3 | Improved data quality and reduced errors
3 | Serial number not transferred to form automatically | Ensure data consistency across all generated forms and templates | Medium | ✅ Yes | 3 | Enhanced user experience and data integrity
4 | Cannot edit generated documents after creation | Add "Edit" button linking back to data editor/generator | High | ✅ Yes | 4 | Increased flexibility and reduced document regeneration
5 | City/series errors in sales contract generation | Fix template data mapping and field binding | High | ✅ Yes | 3 | Ensured document accuracy and compliance
6 | Landing page lacks user trust and professional appearance | Redesign with clearer value proposition, friendlier layout, and trust indicators | Medium | ✅ Yes | 2 | Improved first impression and user confidence
7 | Upload field label unclear showing generic "name" placeholder | Change label to "License Plate Number" for better clarity | Low | ✅ Yes | 2 | Enhanced usability and reduced user errors

</pre>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Usability Testing Metrics</h3>
<h4 class="text-base font-bold text-text-100 mt-1">Test Participants</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Total Participants:</strong> 12</li>
<li class="whitespace-normal break-words"><strong>Citizens:</strong> 8</li>
<li class="whitespace-normal break-words"><strong>Administrative Processors:</strong> 4</li>
<li class="whitespace-normal break-words"><strong>Age Range:</strong> 25-55 years</li>
<li class="whitespace-normal break-words"><strong>Technical Proficiency:</strong> Mixed (beginner to advanced)</li></ul><!--EndFragment-->
</body>
</html>

### Summary
- **Total Issues Identified:** 7
- **Resolved:** 7 (100%)

---

## 💻 4. Repository

**Platform:** GitHub

**Repository URL:** *[Add repository link]*

---

## 🎥 5. Demonstration Video

**Video URL:**https://eafit-my.sharepoint.com/:v:/g/personal/efcortesr_eafit_edu_co/ETl23dZMHWpLunccNplEKCsBEciFcqysFxozeX8cWspaNg?e=aPfhk7*


---

## 🗂️ 6. Project Management

### 📝 6.1 Backlog
*(https://github.com/users/SamuArango01/projects/5)*





