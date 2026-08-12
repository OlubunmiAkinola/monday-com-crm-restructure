Monday.com CRM Restructure — Leads Board, Deals Pipeline, Automations & Reporting Dashboards

Overview
A complete ground-up CRM rebuild on monday.com for a 
growing events and sales business. The client was running 
a fragmented, bucket-based lead system across multiple 
boards doing the same job — with no standardised 
qualification process, no cross-board visibility, and 
no reliable reporting on where leads came from or 
what happened to them.

**Result: One unified, automated CRM system replacing 
the fragmented setup — with a clean leads-to-deals 
pipeline, automated cross-board workflows, a 
standardised discovery call process, and three 
reporting dashboards giving Marketing, Sales, and 
Activity visibility in real time.**

---

The Problem
- Multiple boards running the same job — 
  fragmented and inconsistent
- No unified lead status tracking from 
  New Lead through to Closed Lost
- No mandatory reason captured when a lead 
  was marked as lost — data was disappearing
- Leads manually duplicated into the deals 
  pipeline with no automation
- Two website enquiry forms feeding the CRM 
  with no structured field mapping
- No standardised discovery call process — 
  reps using free-text notes with nothing reportable
- No reliable reporting for Marketing, Sales, 
  or Activity performance

---

The Solution
A fully restructured monday.com CRM built across 
two connected boards — Leads and Deals — with 
cross-board automations, structured workflows, 
website form integration, and three reporting 
dashboards.

---

System Architecture

Board 1: Unified Leads Board
Replaced all fragmented boards with one structured 
leads board using Groups to represent lifecycle stages:

**Groups:**
- New Leads
- Active
- Qualified
- Unqualified

**Columns Built:**

| Column | Type | Purpose |
|--------|------|---------|
| Full Name | Text | Primary identifier |
| Company | Text | Organisation name |
| Email | Email | Contact |
| Phone | Phone | Contact |
| Lead Status | Status | New Lead → Qualified → Contract Sent → Closed Lost |
| Lead Source | Dropdown | Paid Social, Paid Search, Organic, Referral, Direct |
| Event Interest | Dropdown | Glasgow, Manchester, Dubai, Webinar, Other |
| Qualification Notes | Long Text | Discovery call findings |
| Estimated Value | Numbers / Currency | Pipeline value |
| Closed Lost Reason | Dropdown | Mandatory — Budget, Timing, Competitor, No Need, Other |
| Qualified Date | Date | Auto-set when status reaches Qualified |
| Assigned Rep | People | Owner of the lead |
| Last Activity | Date | Most recent touchpoint |
| Discovery Call Complete | Checkbox | Confirmation of qualification step |

**Closed Lost Reason Logic:**
Automation triggers when lead status changes to 
Closed Lost — prompting the rep to complete the 
reason dropdown before the item can be archived. 
Prevents data loss on every lost lead.

---

Board 2: Deals Pipeline
A separate high-stakes board that only receives 
leads once a contract has been sent. Populated 
entirely through automation — no manual entry.

**Deal Stages:**
Contract Sent → Verbal Commitment → 
Deposit Received → Closed Won → Closed Lost

**Columns Built:**

| Column | Type | Purpose |
|--------|------|---------|
| Deal Name | Text | Auto-populated from lead name |
| Linked Lead | Connect Boards | Two-way link to original lead record |
| Lead Source | Mirror | Pulled live from Leads board |
| Event Interest | Mirror | Pulled live from Leads board |
| Deal Value | Currency | Contract value |
| Deal Stage | Status | Tracks progression through pipeline |
| Close Date | Date | Expected or actual close date |
| Closed Lost Reason | Dropdown | Mandatory at deal lost stage |
| Assigned Rep | People | Deal owner |
| Probability % | Numbers | Win likelihood for forecasting |

---

Automations Built

Automation 1 — Lead to Deal Creation

TRIGGER: Lead status changes to "Contract Sent"
ACTION: Create new item on Deals board
→ Carry over: Lead name, source, event,
value, assigned rep, contact details
→ Connect boards: Link deal back to
original lead record
→ Notify: Assigned rep that deal
has been created


Automation 2 — Closed Lost Reason Prompt (Leads Board)

TRIGGER: Lead status changes to "Closed Lost"
ACTION: Notify assigned rep with prompt to
complete the Closed Lost Reason dropdown
before moving to Unqualified group


Automation 3 — Closed Lost Reason Prompt (Deals Board)

TRIGGER: Deal stage changes to "Closed Lost"
ACTION: Notify assigned rep with mandatory
prompt to complete deal lost reason


Automation 4 — Qualified Date Stamp

TRIGGER: Lead status changes to "Qualified"
ACTION: Set Qualified Date column to today's date
automatically — enables Time to Qualify
(TTQ) reporting


 Automation 5 — Discovery Call Reminder

TRIGGER: Lead status changes to "Active"
ACTION: Create a task for the assigned rep to
complete a discovery call within
2 business days


---

 Discovery Call Workflow
Replaced free-text notes with a structured, 
reportable discovery call template embedded 
into the activity workflow.

**Structured Fields (Reportable):**

| Field | Type | Options |
|-------|------|---------|
| Budget Confirmed | Dropdown | Yes / No / Unclear |
| Budget Range | Dropdown | Under £5k / £5k–£15k / £15k+ |
| Primary Pain Point | Dropdown | Lead Gen / Brand / Events / Other |
| Decision Maker Present | Dropdown | Yes / No |
| Timeline to Decision | Dropdown | This Month / This Quarter / 6+ Months |
| Event Interest Confirmed | Dropdown | Glasgow / Manchester / Dubai / Webinar |
| Next Step Agreed | Dropdown | Proposal / Demo / Follow-up Call / No Fit |
| Lead Score | Numbers | 1–10 rating |

Because every field is structured — not free text — 
the data is reportable across all reps and 
all discovery calls.

---

Website Form Integration

Form 1: General Enquiry Form
Re-mapped all form fields to the new Unified Leads 
board columns. Lead source set to field that 
identifies the submission origin.

Form 2: Event-Specific Showcase Form
Pre-populates the Event Interest field based on 
which page the form is submitted from — using a 
hidden field that maps to the exact label in the 
Event Interest dropdown column.

**Integration Method:**
Both forms are build on Monday CRM.

---

 Email Automation & History

 Automated Sequences
monday.com CRM Sequences configured to trigger 
follow-up email series based on lead status changes:
- New Lead created → Day 1, Day 3, Day 7 
  follow-up sequence
- No response after sequence → Status updated 
  to Nurture automatically

Email History Storage
Emails & Activities app configured against 
every lead and deal record — storing:
- Subject line
- Send time
- Campaign trigger
- Inbound and outbound email content
- Full email timeline per lead

---

Reporting Dashboards

Dashboard 1: Marketing Performance
**Purpose:** Track where leads come from and 
how they convert

**Widgets:**
- Leads by Source (Bar chart)
- Leads by Event Interest (Pie chart)
- Lead volume over time (Line chart)
- Source-to-Qualified conversion rate
- Revenue attribution by source

Dashboard 2: Sales Performance
**Purpose:** Track deal health and rep performance

**Widgets:**
- Deals by stage (Battery widget)
- Win rate by rep (Chart widget)
- Average deal value
- Revenue forecast (Deal value x probability)
- Closed Won vs Closed Lost by rep
- Time to close by rep

Dashboard 3: Activity Performance
**Purpose:** Track rep activity and productivity

**Widgets:**
- Calls, emails, and meetings per rep
- Tasks completed vs overdue
- Discovery calls completed this week
- Activity-to-conversion ratio
- Lead response time by rep

---

Results
- One unified CRM replacing multiple 
  fragmented boards
- Zero leads lost without a documented 
  closed lost reason
- Deals pipeline auto-populated from leads 
  — no manual duplication
- Standardised discovery call process 
  across all reps — fully reportable
- Website forms integrated cleanly with 
  correct field mapping
- Three reporting dashboards giving 
  real-time visibility to Marketing, Sales, 
  and Activity teams

---

 Tools Used
- monday.com (boards, automations, dashboards, 
  Emails & Activities app,forms)
- monday.com CRM Sequences (email automation)
- Zapier (website form integration where applicable)
- Website form platform (Typeform / WPForms — 
  client environment)

---

 Screenshots
> Add the Unified Leads board screenshot here
> Add the Deals pipeline board screenshot here
> Add the cross-board automation setup screenshot
> Add the Marketing dashboard screenshot
> Add the Sales dashboard screenshot
> Add the Activity dashboard screenshot
> Add the discovery call workflow screenshot

---

 Certifications
This project was built using skills validated by:
- Certified monday.com CRM Specialist
- Make Basics Certification — Make Academy, 2026
- Certified Airtable Builder — Airtable, 2026

---

Approach Decisions

Event Board Structure: Dropdown vs Connected Board
**Decision: Dropdown for up to 15 events. 
Connected Board for 20+ events.**

For this client's current event list 
(Glasgow, Manchester, Dubai, Webinar) — 
a dropdown column was the right choice. 
It is fast to update, easy to filter, 
and sufficient for reporting at this scale.

If the event portfolio grows beyond 15 events 
a Connected Board becomes necessary — enabling 
event-specific reporting, capacity tracking, 
and event-level pipeline attribution.

Lead Source Tracking
Dropdown column with locked options rather than 
free text. This ensures consistent categorization 
across all reps and makes source-to-revenue 
attribution reporting reliable.

---
Watch the walk-through video here: https://youtu.be/lpRsBGLykIA




 Key Takeaway
A CRM is only as useful as the data inside it. 
Fragmented boards, free-text notes, and missing 
closed lost reasons do not just create an 
organizational problem — they make it impossible 
to know which marketing channels drive revenue, 
which reps are performing, and why deals are 
being lost.

This rebuild turned a chaotic, unreliable system 
into a single source of truth that the whole 
revenue team operates from.

---

*Built by Olubunmi Akinola — AI-Powered Operations Specialist*  
*[LinkedIn](your-linkedin-url) | aoluwabunmilofe@yahoo.com*  
*[GitHub](your-github-url) | [Portfolio](your-portfolio-url)*
