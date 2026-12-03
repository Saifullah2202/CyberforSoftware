# Week 5 cross-tool triage

Your name: Malik Saif Ullah
Date: 12/03/2026
Atrium address and port: Week 4's temporary local test server was `http://127.0.0.1:57295` (stopped after testing); the project checks use fresh throwaway apps.
Atrium version or date of local copy: Atrium 0.1.0, local copy checked 12/03/2026.

ZAP was not available as a command, so no ZAP spider, active scan, alert list, or ZAP request/response record exists. I could not find a Week 4 README; I used `labs/week-04/runtime-evidence.md` and the local checks instead. No passwords or full session cookies are recorded below.

## 1. Scan coverage and sources

- Static evidence: `npm run scan` ran successfully and reported three Semgrep matches for `sql-built-by-joining-text`: `src/db/reset.js:12-13` (S1), `src/handlers/directory.js:8-11` (S2), and `src/handlers/resources.js:1-5` (S3).
- Runtime evidence: `labs/week-04/runtime-evidence.md`, the focused `npm run check` output, and `npm run check:session` / `npm run check:access`. ZAP itself was not run.
- Signed-in account used for protected routes: Alice Nolan (`alice.nolan`, staff), using a fresh seeded test database.
- Evidence that a protected route returned its page rather than `/login`: Alice's authenticated `GET /dashboard` returned 200 and included her name; `GET /directory?q=Alice` returned 200 with Alice in the results. The Week 4 manual request record contains the local address and port.
- Active scan target and how login and logout stayed outside it, if I used ZAP: Not applicable; no active scan or target.
- An entry my scan did not reproduce, and how I checked it instead: S1 looked like joined SQL text, but source inspection shows a fixed statement with placeholders and values passed separately to `addUser.run(...)` in `src/db/reset.js:12-13,30-42`. The three scan matches have different dataflows; a textual match alone did not settle their status.

## 2. The queue

| ID | Status | Evidence or missing check | Overlap with another ID? | Investigate now, later, or close? |
|---|---|---|---|---|
| S1 | **ruled out** | `src/db/reset.js:12-13,30-42`: fixed SQL template uses placeholders; row values are supplied separately. | Same Semgrep rule as S2/S3, but different statement and no user-controlled SQL text. | Close for this version; reopen if values are later concatenated into the SQL. |
| S2 | **supported** | `src/handlers/directory.js:8-13` concatenates `q` into SQL. `npm run check`: ordinary Keane search found Bob; the built-in boolean-condition check returned everyone, and the quote check returned 500. | The manual HTML reflection on the same route is a separate output-encoding issue, not the same SQL construction flaw. ZAP ID mapping is unavailable. | Investigate now. |
| S3 | **ruled out** | `src/handlers/resources.js:1-5,18`: fixed SQL has an `id` placeholder; `req.params.id` is passed to `.get(...)` separately. | Same rule as S1/S2, but no user input is joined into the SQL text. | Close for this version; reopen if the query or value binding changes. |
| Z1 | **needs review** | No ZAP alert export, request, response, risk, or confidence was available. Manual Week 4 testing found a reflected-markup response on `/directory`, but it cannot be assigned to Z1 without the report. | It may overlap the manual directory output observation; not established. | Investigate now by obtaining the ZAP alert and exact request/response. |
| Z2 | **needs review** | ZAP was not run; alert name, endpoint, input, and response are unknown. | Unknown; no evidence to compare. | Later, after retrieving the ZAP report. |
| Z3 | **needs review** | ZAP was not run; alert name, endpoint, input, and response are unknown. | Unknown; no evidence to compare. | Later, after retrieving the ZAP report. |
| Z4 | **needs review** | ZAP was not run; alert name, endpoint, input, and response are unknown. | Unknown; no evidence to compare. | Later, after retrieving the ZAP report. |
| Z5 | **needs review** | No Z5 response or alert details were available. `npm run check:session` independently reports a source-defined session key, `HttpOnly` off, and `SameSite` unset; that does not prove Z5 is about the session. | Possible relationship to session configuration, but no ZAP ID mapping is established. | Investigate now by obtaining Z5's alert and comparing its response with a fresh login response. |

The ZAP IDs are deliberately left unmapped rather than assigned names from guesswork. To settle Z1-Z5, I need the ZAP alert export or History entries with alert name, affected URL, request, response, risk and confidence.

Separate from these eight IDs, `npm run check:access` also found that Alice could read Bob's profile, change Bob's profile through the form, and list all accounts. Those results need their own follow-up; without the missing ZAP report I cannot tell whether any corresponds to Z1-Z5.

## 3. First three matters to investigate

1. **First:**
   - Queue ID or IDs: S2
   - Account and place: Alice, signed in; `GET /directory` search; `src/handlers/directory.js:8-13`.
   - Why first: The source shows search text inserted into SQL, and the local check observed broadened results and a server error. This is the strongest directly supported issue in the queue.
   - Next check: Bind the `LIKE` value as a parameter and rerun ordinary, no-match, and special-input checks; inspect the ZAP record separately if it maps to this route.
2. **Second:**
   - Queue ID or IDs: Z5
   - Account and place: ZAP account/context unknown; local session check used a fresh Alice sign-in.
   - Why second: The prompt singles out Z5's response, while the independent session check found unsafe session settings. The connection is only a lead; Z5's identity is not verified.
   - Next check: Retrieve Z5's exact alert, request and response; compare its cookie attributes with a fresh `POST /login` response and `src/config/session.js`.
3. **Third:**
   - Queue ID or IDs: Z1
   - Account and place: ZAP account/context unknown; manual evidence is Alice's authenticated `GET /directory?q=%3Cu%3EW9%3C%2Fu%3E`.
   - Why third: The manual response contains the marker as HTML, but neither an executable impact nor a ZAP alert mapping has been established.
   - Next check: Get Z1's ZAP request and response, then repeat only that exact benign test input and inspect the response and browser rendering.

## 4. One exclusion or combination

- Entry ID: S1
- Close, exclude from active work, or combine with another entry? Close as a SQL-injection finding for the current code; do not combine it with S2 or S3.
- Evidence for this decision: `src/db/reset.js:12-13` contains a constant SQL template with placeholders; `src/db/reset.js:30-42` binds the user fields through `addUser.run(...)`.
- What change would make me reopen it: Any change that puts seed values or other external data into the SQL string instead of binding them separately.

## 5. One static and runtime comparison

- Semgrep entry and ZAP entry: S2 is identified. There is no verified ZAP entry to pair with it; Z1 is only a possible, unconfirmed match to the manual HTML observation.
- What the code observation shows: `src/handlers/directory.js:19-21` obtains `q` from the request and passes it to `searchDirectory`; lines 8-13 concatenate it into the SQL statement. Separately, `views/directory/index.ejs:20` emits `q` without HTML escaping.
- What the request and response show: `npm run check` reports normal Keane search returns Bob, the built-in special-input check returns all three colleagues, and an unmatched quote produces 500. The Week 4 manual request returned 200 with `<u>W9</u>` present as markup in the response.
- Do they concern the same underlying matter? The S2 code and search-check result concern SQL construction. The markup response concerns HTML output encoding. They share the `q` input and route but are separate sinks and separate fixes; without ZAP output I cannot say either is Z1.
- One claim they do not yet prove: The markup response does not prove script execution, and the directory SQL result does not prove access to arbitrary tables or data modification.

## 6. One finding for a colleague

**Finding:** The authenticated directory search has a supported SQL-injection issue in `src/handlers/directory.js:8-13`: request parameter `q` is concatenated into the SQL before it is prepared. In local checks, an ordinary search returned Bob Keane, while the built-in special-input test broadened the results to all three seeded colleagues and a quote test returned 500. The demonstrated impact is limited to this read-only directory route and test data; broader database impact is untested. Use a bound parameter for the complete `LIKE` value and rerun the ordinary, no-match, and special-input checks.

**Evidence references:** `npm run scan` output (S2); `npm run check` output; Week 4 manual record in `labs/week-04/runtime-evidence.md`; source at `src/handlers/directory.js:8-13`.

---

## Optional, if you had time

`src/config/session.js:5,8,12-14` shows that the session key is hard-coded and that `HttpOnly` and `SameSite` are disabled. The Z5 response cannot show where the secret is defined; source inspection alone cannot prove what cookie attributes the server actually sent. There is no Z5 response available here, but `npm run check:session` independently inspected a fresh sign-in response and reported `HttpOnly` off and `SameSite` not set; a ZAP response would still be needed to identify Z5 and its exact observation.
