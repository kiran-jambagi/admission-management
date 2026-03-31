# EduMerge — Admission Management System

A fully functional web-based Admission Management & CRM system built as a single-file HTML application with zero dependencies (aside from Google Fonts).

---

## 🚀 Setup & Running

### Option 1: Open Directly (Simplest)
```bash
# Just open the file in any browser:
open index.html
# or double-click it in your file explorer
```

### Option 2: Local Dev Server (Recommended)
```bash
# Using Python (built-in, no install needed):
python3 -m http.server 8080
# Then visit: http://localhost:8080

# Or using Node.js (npx, no install needed):
npx serve .
# Then visit: http://localhost:3000
```

### Option 3: Deploy to GitHub Pages
1. Push this folder to a GitHub repo
2. Go to **Settings → Pages → Source → main branch → / (root)**
3. Access via `https://yourusername.github.io/repo-name/`

---

## 🏗️ Architecture

**Single-file HTML application** — all HTML, CSS, and JavaScript in one `index.html` file.

- **No backend required** — state is persisted in `localStorage`
- **No build step** — open and run instantly
- **No dependencies** — Google Fonts is the only external resource (optional)

---

## ✅ Features Implemented

### 2.1 Master Setup
| Feature | Status |
|---|---|
| Institution management (name, code, type, city) | ✅ |
| Campus management (linked to institution) | ✅ |
| Department management (code, head) | ✅ |
| Program/Branch setup (UG/PG, Regular/Lateral) | ✅ |
| Academic Year configuration (active/inactive) | ✅ |

### 2.2 Seat Matrix & Quota
| Feature | Status |
|---|---|
| Per-program quota configuration | ✅ |
| KCET / COMEDK / Management / NRI / SNQ quotas | ✅ |
| Real-time filled/remaining counter | ✅ |
| Block allocation when quota full | ✅ |
| Visual fill-rate progress bars | ✅ |
| Quota deletion blocked if seats are filled | ✅ |

### 2.3 Applicant Management
| Feature | Status |
|---|---|
| Applicant form (exactly 15 fields) | ✅ |
| Category (GM/SC/ST/OBC/EWS) | ✅ |
| Quota type, entry type, admission mode | ✅ |
| Qualifying exam marks | ✅ |
| Government allotment number | ✅ |
| Document status: Pending / Submitted / Verified | ✅ |
| Quick-view applicant detail modal | ✅ |

### 2.4 Admission Allocation
| Feature | Status |
|---|---|
| Government flow (allotment number → select quota → system check) | ✅ |
| Management flow (create applicant → select quota → allocate) | ✅ |
| Real-time quota availability display | ✅ |
| Seat lock on allocation | ✅ |
| Disabled button when quota full | ✅ |

### 2.5 Admission Confirmation
| Feature | Status |
|---|---|
| Auto-generated admission number | ✅ |
| Format: `INST/YEAR/COURSETYPE/DEPT/QUOTA/SEQ` | ✅ |
| Unique and immutable once generated | ✅ |
| Confirmation only when fee=Paid AND docs=Verified | ✅ |
| Admission slip / print view | ✅ |

### 2.6 Fee Status
| Feature | Status |
|---|---|
| Fee: Pending / Paid | ✅ |
| One-click "Mark Paid" from confirmations view | ✅ |
| Confirmation blocked until fee is Paid | ✅ |

### 2.7 Dashboard
| Feature | Status |
|---|---|
| Total intake vs admitted | ✅ |
| Quota-wise filled seats with progress bars | ✅ |
| Program-wise seat fill rates | ✅ |
| Pending documents list | ✅ |
| Fee pending count | ✅ |
| Recent admissions table | ✅ |

### User Roles
| Role | Access |
|---|---|
| **Admin** | Full access: all master setup + admissions |
| **Admission Officer** | Applicants + Seat Allocation + Confirmations + Dashboard |
| **Management** | Dashboard only (read-only) |

---

## 🔑 Key System Rules Enforced

1. **No overbooking** — `quota.filled < quota.total` is checked before every allocation
2. **Immutable admission number** — generated once, never overwritten
3. **Confirmation gate** — requires both `feeStatus === 'Paid'` AND `docStatus === 'Verified'`
4. **Quota counter** — incremented atomically on seat lock
5. **Quota deletion guard** — cannot delete a quota that has filled seats

---

## 🗺️ User Journeys

### Journey 1: System Setup (Admin)
```
Dashboard → Institutions → Add RVCE
          → Departments → Add CSE
          → Programs → Add B.Tech CSE (UG, Regular)
          → Seat Matrix → Add KCET:60, COMEDK:20, Management:20
```

### Journey 2: Government Admission
```
Applicants → Add Applicant (fill allotment number, select KCET quota)
Allocate → System checks KCET availability → Lock seat
Confirmations → Mark fee Paid → Mark docs Verified → Confirm → Admission number generated
```

### Journey 3: Management Admission
```
Applicants → Add Applicant (select Management quota)
Allocate → Check availability → Lock seat
Confirmations → Mark fee Paid → Confirm → Number generated
```

### Journey 4: Monitoring (Management role)
```
Switch to Management role → Dashboard shows filled seats, quota status, pending fees/docs
```

---

## 📸 Demo Data

The app seeds demo data on first load:
- **Institution**: RV College of Engineering (RVCE)
- **Programs**: B.Tech CSE (100 seats) and B.Tech ECE (100 seats)
- **Quotas**: KCET / COMEDK / Management configured for both
- **3 sample applicants** in various stages
- **1 confirmed admission** (Arjun Sharma — RVCE/2025/UG/CSE/KCET/0001)

---

## 🤖 AI Disclosure

This project was built with the assistance of **Claude (Anthropic — claude-sonnet-4-6)**.

**AI-assisted portions:**
- Full HTML/CSS/JS code generation
- UI layout and component design
- State management logic
- Form validation and workflow logic

**Candidate-directed design decisions:**
- Requirement mapping from BRS to feature implementation
- Business rule enforcement (quota blocking, admission confirmation gates)
- Admission number format design
- Role-based access control structure

The code is fully understood and explainable by the candidate, including all logic for quota enforcement, state transitions, and admission workflows.

---

## 📁 File Structure

```
admission-management/
└── index.html       # Complete single-file application
└── README.md        # This file
```

---

## 🛠️ Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| UI | Vanilla HTML/CSS/JS | Zero setup, maximum portability |
| Fonts | DM Serif Display + DM Sans + JetBrains Mono | Clean, professional hierarchy |
| Storage | localStorage | No backend needed for demo |
| Bundler | None | Single-file, open and run |
