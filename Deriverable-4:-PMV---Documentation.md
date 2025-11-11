<html>
<body>
<!--StartFragment--><h1 class="text-2xl font-bold mt-1 text-text-100">🚗 Car2Data – Deliverable 4: PMV &amp; Documentation</h1>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">📋 Table of Contents</h2>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><a class="underline" href="#1-project-requirements">Project Requirements</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#2-system-design">System Design</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#3-usability-analysis">Usability Analysis</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#4-repository">Repository</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#5-demonstration-video">Demonstration Video</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#6-project-management">Project Management</a></li>
</ol>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">🧩 1. Project Requirements</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Functional Requirements</h3>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
ID | Requirement Description | Developed | Sprint
-- | -- | -- | --
FR01 | The system MUST allow authenticated users to upload vehicle ownership PDF documents (max 10 MB for citizens, 50 MB for processors). | ✅ Yes | 1
FR02 | The system MUST automatically process uploaded PDFs using AI to extract relevant data (plate, VIN, owner, model, year, etc.). | ✅ Yes | 2
FR03 | The system MUST show a preview interface for users to review, edit, and validate extracted data. | ✅ Yes | 2
FR04 | The system MUST auto‑fill official documents using validated data for the selected procedure. | ✅ Yes | 3
FR05 | The system MUST generate downloadable and printable documents that meet government standards. | ✅ Yes | 2–3
FR06 | The system MUST detect and correct common errors in extracted PDF data. | ❌ No | –
FR07 | The system MUST manage users securely (login, password recovery, profile updates). | ✅ Yes | 2
FR08 | The system MUST classify users (citizen or admin) and adapt the interface accordingly. | ✅ Yes | 2
FR09 | The system MUST maintain a searchable document history per user for 2 years. | ✅ Yes | 3
FR10 | The system MUST display non‑intrusive notifications for process updates. | ✅ Yes | 2
FR11 | Administrators MUST manage users, logs, and system settings. | ❌ No | –
FR12 | The system MUST validate PDF authenticity and structure. | ✅ Yes | 2
FR13 | The system MUST generate multiple administrative document types (mandate, forms, contracts). | ✅ Yes | 3
FR14 | The system MUST restrict permissions by role. | ❌ No | –
FR15 | The system MUST support PDF and DOCX downloads maintaining official structure. | ❌ No | –
FR16 | The system MUST ensure data security and privacy (encryption, access control, auditing). | ✅ Yes | 4
FR17 | The system MUST maintain document version history for 7 years. | ✅ Yes | 4

</pre>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Summary</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Total Issues Identified:</strong> 7</li>
<li class="whitespace-normal break-words"><strong>Resolved:</strong> 7 (100%)</li>
</ul>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">💻 4. Repository</h2>
<p class="whitespace-normal break-words"><strong>Platform:</strong> GitHub</p>
<p class="whitespace-normal break-words"><strong>Repository URL:</strong> <em>[Add repository link]</em></p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Repository Structure</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__Ywhj1" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M10 1.5C11.1097 1.5 12.0758 2.10424 12.5947 3H14.5C15.3284 3 16 3.67157 16 4.5V16.5C16 17.3284 15.3284 18 14.5 18H5.5C4.67157 18 4 17.3284 4 16.5V4.5C4 3.67157 4.67157 3 5.5 3H7.40527C7.92423 2.10424 8.89028 1.5 10 1.5ZM5.5 4C5.22386 4 5 4.22386 5 4.5V16.5C5 16.7761 5.22386 17 5.5 17H14.5C14.7761 17 15 16.7761 15 16.5V4.5C15 4.22386 14.7761 4 14.5 4H12.958C12.9853 4.16263 13 4.32961 13 4.5V5.5C13 5.77614 12.7761 6 12.5 6H7.5C7.22386 6 7 5.77614 7 5.5V4.5C7 4.32961 7.0147 4.16263 7.04199 4H5.5ZM12.54 13.3037C12.6486 13.05 12.9425 12.9317 13.1963 13.04C13.45 13.1486 13.5683 13.4425 13.46 13.6963C13.1651 14.3853 12.589 15 11.7998 15C11.3132 14.9999 10.908 14.7663 10.5996 14.4258C10.2913 14.7661 9.88667 14.9999 9.40039 15C8.91365 15 8.50769 14.7665 8.19922 14.4258C7.89083 14.7661 7.48636 15 7 15C6.72386 15 6.5 14.7761 6.5 14.5C6.5 14.2239 6.72386 14 7 14C7.21245 14 7.51918 13.8199 7.74023 13.3037L7.77441 13.2373C7.86451 13.0913 8.02513 13 8.2002 13C8.40022 13.0001 8.58145 13.1198 8.66016 13.3037C8.88121 13.8198 9.18796 14 9.40039 14C9.61284 13.9998 9.9197 13.8197 10.1406 13.3037L10.1748 13.2373C10.2649 13.0915 10.4248 13.0001 10.5996 13C10.7997 13 10.9808 13.1198 11.0596 13.3037C11.2806 13.8198 11.5874 13.9999 11.7998 14C12.0122 14 12.319 13.8198 12.54 13.3037ZM12.54 9.30371C12.6486 9.05001 12.9425 8.93174 13.1963 9.04004C13.45 9.14863 13.5683 9.44253 13.46 9.69629C13.1651 10.3853 12.589 11 11.7998 11C11.3132 10.9999 10.908 10.7663 10.5996 10.4258C10.2913 10.7661 9.88667 10.9999 9.40039 11C8.91365 11 8.50769 10.7665 8.19922 10.4258C7.89083 10.7661 7.48636 11 7 11C6.72386 11 6.5 10.7761 6.5 10.5C6.5 10.2239 6.72386 10 7 10C7.21245 10 7.51918 9.8199 7.74023 9.30371L7.77441 9.2373C7.86451 9.09126 8.02513 9 8.2002 9C8.40022 9.00008 8.58145 9.11981 8.66016 9.30371C8.88121 9.8198 9.18796 10 9.40039 10C9.61284 9.99978 9.9197 9.81969 10.1406 9.30371L10.1748 9.2373C10.2649 9.09147 10.4248 9.00014 10.5996 9C10.7997 9 10.9808 9.11975 11.0596 9.30371C11.2806 9.8198 11.5874 9.99989 11.7998 10C12.0122 10 12.319 9.81985 12.54 9.30371ZM10 2.5C8.89543 2.5 8 3.39543 8 4.5V5H12V4.5C12 3.39543 11.1046 2.5 10 2.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>car2data/
</span></span><span>├── frontend/
</span><span>├── backend/
</span><span>├── docs/
</span><span>├── tests/
</span><span>└── README.md</span></code></pre></div></div>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">🎥 5. Demonstration Video</h2>
<p class="whitespace-normal break-words"><strong>Video URL:</strong> <em>[Add video link]</em></p>
<p class="whitespace-normal break-words"><strong>Duration:</strong> <em>[Add duration]</em></p>
<p class="whitespace-normal break-words"><strong>Contents:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">System overview</li>
<li class="whitespace-normal break-words">User authentication flow</li>
<li class="whitespace-normal break-words">PDF upload and processing</li>
<li class="whitespace-normal break-words">Data extraction and validation</li>
<li class="whitespace-normal break-words">Document generation</li>
<li class="whitespace-normal break-words">Administrative features</li>
</ul>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">🗂️ 6. Project Management</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">📝 6.1 Backlog</h3>
<p class="whitespace-normal break-words"><em>[Add link to product backlog or include summary]</em></p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">📅 6.2 Weekly Meetings</h3>
<p class="whitespace-normal break-words"><em>[Add meeting schedule and notes]</em></p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">🔄 6.3 Retrospective</h3>
<h4 class="text-base font-bold text-text-100 mt-1">What Went Well</h4>
<p class="whitespace-normal break-words"><em>[Add retrospective insights]</em></p>
<h4 class="text-base font-bold text-text-100 mt-1">What Could Be Improved</h4>
<p class="whitespace-normal break-words"><em>[Add areas for improvement]</em></p>
<h4 class="text-base font-bold text-text-100 mt-1">Action Items</h4>
<p class="whitespace-normal break-words"><em>[Add action items for future sprints]</em></p>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">📊 Project Statistics</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Project Duration:</strong> 4 Sprints</li>
<li class="whitespace-normal break-words"><strong>Requirements Completed:</strong> 13/17 (76.5%)</li>
<li class="whitespace-normal break-words"><strong>Usability Issues Resolved:</strong> 7/7 (100%)</li>
<li class="whitespace-normal break-words"><strong>Team Size:</strong> <em>[Add team size]</em></li>
</ul>
<hr class="border-border-300 my-2">
<p class="whitespace-normal break-words"><strong>Document Version:</strong> 1.0<br>
<strong>Last Updated:</strong> November 11, 2025<br>
<strong>Next Review:</strong> <em>[Add date]</em></p><!--EndFragment-->
</body>
</html>🚗 Car2Data – Deliverable 4: PMV & Documentation

📋 Table of Contents

[Project Requirements](https://github.com/SamuArango01/Proyecto-1/wiki/Deriverable-4%3A-PMV---Documentation/_edit#1-project-requirements)
[System Design](https://github.com/SamuArango01/Proyecto-1/wiki/Deriverable-4%3A-PMV---Documentation/_edit#2-system-design)
[Usability Analysis](https://github.com/SamuArango01/Proyecto-1/wiki/Deriverable-4%3A-PMV---Documentation/_edit#3-usability-analysis)
[Repository](https://github.com/SamuArango01/Proyecto-1/wiki/Deriverable-4%3A-PMV---Documentation/_edit#4-repository)
[Demonstration Video](https://github.com/SamuArango01/Proyecto-1/wiki/Deriverable-4%3A-PMV---Documentation/_edit#5-demonstration-video)
[Project Management](https://github.com/SamuArango01/Proyecto-1/wiki/Deriverable-4%3A-PMV---Documentation/_edit#6-project-management)


🧩 1. Project Requirements
Functional Requirements
IDRequirement DescriptionDevelopedSprintFR01The system MUST allow authenticated users to upload vehicle ownership PDF documents (max 10 MB for citizens, 50 MB for processors).✅ Yes1FR02The system MUST automatically process uploaded PDFs using AI to extract relevant data (plate, VIN, owner, model, year, etc.).✅ Yes2FR03The system MUST show a preview interface for users to review, edit, and validate extracted data.✅ Yes2FR04The system MUST auto‑fill official documents using validated data for the selected procedure.✅ Yes3FR05The system MUST generate downloadable and printable documents that meet government standards.✅ Yes2–3FR06The system MUST detect and correct common errors in extracted PDF data.❌ No–FR07The system MUST manage users securely (login, password recovery, profile updates).✅ Yes2FR08The system MUST classify users (citizen or admin) and adapt the interface accordingly.✅ Yes2FR09The system MUST maintain a searchable document history per user for 2 years.✅ Yes3FR10The system MUST display non‑intrusive notifications for process updates.✅ Yes2FR11Administrators MUST manage users, logs, and system settings.❌ No–FR12The system MUST validate PDF authenticity and structure.✅ Yes2FR13The system MUST generate multiple administrative document types (mandate, forms, contracts).✅ Yes3FR14The system MUST restrict permissions by role.❌ No–FR15The system MUST support PDF and DOCX downloads maintaining official structure.❌ No–FR16The system MUST ensure data security and privacy (encryption, access control, auditing).✅ Yes4FR17The system MUST maintain document version history for 7 years.✅ Yes4
Requirements Summary

Total Requirements: 17
Implemented: 13 (76.5%)
Pending: 4 (23.5%)


🏗️ 2. System Design
⚙️ 2.1 Deployment View
[Add deployment architecture diagram and description]
🧩 2.2 Implementation View
[Add implementation architecture diagram and description]
🗄️ 2.3 Data Model
[Add database schema and entity relationship diagram]

👥 3. Usability Analysis
Improvements Based on User Feedback
ObservationSuggested ImprovementImplementedThe Auction Data field appears unnecessarily.Remove that field and exclude it from extraction.✅ YesManual buyer info lacks validation.Add mandatory field validation.✅ YesSerial number not transferred to form.Ensure data consistency across forms.✅ YesCannot edit generated documents.Add Edit button linking back to generator.✅ YesCity/series errors in sales contract.Fix template data mapping.✅ YesLanding page lacks user trust.Redesign with clearer and friendlier layout.✅ YesUpload field label unclear ("name").Change to "License Plate Number."✅ Yes
Summary

Total Issues Identified: 7
Resolved: 7 (100%)


💻 4. Repository
Platform: GitHub
Repository URL: [Add repository link]
Repository Structure
car2data/
├── frontend/
├── backend/
├── docs/
├── tests/
└── README.md

🎥 5. Demonstration Video
Video URL: [Add video link]
Duration: [Add duration]
Contents:

System overview
User authentication flow
PDF upload and processing
Data extraction and validation
Document generation
Administrative features


🗂️ 6. Project Management
📝 6.1 Backlog
[Add link to product backlog or include summary]
📅 6.2 Weekly Meetings
[Add meeting schedule and notes]
🔄 6.3 Retrospective
What Went Well
[Add retrospective insights]
What Could Be Improved
[Add areas for improvement]
Action Items
[Add action items for future sprints]

📊 Project Statistics

Project Duration: 4 Sprints
Requirements Completed: 13/17 (76.5%)
Usability Issues Resolved: 7/7 (100%)
Team Size: [Add team size]


Document Version: 1.0
Last Updated: November 11, 2025
Next Review: [Add date]