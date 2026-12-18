# Implementation Plan: Form Availability Window (Start and End Dates)

## 1. Background

The customer asked for a way to limit how long a form accepts submissions. The impact analysis and the customer's answers to the clarifying questions are in [ImpactAnalysis.md](ImpactAnalysis.md). This plan turns those answers into concrete changes.

## 2. Design Decisions

| # | Topic | Decision | Source |
|---|---|---|---|
| D1 | Granularity | Dates only, no time of day. A form opens at 00:00 on its start date and closes at the **end** of its end date (the start of the next day). | Answer 1 |
| D2 | Time zone | All date checks use the server's time zone, through an injected `java.time.Clock`. Dates are stored and sent as plain dates (`LocalDate`, ISO `YYYY-MM-DD`), with no time zone conversion in the browser. | Answer 2 |
| D3 | Optional dates | Start and end dates are each optional and independent. No start date means "already open"; no end date means "open until changed". | Answer 8 |
| D4 | Existing forms | Existing forms get no dates (both `NULL`), so they behave exactly as today. No data migration. | Answer 10 |
| D5 | Visibility | Regular users do **not** see forms that are upcoming or closed in the forms list. Admins see every form, with a status badge. | Answer 4 |
| D6 | Submissions after closing | Regular users cannot submit to a form, or edit their submission, once the form is closed (after the grace period). They can still **view** their past submissions. | Answer 3 |
| D7 | Admin override | Admins can submit to, and edit submissions for, forms in any state. | Answer 5 |
| D8 | Grace period | Submissions and submission edits are still accepted for **30 minutes** after the closing time. The grace period is configurable (`app.forms.submission-grace-period`, default `PT30M`). It applies only to accepting writes. For the forms list and the form status, the form counts as closed at the closing time. No grace period applies before the start date. | Answer 6 |
| D9 | Manual close | No separate open/close switch. An admin can close a form immediately by setting its end date to yesterday, and reopen it by moving or clearing the end date. | Answer 7 |
| D10 | Validation | If both dates are set, the start date must be on or before the end date. End dates in the past are allowed (see D9). | Analysis |
| D11 | Notifications | Out of scope. | Answer 9 |
| D12 | Enforcement | The backend enforces the window. The frontend only reflects it in the UI. A rejected write returns `409 Conflict` with error code `FORM_NOT_OPEN`. | Analysis |
| D13 | Status field | The backend computes `status` (`UPCOMING` / `OPEN` / `CLOSED`) for each form and a per-submission `editable` flag, so the frontend does not need to calculate dates itself. | Analysis |

### Window rules (reference)

With `zone` = server time zone and `now` = current instant from the `Clock`:

```
opensAt  = availableFrom  == null ? -∞ : availableFrom.atStartOfDay(zone)
closesAt = availableUntil == null ? +∞ : availableUntil.plusDays(1).atStartOfDay(zone)

status   = now <  opensAt  → UPCOMING
           now >= closesAt → CLOSED
           otherwise       → OPEN

acceptsWrites(user) = user is ADMIN
                      OR (now >= opensAt AND now < closesAt + gracePeriod)
```

### Assumptions to confirm during implementation

- **`GET /api/forms` access.** The specs disagree on whether it is public (see ImpactAnalysis.md, "Spec Problems"). This plan keeps the current behaviour and filters the list for everyone who is not an admin, including users who are not logged in.
- **Edit form route.** The routing table lists only `/create-form`. The date fields are added to `EditForm.tsx`, which is used for both creating and editing forms (UC-10). Confirm how the edit page is reached in the code.
- **`DatabaseInitializer`.** Check whether it overwrites existing forms at startup. If it does, it would reset dates set by an admin and must be changed to insert only forms that don't exist yet.

## 3. Database Changes

Add two nullable columns to the `form` table:

```sql
ALTER TABLE form ADD COLUMN available_from  DATE NULL;
ALTER TABLE form ADD COLUMN available_until DATE NULL;
```

- Hibernate (`ddl-auto: update`) adds the columns automatically. Existing rows get `NULL` (D4).
- Optional: index on `available_until` is not needed at current data volumes.
- `form_data` is unchanged.

## 4. Backend Changes

Package: `com.example.backend`.

### 4.1 Configuration

- `config/TimeConfig.java` (new): a `Clock` bean, `Clock.systemDefaultZone()` (D2).
- `application.yaml`: `app.forms.submission-grace-period: PT30M` (D8), bound with `@ConfigurationProperties` or `@Value` as `java.time.Duration`.

### 4.2 Entity

- `entity/Form.java`: add `LocalDate availableFrom` and `LocalDate availableUntil`, both nullable.

### 4.3 Availability logic

- `service/FormAvailabilityService.java` (new): the single place for the window rules above.
  - `FormStatus statusOf(Form form)`
  - `boolean acceptsWrites(Form form, boolean isAdmin)`
  - `void assertAcceptsWrites(Form form, boolean isAdmin)`, which throws `FormNotOpenException`
- `entity/FormStatus.java` (new enum, or in `dto/`): `UPCOMING`, `OPEN`, `CLOSED`.
- `service/FormNotOpenException.java` (new): extends `IllegalStateException`, so it fits the existing exception style but can be mapped to its own response.

### 4.4 DTOs and mappers

- Full form DTO: add `availableFrom`, `availableUntil`, `status`.
- Summary DTO used by `GET /api/forms` (currently `formKey`, `title`): add `availableFrom`, `availableUntil`, `status`.
- Create/update form request DTO: add optional `availableFrom` and `availableUntil`. Add a class-level Bean Validation constraint (`@ValidAvailabilityWindow`, with a `ConstraintValidator`) for D10.
- Submission DTO: add `editable` (boolean), computed for the current user (D6, D7, D13).
- `mapper/*`: map the new fields. `status` and `editable` depend on the clock and the user, so compute them in the service (or with a MapStruct `@Context`), not in the entity.

### 4.5 Services

- **Form service:**
  - Create and update store the dates. Validate D10 (in addition to Bean Validation, so the rule also holds for seed data).
  - The list method takes a flag for admin access. Non-admins get only forms with status `OPEN` (D5).
  - Get by key returns the form in any state, with its `status`. It must not return 404 for closed forms, because viewing old submissions needs the form definition.
- **Form-data service:**
  - Submit: load the form and call `assertAcceptsWrites(form, isAdmin)` before saving. If the form doesn't exist, keep the current behaviour.
  - Update submission: the existing ownership check, then `assertAcceptsWrites(form, isAdmin)` (D6, D7).
  - List and get submissions: fill in `editable` for each submission.

### 4.6 Controllers

- `FormController`: pass whether the caller has `ROLE_ADMIN` into the list method (from `Authentication`, which may be null for an anonymous call).
- `FormDataController`: pass the admin flag into submit and update.

### 4.7 Error handling

- `@RestControllerAdvice`: map `FormNotOpenException` to `409 Conflict` with body `{ "code": "FORM_NOT_OPEN", "message": "..." }`. Make sure this handler takes priority over any generic `IllegalStateException` handler.
- Map validation failures of the date rule to the existing `400 Bad Request` format, with field `availableUntil`.

### 4.8 Seed data

- `config/DatabaseInitializer`: accept the optional `availableFrom` and `availableUntil` in the JSON files under `resources/forms/`. Do not change the existing JSON files (D4). See the assumption in section 2 about overwriting.

## 5. API Changes

All changes are additive. Clients that ignore the new fields keep working.

| Endpoint | Change |
|---|---|
| `GET /api/forms` | Non-admins: only forms with status `OPEN`. Admins: all forms. Each item gets `availableFrom`, `availableUntil`, `status`. |
| `GET /api/forms/all` | Each item gets `availableFrom`, `availableUntil`, `status`. Apply the same admin-only filtering rule as `GET /api/forms`, so closed forms cannot be found through this endpoint. |
| `GET /api/forms/{key}` | Response gets `availableFrom`, `availableUntil`, `status`. Still returns closed and upcoming forms. |
| `POST /api/forms`, `PUT /api/forms/{key}` | Accept optional `availableFrom`, `availableUntil` (`YYYY-MM-DD`). `400` if start is after end. |
| `POST /api/form-data/{key}` | `409 Conflict` with `code: FORM_NOT_OPEN` when a non-admin submits outside the window plus grace period. |
| `PUT /api/form-data/submission/{id}` | Same `409` rule for non-admins. |
| `GET /api/form-data`, `GET /api/form-data/{key}`, `GET /api/form-data/submission/{id}` | Each submission gets `editable`. |

Example form response:

```json
{
  "formKey": "summer-survey",
  "title": "Summer Survey",
  "availableFrom": "2027-06-01",
  "availableUntil": "2027-06-30",
  "status": "OPEN"
}
```

Example error response:

```json
{
  "code": "FORM_NOT_OPEN",
  "message": "Form 'summer-survey' is not accepting submissions."
}
```

## 6. Frontend Changes

### 6.1 Types and API client

- `types/Form.ts`: add `availableFrom?: string | null`, `availableUntil?: string | null`, `status: 'UPCOMING' | 'OPEN' | 'CLOSED'`. Add `editable: boolean` to the submission type.
- `services/formClient.ts` / `services/http.ts`: pass the new fields through. Turn a `409` with `code: FORM_NOT_OPEN` into a typed error the pages can recognise.
- Date handling: treat dates as plain strings and format them as dates. **Do not** use `new Date("YYYY-MM-DD")`, which parses as UTC midnight and can show the previous day in some time zones.

### 6.2 Form editor (`pages/EditForm.tsx`)

- Two optional date inputs, "Available from" and "Available until", each with a way to clear it.
- Zod rule: if both are set, start must be on or before end. Show the error under "Available until".
- Help text: "The form closes at the end of this day (server time)."

### 6.3 Forms list (`pages/Forms.tsx`)

- Users see only what the backend returns (open forms). If a form has an end date, show "Open until {date}".
- Admins see all forms with a status badge: "Upcoming – opens {date}", "Open", "Closed".

### 6.4 Form submission page (`pages/FormSubmission.tsx`)

- New submission, non-admin, status not `OPEN`: show an information message ("This form is not currently accepting submissions") instead of the form.
- Edit mode, non-admin, submission not `editable`: show the same kind of message, with a link to view the submission.
- Admin on a closed or upcoming form: show the form with a warning banner that the form is closed for regular users.
- On a `FORM_NOT_OPEN` error from the server (the form closed while the user was filling it in): show an error message and keep the entered values.

### 6.5 Submissions list (`pages/FormSubmissions.tsx`)

- Show the **Edit** action only when `editable` is true. **View** is always available.

### 6.6 Submission detail (`pages/SubmissionDetail.tsx`)

- No functional change. Check that it still loads for closed forms.

### 6.7 Caching

- Give the `['forms']` and `['form', formKey]` queries a short `staleTime` (e.g. 60 seconds) and keep refetch on window focus, so the status does not stay out of date after a form closes.
- After a `FORM_NOT_OPEN` error, invalidate `['forms']` and `['form', formKey]`.

### 6.8 Translations

- Add keys to `public/locales/en/translation.json` (and any other language files), for example:
  - `formEditor.availableFrom`, `formEditor.availableUntil`, `formEditor.availableUntilHelp`, `formEditor.errors.dateOrder`
  - `forms.status.upcoming`, `forms.status.open`, `forms.status.closed`, `forms.openUntil`
  - `form.notOpen`, `form.adminClosedWarning`, `form.errors.formNotOpen`
- Format dates with the user's selected language.

## 7. Testing Plan

### 7.1 Backend unit tests (JUnit 5, Mockito, fixed `Clock`)

`FormAvailabilityService`:

| Case | Expected |
|---|---|
| No dates | `OPEN`, accepts writes |
| Only start date, today before it | `UPCOMING`, rejects |
| Only start date, at 00:00 on start date | `OPEN`, accepts |
| Only end date, at 23:59 on end date | `OPEN`, accepts |
| Only end date, at 00:00 the next day | `CLOSED`, accepts (grace period) |
| Only end date, at 00:29 the next day | `CLOSED`, accepts (grace period) |
| Only end date, at 00:30 the next day | `CLOSED`, rejects |
| Start and end on the same day | `OPEN` for that whole day |
| Closed form, admin | accepts |
| Upcoming form, admin | accepts |
| Grace period set to a different value in configuration | the configured value is used |

Also:

- Form service: start after end is rejected; equal dates accepted; end date in the past accepted; list filtering for users and admins; get by key returns closed forms.
- Form-data service: submit and update call the availability check; `editable` is set correctly for owner, non-owner and admin.
- Date-order validator (`@ValidAvailabilityWindow`).

### 7.2 Backend integration tests (Spring Boot Test, H2 / Testcontainers)

- `POST /api/forms` and `PUT /api/forms/{key}` with dates: saved and returned; `400` when start is after end; `403` for non-admins (existing behaviour).
- `GET /api/forms` as user: closed and upcoming forms are not listed. As admin: all forms with `status`.
- `GET /api/forms/{key}` for a closed form returns `200` with `status: CLOSED`.
- `POST /api/form-data/{key}` as user to a closed form: `409` with `FORM_NOT_OPEN`, nothing saved. As admin: `201`.
- `PUT /api/form-data/submission/{id}` as owner after closing: `409`. As admin: `200`.
- Submissions list returns the correct `editable` values.
- Regression: forms without dates (including seed forms) behave exactly as before.

### 7.3 Frontend tests (Vitest, Testing Library)

- `EditForm`: date fields render, load existing values, can be cleared; the date-order error appears.
- `Forms`: status badges for admins; "Open until" text for users.
- `FormSubmission`: "not open" message for non-admins; warning banner for admins; `FORM_NOT_OPEN` error keeps the entered values.
- `FormSubmissions`: Edit hidden when `editable` is false; View always shown.
- Date formatting: `"2027-01-31"` is shown as 31 Jan in a time zone behind UTC (no off-by-one day).

### 7.4 End-to-end tests (Selenium)

1. Admin creates a form with an end date of yesterday. User does not see it in the list; opening its URL shows the "not open" message.
2. Admin creates a form open today. User submits it successfully. Admin sets the end date to yesterday. User sees no Edit action for the submission but can still view it.
3. Admin submits to a closed form successfully.

### 7.5 Coverage

- Keep backend and frontend unit coverage above the 70% target (RequirementsSpecification.md, section 4.4).

## 8. Documentation Updates

- **UseCases.md**
  - UC-03: users see only open forms; admins see all forms with status.
  - UC-04: new alternative flow "Form not open" (including the grace period and the admin override).
  - UC-07: new alternative flow "Form closed", where users can no longer edit.
  - UC-09 / UC-10: new optional properties "Available from" and "Available until", with the date-order validation.
  - Authorization summary: add "Submit to / edit submissions for a closed form: User No, Admin Yes".
- **RequirementsSpecification.md**: add the availability window to sections 3.2 and 3.3.
- **TechnicalSpecification.md**: update the `form` table, the field and DTO examples, section 5 (API), the new configuration property, and the error response format.

## 9. Phased Implementation Plan

The work is split into four phases. Within each phase, the work is divided into **tracks**: groups of tasks that can be done concurrently by different developers, because they touch different files and depend only on earlier phases. The plan assumes up to four developers (for example two backend and two frontend), but it also works with fewer people taking tracks one after another.

**How phases and tracks relate:**
- A phase's **entry criteria** must be met before its tracks start.
- A phase's **exit criteria** are the checkpoint that closes it.
- A track may start early if all the tracks it depends on are finished, even if the rest of the previous phase is not. The dependency column in each table lists exactly what each track needs.
- **Frontend tracks do not wait for the backend.** They build against the API contract agreed in Phase 0 and use mocked API responses in their tests. They are connected to the real backend in Phase 3.

The estimates are rough sizes in developer-days, used only to find the critical path.

### Phase 0 — Contract and Preparation

**Goal:** settle everything both sides depend on, so backend and frontend can work in parallel without waiting on each other.

**Entry criteria:**
- This plan is approved.
- The customer's answers (ImpactAnalysis.md) are accepted as the requirements.

| Track | Tasks | Depends on | Size |
|---|---|---|---|
| **0A — API contract** | Freeze the JSON shapes in section 5: field names `availableFrom`, `availableUntil`, `status`, `editable`; date format `YYYY-MM-DD`; the `409` / `FORM_NOT_OPEN` error body. Add `FormStatus` enum and the new DTO fields as empty stubs so both sides compile against them. | — | 0.5 |
| **0B — Verify assumptions** | Check the three assumptions in section 2 in the real code: `GET /api/forms` access, how the form edit route works, and whether `DatabaseInitializer` overwrites existing forms. Record the results in this plan. | — | 0.5 |

**Exit criteria:**
- The API contract is written down and agreed by backend and frontend developers.
- All three assumptions are confirmed, or the plan is updated to match the code.

### Phase 1 — Foundations

**Goal:** build the pieces that later work is built on, each tested on its own.

**Entry criteria:** Phase 0 exit criteria met.

| Track | Tasks | Depends on | Size |
|---|---|---|---|
| **1A — Backend availability logic** | `Clock` bean (`config/TimeConfig`), grace period setting, `FormNotOpenException`, `FormAvailabilityService` (section 4.3). Unit tests for every case in the table in section 7.1. | 0A | 1 |
| **1B — Backend data model** | Date fields on the `Form` entity; new fields on the form, summary, request and submission DTOs; mapper updates; `@ValidAvailabilityWindow` validator with tests. Check that the columns are added and existing forms load with `NULL` dates. | 0A | 1 |
| **1C — Frontend foundation** | `types/Form.ts` changes; typed `FORM_NOT_OPEN` error in `formClient.ts` / `http.ts`; date formatting helper with the time zone test from section 7.3; all new translation keys (section 6.8); mock API data for the new fields. | 0A | 1 |
| **1D — Documentation** | Update UseCases.md, RequirementsSpecification.md and TechnicalSpecification.md (section 8) from the agreed contract. | 0A | 0.5 |

**Exit criteria:**
- Backend and frontend both build.
- All unit tests from tracks 1A, 1B and 1C pass.
- Draft documentation updates are ready for review.

### Phase 2 — Feature Implementation

**Goal:** build the visible feature on both sides.

**Entry criteria:** Phase 1 exit criteria met (or, per track, the tracks listed under "Depends on" are finished).

| Track | Tasks | Depends on | Size |
|---|---|---|---|
| **2A — Backend form management** | Store dates on create and update; return `status` from all form endpoints; filter `GET /api/forms` and `GET /api/forms/all` for non-admins; optional dates in `DatabaseInitializer` (fixed according to 0B). Service and integration tests for the form endpoints (sections 7.1 and 7.2). | 1A, 1B | 1.5 |
| **2B — Backend submission enforcement** | Availability check in submit and update; `409` handler in `@RestControllerAdvice`; `editable` in submission responses. Service and integration tests for the submission endpoints, including the admin override and the grace period. | 1A, 1B | 1.5 |
| **2C — Frontend form editor** | Date inputs, clear buttons, help text and zod date-order rule in `EditForm.tsx`, with tests. | 1C | 1 |
| **2D — Frontend forms list and submission page** | Status badges and "Open until" in `Forms.tsx`; "not open" message, admin warning banner, `FORM_NOT_OPEN` handling that keeps entered values in `FormSubmission.tsx`; caching changes (section 6.7). Tests for all of these. | 1C | 2 |
| **2E — Frontend submissions list** | Show Edit only when `editable` is true in `FormSubmissions.tsx`; check that `SubmissionDetail.tsx` still works for closed forms. Tests. | 1C | 0.5 |
| **2F — End-to-end test scripts** | Write the three Selenium scenarios from section 7.4, including test data setup (forms with past and future dates). | 0A | 1 |

**Notes on parallel work:**
- 2A and 2B change different services and controllers (`FormService` / `FormController` vs. `FormDataService` / `FormDataController`). The only shared file is the exception handler, which only 2B changes.
- 2C, 2D and 2E change different pages. 2D is the largest track. If a fifth developer is available, split it into the forms list and the submission page.
- 2E is small. The developer who finishes it can help with 2D or 2F.

**Exit criteria:**
- All backend unit and integration tests pass, including regression tests for forms without dates.
- All frontend unit tests pass using mocked API responses.
- The E2E scripts are written and ready to run.

### Phase 3 — Integration, Verification and Release

**Goal:** connect frontend and backend, verify the whole feature, and prepare it for release.

**Entry criteria:** Phase 2 exit criteria met.

| Track | Tasks | Depends on | Size |
|---|---|---|---|
| **3A — Integration and E2E** | Run the frontend against the real backend. Run the Selenium scenarios. Manual test of a form closing at midnight, including the grace period (use a short grace period in a dev profile if needed). Fix any differences from the contract. | 2A–2F | 1 |
| **3B — Quality checks** | Full build (`mvn clean install`); check coverage stays above 70%; run lint and Prettier; regression check that existing seed forms and all existing endpoints behave as before. | 2A–2E | 0.5 |
| **3C — Documentation sign-off** | Update the documentation drafted in 1D with anything that changed during implementation; review. | 1D, 2A–2E | 0.5 |

3A, 3B and 3C can run concurrently. Bugs found in 3A are fixed by the owner of the track where the code was written.

**Exit criteria (Definition of Done for the feature):**
- All automated tests pass (backend, frontend, E2E) and coverage is at least 70%.
- The manual midnight and grace period test passes.
- The three specification documents are updated and reviewed.
- Forms that existed before the release behave exactly as before.

## 10. Dependencies and Concurrency Map

### 10.1 Dependency graph

Arrows mean "must finish before". Tracks in the same column run at the same time. The critical path is highlighted in red.

```mermaid
flowchart LR
    subgraph P0["Phase 0 — Contract"]
        A0["0A API contract<br/>0.5d"]
        B0["0B Verify assumptions<br/>0.5d"]
    end
    subgraph P1["Phase 1 — Foundations"]
        A1["1A Availability logic<br/>1d"]
        B1["1B Data model<br/>1d"]
        C1["1C Frontend foundation<br/>1d"]
        D1["1D Documentation<br/>0.5d"]
    end
    subgraph P2["Phase 2 — Features"]
        A2["2A Form management<br/>1.5d"]
        B2["2B Submission enforcement<br/>1.5d"]
        C2["2C Form editor<br/>1d"]
        D2["2D Forms list & submission page<br/>2d"]
        E2["2E Submissions list<br/>0.5d"]
        F2["2F E2E scripts<br/>1d"]
    end
    subgraph P3["Phase 3 — Integration"]
        A3["3A Integration & E2E<br/>1d"]
        B3["3B Quality checks<br/>0.5d"]
        C3["3C Docs sign-off<br/>0.5d"]
    end

    A0 --> A1 & B1 & C1 & D1 & F2
    B0 --> A2
    A1 --> A2 & B2
    B1 --> A2 & B2
    C1 --> C2 & D2 & E2
    A2 & B2 & C2 & D2 & E2 & F2 --> A3
    A2 & B2 & C2 & D2 & E2 --> B3
    D1 --> C3
    A2 & B2 & C2 & D2 & E2 --> C3

    classDef critical fill:#fde2e2,stroke:#c0392b,stroke-width:2px;
    class A0,C1,D2,A3 critical;
```

### 10.2 Timeline (four developers)

Times are in days from the start. Frontend developer 2 starts 2F early: it only depends on the contract (0A), so writing the E2E scripts first keeps them from delaying 3A.

| Developer | 0 – 0.5 | 0.5 – 1.5 | 1.5 – 2.5 | 2.5 – 3.5 | 3.5 – 4.5 |
|---|---|---|---|---|---|
| Backend dev 1 | 0A | 1A | 2A (to 3.0) | 2A, then supports 3A / bug fixes | 3A support |
| Backend dev 2 | 0B | 1B | 2B (to 3.0) | 2B, then supports 2D / 3B prep | 3B (to 4.0) |
| Frontend dev 1 | joins 0A review | **1C** | **2D** | **2D** | **3A** |
| Frontend dev 2 | joins 0A review | 1D (to 1.0), 2F | 2F (to 2.0), 2C (to 3.0) | 2C, 2E (to 3.5) | 3C (to 4.0) |

Key moments:
- **Day 0.5:** contract frozen (end of Phase 0).
- **Day 1.5:** all foundations done (end of Phase 1).
- **Day 3.5:** all features done (end of Phase 2).
- **Day 4.5:** feature verified and ready for release (end of Phase 3).

Bold cells are the critical path.

### 10.3 Critical path

**0A API contract → 1C Frontend foundation → 2D Forms list and submission page → 3A Integration and E2E**

≈ 0.5 + 1 + 2 + 1 = **4.5 developer-days of elapsed time** with four developers, compared with about 14 developer-days if one person did all the tracks in order.

- **2D is the bottleneck.** It is the largest single track and nothing in Phase 3 can finish without it. Splitting 2D between two developers (forms list / submission page) shortens the critical path by about one day.
- **The backend has slack.** The backend path (0A → 1A/1B → 2A/2B) finishes about half a day before 2D. Backend developers can use that time to help with 2D (for example, pairing on the error handling against the real `409`) or to prepare 3B.
- **The biggest schedule risk is Phase 0.** If the API contract changes after Phase 0, both the frontend tracks and the backend tracks need rework. Freeze it before starting Phase 1.
- **Second risk is 0B.** If `DatabaseInitializer` does overwrite existing forms, 2A grows. That is not on the critical path, but it uses up the backend's slack.
