# SwimBuddz Academy V2 Curriculum & Programme Admin Guide

**Audience:** Founders, Academy Operations Admins, and Lead Coaches  
**Related Decisions:** `ADR-010` (Modular V2 Curriculum), `ADR-029` (Beginner Method, Coach L1, V2 Syllabus Bridge & Contextual Guide)

---

## 1. How the V2 System Works (In-App Guidance Included)

Every Academy V2 admin screen now includes two built-in progressive-disclosure learning tools so any new team member can operate the system confidently without leaving the page:

1. **Collapsible Quick-Start Guide (`CurriculumGuideCard`):** Shown at the top of `/admin/academy`, `/admin/academy/curriculum-library`, and `/admin/academy/requirements` with three tabs:
   - **1. How Blocks Connect** — visual pipeline (`Drill → Lesson → Module → Programme → Cohort`) plus 6 plain-English block cards.
   - **2. 3 Track Toolkits & Recipes** — explains **Beginner Method (`*-BEG-*`)**, **Foundations & TI (`*-F1..A1-*`)**, and **Coach L1 (`*-COACH-*`)**, with ready-to-stack programme recipes.
   - **3. Create & Launch Steps** — 4 clickable steps linking straight to each screen.
   - Click **Hide guide** when you know the workflow (remembered in `localStorage`) and click **Show quick guide** anytime to reopen.
2. **Contextual `ⓘ` Info Popovers (`HelpTip`):** Hover (desktop), tap/click to pin (mobile/tablet), or Tab-focus any `ⓘ` icon next to tabs, track filters, buttons, form fields, and panels to read a plain-English explanation, real example, and guardrail tip (press `Escape` or tap outside to close).

### The 5 Building Blocks + Remedial Drill Mapping

| Block | Code Prefix | What It Is | How It Stacks |
|---|---|---|---|
| **Drill** | `DRL-*` | One repeatable pool or coaching exercise with step-by-step instructions and **ONE primary focal cue** | Added in order inside **Lessons**, and linked to **Milestones** as Remedial Drills |
| **Lesson** | `LSN-*` | Reusable 60–120 min class blueprint (timed blocks + ordered published Drills). Not tied to a calendar date | Bundled inside **Modules** |
| **Milestone** | `MS-*` | Pass/fail observable proof backed by a rubric and evidence policy (`video`, `time_trial`, or `observation`). Passed milestones live forever on the learner's **Competency Passport** | Bundled inside **Modules** (or attached directly to a Programme/Cohort) |
| **Quiz** | `QZ-*` | Multiple-choice theory/safety/etiquette check with a passing score (e.g., 80%–100%). Never replaces practical proof | Bundled inside **Modules** |
| **Module** | `MOD-*` | One stackable learning stage bundling published Lessons, Milestones, and Quizzes | Stacked in any order onto **Programmes** |
| **Remedial Drill Mapping** | *(on Milestone)* | Links a Milestone to recommended practice Drills + a short coach tip | Unpassed milestones automatically show those drills on the student's enrollment page |

### The 3 Pre-Seeded Track Toolkits

All **35 drills**, **18 lessons**, **14 milestones**, **6 quizzes**, **13 modules**, and **28 remedial drill links** are already seeded and published in `/admin/academy/curriculum-library`:

1. **Beginner Method (`*-BEG-*`)** — SwimBuddz's proven 4-stage Lagos adult progression:
   - `MOD-BEG-S1-COMFORT` (entry/exit, mouth-in/nose-out breathing)
   - `MOD-BEG-S2-MOVEMENT` (glide, stand recovery, wall/board/vertical flutter kick, transitional breathing)
   - `MOD-BEG-S3-HEAD-ROTATION` (4-step kickboard quadrant side breathing, Step 4 arm pull + recovery, no-board trial)
   - `MOD-BEG-S4-BODY-ROTATION` (center-snorkel 90° alternating roll, extended-arm broken-arm pull to thigh, high-elbow recovery, side-balance board, full freestyle)
2. **Foundations & TI (`*-F1..A1-*`)** — 6 modules covering Total Immersion efficiency drills (`MOD-F1`–`MOD-F4`, `MOD-S1-FREESTYLE`) and Deep Water Treading (`MOD-A1-DEEP-WATER`), plus Stroke Lab AI links.
3. **Coach L1 (`*-COACH-*`)** — 3 modules covering SwimBuddz etiquette, safeguarding, 30-min deck checks, the mandatory `Why → Show → Hear Back` teach-back loop (`MOD-COACH-L1-FOUNDATIONS`), consented milestone filming & end-of-class register ops (`MOD-COACH-L1-OPS-VIDEO`), and 4–6 adult group delivery + final live exam (`MOD-COACH-L1-PRACTICUM`).

---

## 2. Step-by-Step: Create Any Programme & Stack V2 Modules Yourself

### Step A — Create the Programme Shell (Saves as Draft)

1. Go to **Admin → Academy** (`/admin/academy`) and click **`Create Program`** (opens `/admin/academy/programs/new`).
2. Fill **Step 1: Basic Info**:
   - **Program Name:** e.g. `Standard Adult Beginner Programme`
   - **Description:** Plain-English summary of who it's for and the outcome
   - **Level:** `BEGINNER 1` (Standard Beginner), `BEGINNER 2` (Accelerated), or `SPECIALTY` (Coach Certification)
   - **Duration (Weeks):** e.g. `12` (Standard / Coach L1) or `6` (Accelerated)
   - **Annual SwimBuddz Membership policy:**
     - `Included` — tuition bundles 12 months of Annual Membership (`₦20,000`)
     - `Required` — adds `₦20,000` at checkout if the member's annual membership is expired
     - `Open` — anyone can enroll without annual membership
   - **Default Capacity:** `6` (SwimBuddz's standard 4–6 adult per coach ratio)
   - **Billing Type:** `One-Time`
   - **Currency & Price (₦):** Enter in **Naira** (e.g. `165000` for Mainland baseline; individual cohorts can override to VI `₦240,000` or Ikoyi `₦300,000`)
   - **Cover Image & Prep Materials (optional):** Add a cover image and required gear notes.
3. Click **`Next →`** to reach **Step 2: Curriculum (Legacy Weekly Builder — Optional)**:
   - **Leave it blank!** Do **not** type duplicate weeks when using V2 Modules.
4. Click **`Next →`** to reach **Step 3: Milestones**:
   - **Leave it blank!** Your V2 Modules already contain all official V2 Milestones and rubrics.
5. Click **`Next →`** to reach **Step 4: Review & Create**, then click **`Create Program`**.
   - New programmes always start as **Draft** (`is_published = false`), invisible to non-admins until you click **Publish**.

---

### Step B — Stack Published V2 Modules onto the Programme

1. Open your new Draft programme (`/admin/academy/programs/<id>`) and click **`Stack V2 Modules & Requirements →`** (opens `/admin/academy/requirements?programId=<id>` with your programme pre-selected).
2. Scroll to **`Build modules & attach them to a programme`** → **`Link published module to programme`**.
3. Pick each published Module from the dropdown in the exact order learners should take it and click **`Link module`** — the **Order index** auto-increments (`0`, `1`, `2`, …) after each link:

| Programme Recipe | Exact Module Stack (Order `0 → N`) |
|---|---|
| **Standard Adult Beginner Programme** (`BEGINNER 1`, 12 wks, cap 6) | `0`: `MOD-BEG-S1-COMFORT` → `1`: `MOD-BEG-S2-MOVEMENT` → `2`: `MOD-BEG-S3-HEAD-ROTATION` → `3`: `MOD-BEG-S4-BODY-ROTATION` → `4`: `MOD-A1-DEEP-WATER` |
| **Accelerated Beginner Programme** (`BEGINNER 2`, 6 wks, cap 6) | `0`: `MOD-BEG-S3-HEAD-ROTATION` → `1`: `MOD-BEG-S4-BODY-ROTATION` → `2`: `MOD-A1-DEEP-WATER` |
| **Level 1 Coach Certification (12 Classes)** (`SPECIALTY`, 12 wks, cap 6) | `0`: `MOD-COACH-L1-FOUNDATIONS` → `1`: `MOD-BEG-S1-COMFORT` → `2`: `MOD-BEG-S2-MOVEMENT` → `3`: `MOD-BEG-S3-HEAD-ROTATION` → `4`: `MOD-BEG-S4-BODY-ROTATION` → `5`: `MOD-COACH-L1-OPS-VIDEO` → `6`: `MOD-COACH-L1-PRACTICUM` |

4. *(Optional)* To add a standalone Milestone without adding a whole module (e.g. `MS-S1-FREE-50M`), use **`Assign an approved milestone`** above it.
5. Go back to your Programme page (`/admin/academy/programs/<id>`) — you will immediately see the complete **Stacked V2 Modules** syllabus preview (modules, lessons, drills with focal cues, milestones, and quizzes).

---

### Step C — Review & Publish the Programme

1. On `/admin/academy/programs/<id>`, click **`Edit`** if you want to adjust the title, price, description, cover image, membership policy, or FAQs.
2. When ready for members and the public site to see it, click the green **`Publish`** button in the top-right corner.

---

### Step D — Open a Cohort & Freeze V2 Requirements Before Week 1

1. Go to **Admin → Academy** (`/admin/academy`) and click **`Create Cohort`** (`/admin/academy/cohorts/new`).
2. Select your Programme, then fill **Cohort Details**:
   - **Cohort Name, Start Date, End Date**
   - **Cohort Type & Capacity** (e.g., `Small group (2–6)` or `Group`, capacity `6`)
   - **Status:** Choose **`Open for Enrollment`** so learners can register now.
   - **Lead Coach / Assistant Coach** and **Pool** (from Pool Registry).
   - **Require admin approval:** Turn **ON** for **Level 1 Coach Certification** (so you vet candidates before placement) or any cohort with negotiated commercial terms (`ADR-002`).
   - **Price Override (₦):** Leave empty to use the Programme price, or enter a pool-specific price (e.g. `240000` for VI, `300000` for Ikoyi).
   - **Installment Plan** (optional) & **Session Defaults** (day/time of weekly classes).
3. Click **`Create Cohort`**.
4. **Critical final step before Week 1:** Go to **Admin → Academy → Programme Requirements** (`/admin/academy/requirements`), select your **Programme** and your new **Cohort**, review **`Cohort requirements preview`**, and click **`Freeze cohort requirements`**.
   - Freezing creates an immutable SHA-256 snapshot of the cohort's milestones and rubrics so enrolled students see their exact checklist + auto-suggested remedial drills, and coaches can record verified V2 assessments.

---

## 3. Idempotent Seeding of the 3 Canonical Draft Programmes

For fresh environments (staging, local dev, or initial production setup), the 3 canonical pathways can also be created safely as unpublished **Drafts** (`is_published = False`) via:

```bash
# 1. Seed reusable V2 catalog first (idempotent)
python scripts/seed/academy_curriculum_v2.py

# 2. Seed the 3 canonical V2 Draft programmes with stacked modules (idempotent; never overwrites existing slugs)
python scripts/seed/academy_v2_draft_programs.py
```

Existing programmes (whether still Draft or already Published/edited by an admin) are never modified when re-running the script.
