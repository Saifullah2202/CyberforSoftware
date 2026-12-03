# Week 4 runtime evidence

Your name: Malik Saif Ullah
Date: 12/03/2026
Atrium address and port: `http://127.0.0.1:57295` (temporary local test server; stopped after the requests)
ZAP run: Not performed. ZAP was not available as a command on this machine. I did not run a spider or active scan.

I could not find a Week 4 README in `labs/week-04`; I used the prompts in this evidence file. The focused manual requests below ran against a fresh, throwaway Atrium database. No full session cookie value was recorded.

## 1. Coverage before sign-in

- Account state: Signed out; the first request had no session cookie.
- Routes reached by the spider: None established. ZAP was unavailable, so I did not run its spider.
- My direct `GET /directory` request: `302` with `Location: /login`; following that redirect with `GET /login` returned `200`.
- What this run could not test: Spider coverage, ZAP alerts, and any route or state beyond the direct requests recorded here.

## 2. Coverage after sign-in

- Seeded account used: Alice Nolan (`alice.nolan`), a staff account. I did not record the password or full cookie.
- Evidence that ZAP received the dashboard as this account: Not applicable; ZAP was not run. In my manual HTTP check, signing in redirected to `/dashboard`, and authenticated `GET /dashboard` returned `200` and included Alice Nolan.
- Evidence that ZAP received `/directory?q=Alice` as this account: Not applicable; ZAP was not run. My authenticated manual `GET /directory?q=Alice` returned `200` and the result table included Alice Nolan.
- Routes reached as this user: Manually reached `/dashboard` and `/directory?q=Alice`.
- Routes or states newly reached compared with section 1: The dashboard and a directory search, both using Alice's authenticated session.
- Active scan target and how I kept login and logout out of it: No active scan was run, so there was no scan target or scan scope to configure.

## 3. Scanner alert

- Alert name: No ZAP alert was observed. Manual testing showed that directory search text is reflected as markup; this is not a scanner alert.
- Risk and confidence as ZAP reported them: Not available; ZAP did not run.
- Method and affected URL: No ZAP request. My manual comparison used `GET /directory?q=Alice` and `GET /directory?q=%3Cu%3EW9%3C%2Fu%3E`.
- The input ZAP sent: None. In my manual check I used the harmless formatting tag `<u>W9</u>`.
- Response status and relevant evidence: The manual marker request returned `200`. The response summary contained `Showing colleagues matching <strong><u>W9</u></strong>.`, so the tag was present as HTML rather than escaped text.
- Where I saw the request and response: In the console output from a short local HTTP check against a temporary server, not in ZAP's History or Alerts panels.

## 4. Manual comparison

**Ordinary search**

- Account, method and full URL: Alice Nolan; `GET http://127.0.0.1:57295/directory?q=Alice`.
- Status and any redirect: `200`; no redirect.
- Relevant response text or visible result: The result table contained Alice Nolan.

**Alert request repeated by me**

- Account, method and full URL: Alice Nolan; there was no ZAP alert request to repeat. For a manual comparison I sent `GET http://127.0.0.1:57295/directory?q=%3Cu%3EW9%3C%2Fu%3E`.
- Status and any redirect: `200`; no redirect.
- Relevant response text or visible result: The response summary contained the unescaped `<u>W9</u>` element inside `<strong>`.
- Did the alert's observation repeat? There was no ZAP observation to reproduce. The manual response did repeat the unescaped-markup observation; I did not test script execution or claim that this alone proves executable XSS.

## 5. Conclusion

**What this evidence proves.** For Alice's authenticated `GET /directory` request on this local version, the supplied search text was reflected in the response as HTML markup. The ordinary search also returned `200` and included Alice in the results.

**What this evidence does not prove.** It does not prove that script can execute, establish a ZAP risk rating, or show what an unauthenticated user can access beyond the tested redirect. Those claims need separate tests.

## 6. Short finding

On the authenticated directory page, `views/directory/index.ejs:20` renders the `q` search value with unescaped EJS output. In a manual request as Alice, a harmless `<u>W9</u>` marker appeared as an HTML element in the `200` response, while an ordinary Alice search returned her result. This supports a reflected HTML-injection concern on this route; executable impact remains untested. Use EJS's escaped output form (`<%= q %>`) for this value, then repeat the same request and verify the response contains escaped text instead of a parsed element.

---

## Optional, if you had time

I cannot say which signed-in page was absent from the spider's route list because ZAP and its spider were not run. The manual check reached the dashboard after sign-in, which shows why a logged-out direct request alone does not establish authenticated route coverage.
