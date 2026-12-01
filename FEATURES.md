# thrumble.coaching — Complete Feature Guide

**Under the Thrumble Product Suite** | **Multi-Branch Coaching Institute, Academy & LMS ERP**

---

## 1. Executive Overview

**thrumble.coaching** is a multi-branch Coaching Institute Management ERP and Learning Management System (LMS) built under the **Thrumble** banner. It unifies the end-to-end operational lifecycle of Indian coaching institutes, test-prep academies (IIT-JEE, NEET, CBSE/Boards), IT & software training bootcamps, and vocational skill centers—from initial student enquiry and counselling follow-ups through admission, dynamic installment scheduling, fee collection with GST receipts, batch & timetable allocation, daily attendance, examinations & scorecards, digital study materials, branch expenses, and publicly verifiable graduation certificates.

### Ideal Target Businesses in India
- **IT & Vocational Training Institutes** (Software development, AI/ML, Python, Digital Marketing, Tally/GST accounting)
- **Competitive Exam & Test-Prep Academies** (IIT-JEE, NEET, Foundation batches, UPSC/SSC coaching)
- **K-12 Tuition & Board Coaching Centers** (CBSE/ICSE/State Board coaching across multiple city branches)
- **Multi-Branch Coaching Franchises & Hybrid Academies** (Offline classroom + online/hybrid delivery hubs)

### Core Value Proposition
- **Lead-to-Alumni Pipeline**: 1-click conversion from CRM enquiries (`ENQ-YYYY-XXXX`) into confirmed admissions (`ADM-YYYY-XXXX`) with automatic student portal account creation and batch enrollment.
- **Flexible Indian Fee & Installment Engine**: Live course fee + 18% GST calculation, scholarship/waiver deductions, custom editable installment milestones, and instant down-payment receipting across UPI, Cash, POS Card, NEFT/IMPS, and Cheque/DD.
- **Role-Specific Portals**: Dedicated views and navigation tailored for Super Admin/Branch Manager, Academic Counsellor, Accountant/Cashier, Faculty/Instructor, and Student.
- **Multi-Campus Consolidation**: Company → Institute → Branch hierarchy supporting campus-isolated metrics or consolidated multi-branch reporting.
- **Zero-Bloat Print & Public Verification**: Browser-printable tax receipts, admission slips, student scorecards, analytics reports, and ornamental certificates with a public `/verify-certificate/{code}` verification endpoint.

### Codebase Metrics Summary

| Metric | Verified Count / Value | Notes |
|---|---|---|
| **Active Functional Modules** | 14 | Auth/Portals, CRM Enquiries, Admissions, Student 360°, Courses/Syllabus, Batches/Timetable, Attendance, Fees/Cashier, Exams/Scorecards, LMS, Certificates, Expenses, Reports, Settings |
| **Eloquent Models** | 40 | Full relational schema across organization, CRM, academics, finance, exams, LMS, HR, and system tables |
| **Database Migrations** | 11 | Covers 30+ normalized tables including pivot tables (`role_has_permissions`, `batch_faculty`, `batch_students`) |
| **Controllers** | 16 | 15 feature controllers + base `Controller` |
| **Web Routes** | 75 explicit routes (`routes/web.php`) + `/up` health route | 6 `Route::resource` groups + 33 explicit routes; 0 REST API routes (`api.php` not present) |
| **Blade Views** | 39 | Role-specific dashboards, CRUD views, print-ready templates, and public verification page |
| **Seeded System Roles** | 7 | `super_admin`, `branch_manager`, `counsellor`, `accountant`, `faculty`, `student`, `parent` |
| **Core Stack** | Laravel 12 (`^12.0`), PHP `^8.2`, Tailwind CSS v3, Alpine.js, Chart.js | SQLite (default in `.env.example`) / MySQL-compatible |

---

## 2. Technology Stack & Architecture

Verified from `composer.json`, `package.json`, `bootstrap/app.php`, and `resources/views/layouts/app.blade.php`:

| Layer | Technology / Implementation | Details |
|---|---|---|
| **Backend Framework** | Laravel `^12.0` (`laravel/framework`) | PHP `^8.2`, `laravel/tinker ^2.9`, `bootstrap/app.php` routing & `/up` health endpoint |
| **Database** | Relational SQL (SQLite default in `.env.example`, MySQL-ready) | 11 migration files with foreign-key constraints and composite unique indexes |
| **Frontend Styling** | Tailwind CSS v3 | Loaded via CDN (`cdn.tailwindcss.com`) in `layouts/app.blade.php` and `auth/login.blade.php` with custom `brand` indigo palette; `tailwindcss ^3.4.13` & Vite `^6.0.11` also configured in `package.json` |
| **Interactivity** | Alpine.js `3.14.3` | Used for live installment calculator, fee collection modal, student 360° tabs, settings tabs, bulk attendance toggles, and mobile sidebar drawer |
| **Data Visualization** | Chart.js (`cdn.jsdelivr.net/npm/chart.js`) | Powers Executive Dashboard Cashflow Bar Chart and Enquiry Pipeline Doughnut Chart |
| **Icons** | Font Awesome `6.5.1` | Loaded via CDN across sidebar, KPI cards, and printable documents |
| **Authentication** | Laravel Session Auth (`web` guard) | `AuthController` supports login via email, Admission No, Roll No, or Phone; includes 1-click demo role switcher (`/quick-login/{type}`) |
| **RBAC Schema** | Custom `Role` & `Permission` models | `roles`, `permissions`, `role_has_permissions`, and `users.user_type` / `users.role_id` |
| **PDF / Excel / Barcode** | Native Browser Print (`window.print()` + `@media print` CSS) | No server-side PDF (DomPDF/Snappy), Excel (Maatwebsite), or QR/barcode packages are installed in `composer.json` |
| **Caching & Queues** | Database cache & queue drivers (`.env.example`) | `AppServiceProvider` caches `system_settings_dict`, `default_institute`, and `default_company` for 300s (invalidated on settings update) |
| **Testing & Dev Tooling** | PHPUnit `^11.0.1`, Laravel Pint, Laravel Pail, Sail, Faker | 17 feature tests in `tests/Feature/CoachingErpWorkflowTest.php` + 1 unit test in `tests/Unit/ExampleTest.php` |

---

## 3. User Roles & Access Control

The database seeds **7 system roles** in `roles` (`DatabaseSeeder.php`), along with **56 granular permissions** (`14 modules × 4 actions: view, create, edit, delete`) attached to `super_admin`:

| Role Name | Slug (`user_type`) | Seeded Demo Account | Implemented Portal & Sidebar Access |
|---|---|---|---|
| **Super Administrator** | `super_admin` | `admin@thrumble.coaching` | Executive Operations Dashboard with multi-branch switcher; full sidebar across Student Acquisition, Academics & Batches, Finances & Cashier, Evaluation & LMS, Certificates, Reports, and Settings (`branches`, `users`, `general`) |
| **Branch Manager** | `branch_manager` | `manager.central@thrumble.coaching`, `manager.north@thrumble.coaching` | Same Executive Operations Dashboard & full operational navigation as `super_admin` (`$isAdmin = $u->isSuperAdmin() || $u->isBranchManager()`) |
| **Academic Counsellor** | `counsellor` | `counsellor1@thrumble.coaching` (5 seeded) | Counsellor & CRM Desk (`dashboard.counsellor`); access to Enquiries & Leads CRM, Admissions & Enroll, Student Directory, Courses & Syllabus, Batches & Timetable |
| **Accountant / Cashier** | `accountant` | `accounts@thrumble.coaching` | Financial Accounts Console (`dashboard.accountant`); access to Admissions Register, Student Directory, Fee Dues & Installments, Cashier Collection Desk, Fee Payment Receipts, Operating Expenses, and Reports & Business Analytics |
| **Faculty / Instructor** | `faculty` | `alok.nath@thrumble.coaching` (15 seeded) | Faculty Academic Console (`dashboard.faculty`); access to My Cohorts & Timetable, Daily Attendance Register, Examinations & Results, Assignments & Homework, Study Materials & LMS |
| **Student** | `student` | `student1.aarav@thrumble.coaching` (100 seeded, plus alias shortcuts) | Student Academic Portal (`dashboard.student`); access to My Classes & Batches, My Attendance Record, My Fee Installments, My Payment Receipts, Exams & Scorecards, My Homework Assignments, Digital Study Handouts, My Issued Certificates |
| **Parent / Guardian** | `parent` | *(Role seeded; no seeded users)* | **Implementation Note**: Defined in `roles` and `User::isParent()`, but has no dedicated dashboard view or sidebar menu branch in `DashboardController` or `layouts/app.blade.php` |

### Access Control Implementation Notes
- **Authentication**: `AuthController` supports multi-identifier login: direct email, seeded alias (`student1.aarav@thrumble.coaching`), Student `admission_no`, `roll_no`, `phone`, or `email` lookup, and username shortcuts (`student`, `student1`, `student@thrumble.coaching`).
- **Route Protection**: All application routes (except `/login`, `/quick-login/{type}`, and `/verify-certificate/{code}`) sit behind Laravel's `auth` middleware.
- **Role/Permission Gap**: While `Role`, `Permission`, `User::hasRole()`, and `User::hasPermission()` exist in the data layer, **controllers and routes do not enforce role middleware or Laravel Policies**. UI isolation is implemented in `DashboardController` (rendering role-specific dashboard views) and `layouts/app.blade.php` (hiding sidebar navigation sections by role).

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Multi-Role Dashboards & Executive Console (`DashboardController`)
- **Executive Dashboard (`super_admin`, `branch_manager`)**:
  - **Branch Filter Switcher**: Dropdown (`All Campuses (Consolidated)` or individual branch) persisted in session (`active_branch_id`) that scopes all KPI cards, charts, and tables.
  - **KPI Cards**: Total Enrolled Students, Leads & Enquiries (with overall conversion rate `%`), Total Fee Collected (`₹`), and Net Operating Surplus (`Total Fee Collected - Operating Expenses`).
  - **Charts**: Chart.js Bar Chart (*Fee Collections vs. Operating Expenses vs. Net Operating Surplus*) and Doughnut Chart (*Enquiry Pipeline status breakdown*).
  - **Operational Feeds**: Latest 5 Enquiries, Latest 5 Payment Receipts, and up to 5 Active Academy Batches.
- **Counsellor Dashboard (`counsellor`)**:
  - Tracks `My Assigned Leads`, `Follow-ups Due Today` (`next_follow_up_date <= today` excluding `converted` and `dropped`), `Converted Admissions`, and personal `Conversion Velocity (%)`.
  - Visual 6-stage pipeline counter (`new`, `contacted`, `counselling_scheduled`, `demo_attended`, `converted`, `dropped`) and priority queue table.
- **Accountant Dashboard (`accountant`)**:
  - Tracks `Gross Fee Collections`, `Today's Inflow`, `Pending Receivables` (`StudentFeeDue.net_amount - Payment.amount`), and `Operating Expenses`.
  - Lists 8 recent payment receipts and 8 pending installment dues with direct `Collect` buttons.
- **Faculty Dashboard (`faculty`)**:
  - Displays `My Active Cohorts` (where `primary_mentor_id` or `batch_faculty` matches), `Total Enrolled Candidates`, `Today's Lectures` (filtered by current weekday from `timetables`), and `Assignments Published`.
  - Quick links to mark daily attendance directly from today's lecture slots.
- **Student Portal Dashboard (`student`)**:
  - Shows Student Banner (`admission_no`, `roll_no`, branch), `Attendance Rate (%)` with **75% exam eligibility indicator**, `Pending Fee Dues`, `Enrolled Batches`, and `Completed Assessments` + `Certificates` count.
  - Displays active batches & timings, up to 5 upcoming active assignments, and up to 5 recent exam scorecards.

---

### 4.2 Enquiries & Leads CRM (`EnquiryController`)
- **Lead Registration (`/enquiries/create`)**:
  - Auto-generates unique Enquiry Reference (`ENQ-YYYY-XXXX`) and binds to the active `AcademicSession`.
  - Captures campus, enquiry date, priority (`low`, `medium`, `high`, `urgent`), student & father/guardian name, phone, alternate phone, email, previous school/college, city, interested course (displaying standard fee), lead marketing source (`Google Ads`, `Walk-in Inquiry`, `Website Online Form`, `Student Referral`, `Instagram / Meta Ads`, `Newspaper / Flyer`), assigned counsellor, next follow-up date, and optional initial discussion notes (automatically saved as the first `EnquiryFollowup`).
- **Pipeline & Filtering (`/enquiries`)**:
  - Search by student name, phone, email, or `enquiry_no`.
  - Filter by status (`new`, `contacted`, `counselling_scheduled`, `demo_attended`, `admission_offered`, `converted`, `dropped`, `closed`), branch, and course.
  - Paginated (15 per page) with overdue follow-up date highlighting and priority badges (`HIGH`, `URGENT`).
- **Follow-up Timeline & Conversion (`/enquiries/{enquiry}`)**:
  - Logs structured interactions (`followup_date`, `contact_method`: `call`, `whatsapp`, `email`, `in_person`, `sms`; `response_status`: `positive`, `interested`, `neutral`, `call_back_later`, `not_interested`, `wrong_number`; `conversation_summary`; `next_followup_date`; optional status progression).
  - **1-Click "Convert to Admission"** button pre-populates the Admission form (`/admissions/create?enquiry_id=...`).

---

### 4.3 Admissions & Enrollment Engine (`AdmissionController`)
- **Atomic Enrollment Transaction (`DB::transaction`)**:
  1. Auto-generates sequential `admission_no` (`ADM-YYYY-XXXX`) and `roll_no` (`RYY-XXX`).
  2. Creates a `User` login account (`user_type = student`, default password `password123`) linked to the `student` role.
  3. Creates the `Student` profile record.
  4. Enrolls the student into the selected `Batch` via `batch_students` pivot with `roll_no`, `enrolled_at`, and `status = active`.
  5. Creates the `Admission` financial contract (`total_course_fee`, `discount_amount`, `discount_reason`, `final_agreed_fee`, `fee_plan`, `installments_count`, `status = confirmed`).
  6. Generates `StudentFeeDue` installment records and optional immediate `Payment` receipt(s).
  7. Marks the linked `Enquiry` as `converted` (if converted from CRM).
- **Dynamic Alpine.js Fee & Custom Installment Calculator (`admissions/create.blade.php`)**:
  - Selecting a course auto-populates its `total_fee` (GST-inclusive).
  - Supports `Scholarship / Fee Waiver` (`discount_amount`) deduction.
  - Supports two fee plans: `full_upfront` (1 lump-sum payment) or `installments` (1, 2, 3, 4, 6, 8, or 12 installments, plus dynamic `+ Add Installment` / remove installment rows up to 24 max server-side).
  - **Custom Installment Modification**: Staff can edit each installment's title, scheduled due date (defaulting to 30-day intervals), and rupee amount. Live variance indicator shows whether the custom schedule adds a surcharge (`+₹...`) or custom reduction (`-₹...`) compared to `Base Net Fee`; on submission, `final_agreed_fee` reflects the custom installment sum.
  - **Instant Desk Down-Payment**: Optional `collected_downpayment` field (with 1-click `Set Downpayment` button on Installment #1) settles dues sequentially (marking installments `paid` or `partially_paid`) and generates `RCP-YYYY-XXXXX` payment receipts immediately.
- **Admission Confirmation & Print Slip (`/admissions/{admission}`)**:
  - Displays candidate & roll summary, enrolled course/batch/classroom, financial contract, installment schedule table with direct `Collect` / `Receipt` actions, and browser print slip.

---

### 4.4 Student Directory & 360° Profile (`StudentController`)
- **Directory (`/students`)**:
  - Search by `first_name`, `last_name`, `admission_no`, `roll_no`, `phone`, or `email`.
  - Filter by `branch_id`, `batch_id`, and `status` (`active`, `completed`, `suspended`, `dropped`, `alumni`).
- **Student 360° Profile (`/students/{student}`)**:
  - Header banner with live KPIs: `Attendance Rate (%)` (highlighted green if $\ge 75\%$, rose if $< 75\%$), `Total Fee Paid`, and `Pending Balance`.
  - **6 Interactive Alpine.js Tabs**:
    1. **Overview & Personal**: DOB, gender, blood group, contact details, current address, and parent/guardian profile.
    2. **Batches & Classes**: Enrolled batches, course, classroom, mentor, timings, and enrollment date.
    3. **Attendance Log**: Date, subject, status badge (`present`, `late`, `absent`, etc.), check-in time, and remarks.
    4. **Fee Ledger & Receipts**: Full installment schedule with `Collect` buttons for unpaid/partial dues + issued receipts table with `Print Receipt` links.
    5. **Exams & Marks**: Score/max, percentage, grade, pass/fail badge, and direct `View Scorecard` links.
    6. **Certificates**: Cards showing issued certificates, grade, `certificate_no`, `verification_code`, and `View Certificate` link.
- **Update Endpoint (`StudentController@update`)**: Updates student demographics/status and syncs name, email, and phone back to the linked `User` account. *(Note: `students.edit` Blade view is not yet created—see Implementation Notes).*

---

### 4.5 Courses, Curriculum & Fee Structures (`CourseController`)
- **Course Catalog (`/courses`)**: Card grid showing category badge, course code, description, duration (`days`, `weeks`, `months`, `years`), delivery mode (`offline`, `online`, `hybrid`), subject count, active batch count, and GST-inclusive fee.
- **Course Creation (`/courses/create`)**:
  - Calculates `total_fee = base_fee + round(base_fee * (gst_percentage / 100), 2)` (default GST: `18.00%`).
  - Automatically generates a default 3-part `FeeStructure` and `FeeInstallment` template:
    - Installment 1: 40% (`due_days_offset = 0` days)
    - Installment 2: 30% (`due_days_offset = 30` days)
    - Installment 3: 30% (`due_days_offset = 60` days)
- **Course Detail & Syllabus Management (`/courses/{course}`)**:
  - Lists curriculum subjects with hours and `Practical Lab` vs `Theory` tags, associated batches, and default installment breakdown.
  - Inline form (`POST /courses/{course}/subjects`) to add new subjects (`name`, `code`, `total_hours`, `is_practical`, `syllabus`).

---

### 4.6 Batches, Classrooms & Timetables (`BatchController`)
- **Batch Directory (`/batches`)**: Filterable by `course_id`, `branch_id`, and `status` (`active`, `upcoming`, `completed`). Displays visual capacity progress bar (`enrolled / capacity`), classroom, primary mentor, and daily timings.
- **Batch Creation (`/batches/create`)**: Assigns campus, course, active academic session, start/end dates, daily start/end times, max capacity, delivery mode (`offline`, `online`, `hybrid`), physical `Classroom` (with seating capacity display), and `primary_mentor_id` (also attached to `batch_faculty` pivot).
- **Batch Workspace (`/batches/{batch}`)**:
  - Displays weekly lecture `Timetable` grid (day of week, subject, instructor, time slot, classroom/link).
  - Displays enrolled students roster with roll numbers, admission numbers, contact info, and profile links.
  - **Quick Enroll Form** (`POST /batches/{batch}/enroll`): Attaches any active student not yet in the batch via `syncWithoutDetaching()`.

---

### 4.7 Daily Student Attendance Register (`AttendanceController`)
- **Batch & Date Register (`/attendance`)**:
  - Filter by active batch and date (defaults to today).
  - Loads existing attendance records for that batch & date, defaulting unmarked students to `present`.
  - **Quick Bulk Toggles** (Alpine.js): `All Present` and `All Absent` buttons.
  - **4 UI Status Options**: `present`, `late`, `absent`, `excused` (database enum also supports `half_day`), plus per-student arrival/absence remarks.
  - **Automatic Check-in Timestamping**: `present` logs `in_time = 08:30:00`, `late` logs `08:45:00`, others `null`; uses `updateOrCreate` keyed on `(batch_id, student_id, attendance_date)` and records `marked_by`.

---

### 4.8 Fee Management, Cashier Desk & GST Receipts (`FeeController`)
- **Fee Dues Ledger (`/fees`)**:
  - Summary cards: `Total Contract Dues`, `Total Fee Collected`, `Total Outstanding Balance`.
  - Search by student name, admission no, or phone; filter by status (`unpaid`, `partially_paid`, `paid`) and campus.
  - **Quick Cashier Collection Modal**: Opens inline via Alpine.js pre-filled with the due's `balance_amount`, allowing instant collection without leaving the ledger.
- **Dedicated Cashier Collection Desk (`/fees/collect`)**:
  - Supports direct collection for a specific `due_id` or selecting any unpaid/partially paid due from a dropdown.
  - Payment modes: `upi`, `cash`, `card`, `net_banking`, `cheque`, `dd` (note: modal & collect form display UPI, Cash, Card, Net Banking, Cheque/DD).
- **Payment Processing (`storePayment`)**:
  - Runs inside `DB::transaction`: auto-generates `RCP-YYYY-XXXXX` receipt number and fallback `TXN...` reference if blank, creates `Payment`, updates `StudentFeeDue.paid_amount`, recalculates `balance_amount = max(0, net_amount - newPaid)`, and transitions status to `paid` or `partially_paid`.
- **Receipts Register (`/fees/payments`)**: Searchable audit log by `receipt_no`, `transaction_reference`, or student details.
- **Printable Official GST Receipt (`/fees/receipt/{payment}`)**:
  - Letterhead with Institute Name, Tagline, Company `GSTIN` (`09AAACT1234F1Z5`) & `PAN` (`AAACT1234F`), Receipt No, Date, Candidate Particulars, Course, Campus, Payment Mode & Reference, itemized fee row noting `inclusive of 18% GST (CGST 9% + SGST 9%)`, Amount in Words, and Cashier signature block.

---

### 4.9 Examinations, Question Bank & Report Cards (`ExamController`)
- **Exam Scheduling (`/exams`, `/exams/create`)**:
  - Supports `offline`, `online`, and `hybrid` exams with auto-generated `exam_code` (`EXAM-XXX`), branch, course, batch, optional subject, start/end timestamps, duration in minutes, `total_marks`, `passing_marks`, and candidate instructions.
- **Exam Detail, Question Bank & Marks Entry (`/exams/{exam}`)**:
  - Displays curated `ExamQuestion` items (`mcq`, options A–D, marks, correct answer, explanation).
  - **Batch Marks Entry Sheet**: Lists all students in the exam's batch; accepts `marks` (0.5 step) and `faculty_remarks`.
  - **Automated Evaluation Rules (`saveMarks`)**:
    - Calculates `percentage = round((score / total_marks) * 100, 2)`
    - Assigns grade: `A+` ($\ge 85\%$), `A` ($\ge 75\%$), `B` ($\ge 60\%$), `C` ($\ge 50\%$), `F` ($< 50\%$) *(Note: `report_card.blade.php` legend lists `C` as 40%–59% while controller code sets `C` at $\ge 50\%$)*
    - Determines `result`: `pass` if `score >= passing_marks`, else `fail`
    - Updates exam status to `results_published`
- **Printable Official Student Scorecard (`/exams/{exam}/report-card/{student}`)**:
  - Formal scorecard with Institute header, candidate particulars, exam details, marks obtained vs passing cutoff, percentage, grade, evaluator feedback, grading scale legend, and Controller of Examinations signature block.

---

### 4.10 LMS — Assignments & Study Materials (`LmsController`)
- **Assignments & Homework (`/lms/assignments`)**:
  - Paginated list of batch assignments showing title, description, batch, subject, max marks, due datetime, and status (`active`, `closed`, `archived`).
  - Inline creation form for faculty/admin to publish assignments (`POST /lms/assignments`).
- **Study Materials Repository (`/lms/materials`)**:
  - Course-filterable digital resource library supporting `pdf`, `video_link`, `document`, `audio`, and `notes`.
  - External URLs (e.g., YouTube/Drive) open in new tabs; inline upload metadata form (`POST /lms/materials`) creates resource entries.

---

### 4.11 Certificates & Public Verification (`CertificateController`)
- **Certificate Issuance (`/certificates`)**:
  - Lists issued certificates and provides an issuance form selecting active student, course, award title, standing (`Distinction (A+)`, `First Class with Honours (A)`, `First Class (B)`, `Pass Class (C)`), and issue date.
  - Auto-generates `CERT-YYYY-XXXX` and a random 12-character verification code (`VERIF-XXXXXXXXXXXX`).
- **Ornamental Printable Certificate (`/certificates/{certificate}`)**:
  - Gold double-bordered serif certificate displaying Institute Name, student name, admission/roll numbers, course name, graduation standing, issue date, certificate number, `Digitally Verified` seal, verification code, and direct link to public verification URL.
- **Public Verification Portal (`/verify-certificate/{code}`)**:
  - Unauthenticated endpoint for employers/verifiers showing either **Valid & Authenticated Credential** (with student, admission no, course, grade, certificate no, issue date, campus) or **Invalid Verification Code**.

---

### 4.12 Operating Expenses & Vouchers (`ExpenseController`)
- **Expense Ledger & Voucher Entry (`/expenses`)**:
  - Filterable by `branch_id` and `category`; displays total operating outflow (`₹`).
  - Categories in UI: `Utilities`, `Rent`, `Internet & IT`, `Marketing`, `Printing & Stationery`, `Office Operations`, `Faculty Honorarium`.
  - Payment modes: `upi`, `bank_transfer`, `cash`, `cheque`.
  - Auto-generates sequential `voucher_no` (`EXP-YYYY-XXXX`) and records `approved_by`.

---

### 4.13 Reports & Business Analytics (`ReportController`)
- **Executive Analytics (`/reports`)**:
  - **Financial P&L Summary**: Gross Collections, Operating Expenses, and Net Operating Surplus (EBITDA).
  - **Fee Collection Channels**: Horizontal progress bar breakdown by `payment_method` (`upi`, `cash`, `card`, `net_banking`, etc.) with `₹` totals.
  - **Lead Acquisition Channels**: Attribution breakdown across `enquiry_sources` with lead count and percentage share.
  - **Campus Revenue & Admission Volume**: Branch-by-branch table summing `admissions.final_agreed_fee`.
  - **Print Export**: `Export Analytics Report` triggers `window.print()`.

---

### 4.14 Institute Settings, Multi-Branch & User Administration (`SettingsController`)
- **4-Tab Settings Hub (`/settings`)**:
  1. **Institute Profile & Branding**: Updates `SystemSetting`, `Institute`, and `Company` records simultaneously (Name, Tagline, Code, Email, Phone, Website, Address, City, State, Pincode, Registration/Affiliation No, GSTIN) with a live Sidebar & Receipt Header preview card and automatic cache invalidation.
  2. **Master System Parameters**: Configures Currency Symbol (`₹`), Currency ISO Code (`INR`), Academic Session Period, GST/Tax Name, Default GST Tax Rate (`18%`), Minimum Attendance Threshold (`75%`), and toggle switches for `Email Alerts`, `SMS Gateway`, and `WhatsApp Alerts`.
  3. **Campuses & Branches**: Lists branches (`Headquarters` vs `Campus Branch`) and registers new branches (`POST /settings/branches`).
  4. **Staff Users & Roles**: Paginated user directory with role/branch/designation display and staff account creation (`POST /settings/users`).

---

## 5. Dashboards, Analytics, Reports & Exports

### Interactive Dashboards
- **5 Dedicated Role Dashboards**: Executive (`dashboard.index`), Counsellor (`dashboard.counsellor`), Accountant (`dashboard.accountant`), Faculty (`dashboard.faculty`), and Student (`dashboard.student`).
- **Chart.js Visualizations** (Executive Dashboard):
  - `financeChart`: Bar chart comparing Fee Collections, Operating Expenses, and Net Operating Surplus in INR (`₹`).
  - `leadStatusChart`: Doughnut chart showing Enquiry Pipeline distribution by status.

### Analytics & Operational Reports
- **Executive Reports Page (`/reports`)**: Gross Collections, Operating Expenses, Net Operating Surplus (EBITDA), Fee Collection Channels distribution, Marketing Lead Source attribution, and Campus Contracted Revenue comparison.
- **Note on Controller Data**: `ReportController` also queries `$batchStats` (`Batch::withCount(['students', 'attendances'])->with('course')->take(10)->get()`), though `reports/index.blade.php` currently renders the financial, channel, lead-source, and campus-revenue sections.

### Printable Documents & Exports
No binary PDF/Excel export packages are installed; all printable deliverables use clean browser `@media print` stylesheets:
1. **Official GST Fee Receipt** (`/fees/receipt/{payment}`) — prints `#printable-receipt` with GSTIN/PAN and itemized tax breakdown.
2. **Official Student Scorecard** (`/exams/{exam}/report-card/{student}`) — prints `#printable-scorecard` with grading legend.
3. **Completion Certificate** (`/certificates/{certificate}`) — prints `#printable-cert` ornamental border layout.
4. **Admission Confirmation Slip** (`/admissions/{admission}`) — `Print Admission Slip` button (`window.print()`).
5. **Executive Analytics Report** (`/reports`) — `Export Analytics Report` button (`window.print()`).

---

## 6. Indian Business & Compliance Features

Verified directly from migrations, seeders, controllers, and Blade views:
- **Indian Rupee (`₹` / `INR`) Formatting**: Consistent `₹` currency formatting across all dashboards, fee ledgers, receipts, expense vouchers, and reports (`number_format(..., 2)` and `en-IN` locale formatting in Alpine.js).
- **GST & Tax Compliance**:
  - `companies` table stores `pan_number` (`AAACT1234F`), `gstin` (`09AAACT1234F1Z5`), and `registration_no` (`UP-AGR-ED-2024-9981`).
  - `courses` table stores `base_fee`, `gst_percentage` (default `18.00%`), and computes `total_fee`.
  - Printable fee receipts display institute `GSTIN`, `PAN`, and specify *"Course tuition inclusive of 18% GST (CGST 9% + SGST 9%)"*.
  - Settings UI allows configuring `tax_name` (`GST`) and `default_tax_rate`.
- **Indian Payment Channels**: Native support for **UPI / QR (PhonePe, GPay, Paytm)**, **Cash**, **Card POS Terminal**, **Net Banking / IMPS / NEFT**, **Cheque**, and **Demand Draft (DD)** across fee collection and expense vouchers.
- **Indian Academic & Address Structure**:
  - Indian address fields (`city`, `state`, `pincode` — seeded with Agra, Uttar Pradesh `282002`), `+91` phone formatting, and April–March Academic Year (`2026-2027 Academic Year`, `2026-04-01` to `2027-03-31`).
  - Domain courses tailored to India: `Tally Prime`, `GST Rules, E-Way Bill & Income Tax Returns`, `IIT-JEE Main/Advanced & NEET`, and `Class 10 CBSE`.
- **Student Document Schema**: `student_documents` migration anticipates Indian KYC/academic documents (commented examples: *Aadhar Card, 10th Marks Card, Transfer Certificate*).
- **Notification Channel Configuration**: `SystemSetting` stores `sms_gateway_enabled`, `whatsapp_alerts_enabled`, and `email_alerts_enabled` toggles, and `EnquiryFollowup` tracks `whatsapp` and `sms` contact methods (actual third-party gateway API integration is not yet wired).

---

## 7. Data Model & Core Entities

The codebase defines **40 Eloquent Models** across 8 functional domains:

| Domain | Eloquent Models (`app/Models/`) | Key Relationships & Purpose |
|---|---|---|
| **Organization & Multi-Branch** | `Company`, `Institute`, `Branch`, `AcademicSession` | `Company` hasMany `Institute` → hasMany `Branch`, `AcademicSession`, `Course`; `Branch` scopes users, classrooms, batches, enquiries, students, admissions, and expenses |
| **Access Control** | `User`, `Role`, `Permission` | `User` belongsTo `Company`, `Branch`, `Role`, hasOne `Student`; `Role` belongsToMany `Permission` via `role_has_permissions` |
| **CRM & Pre-Admission** | `EnquirySource`, `Enquiry`, `EnquiryFollowup`, `CounsellingSession`, `DemoClass` | `Enquiry` belongsTo `Branch`, `Course`, `EnquirySource`, `User` (`assignedTo`), hasMany `EnquiryFollowup`, `CounsellingSession`, `DemoClass`, hasOne `Admission` |
| **Academic Masters & Scheduling** | `CourseCategory`, `Course`, `Subject`, `Classroom`, `Batch`, `BatchStudent`, `Timetable` | `Course` belongsTo `CourseCategory`, hasMany `Subject`, `Batch`, `FeeStructure`, `Exam`; `Batch` belongsTo `Branch`, `Course`, `AcademicSession`, `Classroom`, `User` (`mentor`), belongsToMany `Student` (`batch_students`) & `User` (`batch_faculty`), hasMany `Timetable` |
| **Students & Admissions** | `Student`, `Admission`, `StudentDocument`, `PlacementRecord` | `Student` belongsTo `User`, `Branch`, hasMany `Admission`, `StudentDocument`, `StudentAttendance`, `StudentFeeDue`, `Payment`, `StudentExamAttempt`, `AssignmentSubmission`, `Certificate` |
| **Attendance** | `StudentAttendance`, `StaffAttendance` | `StudentAttendance` belongsTo `Student`, `Batch`, `Subject` with unique index `(batch_id, student_id, attendance_date, subject_id)`; `StaffAttendance` belongsTo `User` |
| **Finance & Accounting** | `FeeStructure`, `FeeInstallment`, `StudentFeeDue`, `Payment`, `Expense` | `FeeStructure` hasMany `FeeInstallment`; `Admission` hasMany `StudentFeeDue` → hasMany `Payment`; `Expense` belongsTo `Branch`, `User` (`approver`) |
| **Exams, LMS & Credentials** | `Exam`, `ExamQuestion`, `StudentExamAttempt`, `Assignment`, `AssignmentSubmission`, `StudyMaterial`, `Certificate` | `Exam` hasMany `ExamQuestion`, `StudentExamAttempt`; `Assignment` hasMany `AssignmentSubmission`; `Certificate` belongsTo `Student`, `Course`, `Branch` |
| **System & Audit** | `SystemSetting`, `ActivityLog`, `Announcement` | Key-value settings (`system_settings`), user action logs (`activity_logs`), and campus/audience notices (`announcements`) |

---

## 8. APIs, Automation & Integrations

- **REST APIs & Webhooks**: **None implemented.** There is no `routes/api.php` file and no Laravel Sanctum/Passport API token authentication in `composer.json`. All endpoints are server-rendered Blade web routes in `routes/web.php`.
- **Artisan Console Commands & Scheduled Tasks**: `routes/console.php` contains only Laravel's default `inspire` command. No custom Artisan commands, cron schedules, Queue Jobs (`app/Jobs/`), Mailables (`app/Mail/`), or Notifications (`app/Notifications/`) exist.
- **Multi-Branch & Multi-Institute Architecture**:
  - Database schema supports multiple `Company` → `Institute` → `Branch` records (`branches` can be added dynamically in Settings).
  - Executive Dashboard supports live branch switching (`?branch_id=...` stored in session).
  - **Limitation**: `SettingsController::updateSettings()` updates `Institute::first()` and `Company::first()`, and `AppServiceProvider` caches the first `Institute`/`Company` globally. While branch-level filtering exists on dashboards, enquiries, admissions, students, batches, fees, and expenses, strict tenant/branch isolation middleware is not enforced across queries.
- **Public Endpoint**: `GET /verify-certificate/{code}` provides unauthenticated credential verification for employers and external parties.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting
- **Zero Heavy Binary Dependencies**: Requires only **PHP 8.2+**, Composer dependencies (`laravel/framework ^12.0`), and a SQLite or MySQL database. No headless Chrome/Puppeteer, wkhtmltopdf, Redis, or external queue workers are required for core operation.
- **CDN-Resilient UI**: Because Tailwind CSS (`cdn.tailwindcss.com`), Alpine.js (`3.14.3`), Chart.js, and Font Awesome (`6.5.1`) are loaded via CDN in `layouts/app.blade.php` and `auth/login.blade.php`, the UI renders immediately even without running a Node/Vite build step (`npm run build`). (Note: offline/air-gapped deployments would need local Vite bundling.)
- **Pre-Seeded Demo Environment**: `DatabaseSeeder` generates a rich, relationally consistent demo dataset (1 company, 2 institutes, 3 Agra campuses, 10 courses, 30 subjects, 20 batches, 10 classrooms, 100 enquiries, 100 students, 100 admissions, 75 fee dues, 50 payments, 100 attendance records, 10 exams with 40 questions & 100 attempts, 20 assignments, 30 study materials, 10 certificates, 10 expenses, 2 announcements, and 14 system settings) plus 1-click demo role login buttons on `/login`.
- **Environment Config (`.env.example`)**: Configured out-of-the-box for SQLite (`DB_CONNECTION=sqlite`), `SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database`, and `MAIL_MAILER=log`. No `Dockerfile` or `docker-compose.yml` is present in the repository root.

### Honest Implementation Notes & Known Gaps
1. **Schema-Ready Models Without UI/Controllers**: The following tables and Eloquent models are migrated and defined, but have **no controllers, routes, or UI screens** yet: `CounsellingSession`, `DemoClass`, `StaffAttendance`, `StudentDocument`, `PlacementRecord`, `Announcement`, `ActivityLog`, and `AssignmentSubmission` (students cannot upload assignment submissions in the UI yet).
2. **Online CBT Quiz Taking**: `Exam` and `ExamQuestion` store MCQ options and negative marks, and `exams/show.blade.php` displays the question paper, but there is **no student-facing online exam-taking route/UI or question-builder form**; scores are entered manually by faculty/admin via `ExamController@saveMarks`.
3. **RBAC Enforcement**: `Role` and `Permission` tables exist, and `DashboardController` + `layouts/app.blade.php` isolate dashboards and sidebar links by `user_type`. However, **no route middleware or Laravel Policies block direct URL access** across roles (e.g., a logged-in student navigating directly to `/settings` or `/enquiries` is not blocked by middleware). Also, the seeded `parent` role has no dedicated dashboard or sidebar branch.
4. **Missing Edit View & Minor Route Gaps**:
   - `Route::resource` registers `edit`, `update`, and `destroy` routes for Enquiries, Admissions, Students, Courses, Batches, and Exams, but only `StudentController` implements `edit`/`update`—and `resources/views/students/edit.blade.php` is missing.
   - `CertificateController` renders a CSS "Digitally Verified" badge and verification code string rather than a scannable QR code image (despite `README.md` mentioning QR codes).
   - `FeeController::index()` computes top KPI totals across all branches globally even when a branch filter is applied, and `storePayment()` does not enforce `amount <= balance_amount` on the server.
   - `StudentFeeDue` calculates `fine_amount` and `discount_amount` columns in the schema, though no late-fee fine automation or installment waiver UI is implemented.
   - `LmsController::storeMaterial()` hardcodes `branch_id = 1` and accepts `external_url` / metadata without actual file upload handling (`multipart/form-data`).
   - Notification channel toggles (`sms_gateway_enabled`, `whatsapp_alerts_enabled`, `email_alerts_enabled`) persist in `system_settings`, with no outbound SMS/WhatsApp/Email dispatch implementation.
5. **Automated Tests**: `tests/Feature/CoachingErpWorkflowTest.php` includes 17 comprehensive feature tests (61 assertions per `README.md`), though `vendor/` is not currently installed in this workspace directory to execute `php artisan test`.
