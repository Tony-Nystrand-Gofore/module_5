# Impact Analysis: Start and End Dates for Forms

## Customer Request

> "Hey, we have some forms that should only be open for a limited time but right now there's no way to control that — people keep submitting to old forms. Would it be possible to add some kind of start/end date thing to forms?"

This analysis is based on [RequirementsSpecification.md](RequirementsSpecification.md), [TechnicalSpecification.md](TechnicalSpecification.md) and [UseCases.md](UseCases.md). The component and file names come from the technical specification.

## Summary

The customer wants each form to have an optional time window for accepting submissions. The key point is that **the backend must enforce the window**. Hiding closed forms in the UI isn't enough: someone with an old link, or with the page already open, could still submit (`POST /api/form-data/{key}`). Almost every layer is affected, but each change is small.

## Areas Affected

### 1. Database

- Add two nullable columns to `form`: `available_from` and `available_until`. Nullable means "no limit", so existing forms keep working unchanged.
- The existing columns are `TIMESTAMP` without time zone. To avoid time zone problems, use `TIMESTAMP WITH TIME ZONE` / `Instant` for these (see the open questions).
- Schema changes are applied automatically (Hibernate `ddl-auto: update`), so adding nullable columns is safe. There are no migration scripts. If the dates need to be required later, a migration tool would be needed.
- `form_data` needs no change.

### 2. Backend

| Component | Change |
|---|---|
| `entity/Form` | Add the two fields |
| `dto/*` (full form DTO and the summary DTO used by `GET /api/forms`) | Add both fields, plus a derived `status` (`UPCOMING` / `OPEN` / `CLOSED`) so the frontend doesn't have to work it out from the browser's clock |
| `mapper/*` (MapStruct) | Map the new fields; check the summary mapping too, since it currently returns only `formKey` and `title` |
| Form service (create/update) | Validation: start must be before end. Decide whether an end date in the past is allowed |
| **Form-data service (submit)** | **Core change:** reject submissions outside the window, using the server's clock |
| Form-data service (update submission, UC-07) | Decide whether users can still edit their submissions after the form closes |
| `@RestControllerAdvice` | Map "form not open" to a clear error code (e.g. `409 Conflict` or `403`) with a machine-readable error code the frontend can translate. Today `IllegalStateException` might be mapped to something generic |
| Form listing endpoint(s) | Decide whether regular users see closed and upcoming forms, or only open ones. Admins should always see every form |
| `config/DatabaseInitializer` | The seed form JSON files in `resources/forms/` should accept the optional dates |
| Testability | Inject a `java.time.Clock` instead of calling `now()` directly, so tests can check the boundaries reliably |

### 3. API Contract

- `GET /api/forms`, `GET /api/forms/all`, `GET /api/forms/{key}`: responses gain `availableFrom`, `availableUntil` and `status`.
- `POST` / `PUT /api/forms`: requests accept the two optional dates.
- `POST /api/form-data/{key}` (and maybe `PUT /api/form-data/submission/{id}`): new error response when the form is closed.
- **`GET /api/forms/{key}` must still return closed forms.** The page that shows a submission (`SubmissionDetail`) and the page for editing a submission need the form definition to display the field labels. Returning 404 for closed forms would break viewing old submissions.

### 4. Frontend

| Component | Change |
|---|---|
| `types/Form.ts` | New fields and a status type |
| `services/formClient.ts` | Pass the fields through; handle the new error response |
| `pages/EditForm.tsx` | Two date-time pickers (optional), a zod rule that start is before end, and probably a "clear" option for each date |
| `pages/Forms.tsx` | Filter out or label closed and upcoming forms (e.g. badges like "Closes 31 Jan", "Opens 1 Feb", "Closed"), with different views for admins and users |
| `pages/FormSubmission.tsx` | If the form isn't open, show a message instead of the form, or a disabled form. Also handle the case where the form closes while the user is filling it in: show the server's rejection clearly and keep what they typed |
| `pages/FormSubmissions.tsx` | Hide or disable **Edit** for submissions to closed forms, if the backend blocks those edits |
| React Query | The `['forms']` and `['form', key]` caches can hold an out-of-date status. Use a short `staleTime` or refetch when the page regains focus |
| i18n `translation.json` | New text: field labels, status badges, the "form closed" error, and dates formatted for the user's language |

### 5. Tests

- **Backend unit tests:** check the window at exactly the start time and exactly the end time (inclusive or exclusive?), only start set, only end set, neither set, and start after end. Use a fixed `Clock`.
- **Backend integration tests:** submitting to an upcoming form or a closed form gets the error response; admin create/update with dates; existing forms with no dates still accept submissions.
- **Frontend (Vitest):** date validation in the editor, status badges, the closed-form message, and handling the server rejection.
- **Selenium end-to-end:** admin creates a form with a window, then a user tries to submit after it closes.
- **Regression:** forms loaded from the seed files and all existing endpoints work unchanged when no dates are set.

### 6. Documentation

- **UseCases.md:** UC-03, UC-04, UC-07, UC-09 and UC-10 each need new alternative flows, plus authorization matrix rows if admins can bypass the window.
- **RequirementsSpecification.md:** add to sections 3.2 and 3.3.
- **TechnicalSpecification.md:** update the schema, the DTO examples and section 5 (API).

## Spec Problems to Fix First

1. **Is `GET /api/forms` public?** UseCases.md (UC-03) says it requires login. TechnicalSpecification.md (sections 5.3 and 6.2) says it's public. If it's public, anyone without logging in could see when forms open and close.
2. **No route for editing a form.** The routing table only has `/create-form`, but UC-10 (edit a form definition) exists. The date fields will be added in that editor, so confirm how the edit page is reached.
3. **The backend doesn't check submissions against the form definition** (listed under Known Limitations). The window check doesn't depend on that, but it is the first server-side check on submissions, so decide where it belongs.

## Unclear Points and Edge Cases

- **Date only or date and time?** "End date 31 Jan": does that mean 00:00 or 23:59:59?
- **Time zone:** server time, the admin's time, or a time zone chosen per form? Users in other time zones would see different local times.
- **Edits after closing:** can users still edit (UC-07) after the end date? That's probably the main question for the customer.
- **Admin override:** can admins submit to, or edit submissions for, a closed form?
- **What users see:** should closed and upcoming forms be hidden, or shown with a status? Should users who already submitted still see the form?
- **Form closes mid-fill:** a user starts before the end date and submits after it. Is there a grace period, or a hard cutoff?
- **Closing manually:** "people keep submitting to old forms" may really mean "let me close this now." A simple open/closed switch might cover it, alongside or instead of dates.
- **Reopening:** can an admin extend or clear the end date on a closed form? (Probably yes.)
- **Notifications:** emails or reminders before a form opens or closes? (Probably out of scope, since there are no notifications at all yet.)
- **Repeating windows:** does any form need to open on a schedule, e.g. monthly? (Probably out of scope.)

## Questions for the Customer

1. Do you need to set a specific time (e.g. 17:00), or is a date enough? If only a date, should the form close at the start or the end of that day?
2. Which time zone should the dates use? Are all your users in one time zone?
3. After a form closes, should people still be able to **edit** a submission they already sent?
4. Should closed forms (and forms not yet open) be **hidden** from users, or shown as "Closed" / "Opens on …"?
5. Should admins be able to submit to closed forms, e.g. to enter late responses on someone's behalf?
6. If someone is filling in a form when it closes, should their submission be rejected, or should there be a short grace period?
7. Would you also like a simple "Close now" / "Reopen" switch, or are start and end dates enough?
8. Should a form be able to have only a start date, or only an end date? (We'd suggest yes: no end date means open until changed.)
9. Do you need any notifications or reminders around opening and closing, or is that a later step?
10. For your existing forms: should they all stay open with no limit, or should we set end dates on some of them when we release this?

## Customers answers:
1. Use end of the day
2. Use server time zone
3. They should not be able to edit
4. Hide the forms from the user
5. Yes, admins should be allowed to do that
6. A short grace period would be fine, e.g 30min
7. Start and end dates are enough
8. Yes
9. We can take that later
10. Don't touch old forms