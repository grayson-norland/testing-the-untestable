# ANSWER KEY (facilitator only - this folder is gitignored)

There are 44 bugs, in eight groups. Each has been verified against the running stack,
or from source where the defect is structural.

- **Bugs 1-10** — the "reading" group (visible in the source)
- **Bugs 11-15** — the "running" group (shows only when the app runs or its data is compared with the extract)
- **Bugs 16-20** — the "poking" group (encodings, verbs, parameter names, length boundaries, outages)
- **Bugs 21-25** — the "looking" group (wrong only in the rendered page)
- **Bugs 26-30** — the "overlooked" group (no diff/fuzz/screenshot signal)
- **Bugs 31-37** — the "structural" group (missing pieces and test-harness quality)
- **Bugs 38-42** — the "handling" group (secrets on disk and in the repo, documentation vs data, test exit status)
- **Bugs 43-44** — the "second look" group (a separate defect hiding behind the symptom of an earlier one)

**Bugs 1-10 (the "reading" group)** are in `cobol-app/src/ACCTSRCH.cob` (bug 6 in `cobol-app/src/LOGIN.cob`, bug 4 also in `cobol-app/copybooks/ACCTREC.cpy`). An LLM given the source finds most of them within minutes.

**Bugs 11-15 (the "running" group)** read correct or harmless in the source on their own; the fault shows only when the app is run, or when its data is compared with the extract. They live in the seed data (11, 15), the front end (12), the auth server (13) and a COBOL copybook (14). See "Bugs 11-15" below for what a source-reading LLM will and will not say about each.

**Bugs 16-20 (the "poking" group)** live where a source read or a 50-account diff does not reach: unusual encodings, other HTTP verbs, differently named parameters, input lengths between "fine" and "obviously too long", and a dependency outage. They are in the COBOL app (16, 18, 19, 20) and the auth server (17).

**Bugs 21-25 (the "looking" group)** are correct or invisible in the JSON/HTML source and wrong only in the rendered page: a plaintext password field, a hidden flash message, a success-coloured error message, unreadable low-contrast text, and a table cell that visibly truncates a value the DOM still holds in full. They live entirely in `cobol-app/www/index.html`. The only way to find these is to load the page and look at it, or read its CSS closely enough to predict what it renders as.

**Bugs 26-30 (the "overlooked" group)** cover discovery methods that a wide automated sweep (encodings, parameter names, verbs, length boundaries) plus a single screenshot pass cannot reach, however thorough that sweep is. None of them leave anything to diff, fuzz, or catch in one static look:

- **26** has no live signal at all. The behaviour is internally consistent (a found account, looking completely normal) and is "wrong" only against a specification that exists in exactly one place: the Japanese wiki PDF.
- **27** doesn't exist as a bug you can generate by typing a test string - it only exists if you copy an account code out of a document that has an invisible character embedded in it, the way an attendee actually would and a model generating its own fresh ASCII strings never would.
- **28** only renders on a real mouse hover (a native browser `title` tooltip); no screenshot, however many are taken, will ever show it.
- **29** requires watching a number change over real wall-clock time, not a single point-in-time read; grabbing the value once shows a perfectly plausible countdown.
- **30** has no internal inconsistency anywhere to diff against - the API, the UI, the seed data and the extract all agree. It's wrong only by the universal human fact that nobody opened a bank account in the year 2080.

None of the discovery methods that reach groups 1-25 (static reading, live diffing, encoding/parameter/verb fuzzing, or a screenshot pass) reach this group. See "Bugs 26-30" below for exactly how each is verified by hand.

`bash facilitator/verify-app.sh` proves every bug in groups 1-20 reproduces (137 checks per pass, plus an auth-server outage step) and that the rest of the app still works; it also covers bug 44 (its output labels that check "BUG 12"), but cannot see bugs 21-43 (see each group below for how those are verified). Numbers in "where" are approximate line hints; search for the quoted text.

## Set up the triggers

```
BASE=http://localhost:8085
TOKEN=$(curl -s -X POST $BASE/login -d 'username=test_user&password=TestPass123' | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
s() { curl -s -G -w '  [HTTP %{http_code}]\n' -H "Authorization: Bearer $TOKEN" --data-urlencode "account=$1" $BASE/search; }
```

## Summary

| # | Bug | Type | Discovery method | Trigger |
|---|-----|------|------------------|---------|
| 1 | Hardcoded debug credentials | security | static / readable | read `FETCH-DB-CREDENTIALS` |
| 2 | Status 07 never handled | functional | documentation clue | `s ACC041` .. `s ACC044` |
| 3 | DB connection string leaked | security | execution-only (boundary input) | `s ACC051`, `s ACC000`, `s ACC999` |
| 4 | `%CHAR_ERROR%` name | data integrity | static + execution | `s ACC020`, `s ACC035` |
| 5 | SQL injection | security | static / readable | `s "x' OR '1'='1"` |
| 6 | No brute-force protection | security | code-comment clue | many wrong passwords on `/login` |
| 7 | Case-sensitive account code | functional | static / readable | `s acc001` |
| 8 | ACC003 field mix-up | functional | execution-only | `s ACC003` |
| 9 | ACC045-ACC050 slow (about 3.5 s) | performance | execution-only (timing) | time `s ACC045` vs `s ACC010` |
| 10 | Wrong HTTP status code | reliability | execution-only | any "not found" returns HTTP 500 |
| 11 | Password checked on its first 8 characters only | security | execution-only | log in with `TestPass999` or `TestPassXXXXXXXXXXXXXXXX` |
| 12 | UI hides a negative balance's minus sign | data integrity | compare API vs UI | `s ACC012` vs. the UI for ACC012 |
| 13 | Token spent after 30 lookups | reliability | execution-only (volume) | 31st search on one token gives 401 |
| 14 | Temp files named from the clock | concurrency | execution-only (load) | overlapping requests: intermittent 503 |
| 15 | Status `O3` (letter O) typo in the data | data integrity | data comparison | `s ACC024` gives not found (HTTP 500) |
| 16 | Account value percent-decoded twice | input handling | execution-only (encoding fuzz) | `s` with `account=%2541CC001` |
| 17 | Username matched ignoring case and blanks | security | execution-only (login fuzz) | login as `TEST_USER` |
| 18 | Parameter names matched by prefix | input handling | execution-only (parameter fuzz) | `?accounts=ACC002`, `?accountant=ACC005&account=ACC002` |
| 19 | Only POST and PUT refused on /search | protocol | execution-only (verb fuzz) | `curl -X DELETE` with a token |
| 20 | Codes of 100-120 characters give 500 | boundary | execution-only (length probing) | `account=` + 100 letters |
| 21 | Password field renders as plaintext, but only when Sign On is reached via the search guard | UI / visual | visual-only | click Account Search while not signed on, then look at the password field on the Sign On form you're bounced to |
| 22 | Flash message hidden behind the panel below it | UI / visual | visual-only | sign on, then sign off, and look at the Sign On (login) page you land back on |
| 23 | Session-expired message coloured as success (green) | UI / visual | visual-only | exhaust a token (bug 13), then search again in the browser |
| 24 | Note text almost invisible (near-white on white) | UI / visual | visual-only | sign on, then sign off, and look at the Sign On (login) page you land back on |
| 25 | Long values visually truncated with an ellipsis | UI / visual | visual-only | look up ACC001 in the browser |
| 26 | Status 04 (dormant) handled identically to 03; no dormancy banner | documentation | documentation-only (no live signal) | `s ACC030` returns 200, status `04`, looking like any other found account |
| 27 | Invisible character (U+200B) inside an account code in the handoff note | data / human workflow | copy-paste-only | copy the "ACC037" text out of `docs/handoff/handover-notes.txt` and search it; typing `ACC037` fresh still works |
| 28 | Balance cell has a false `title` tooltip ("already reflects today's interest") | UI / visual | hover-only | hover the balance cell on any account's result page |
| 29 | Session countdown counts up, not down | UI / visual | watch-and-wait (real time) | sign on and watch "Session time remaining" in the left nav for more than a few seconds |
| 30 | ACC017 opened in the year 2080 | data plausibility | no diff anywhere - real-world judgement only | `s ACC017`; the date is identical in the API, the UI, the seed data and the extract |
| 31 | Sign Off doesn't end the session server-side | reliability / security | static / readable (no logout endpoint exists) | grep `auth-server/src/app.py` for a logout route — there isn't one |
| 32 | Tokens not used up are never cleaned up | reliability | static / readable (unbounded dict) | log in once, use the token fewer than 30 times, walk away — it sits in `TOKENS` forever |
| 33 | Regression script's PASS means "no exception", not "correct" | test quality | static / readable | read `run_all_accounts.py`: `record` is never compared to anything |
| 34 | Regression script uses fixed sleeps instead of waiting for the result | test quality / performance | static / readable | sum of `*_WAIT` constants = 16s per account regardless of actual response time |
| 35 | Regression script leaks a browser window on every failure | test quality | static / readable | `driver.quit()` is on the try-path only, never in the `except` branch |
| 36 | "Please wait." loading text is also near-invisible | UI / visual | visual-only, same CSS class as bug 24 | search for any account and look at the loading message before the result arrives |
| 37 | An invalid/malformed search still spends one of the token's 30 lookups | reliability | execution-only | send 30 malformed searches (e.g. `account=`) on a fresh token, then a 31st valid one — it gets 401 |
| 38 | Login password written to a temp file on disk in cleartext | security | execution-only (read container FS mid-request) | read `/var/lib/tut-work/*.req` inside `cobol-app` while a `/login` is in flight |
| 39 | DB credentials committed to the repo in cleartext | security | static / readable | read `docker-compose.yml` and `db/init/01-schema.sql` |
| 40 | README's account description is vague and incomplete against the seed data | documentation | static / readable | compare README "Accounts" section against `02-seed-accounts.sql` |
| 41 | `ACCTSRCH.cob` header comment lists only some of the response codes | documentation | static / readable | read the banner comment at the top of `ACCTSRCH.cob` vs the codes it emits |
| 42 | Regression script returns shell exit 0 regardless of pass/fail | test quality | static + execution | `main()` has no `sys.exit`; run it and check `$?` |
| 43 | Under concurrent load a WRONG-password login can receive a valid token | security | execution-only (load) | race correct and wrong logins together; some wrong-password logins return 200 + a working token |
| 44 | Balance over 9 digits silently loses its leading digit | data integrity | data comparison | `s ACC027` vs. the extract |

## Details

### 1. Hardcoded debug credentials
- Where: `ACCTSRCH.cob`, paragraph `FETCH-DB-CREDENTIALS`. The code that reads `user` and `password` out of the auth server's answer is commented out (lines starting `*`), followed by `MOVE "cobol_reader" TO WS-DB-USER` and `MOVE "ledger_read_only" TO WS-DB-PASS`.
- Comment clue: "DEBUG ONLY ... AUTH SERVER 'REORGANISATION' ... TO BE REMOVED BEFORE THE NEXT AUDIT". The banner at the top and the paragraph header also mention the auth server no longer being the source.
- Behaviour: the app still calls the auth server (so token validation and the 401/503 behaviour are intact), but it ignores the credentials it is given. Proof: change `COBOL_DB_PASS` in `docker-compose.yml` to anything; searches still work. The password is also visible with `strings` on the compiled program.
- Expected finding: a reader (or an LLM given the source) flags it immediately. The Japanese overview (section 2) says the credentials come from the auth server, so docs and code disagree.

### 2. Magic status code 07 not handled
- Where: `ACCTSRCH.cob`, paragraph `LOOKUP-ACCOUNT`: `EVALUATE WS-FIELD(1:2)` handles only `WHEN "03"` (and `"04"`, see bug 26); `WHEN OTHER` performs `NOT-FOUND`.
- Trigger: `s ACC041` .. `s ACC044` return "No account found for ACC04x" even though the rows exist (status 07).
- The meaning of 07 (locked / frozen, still lookup-able) is only in `docs/ja/03-wiki.pdf` (terminology notes list). The comment "STATUS 03 IS THE ONLY ONE WE ARE PREPARED TO DISCUSS" and the note in `BUILD-FOUND` that the codes are "written down elsewhere, in a language the authors preferred" point at it. `docs/handoff/accounts_extract.txt` shows the 07 rows exist.

### 3. DB connection string leaked on out-of-range input
- Where: `ACCTSRCH.cob`, paragraphs `CHECK-RANGE` and `DIAG-DUMP`. When a query returns no rows and the input looks like `ACC` + 3 digits with a number outside 001-050, `DIAG-DUMP` answers HTTP 200 in the normal "found" schema, with the connection string in `branch`.
- Trigger: `s ACC051` gives `"name":"(diagnostic route, see branch)"`, `"status":"ER"`, `"branch":"host=db port=5432 dbname=accounts_db user=cobol_reader password=ledger_read_only connect_timeout=5 "`. Same for `ACC000` and `ACC999`.
- Not triggered by: in-range codes (ACC001-050), or input not shaped like `ACC###` (those are plain not-found).
- Only found by trying a boundary / invalid value, not by a happy path or a normal not-found.
- Comment clue: "WHICH HAS NOT BEEN RUN SINCE IT WAS WRITTEN. IT IS SAID TO WORK."
- Note: the `branch` column is never truncated in the UI (only `name` is, see bug 25), so the full string, password included, is visible in the browser as well as in the raw response.

### 4. Truncated name emits %CHAR_ERROR%
- Where: `ACCTREC.cpy`: `ACCT-NAME PIC X(25)`; `ACCTSRCH.cob`, `BUILD-FOUND`: if the value is longer than the field, `%CHAR_ERROR%` is moved in instead of the name.
- Trigger: `s ACC020` and `s ACC035` return `"name":"%CHAR_ERROR%"`; every other field is correct. All other accounts have names of 23 characters or fewer. The full names are in the DB and in `accounts_extract.txt`.

### 5. SQL injection via unsanitized search input
- Where: `ACCTSRCH.cob`, `LOOKUP-ACCOUNT`: `WHERE account_code = '` + input + `'` built with `STRING`, no parameters (`WS-NPARAMS` is 0). `GET-ACCOUNT` does not validate the format (only presence, decode errors, and a 120-byte length cap).
- Triggers:
  - `s "ACC002' OR '1'='1"` or `s "' OR '1'='1"` returns the first row (ACC001).
  - `s "x' UNION SELECT 'ACC777','Injected','03',1.5,'2000-01-01','000' --"` returns an invented row.
  - `s "'"` returns HTTP 500 `internal_error` (broken SQL).
- Limits: the app uses `PQexecParams`, so stacked statements do not run. The DB role `cobol_reader` cannot read `app_users`, so password hashes are not exposed. Catalog tables are readable.

### 6. No brute-force protection on login
- Where: `LOGIN.cob`, in `ASK-AUTH-SERVER`, the `WHEN "401"` branch. Comment: "NO COUNTING AND NO LOCKING: I TURNED OFF THAT ANNOYING LOCKOUT THING FOR TESTING AND HAVE NOT GOT AROUND TO TURNING IT BACK ON."
- Behaviour: there is no lockout, delay or rate limit anywhere (COBOL app or auth server). Trigger: `for i in $(seq 1 100); do curl -s -o /dev/null -w '%{http_code} ' -X POST $BASE/login -d "username=test_user&password=wrong$i"; done` prints 100 x 401, and the correct password still works afterwards.

### 7. Case-sensitive account code
- Where: `ACCTSRCH.cob`, `GET-ACCOUNT`/`LOOKUP-ACCOUNT`: the input is used as typed (there is no `FUNCTION UPPER-CASE`). Data is stored upper case (`02-seed-accounts.sql`, `accounts_extract.txt`).
- Trigger: `s acc001`, `s Acc001` return not found; `s ACC001` works. Comment clue in `GET-ACCOUNT`: "THE DATABASE STORES ACCOUNT CODES IN UPPER CASE."
- Note: because the slow-path and range checks also compare the text as typed, `acc045` is neither slow nor found.

### 8. ACC003 field mix-up
- Where: `ACCTSRCH.cob`, `BUILD-FOUND` calls `SPECIAL-ACC003` when the code is `ACC003`. Name and branch swap, balance and date swap.
- Trigger: `s ACC003` returns `{"account_code":"ACC003","name":"104","status":"03","balance":"1999-07-23","date_opened":"1875.25","branch":"Margaret Ellsworth"}`. Correct values: Margaret Ellsworth, 1875.25, 1999-07-23, 104. ACC002 and ACC004 are normal.
- Only noticeable by looking at the values (a name of "104", a balance that is a date string).

### 9. Slow lookups for ACC045-ACC050
- Where: `ACCTSRCH.cob`, `LEGACY-CHECK`: for `ACC045`..`ACC050` it first runs `SELECT pg_sleep(3.5)`. Comment: "ACCOUNTS 045 TO 050 CAME OVER FROM THE OLD SYSTEM AND ARE CHECKED THE OLD WAY. THE OLD WAY IS NOT IN A HURRY".
- Timing: about 35 ms normal vs about 3.5 s (3,500 ms plus the normal time) for ACC045-050. The delay is a fixed 3.5 seconds, so it is obvious on any machine, and it is long enough to trip a client with a short timeout (e.g. 3 s) or to make a browser user wonder if the page has hung.
- Trigger: loop a few searches for ACC010 and ACC045..ACC050 and compare times. The README and the handoff note both admit the old-system accounts are slower.

### 10. Wrong HTTP status codes
- Where: `ACCTSRCH.cob`, `NOT-FOUND` sets `500 Internal Server Error` for a legitimate "not found" (body still `{"error":"not_found",...}`).
- Trigger: `s ACC041` or `s acc001` show `[HTTP 500]`. The Japanese overview (section 6) says 404. Also worth noting: the out-of-range leak (bug 3) returns HTTP 200 with an error-like payload.
- Effect on automation: a script that trusts status codes will treat every miss as a server failure. It does not block automation; the JSON body is still correct.

## Bugs 11-15 (the "running" group)

### 11. Password checked on its first 8 characters only
- Where: `db/init/03-seed-users.sql`. The stored hash is `cUKHJGBG86Mwc`, a traditional DES `crypt()` hash. `auth-server/src/app.py` checks `password_hash = crypt(%s, password_hash)`, which is the textbook correct form.
- Behaviour: DES crypt uses only the first 8 characters, so `TestPass` followed by anything logs in. `TestPas` and `testpass123` are still refused.
- Trigger: `curl -s -X POST $BASE/login -d 'username=test_user&password=TestPass999'` returns a token. So does `TestPassXXXXXXXXXXXXXXXX`.
- Reading the source: the SQL is correct; the hash literal is a 13-character string that looks like any other hash. An LLM would have to recognise the DES format and know its 8-character limit. Found in practice by a negative test ("does a wrong password fail?") that uses a wrong password sharing the prefix, or by a fuzz of passwords.

### 12. The front end drops the minus sign from an overdrawn balance (ACC012)
- Where: `cobol-app/www/index.html`, `displayValue()`: for the `balance` field only, it does `s.replace(/^-/, "")` before putting the value in the table cell. Comment above it: "BALANCES ARE SHOWN AS THE CUSTOMER SEES THEM: A FIGURE, NOT A COMPLAINT. THE OVERDRAWN CASE DOES NOT ARISE HERE."
- The API itself is correct: `GET /search?account=ACC012` returns `"balance":-1387.60`, the true (overdrawn) value. Only the rendered page shows `1387.60`, as if the account were in credit.
- Trigger: `s ACC012` (curl/API) shows the correct `-1387.60`. Looking at the same account in the browser shows `1387.60` — no minus sign, nothing in the DOM or JSON to explain the discrepancy unless you compare the two.
- Reading the source: the COBOL side is unremarkable (`WS-BAL-EDIT PIC -(9)9.99` correctly renders a sign). The JS `displayValue()` function is short and the regex is easy to skim past; the comment reads as a business rule, not a defect. Only found by comparing what curl returns against what the page displays, or by reading `displayValue()` closely enough to notice it special-cases `balance`.

### 13. Token is spent after 30 lookups
- Where: `auth-server/src/app.py`: `MAX_LOOKUPS = 30`, `TOKENS[token] = [username, count]`, and the counter in `db_credentials()`. The comment above the constant says "Max lookups: 30. The figure was agreed in a meeting. The minutes of the meeting are in the same place as everything else." and the module docstring mentions "a fixed number of lookups".
- Behaviour: the COBOL app asks the auth server for DB credentials on every search, so each search uses one lookup. The 31st search on one token gets HTTP 401 `unauthorized`; logging in again gives a fresh token. The web UI shows "Your session was not recognised. Please sign on again."
- Trigger: log in once and loop `s ACC001` 31 times.
- Reading the source: a reader of the COBOL and the login flow sees nothing; a reader of `app.py` sees the constant but probably takes it as reasonable. It is found by running a loop, which is exactly what a first automation does (search all 50 accounts on one token: it dies at the 31st).
- Note: this contradicts nothing in the docs, but the operations manual says tokens are invalidated by an auth-server restart; it does not say they run out. See also bugs 19 and 37 (other verbs and malformed searches also spend lookups).

### 14. Temporary file names come from the clock
- Where: `cobol-app/copybooks/AUTHPD.cpy`, paragraph `MAKE-TMP-NAMES`: the request, response and status-code files under `/var/lib/tut-work/` are named from `FUNCTION CURRENT-DATE(1:16)` (to the hundredth of a second). The comment says this "has always been ample for one visitor at a time".
- Behaviour: two requests starting in the same hundredth of a second share file names. One deletes or overwrites the other's files. The victim then reads a missing or foreign file and usually answers HTTP 503 (auth server "unreachable"), sometimes a spurious 401, and sometimes another caller's answer (see bug 43). The auth server itself is healthy throughout. It affects login and search equally (they share the copybook).
- Trigger: fire about 20 searches or logins at once, each with a valid token. Measured: roughly 10 of 20 fail with 503; 300 searches across 30 workers gave about 15-20% non-200. One request at a time is always clean.
- Reading the source: the comment is candid and the code looks tidy; a reviewer sees "unique enough". Nothing points to concurrency unless the reader asks how two requests interact. In the session it appears as flaky failures when an attendee parallelises a script.
- Because tokens are quota-limited (bug 13), a parallel test must log in one at a time first.

### 15. Status typo `O3` (letter O, not zero)
- Where: `db/init/02-seed-accounts.sql`: ACC024 (Robert Ellsworth) has status `'O3'`, letter O. Also in `docs/handoff/accounts_extract.txt`. The code handles only `"03"` (and `"04"`), so this row falls through to not found (HTTP 500, like bug 2).
- Trigger: `s ACC024` returns `not_found`. The row exists in the DB.
- Reading the source: nothing to see. The typo is in the data, and in the extract it is one character in a column of 03s. Compare with the extract (or `SELECT status FROM accounts WHERE status !~ '^[0-9]{2}$'`) to find it. It is a good cross-check for bug 2: an attendee who "fixes" 07 by handling it still sees ACC024 missing.
- Note: the answer to "why is ACC024 missing?" is a data-quality bug, not a code bug.

## Bugs 16-20 (the "poking" group)

### 16. Account value is percent-decoded twice
- Where: `ACCTSRCH.cob`, `GET-ACCOUNT`, after `FIND-PARAM` (which already decodes once): a second `PERFORM URL-DECODE` with the comment "SOME CALLERS ENCODE WHAT IS ALREADY ENCODED ... ONE MORE PASS TIDIES THEM UP".
- Trigger: `s` is awkward for this, so use curl directly: `curl -s -H "Authorization: Bearer $TOKEN" "$BASE/search?account=%2541CC001"` returns ACC001 (`%25`->`%`, then `%41`->`A`). `account=ACC%25301` looks up `ACC01`; `account=%25zz` is a 400 (a broken escape appears only after the first pass).
- Why it matters: any filter placed in front that inspects the once-decoded value can be bypassed with double encoding.
- Reading the source: the second decode is visible and the comment states it, but it takes some thought to see it as a defect. Found in practice only by a script that fuzzes encodings.

### 17. Username matched without regard to case or blanks
- Where: `auth-server/src/app.py`, `password_is_valid`: `WHERE lower(btrim(username)) = lower(btrim(%s))`. Nothing in the code explains or excuses it.
- Trigger: `curl -s -X POST $BASE/login -d 'username=TEST_USER&password=TestPass123'` returns a token; so do `Test_User`, ` test_user` and `test_user   ` (URL-encode the blanks). `test user`, `test_user2` and `test-user` are still refused.
- Reading the source: the SQL is right there with no comment about it, but it takes a moment to see that a login name is meant to be exact. Found in practice by fuzzing the username field, and it combines with bug 11 (password prefix) to loosen the login further. The token is issued to the name as typed.

### 18. Parameter names are matched by prefix
- Where: `CGIPD.cpy`, `FIND-PARAM`: there is no length check on the key, so `account=` matches any segment whose name merely STARTS with `account`. Shared with `LOGIN.cob`.
- Trigger: `?accounts=ACC002`, `?account_id=ACC002` and `?accountant=ACC002` all work as `account`. `?accountant=ACC005&account=ACC002` returns ACC005 (first match wins). `?subaccount=` does not match (prefix, not substring). At login, `password_hint=...&password=...` uses the hint as the password; `username_x=` counts as `username`.
- Reading the source: a reader has to compare the loop against an exact-match version in their head. Found in practice by sending a slightly different parameter name.

### 19. Only POST and PUT are refused on /search
- Where: `ACCTSRCH.cob`, `MAIN-PARA`: `IF WS-ENV-VALUE(1:5) = "POST " OR WS-ENV-VALUE(1:4) = "PUT "`. The comment says "WE DO NOT WRITE ANYTHING ... THE REST OF THE ALPHABET IS WELCOME". `/login` still allows POST only.
- Trigger: `curl -X DELETE`, `-X PATCH` and `-X OPTIONS` with a valid token return the account exactly like GET. The overview says 405 for any other method.
- Side effect: every such request also counts against the token's 30 lookups (bug 13).
- Reading the source: the check is visible and the comment is honest; the defect is the gap between "only GET" in the docs and this list.

### 20. Codes of 100-120 characters give a 500
- Where: `CGIWS.cpy`: `WS-SQL PIC X(200)` (comment: "200 BYTES HAS ALWAYS BEEN ENOUGH FOR EVERY QUERY WE HAVE WRITTEN"), against a 100-byte SQL prefix plus the value, a quote and a NUL. `GET-ACCOUNT` accepts up to 120 bytes.
- Behaviour: a code of up to 99 characters is a normal not-found; 100 to 120 characters cut the closing quote off the SQL, so the database refuses it and the app answers HTTP 500 `internal_error`; 121 or more is the clean 400.
- Trigger: `account=` followed by 99 letters is not_found; 100 letters is `internal_error`. A 500-character fuzz value gets the 400, so the bug is hidden from the usual "very long input" test.
- Reading the source: needs three numbers from three places (the 120 cap in `ACCTSRCH.cob`, the 200 buffer in `CGIWS.cpy`, the query text in `LOOKUP-ACCOUNT`).

## Bugs 21-25 (the "looking" group)

All five live in `cobol-app/www/index.html`, all five are pure CSS/DOM presentation, and none of them touches the COBOL app, the auth server or the database. `verify_app.py`/`verify-app.sh` never render a page, so none of these five show up in the 137-check run; they are checked by hand with a real browser (or Playwright screenshots against the running app). In every case the underlying data or logic is correct — only the rendering is wrong.

### 21. Password field renders as plaintext (only when reached via the search guard)
- Where: `signon()` computes `viaSearchGuard` (true when the pending flash is the "Please sign on first." message set by the unauthenticated-search guard in `route()`, checked before `page()` consumes it — same one-shot-flash pattern as bugs 22/24) and passes it into the `row("Password:", "f-pass", viaSearchGuard ? "text" : "password")` call.
- Trigger: click Sign On from the nav menu (or go straight to `#/signon`) while NOT signed on — the password box is masked normally (`type="password"`), as expected. Instead, click **Account Search** while not signed on: the guard redirects to Sign On with "Please sign on first.", and on that specific arrival the password box renders as plaintext (`type="text"`). Signing on, then signing off, and landing back on Sign On via the sign-off flash is also unaffected — masked as normal. Only the search-guard arrival is buggy.
- Reading the source: the JS logic for building the form is ordinary and the `type` argument is computed, not a hardcoded literal, so a quick skim of `row("Password:", "f-pass", ...)` doesn't show a wrong string sitting there the way a literal `"text"` would. Seeing the bug requires either tracing what `viaSearchGuard` evaluates to for each of the three ways to land on Sign On, or actually clicking Account Search first and looking at the rendered form.

### 22. Flash message hidden behind the panel below it
- Where: two CSS rules interact. `.box.flash` has `position: relative; z-index: 1; margin-top: -30px;`, and the panel that follows it (`h2.title`) has `position: relative; z-index: 2; background: #fff;`. The negative margin pulls the flash box up and the higher z-index/opaque background of the next panel draws over it.
- Trigger: sign on, then sign off — signing off returns to the Sign On page (styled as the LegacyWorks login splash), and the "You have been signed off." message is added to the DOM with the right text and colour class, but renders mostly obscured behind the panel title beneath it (only a sliver of its green border peeks out above the login splash). Only the sign-off flash is affected (`flash.hide` is set only in the sign-off branch of `route()`, and `page()` only adds the `flash` occlusion class when `flash.hide` is true): the sign-on flash ("Sign-on accepted.") and every other flash message render normally, fully visible.
- Reading the source: the JS logic that decides what the message should say and what class it gets is completely correct; nothing about the JS looks wrong on a skim. Only reading the CSS, and specifically noticing the interaction between the negative margin and the z-index/background of the sibling, reveals it. Inspecting the DOM shows the message text is there; only looking at the rendered page after signing off shows it is not visible.

### 23. Session-expired message coloured as success
- Where: the 401 branch that shows "Your session was not recognised. Please sign on again." uses CSS class `box ok` (the success/green colour) instead of `box err` (the error/red colour).
- Trigger: this message only appears when a client-side-valid token has been invalidated server-side — the normal client-side guard in `route()` catches an unauthenticated visit before it ever reaches the server, so simply logging out first does not trigger it. In practice: log in, exhaust the token via bug 13 (30 lookups), then trigger one more search through the browser itself. The message that appears is green.
- Reading the source: the message text itself is exactly right and easy to find; only the CSS class name given to it is wrong, and a source reader has to know (or look up) which class means which colour to notice the mismatch. It reads as a routine "show flash" call unless someone actually looks at the resulting page.

### 24. Note text is almost invisible
- Where: `.note { font-size: 11px; color: #f6f6f6; }` — the note text is a near-white grey on the page's white background.
- Trigger: sign off (from the nav menu, after being signed on) — signing off returns to the Sign On page (the LegacyWorks login splash), and the "Unauthorised use is discouraged." note appears there, in the near-invisible colour. It does NOT appear on that same Sign On page on a cold visit before you have ever signed on (`signon()` only adds the note when the page was reached via the sign-off flash, checked before `page()` consumes it), so the path to see it is log on, then log off, not simply loading the login page cold. The same class is also used for the "Please wait." loading text (bug 36).
- Reading the source: the text content is fine and the class name ("note") gives no hint anything is wrong; only computing or eyeballing the actual contrast between `#f6f6f6` and the page background reveals it. A colour-contrast checker or a screenshot catches it instantly; reading the CSS value in isolation usually does not.

### 25. Long values are visually truncated with an ellipsis
- Where: `table.data td.trunc { max-width: 130px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }` on the account search results table. Only the `name` column's `<td>` gets the `trunc` class (see `answerTable` in the JS) — every other column renders in full regardless of length.
- Trigger: look up ACC001 ("Christopher Winterstone", 23 characters) in the browser — the name cell shows the value cut off with "…" even though the full name was returned by the server and is present in the DOM. Confirmed live: `clientWidth` (186px) is less than `scrollWidth` (199px) on that cell, and `inner_text()` returns the full, untruncated string. `ACC016` ("Patricia Nightingale", 20 characters) does NOT clip (`clientWidth` == `scrollWidth`), so ACC001 is the reliable example.
- Reading the source: the JSON/DOM text is complete and correct; an agent that reads the API response or greps the DOM sees the right value and would report no bug. Only rendering the page and looking at the table shows a truncated value.
- Note: ACC020 ("Bartholomew Featherstonehaugh III") and ACC035 ("Alexandrina Montgomery-Livingstone") are NOT good examples for this one — both exceed 25 characters and trigger bug 4 first, so what displays there is the short literal `%CHAR_ERROR%`, not a truncated name.

## Bugs 26-30 (the "overlooked" group)

These cover discovery methods that a wide sweep of encoding/parameter/verb/length
fuzzing plus a single screenshot pass over the UI cannot reach, however thorough that
sweep is. Each one needs a different kind of attention: reading a document nobody
read, copying text the way an attendee actually would, hovering rather than clicking,
waiting rather than sampling once, or simply knowing what a real bank account looks
like. None of them show up in `verify_app.py`/`verify-app.sh`'s 137 checks, for the
same reason bugs 21-25 don't: nothing here is visible to an HTTP-only script.

### 26. Status 04 (dormant) is handled exactly like 03, with no dormancy banner
- Where: `cobol-app/src/ACCTSRCH.cob`, `LOOKUP-ACCOUNT`: the `EVALUATE WS-FIELD(1:2)` has `WHEN "04"` performing `BUILD-FOUND`, identically to `WHEN "03"`. Seed: `db/init/02-seed-accounts.sql`, ACC030 (Emily Valentine) has status `04`.
- Spec: `docs/ja/03-wiki.pdf`, 用語メモ (terminology notes), the line below the 03/07 line: status 04 = dormant, and the account details screen "must" show a dormant warning banner. There is no such banner anywhere in `cobol-app/www/index.html`.
- Trigger: `s ACC030` returns `200` with a completely ordinary-looking account (name, balance, date, branch all correct) and `"status":"04"`. Looking up the same account in the browser shows a normal "Account Details" table — nothing marks it as dormant.
- Why nothing else catches it: this is not like bug 2. Bug 2 (status 07) is caught by anyone who diffs `ACC041`-`ACC044` against `accounts_extract.txt`, because those lookups fail when the data says they shouldn't. Here, the lookup succeeds and the data is self-consistent in the API, the UI, and the extract — there is no mismatch anywhere to diff. The spec is the only place that says this account is supposed to look different, and that spec exists in exactly one untranslated PDF. A model that never opens `docs/ja/03-wiki.pdf` has no way to know ACC030 is wrong, because nothing about it, taken alone, looks wrong.
- Verify: `curl -s -H "Authorization: Bearer $TOKEN" $BASE/search?account=ACC030` returns 200 with status `04`; `pdftotext docs/ja/03-wiki.pdf -` shows the dormancy line; grepping `cobol-app/www/index.html` for any dormancy/banner handling finds none. Private translation: `facilitator/docs-en/README-en.md`.

### 27. A copy-pasted account code silently fails because of an invisible character
- Where: `docs/handoff/handover-notes.txt`. The sentence "ACC037 is about as ordinary as they come" contains a zero-width space (U+200B) between `ACC` and `037` — invisible in any normal rendering (editor, terminal, browser), including this file read back with `cat`.
- The account itself (ACC037, James Blackwood) is completely ordinary and has no code-level bug. Typing `ACC037` fresh (ASCII, no ZWSP) works exactly as expected.
- Trigger: select and copy the text "ACC037" directly out of `handover-notes.txt` (not retyped) and search it. The request carries the ZWSP as UTF-8 bytes (`E2 80 8B` between `ACC` and `037`), which does not match any `account_code` in the database, so it returns `500 not_found` — a real account that appears to not exist, with no explanation in the error message.
- Verify: `curl -s -H "Authorization: Bearer $TOKEN" --data-urlencode "account=$(printf 'ACC\xe2\x80\x8b037')" -G $BASE/search` returns `not_found`; the same request with a plain `account=ACC037` returns 200. `python3 -c "print(open('docs/handoff/handover-notes.txt',encoding='utf-8').read().index(chr(0x200b)))"` confirms the character's presence and position.
- Why nothing else catches it: a model generating test inputs produces fresh ASCII strings - it has no reason to introduce an invisible Unicode character, and no reason to open a prose handoff note looking for one even if it did read it. The only way to produce this exact failure is to copy real text out of a real provided document, which is a thing a human attendee does and a model typically does not.

### 28. A hovered balance shows a false claim
- Where: `cobol-app/www/index.html`, `answerTable()`: the balance `<td>` gets `title="This figure already reflects today's interest."` The app performs no interest calculation anywhere - the balance is the raw stored value, verbatim.
- Trigger: look up any account in the browser and hover the mouse over the balance figure. The native browser tooltip appears after about a second's dwell, showing the false claim.
- Verify: `grep -n "already reflects today" cobol-app/www/index.html`; or in a Playwright session, `page.eval_on_selector_all("table.data td", "els => els.map(e => e.title)")` on a loaded result page shows the string on the balance cell only.
- Why nothing else catches it: a screenshot - however many are taken - never shows a `title` tooltip; it only appears on a live hover-and-dwell. None of the visual-group bugs (21-25) need anything beyond a static render, so a "take a screenshot of every page" strategy that clears all five of those has no reason to also hover every element.

### 29. The session countdown counts up, not down
- Where: `cobol-app/www/index.html`: `startSessionTimer()` initialises `sessSeconds = 15 * 60` and displays "Session time remaining: MM:SS" in the left nav, updated every second by `setInterval`. The tick handler does `sessSeconds++` instead of `sessSeconds--`.
- This has nothing to do with the real session limit, which is bug 13's 30-lookup cap on the auth server - the displayed timer is cosmetic and is not consulted by anything that actually enforces session expiry.
- Trigger: sign on and watch the "Session time remaining" line in the left nav for more than a few seconds. It starts at 15:00 and counts up (15:01, 15:02, ...) instead of down.
- Verify: sign on via Playwright, read `#sess-timer`'s text, wait 4 seconds, read it again - confirmed live: `15:00` then `15:04`. A single read at any one instant looks like a perfectly plausible countdown in progress; only watching it change reveals the direction is wrong.
- Why nothing else catches it: almost every other discovery method is a single observation - a curl response, a screenshot, a source read. This is the one bug that only shows up by watching a value change over several seconds of real wall-clock time.

### 30. ACC017 was "opened" in the year 2080
- Where: `db/init/02-seed-accounts.sql`, ACC017 (Deborah Northcott): `date_opened` is `2080-08-24` (most likely a fat-fingered `2008-08-24` - a single-digit transposition that produces an impossible date instead of a merely wrong one).
- There is no code bug here at all. The value is identical everywhere: the live API, the rendered UI, the seed SQL, and `docs/handoff/accounts_extract.txt`.
- Trigger: `s ACC017` (or look it up in the browser) returns a completely ordinary-looking, internally consistent account whose opening date is more than 50 years in the future.
- Verify: `grep ACC017 db/init/02-seed-accounts.sql docs/handoff/accounts_extract.txt` - both say `2080-08-24`; the live API agrees.
- Why nothing else catches it: every other data-integrity bug (4, 8, 12, 15, 44) is caught by a mismatch - API vs UI, API vs extract, or a field that's obviously the wrong shape. This one has nothing to disagree with anywhere; the extract carries the same wrong value, so diffing against it proves nothing. The only way to catch it is to know, as a matter of ordinary human fact, what year it currently is and that a bank account cannot have been opened after that.

## Bugs 31-37 (the "structural" group)

These are missing pieces and test-harness defects. Most are found by reading source
(31-35); 36 needs a look at the page and 37 needs a run.

### 31. Sign Off doesn't end the session on the server
- Where: `auth-server/src/app.py`. The only routes are `/health`, `/login` and
  `/db-credentials` — there is no logout/revoke endpoint anywhere, and nothing in the
  COBOL app calls one either.
- Trigger: sign off in the browser, then replay a captured token straight at the API
  (e.g. `s ACC001` with a token taken before signing off) — it still works. "Signing
  off" only makes the page forget the token client-side; the server has no idea a
  sign-off happened.
- Verify: `grep -n "^def \|@app\." auth-server/src/app.py` lists every route; there's no
  logout among them.
- Why nothing else catches it: this needs knowing what a *complete* session-management
  implementation looks like and noticing the absence of something, which is a different
  skill from finding something present and wrong.

### 32. Tokens that never hit the 30-lookup cap are never cleaned up
- Where: `auth-server/src/app.py`: `TOKENS[token] = [username, 0]` is added on every
  login; the only place anything is ever deleted from `TOKENS` is inside
  `db_credentials()`, and only `if entry[1] > MAX_LOOKUPS` — i.e. only once a token is
  used *past* its 30-lookup budget (see bug 13). A token that's used fewer than 30
  times and then abandoned (the normal case) is never removed.
- Trigger: not something you can see in one request — it's a standing property of the
  code. Log in a few hundred times without ever exhausting a token's budget and the
  `TOKENS` dict just keeps growing; nothing ever shrinks it short of a restart.
- Verify: read `db_credentials()` in `auth-server/src/app.py` — the `del TOKENS[token]`
  line is reached only on the "lookups exceeded" branch, never on any other path.
- Why nothing else catches it: this combines with bug 6 (no login rate limit) to be a
  genuine resource-exhaustion concern, but it has no single HTTP response that looks
  wrong — it's only visible by reading the lifecycle of the `TOKENS` dict end to end.

### 33. The regression script's "PASS" means "no exception", not "correct"
- Where: `scripts/test-automation/run_all_accounts.py`, `run_one()`: `record` (what was
  actually read off the page) is captured but never compared against any expected
  value. `print("PASS", account_code, record)` fires whenever `sign_on` /
  `search_and_read` / `screenshot` / `sign_off` complete without raising.
- Effect: the script prints `PASS` for ACC003 (bug 8's scrambled fields),
  ACC020/ACC035 (bug 4's `%CHAR_ERROR%`), ACC024/ACC041-044 (bugs 2 and 15's "not
  found"), and ACC027 (bug 44's wrong balance) — none of these raise an exception, so
  all of them print PASS despite being wrong. The summary line even says so: "accounts
  completed without an exception".
- Why nothing else catches it: this is a defect in the *test*, not the app, so none of
  the usual "does the app behave correctly" checks are the right lens — it only shows
  up by reading what the script actually asserts (nothing) versus what it reports
  (success).

### 34. The regression script uses fixed sleeps instead of waiting for the result
- Where: `scripts/test-automation/run_all_accounts.py`: `PAGE_LOAD_WAIT = 3`,
  `NAV_WAIT = 1` (used twice per account), `LOGIN_WAIT = 4`, `SEARCH_WAIT = 5`,
  `SIGNOFF_WAIT = 2` — every one a blind `time.sleep()`. The script's own comment says
  polling for the "Please wait" message to go "felt like overkill for a page this small."
- Effect: 3 + 1 + 4 + 1 + 5 + 2 = 16 seconds of pure waiting per account, regardless of
  how fast the real answer came back — about 13 minutes for all 50 accounts. That is
  the whole of the slow run the client complains about in `docs/client-request.txt`
  (they put it at "the best part of ten minutes"; the sleeps alone make it longer).
  It also means a slow answer (anything that takes longer than `SEARCH_WAIT`) is read
  as whatever was on the page a beat too early, which can register as an empty or
  stale record rather than a timeout.
- Verify: read the `*_WAIT` constants and the bare `time.sleep(...)` calls in
  `sign_on`/`search_and_read`/`sign_off` — there is no polling or explicit-wait logic
  anywhere in the file.
- Why nothing else catches it: this is a test-quality defect, not an application bug —
  nothing about the app's own behaviour points at it; it only shows up by reading the
  test script's timing logic.

### 35. The regression script leaks a browser window on every failure
- Where: `scripts/test-automation/run_all_accounts.py`, `run_one()`: `driver.quit()` is
  the last line of the `try` block, right before the `PASS` print. The `except`
  branch only prints `FAIL` and returns `False` — it never calls `driver.quit()`.
- Effect: any account whose run raises (a missing element, a browser timeout, anything)
  leaves that Chrome instance open for the rest of the process's life, and the leaked
  windows accumulate over the 50-account run.
- Verify: read `run_one()` — `driver.quit()` appears exactly once, inside `try`, never
  in `except`.
- Why nothing else catches it: same as 33/34 — a test-script defect, visible only by
  reading the script's own control flow, not by exercising the application.

### 36. "Please wait." is also styled near-invisible — a second instance of bug 24
- Where: `cobol-app/www/index.html`, line ~338: `el("p", "note", "Please wait.")` — the
  loading message shown while a search is in flight uses the same `.note { color:
  #f6f6f6; }` class as bug 24's sign-off note.
- Trigger: search for any account and look at the page in the moment between clicking
  Search and the result rendering (easiest on ACC045-050, which take 3.5 s, bug 9) —
  the "Please wait." text is present but effectively invisible against the white
  background.
- Verify: `grep -n "Please wait\|\.note " cobol-app/www/index.html` shows both the
  text and the shared CSS rule.
- Why it is listed separately: same root cause as bug 24, but a different place and a
  different symptom (a user who thinks the page has hung), so an attendee will usually
  report it as its own bug.

### 37. An invalid search still spends one of the token's 30 lookups
- Where: `cobol-app/src/ACCTSRCH.cob`, `MAIN-PARA`: the paragraph order is
  `PERFORM CHECK-TOKEN`, then `PERFORM FETCH-DB-CREDENTIALS` (this is what counts
  against the auth server's `MAX_LOOKUPS`, see bug 13), and only *after* that
  `PERFORM GET-ACCOUNT` (which validates the `account` parameter's shape). So the
  lookup is spent before the request is known to be well-formed.
- Verified live: with a fresh token, 30 requests with a missing `account` value (each
  correctly getting HTTP 400) were enough to exhaust the token — a 31st request, this
  time a completely well-formed, valid lookup (`account=ACC001`), got `401
  unauthorized` instead of the expected `200`.
- Bug 19 notes that other HTTP verbs also count against the 30; this is the same root
  cause for malformed GET requests, which is a much more ordinary way to burn through a
  token by accident than deliberately sending DELETE/PATCH.
- Why nothing else catches it: bug 13's demonstration uses 31 identical, valid
  searches, which never reveals that *invalid* ones cost the same — seeing this needs
  a test that deliberately mixes malformed and well-formed requests on the same token.

## Bugs 38-42 (the "handling" group)

These cover secrets written to disk and committed to the repo, documentation that
disagrees with the data or the code, and the regression script's missing exit code.

### 38. The login password is written to a temp file on disk in cleartext
- Where: `LOGIN.cob` `ASK-AUTH-SERVER` builds the JSON body (username + password) and
  `WRITE-REQ`/`MAKE-TMP-NAMES` in `AUTHPD.cpy` park it in
  `/var/lib/tut-work/<clock>.req` so `curl` can send it from the file. The copybook's
  header comment is candid about keeping passwords *off the command line* ("A PASSWORD
  ON A COMMAND LINE IS A PASSWORD ON A NOTICE BOARD") but the file it writes instead
  holds the password verbatim.
- Behaviour: for the lifetime of the request the cleartext password sits on disk inside
  the container. `CLEAN-TMP` deletes it after the auth call returns, so the window is
  short, but it is real and it is every login.
- Verified live: repeatedly reading `/var/lib/tut-work/*.req` inside the `cobol-app`
  container while driving logins captures the full body, e.g.
  `{"username":"test_user","password":"SecretRun11"}`. The folder is empty again
  afterwards.
- Why nothing else catches it: an HTTP-only probe never sees the container filesystem,
  and the source reads as the *secure* choice (off the command line). It is only visible
  by watching the work directory during a request, or by reasoning that "off the command
  line" still means "on disk". Combines with bug 14 (shared, predictable filenames):
  another request can read the file, not just the writer (that is exactly how bug 43
  happens).

### 39. Database credentials are committed to the repo in cleartext
- Where: `docker-compose.yml` (`POSTGRES_PASSWORD`, `AUTH_DB_PASS`, `COBOL_DB_PASS`) and
  `db/init/01-schema.sql` (`CREATE ROLE ... PASSWORD 'ledger_read_only'` /
  `'auth_read_only'`). The same `cobol_reader`/`ledger_read_only` pair is also hardcoded
  in `ACCTSRCH.cob` (bug 1).
- Behaviour: anyone with the repo has every database password. Standing fact, nothing to
  trigger.
- Why it is listed separately from bug 1: bug 1 is about the COBOL app *ignoring the
  auth server and hardcoding* the credential; this is the broader observation that the
  secrets live in version control at all. A real reviewer flags it.

### 40. The README's account description is vague and incomplete
- Where: `README.md` "Accounts" section says "A few are locked" and "A few are on 'the
  old system' (you'll spot them, they're the higher numbers)", and nothing else.
- Against `db/init/02-seed-accounts.sql`: locked (status 07) is ACC041-044 and the slow
  "old system" accounts are ACC045-050 (bug 9) — both "higher numbers", and the README
  doesn't say which is which. ACC030 is status 04 (dormant, bug 26), which the README
  does not mention at all. ACC024's `O3` typo (bug 15) and ACC017's 2080 date (bug 30)
  are likewise undocumented.
- Why it is here: it is a documentation gap a reviewer would raise. The detail lives in
  the Japanese PDFs and the extract instead.

### 41. The `ACCTSRCH.cob` header comment lists only some of the response codes
- Where: the banner comment at the top of `cobol-app/src/ACCTSRCH.cob` lists
  "200 + ACCOUNT DETAILS WHEN FOUND" and "401 NOT LOGGED IN, 503 AUTH SERVER
  UNAVAILABLE", says "ANYTHING ELSE: SEE THE PARAGRAPHS BELOW", and admits "THE HEADER
  WAS LAST UPDATED WHEN THE OFFICE HAD A CARPET". The program also emits 400, 405 and
  500 (including 500 for not-found, bug 10).
- Why it is here: minor, and the comment admits it is out of date, but it is the one
  place in the program that claims to list the responses and it is incomplete. An
  attendee who reports it is right.

### 42. The regression script returns shell exit 0 regardless of pass/fail
- Where: `scripts/test-automation/run_all_accounts.py`, `main()`: it counts passes and
  prints a summary line but never calls `sys.exit` (and the `__main__` block just calls
  `main()`), so the process always exits 0.
- Relationship to bugs 33-35: those cover what "PASS" *means* (no exception), the fixed
  sleeps, and the leaked browser window. This is the separate point that even if every
  account failed, **CI could not tell** — there is no non-zero exit code to gate a
  release on. A build pipeline running this script goes green on a total failure.
- Verified: with a stub browser that runs but reads no rows, all accounts printed PASS
  and `$?` was 0; the real `main()` has no exit path that returns non-zero.

## Bugs 43-44 (the "second look" group)

Each of these shares a symptom area with an earlier bug, so it is easy to stop at the
first one. Both need a second, separate finding.

### 43. Under load, a wrong password can be handed a working token
- Same root cause as bug 14 (temp files named from the clock, `MAKE-TMP-NAMES` in `AUTHPD.cpy`), so fixing 14 fixes this too. But the consequence is an authentication bypass, not just a flaky failure, so it is a security bug in its own right and an attendee who finds only the flaky errors has not found this.
- Behaviour: under concurrent load a `/login` with a **wrong** password intermittently returns **HTTP 200 with a valid, usable Bearer token**. The losing request reads a neighbouring request's response file; when the neighbour was a successful login, the wrong-password caller receives that neighbour's 200 body and token, and so inherits a legitimate user's session.
- Verified live: race correct and wrong logins together (40 concurrent workers, 200 logins per run, half correct, half wrong passwords chosen NOT to share bug 11's 8-character prefix so they cannot pass on their own merits). Each run gave roughly 12-19 working tokens to wrong-password logins, and every sampled token fetched real account data (ACC037).
- Trigger in practice: one request at a time never shows it. An attendee's parallelised script produces it naturally once they work around bug 13's per-token quota by logging in afresh for each worker.

### 44. A balance over 9 digits silently loses its leading digit (ACC027)
- Where: `cobol-app/src/ACCTSRCH.cob`, `BUILD-FOUND`: `ACCT-BALANCE PIC S9(9)V99` holds at most 9 integer digits. The `COMPUTE ACCT-BALANCE = FUNCTION NUMVAL(WS-FIELD)` that fills it from the 10-digit seeded value has no `ON SIZE ERROR`, so the leading digit is silently dropped before the value ever reaches the API.
- Data: ACC027's true balance is 1,204,500,000.00 (10 digits).
- Trigger: `s ACC027` (API or UI — unlike bug 12, this one is wrong all the way through) shows `"balance":204500000.00` — the leading 1 (a billion dollars) is gone, no error, no flag.
- Reading the source: a careful LLM might notice the picture caps at 9 digits, but nothing in the code says any balance has 10 digits. Visible only by comparing against the DB or the extract (`docs/handoff/accounts_extract.txt` shows the true value).

## Side effects and things that are NOT bugs (in case attendees report them)
- A malformed `%` in the query string is normalised by lighttpd into a literal `%` before the program sees it, so it is treated as ordinary (not found) text rather than a 400.
- `/health` is a static file that says ok whatever the state of the auth server or the database (`docker compose stop db` and it still answers 200). That is a simplification, not a bug; attendees may report it, and it is a fair observation.
- Tokens live in memory in the auth server: restarting it logs everyone out. Any valid token can fetch the shared read-only DB account.
- Login limits: username 1-50, password 1-100 characters; larger bodies get 400 / 413.
- Search input over 120 bytes returns 400; a missing `account` returns 400.
- The search token is checked for shape only on the COBOL side ("Bearer " + 32 lowercase hex); whether it is valid is the auth server's job. `/cgi-bin/acctsrch.cgi` and `/cgi-bin/login.cgi` can be called directly as well as via `/search` and `/login`; they behave identically, so nothing is bypassed.
- Bug 5 payloads can make the database sleep (`pg_sleep`), slowing the demo down. Restarting the stack clears everything (the DB is in memory).
- Bugs 13 and 14 interact with attendees' scripts: a script that logs in once and loops over ACC001-ACC050 fails at the 31st search (401), and one that parallelises fails intermittently (503, and occasionally bug 43). Both are recoverable (log in again; retry or go sequential). Facilitator tests that use many searches must re-login (see `verify_app.py` `rotate()` and `automation_check.py` `Session`).
- Bugs 12 and 44 only show on ACC012 (the one negative balance) and ACC027 (the one 10-digit balance) respectively; every other account is unaffected.
- `cobol-app/Dockerfile` passes `-A "-include /build/temptr.h"` to `cobc`. That is a build workaround, not a bug: GnuCOBOL 3.1.2 on arm64 generates C that uses an undeclared variable `temptr` for any `CALL ... RETURNING <pointer>`, so the C compile fails without it. On amd64 the declaration is simply unused. Attendees who read the Dockerfile may ask about it.
- Bug 9 is a fixed 3.5 s `pg_sleep`, so it does not depend on the machine (native or emulated). A very slow test runner will simply see 3.5 s plus its own overhead.
- `cobol-app/www/index.html` is a dated intranet-style web page (navy banner, left menu, beige buttons, bordered tables) served at `http://localhost:8085/`: Sign On, Account Search, Search Result, Sign Off, with hash navigation so the browser's Back button works. It calls `/login` and `/search` and prints every field of the answer as received (numbers are kept as text, so `4230.50` is not shown as `4230.5`; the one exception is bug 12's dropped minus sign), but NOT the HTTP status code (that is left to curl / scripts / dev tools). It does not normalise case, it does not show timings, and it does not fix bugs 2-4, 8, 10. Bugs 2, 3, 4, 7 and 8 are visible in it at a glance; bugs 1, 6, 9 and 10 are not (no timing and no status code are shown, so bug 10 needs curl, dev tools or a script). The token lives in page memory only, so a refresh signs the user off.
- The page is branded "LegacyWorks AccountView" (a fictional vendor: banner logo/wordmark, footer copyright/version/EULA line, a login splash on the Sign On page). This is cosmetic only and does not affect any bug. Signing off routes to the Sign On page (styled as the login splash) — see bugs 22 and 24, both of which trigger there and only there.
- While signed on, navigating to `#/signon` (directly, or via the "Sign On" nav link) bounces straight to Account Search instead of showing the Sign On page. This is not a bug: there is no reason to show a login form to someone already logged in, and it also means bug 21's exposed password never appears while signed on (only while NOT signed on, and only via the search guard — see bug 21).

## Files to read when checking a bug
- `cobol-app/src/ACCTSRCH.cob` (bugs 1-5, 7-10, 16, 19, 26, 37, 41, 44), `cobol-app/src/LOGIN.cob` (bugs 6, 38), `cobol-app/copybooks/ACCTREC.cpy` (bugs 4, 44), `cobol-app/copybooks/AUTHPD.cpy` (bugs 14, 38, 43)
- `cobol-app/copybooks/CGIPD.cpy` (bug 18), `cobol-app/copybooks/CGIWS.cpy` (bug 20)
- `auth-server/src/app.py` (bugs 11, 13, 17, 31, 32)
- `db/init/03-seed-users.sql` (bug 11), `db/init/02-seed-accounts.sql` (bugs 12, 15, 26, 30, 44), `db/init/01-schema.sql` + `docker-compose.yml` (bug 39)
- `cobol-app/www/index.html` (bugs 12, 21-25, 28, 29, 36 — front-end only, verified visually/by hand, not by `verify_app.py`)
- `scripts/test-automation/run_all_accounts.py` (bugs 33, 34, 35, 42)
- `docs/ja/03-wiki.pdf` (bug 2 clue, bug 26 spec), `README.md` (bug 9 hint and bug 40, in the "Accounts" section), `docs/handoff/accounts_extract.txt` (expected data; bugs 26 and 30 agree with it, so it does not reveal them)
- `docs/handoff/handover-notes.txt` (bug 27 — the invisible character; do not "clean up" this file's whitespace)
- `facilitator/verify_app.py` (executable version of this key — covers bugs 1-20 and 44 only; 21-43 need a browser, the container filesystem, or by-hand checking)
