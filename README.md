# BUBT Annex Attendance Assistant — v1.5.2

## Auto Submit (v1.5.2)

1. Open Annex New Attendance and sign into the assistant. Select Intake, Section and Course.
2. Set From/To if needed (inclusive; either may be blank). With neither set, every saved date is included in review.
3. Click **Auto Submit · Review first**. The review shows the exact date/period list and present/absent counts, with locally confirmed periods skipped and filled-only periods unchecked by default. Counts are for the full Marks Portal roster. Unknown values are checked against the selected Annex roster before submitting; periods with no known attendance remain blocked. Compare the list against official Annex history; the extension cannot query it.
4. Check only periods that have not been submitted, acknowledge the review and click **Confirm & submit N periods**. Each period uses No. of Class = 1. No combined submissions in automatic mode.
5. The assistant verifies the form, student roster and checkbox values, clicks the actual Annex Submit Attendance button once, and waits for a new visible success message. Only then does it reload and continue the next reviewed period. The final confirmed period ends the run.
6. **Stop** prevents additional clicks, but an already sent request may still finish. If success is not recognized within 45 seconds, storage fails, the roster or source changes, or the page navigates before confirmation, the batch stops without retrying. Verify Annex before restarting. Native Annex confirmations are not bypassed.

v1.5.1 restores the approved course and date range after each confirmed refresh. Transient query parameters on the same Annex New Attendance route no longer invalidate the batch; actual context changes still stop it and identify the changed fields. The assistant waits for the form to become ready before resuming.

Keep the Annex tab open and do not submit the same course in another tab. The batch is tab-scoped and resumes only after a confirmed submission and an expected refresh; it does not resume after closing the tab, reauthentication or an ambiguous submission. Auto mode requires every Annex student ID to exist uniquely in the Marks Portal roster, with a valid boolean attendance value for that period and an available checkbox. Extra Marks Portal students (including those without attendance for that period) are ignored. Duplicate or invalid IDs, empty lists, and missing Annex student IDs block submission. A uniquely identifiable Submit Attendance button is required. Manual Fill / Fill Next / manual submission remain available. No server changes or new browser permissions. The queue stores only course/date/period metadata, status and a compact change detector (not student attendance or credentials). Production Annex acceptance testing is still required.

---

## Historical v1.4.0 workflow

The statements below describe the original manual workflow, which remains available independently of Auto Submit.

This build replaces the old Excel-upload demo with a server-connected workflow.

## What changed

- Uses the **same Marks/Course Portal server and teacher login**.
- No `.xlsx` or `.csv` upload is used anywhere.
- After login, the teacher selects **Intake → Section → Course**.
- The extension reads that course's saved attendance directly from the protected Marks Portal attendance API.
- Optional **From / To** date filters limit the attendance list. Leave both blank to show all saved attendance.
- Every period has its own **Fill** button.
- **Fill Next Attendance** advances through the currently visible date/period list.
- Multiple periods on the same date are grouped under one date row.
  - If their attendance is identical, **Fill N periods** fills them together by setting Annex **No. of Class = N** and applying the shared attendance.
  - If the attendance differs, combined fill is disabled and each period must be filled individually.
- The extension **never submits attendance**. The teacher must review the Annex form and click Annex Submit manually.

## Data/API flow

1. Extension login → `POST /api/auth/login`
2. Existing teacher token is stored in extension storage and validated through `GET /api/auth/profile`.
3. Teacher courses → `GET /api/courses?archived=false`
4. Attendance sheet → `GET /api/attendance/sheet?courseId=...`
5. Content script selects the matching Annex Course, Intake, Section, Date and No. of Class, then changes only the visible student attendance checkboxes.

All API calls are performed by the extension background service worker. The Annex page does not receive the teacher password or JWT.

## Server changes

**None required for the supplied Course Portal server version.** It already has all required protected endpoints and returns course intake/section plus period-wise attendance matrix data.

The extension is configured to use the same production API found in the supplied Course Portal client:

`https://course-management-server-1l1s.onrender.com/api`

## Install / test

1. Extract this zip to a folder.
2. Open `chrome://extensions/` or `edge://extensions/`.
3. Turn on **Developer mode**.
4. Choose **Load unpacked** and select the extracted extension folder.
5. Open BUBT Annex → **New Attendance**.
6. Open **Attendance Assistant**.
7. Sign in with your Marks Portal teacher account.
8. Select Intake, Section and Course.
9. Optionally select From/To dates.
10. Click any period's **Fill** button, a same-attendance group's **Fill N periods** button, or **Fill Next Attendance**.
11. Verify the Annex form and manually click Annex Submit.

## Safety rule

There is no code that clicks or invokes an Annex Submit/Save button. The extension may locate the button solely to scroll to it. Annex submission always remains manual.


## UI refresh (v1.1.0)
This version updates the extension interface with a more premium teacher-friendly design, clearer dropdown grouping for multiple periods, and more descriptive button labels.


## Premium UI (v1.2.0)
This release completely redesigns the extension drawer and attendance session controls while preserving the same secure Marks Portal server workflow and manual Annex submit behavior.


## Seamless attendance workflow (v1.4.0)

1. Install or **Reload** the extension in `chrome://extensions/` after replacing the extracted folder. Refresh the Annex tab once after updating the extension.
2. On Annex **New Attendance**, open the Attendance Assistant and choose Intake, Section, and Course as usual.
3. Fill an attendance date in Annex using the assistant and check the student checkboxes.
4. **Click Annex Submit yourself.** The assistant does not submit or bypass any Annex confirmation.
5. If Annex displays a **new successful attendance-submission message**, the assistant automatically reloads the Annex page. After reload, the assistant reappears open with the previous course, filters and attendance list already selected (server loading may take a moment).
6. Choose the next saved attendance date and fill again. Your last filled date and expanded period rows remain remembered.
7. If Annex saves data but does not provide a new detectable on-page success confirmation, click **↻ Refresh** beside **Rescan** to reload Annex and restore the same workspace. Do not refresh before Annex confirms the record was saved.
8. You can switch off **Ready for the next date** if you prefer to control refresh manually.

Clicking the extension **×** or elsewhere on Annex (other than its Submit button) closes the drawer; clicking the launcher reopens it. If you deliberately close the drawer, it stays closed after a page refresh.

### Storage and safety
- Remembered UI preferences are kept separately per Annex browser tab using `chrome.storage.session` and are cleared when the tab closes. They are never sent to the Annex server or Marks Portal API.
- Existing Marks Portal account/token storage is unchanged. No new passwords, student list, roll-number data, or attendance matrix is stored as UI state.
- The extension **never** clicks Annex Submit or invokes its submit action. It only observes the teacher's manual submission and, after a newly detected success message, reloads the page.
- An actual page reload temporarily tears down and recreates a page-injected drawer. This build restores it automatically; a completely uninterrupted browser-native panel would need a separate Chrome Side Panel version.

### Testing note
The fill/restore/next-date workflow and fresh-success-triggered page reload were checked using a local browser mock of the Annex form. Actual Annex production DOM and submission behavior need a live signed-in acceptance check because Annex is a third-party site.

## v1.4.0: Faster, safer progress workflow

- Filling **any individual period** sets Annex **No. of Class = 1**, including period 2 or later. The period number identifies the source attendance; it is not the number of classes being submitted.
- Filling an identical-attendance group together still sets **No. of Class = N** (e.g. 2 for two periods).
- After filling the Annex checkboxes, the assistant scrolls the **Annex webpage** to its visible Submit control, without clicking it. If a Submit control cannot be found, it scrolls toward the bottom of the attendance table.
- A small **green circled check** marks each filled period and its date (e.g. **1/2 filled**, **2/2 filled**). The assistant also remembers its progress in Chrome's tab-scoped extension session storage across manual and automatic Annex refresh.
- **Filled** means the extension populated the form; **Submitted** appears only if a fresh success confirmation is detected after the teacher manually clicks Annex Submit. Progress markers are not Annex's official submission history.
- Fill Next skips locally marked periods, including after a reload. An unsubmitted fill may still appear marked after a manual refresh; teachers should verify submission in Annex. Refill a row to try again.
- Progress is stored separately per course and cleared on extension logout/account change. Closing the Annex tab clears the tab-scoped progress. No attendance values or student lists are persisted by this feature.
