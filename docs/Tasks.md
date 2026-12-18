# Tasks: Form Availability Window (Start and End Dates)

Task checklist for [ImplementationPlan.md](ImplementationPlan.md). Phases and tracks match section 9 of the plan.

**How to use this file:**
- Tick a box (`- [x]`) when the task is done and merged.
- Tracks within the same phase are independent and can be worked on by different developers at the same time.
- A track can start as soon as the tracks listed in its **Needs** line are done.
- Close a phase only when every box under its **Exit criteria** is ticked.
- Write your name after a track heading when you take it, e.g. `Owner: @name`.

## Progress

| Phase | Tracks | Status |
|---|---|---|
| Phase 0 — Contract and Preparation | 0A, 0B | Not started |
| Phase 1 — Foundations | 1A, 1B, 1C, 1D | Not started |
| Phase 2 — Feature Implementation | 2A, 2B, 2C, 2D, 2E, 2F | Not started |
| Phase 3 — Integration, Verification and Release | 3A, 3B, 3C | Not started |

Critical path: **0A → 1C → 2D → 3A**

---

## Phase 0 — Contract and Preparation

**Entry criteria**
- [ ] Implementation plan approved
- [ ] Customer answers in ImpactAnalysis.md accepted as the requirements

### Track 0A — API contract (critical path)
Needs: — · Size: 0.5 d · Owner:

- [ ] Confirm form fields: `availableFrom`, `availableUntil` (`YYYY-MM-DD`, nullable), `status` (`UPCOMING` / `OPEN` / `CLOSED`)
- [ ] Confirm submission field: `editable` (boolean)
- [ ] Confirm error body for closed forms: `409 Conflict`, `{ "code": "FORM_NOT_OPEN", "message": "..." }`
- [ ] Confirm which endpoints return the new fields and which are filtered for non-admins (plan section 5)
- [ ] Add `FormStatus` enum to the backend
- [ ] Add the new DTO fields as stubs so backend and frontend compile against them
- [ ] Get sign-off on the contract from one backend and one frontend developer

### Track 0B — Verify assumptions
Needs: — · Size: 0.5 d · Owner:

- [ ] Check whether `GET /api/forms` is public or requires login in `SecurityConfig`
- [ ] Find how the form edit page is reached (route for UC-10) and confirm `EditForm.tsx` handles both create and edit
- [ ] Check whether `DatabaseInitializer` overwrites existing forms at startup
- [ ] Record the results in ImplementationPlan.md, section 2

**Exit criteria**
- [ ] API contract written down and agreed
- [ ] All three assumptions confirmed, or the plan updated to match the code

---

## Phase 1 — Foundations

**Entry criteria**
- [ ] Phase 0 exit criteria met

### Track 1A — Backend availability logic
Needs: 0A · Size: 1 d · Owner:

- [ ] Add `config/TimeConfig.java` with a `Clock` bean (`Clock.systemDefaultZone()`)
- [ ] Add `app.forms.submission-grace-period: PT30M` to `application.yaml` and bind it as a `Duration`
- [ ] Add `FormNotOpenException` (extends `IllegalStateException`)
- [ ] Add `FormAvailabilityService` with `statusOf`, `acceptsWrites` and `assertAcceptsWrites`
- [ ] Unit tests with a fixed `Clock`:
  - [ ] No dates → `OPEN`, accepts writes
  - [ ] Only start date, before it → `UPCOMING`, rejects
  - [ ] Only start date, at 00:00 on the start date → `OPEN`, accepts
  - [ ] Only end date, at 23:59 on the end date → `OPEN`, accepts
  - [ ] Only end date, at 00:00 the next day → `CLOSED`, accepts (grace period)
  - [ ] Only end date, at 00:29 the next day → `CLOSED`, accepts (grace period)
  - [ ] Only end date, at 00:30 the next day → `CLOSED`, rejects
  - [ ] Start and end on the same day → `OPEN` for that whole day
  - [ ] Closed form, admin → accepts
  - [ ] Upcoming form, admin → accepts
  - [ ] A different grace period in configuration is used

### Track 1B — Backend data model
Needs: 0A · Size: 1 d · Owner:

- [ ] Add `availableFrom` and `availableUntil` (`LocalDate`, nullable) to `entity/Form.java`
- [ ] Add the date fields and `status` to the full form DTO
- [ ] Add the date fields and `status` to the summary DTO used by `GET /api/forms`
- [ ] Add the optional date fields to the create/update form request DTO
- [ ] Add `editable` to the submission DTO
- [ ] Update the MapStruct mappers (compute `status` and `editable` outside the entity)
- [ ] Add the `@ValidAvailabilityWindow` validator (start on or before end) with unit tests
- [ ] Check that the new columns are created and existing forms load with `NULL` dates

### Track 1C — Frontend foundation (critical path)
Needs: 0A · Size: 1 d · Owner:

- [ ] Add `availableFrom`, `availableUntil` and `status` to the form type in `types/Form.ts`
- [ ] Add `editable` to the submission type
- [ ] Turn a `409` with `FORM_NOT_OPEN` into a typed error in `services/http.ts` / `formClient.ts`
- [ ] Add a date formatting helper that formats plain `YYYY-MM-DD` strings without `new Date("YYYY-MM-DD")`
- [ ] Test: `"2027-01-31"` shows as 31 Jan in a time zone behind UTC
- [ ] Add all new translation keys to `public/locales/en/translation.json` (plan section 6.8)
- [ ] Add the same keys to any other language files
- [ ] Add mock API data with forms in each status and submissions with `editable` true and false

### Track 1D — Documentation
Needs: 0A · Size: 0.5 d · Owner:

- [ ] UseCases.md, UC-03: users see only open forms; admins see all with status
- [ ] UseCases.md, UC-04: alternative flow "Form not open" (grace period, admin override)
- [ ] UseCases.md, UC-07: alternative flow "Form closed"
- [ ] UseCases.md, UC-09 / UC-10: "Available from" and "Available until" properties and validation
- [ ] UseCases.md: authorization summary row for submitting to / editing a closed form
- [ ] RequirementsSpecification.md: add the availability window to sections 3.2 and 3.3
- [ ] TechnicalSpecification.md: `form` table, DTO examples, API section, configuration property, error format

**Exit criteria**
- [ ] Backend builds and all 1A and 1B unit tests pass
- [ ] Frontend builds and all 1C tests pass
- [ ] Documentation drafts ready for review

---

## Phase 2 — Feature Implementation

**Entry criteria**
- [ ] Phase 1 exit criteria met (or, per track, the tracks under **Needs** are done)

### Track 2A — Backend form management
Needs: 0B, 1A, 1B · Size: 1.5 d · Owner:

- [ ] Store `availableFrom` and `availableUntil` on create (`POST /api/forms`)
- [ ] Store them on update (`PUT /api/forms/{key}`), including clearing them
- [ ] Validate start on or before end in the service as well
- [ ] Return `status` from `GET /api/forms`, `GET /api/forms/all` and `GET /api/forms/{key}`
- [ ] Filter `GET /api/forms` to `OPEN` forms for non-admins (including users not logged in)
- [ ] Apply the same filter to `GET /api/forms/all`
- [ ] Make sure `GET /api/forms/{key}` still returns closed and upcoming forms
- [ ] Pass the admin flag from `FormController` to the service
- [ ] Accept optional dates in the seed JSON files in `DatabaseInitializer`
- [ ] If 0B found that `DatabaseInitializer` overwrites forms: change it to insert only missing forms
- [ ] Service tests: date-order rule, equal dates allowed, past end date allowed, list filtering
- [ ] Integration tests:
  - [ ] Create and update with dates; `400` when start is after end; `403` for non-admins
  - [ ] `GET /api/forms` as user hides closed and upcoming forms
  - [ ] `GET /api/forms` as admin returns all forms with `status`
  - [ ] `GET /api/forms/{key}` for a closed form returns `200` with `status: CLOSED`
  - [ ] Regression: forms without dates and seed forms behave as before

### Track 2B — Backend submission enforcement
Needs: 1A, 1B · Size: 1.5 d · Owner:

- [ ] Call `assertAcceptsWrites` in submit (`POST /api/form-data/{key}`)
- [ ] Call `assertAcceptsWrites` in update (`PUT /api/form-data/submission/{id}`), after the ownership check
- [ ] Pass the admin flag from `FormDataController` to the service
- [ ] Map `FormNotOpenException` to `409` with `FORM_NOT_OPEN` in `@RestControllerAdvice`, ahead of any generic `IllegalStateException` handler
- [ ] Set `editable` on every submission returned by the submission endpoints
- [ ] Service tests: availability check called; `editable` correct for owner, non-owner and admin
- [ ] Integration tests:
  - [ ] User submits to a closed form → `409`, nothing saved
  - [ ] User submits within the grace period → `201`
  - [ ] Admin submits to a closed form → `201`
  - [ ] Owner edits after closing → `409`
  - [ ] Admin edits after closing → `200`
  - [ ] Submissions list returns correct `editable` values
  - [ ] Regression: submissions to forms without dates work as before

### Track 2C — Frontend form editor
Needs: 1C · Size: 1 d · Owner:

- [ ] Add "Available from" and "Available until" date inputs to `EditForm.tsx`
- [ ] Add a way to clear each date
- [ ] Add help text: the form closes at the end of the day, server time
- [ ] Load existing dates when editing a form
- [ ] Add the zod rule: start on or before end, error under "Available until"
- [ ] Send the dates in create and update requests
- [ ] Tests: fields render, load existing values, can be cleared, date-order error shown

### Track 2D — Frontend forms list and submission page (critical path)
Needs: 1C · Size: 2 d · Owner:

*Can be split between two developers: forms list / submission page.*

Forms list (`Forms.tsx`):
- [ ] Users: show "Open until {date}" when a form has an end date
- [ ] Admins: show status badges "Upcoming – opens {date}", "Open", "Closed"
- [ ] Tests for both views

Submission page (`FormSubmission.tsx`):
- [ ] Non-admin, form not `OPEN`: show "not accepting submissions" message instead of the form
- [ ] Non-admin, edit mode, submission not `editable`: show the message with a link to view the submission
- [ ] Admin on a closed or upcoming form: show the form with a warning banner
- [ ] On `FORM_NOT_OPEN` from the server: show an error and keep the entered values
- [ ] Tests for all four cases

Caching:
- [ ] Set a short `staleTime` (e.g. 60 s) on `['forms']` and `['form', formKey]`, keep refetch on window focus
- [ ] Invalidate both queries after a `FORM_NOT_OPEN` error

### Track 2E — Frontend submissions list
Needs: 1C · Size: 0.5 d · Owner:

- [ ] Show **Edit** in `FormSubmissions.tsx` only when `editable` is true
- [ ] Keep **View** always visible
- [ ] Check that `SubmissionDetail.tsx` still loads submissions for closed forms
- [ ] Tests: Edit hidden when `editable` is false; View always shown

### Track 2F — End-to-end test scripts
Needs: 0A · Size: 1 d · Owner:

*Can start right after Phase 0, so it doesn't delay 3A.*

- [ ] Test data setup: forms with past, current and future dates
- [ ] Scenario 1: admin creates a form with yesterday's end date; user doesn't see it; its URL shows "not open"
- [ ] Scenario 2: user submits to an open form; admin sets the end date to yesterday; user sees no Edit but can View
- [ ] Scenario 3: admin submits to a closed form successfully

**Exit criteria**
- [ ] All backend unit and integration tests pass, including regression tests
- [ ] All frontend unit tests pass with mocked API responses
- [ ] E2E scripts written and ready to run

---

## Phase 3 — Integration, Verification and Release

**Entry criteria**
- [ ] Phase 2 exit criteria met

### Track 3A — Integration and E2E (critical path)
Needs: 2A–2F · Size: 1 d · Owner:

- [ ] Run the frontend against the real backend
- [ ] Fix any differences from the API contract
- [ ] Run the three Selenium scenarios; all pass
- [ ] Manual test: a form closing at midnight is hidden from users at 00:00
- [ ] Manual test: submission accepted during the grace period, rejected after it (short grace period in a dev profile if needed)
- [ ] Manual test: the "form closed while filling in" error keeps entered values

### Track 3B — Quality checks
Needs: 2A–2E · Size: 0.5 d · Owner:

- [ ] Full build passes (`mvn clean install`)
- [ ] Backend coverage above 70%
- [ ] Frontend coverage above 70%
- [ ] ESLint and Prettier pass
- [ ] Regression: existing seed forms and all existing endpoints behave as before

### Track 3C — Documentation sign-off
Needs: 1D, 2A–2E · Size: 0.5 d · Owner:

- [ ] Update the 1D drafts with anything that changed during implementation
- [ ] Review UseCases.md, RequirementsSpecification.md and TechnicalSpecification.md
- [ ] Remove resolved assumptions from ImplementationPlan.md, section 2

**Exit criteria (Definition of Done)**
- [ ] All automated tests pass (backend, frontend, E2E) and coverage is at least 70%
- [ ] Manual midnight and grace period tests pass
- [ ] Specification documents updated and reviewed
- [ ] Forms that existed before the release behave exactly as before
- [ ] Feature ready for release
