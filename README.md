# Repository debugging practice

Batch 0 · 19 December 2026 · 72 original projects planned · 0 published

[Research](#research) · [Shared baselines](#shared-baselines) · [Java index](#java-index) · [Angular index](#angular-index)

## Research

### What platforms document

| Platform | What to expect | What to check before submitting |
|---|---|---|
| [HackerRank Code Repository](https://support.hackerrank.com/articles/1900882930-code-repository-questions) | An existing project can carry several tickets. Authors can hide files and configure a scoring command spanning the tickets. [Documented environments](https://support.hackerrank.com/articles/8474307750-october-2025-release-notes) include Java/Spring Boot, Python/Flask and Django, Node.js, Angular and React. | Run the complete suite after the targeted test. A change to a shared mapper can affect another ticket. |
| [CodeSignal filesystem](https://support.codesignal.com/hc/en-us/articles/4407377701015-Create-a-filesystem-question-configure-automatic-scoring) | Authors can provide a file tree and configure automatic unit-test scoring. Run uses visible tests. Submission can include hidden tests. Authors can also make tests read-only. | Preserve signatures and test public behavior at boundaries. A green local run covers only what you can see. |
| [Codility task library](https://support.codility.com/hc/en-us/articles/360043823273-Codility-s-Task-Libraries) | Bug fixing is a distinct category. A short repair can be much smaller than a full project. The [timer](https://support.codility.com/hc/en-us/articles/360046973393-How-much-time-does-a-Codility-assessment-take) covers the assessment as a whole. [Scoring](https://support.codility.com/hc/en-us/articles/360043318374-Automated-Scoring-Principles) can award partial credit for passed assessed cases. | Budget time across tasks. Passing an example does not establish correctness on the assessed suite. |

**Tools and documentation.** [HackerRank](https://support.hackerrank.com/articles/1152916770) can enable an embedded assistant, including a guarded mode for conceptual and syntax help. [CodeSignal](https://support.codesignal.com/hc/en-us/articles/360040370993-How-do-I-prepare-for-this-coding-assessment-Am-I-allowed-to-use-Google-to-help-me-research) explains the distinction between syntax lookup and looking up solutions. Read the specific invitation and on-screen rules before using external docs, an IDE or AI. Permission for an embedded tool does not establish permission for external tools.

### Candidate accounts

These links verify that accounts were published. They do not establish employer-wide policies, question frequencies or passing scores.

- **Mixed OA.** A [LeetCode Discuss account](https://leetcode.com/discuss/post/8499681/amazon-sde-2-selected-blr-aug-2026-by-dh-61y7/) describes an Amazon algorithm task paired with an AI-related repository task. A [Reddit candidate](https://www.reddit.com/r/DSALeetCode/comments/1x3p578/my_amazon_sde1_oa_included_an_ai_assistant_round/) reports 60 minutes for three defects with an in-product assistant and preview. [Another report](https://www.reddit.com/r/leetcode/comments/1yjkbth/amazon_oa_experience_dec_2026_us/) mentions C++. An [older account](https://leetcode.com/discuss/post/1434828/amazon-oa/) describes seven short debugging items in 20 minutes. These are different formats.
- **Live bug squash.** A [Glassdoor Stripe entry](https://www.glassdoor.com/Interview/Bug-squash-given-this-open-source-code-base-run-the-tests-identify-the-bug-and-fix-it-QTN_2407542.htm) describes starting from an open-source checkout and reproducing the failure with tests. A [Reddit account](https://www.reddit.com/r/interviews/comments/1sowu8q/what_do_i_study_for_stripe_interview/) separates repository debugging from an integration exercise built around a JSON file and successive API calls. In a live round, explain the symptom, the experiment that separates two possible causes and the regression check.
- **Short repairs.** A [GeeksforGeeks UST account](https://www.geeksforgeeks.org/interview-experiences/ust-interview-experience-for-software-engineer-full-time/) reports three coding and three debugging tasks. It does not establish that those tasks involved multiple files. I found no directly relevant Blind post I could verify, so no claims rely on Blind.

### What to practise

The following is a training plan inferred from those formats. There is no reliable cross-company distribution of bug types or universal time limit in these sources.

| Symptom | First experiment |
|---|---|
| An endpoint returns the wrong response | Compare path, method, JSON names and status with the contract before stepping through persistence. |
| A user sees another account's record | Repeat the request with the same role and a different owner, then with a different tenant. |
| A total or count differs by one | Check exact limits, rounding stage, duplicate keys and the instant on either side of a time boundary. |
| A replay changes the result | Send the same request twice, then change only its payload. Check both the response and stored effects. |
| A failure appears only in the full suite | Look for mutable singleton state, unstable ordering or a transaction that committed early. |
| An integration works for the first response only | Trace request headers, mapping, missing fields, pagination and error handling through a local fake. |

Allow 20–30 minutes for a narrow repair, 30–45 for a multi-file contract and 45–60 for transactional, concurrent or stateful work. These are practice budgets. Start with a failing test, trace one request end to end and rerun the full suite after the smallest defensible change.

## Shared baselines

- [Plain Java POM](baselines/plain-java/pom.xml) uses Java 17, Maven 3.9.9 as the reference runner, JUnit Jupiter 5.11.4 and Jackson 2.18.3.
- [Spring Boot POM](baselines/spring-boot/pom.xml) uses [Boot 3.5.16](https://docs.spring.io/spring-boot/3.5/system-requirements.html) dependency management, Java 17, MVC, Validation, JPA, H2, Jackson JSR-310, MockMvc and JUnit 5. Activate the security profile by adding the file `src/main/resources/security.enabled` in security projects. This keeps unrelated REST tasks free of default login filters. Use Jakarta imports, constructor injection, an injected Clock and fixed instants. Use barriers or latches for concurrency tests.
- [Angular package](baselines/angular/package.json) and [Karma configuration](baselines/angular/karma.conf.task1.js) target [Angular 20.2](https://angular.dev/reference/versions) with NgModule declarations and explicit `standalone: false`. Use Node 22.14.0, npm 10.9.2 and ChromeHeadless. FE01 uses `karma.conf.task1.js` through FE08 using `karma.conf.task8.js`. Each project sets the matching filename in its test script and uses the Angular CLI Karma builder. Use TestBed, provideHttpClient before provideHttpClientTesting, HttpTestingController.verify after each HTTP spec and virtual time for asynchronous behavior.

These are reusable configuration files. Each future project will include its own build configuration and sources. Java runs with `mvn test`, Angular with `npm install` then `npm test`.

## Delivery rules

Java starters go under `questions/` and patches under `solutions/`. Angular uses `frontend-questions/` and `frontend-solutions/`. Each project has 4–8 main source files, a contract, file map, run commands, triage checklist and three collapsible hints. All 6–12 tests must compile and fail on the starter and pass on the solution, including 2–4 locally visible hidden-style cases derived from the contract. Solutions include a walkthrough, per-test trace, unified patch and only the changed files in full.

Each **next** delivers two consecutive plain Java projects or one Spring Boot or Angular project. **next (solve)** holds back the solution until **reveal**. Read only the project README during a timed attempt. The index names the intended skill and can give clues.

## Java index

32 topics × 2 · 40 Plain Java + 24 Spring Boot · 38 FIX / 19 TODO / 7 FEATURE · 13 Easy-Med / 35 Med / 16 Med-Hard. Angular is counted separately. Topic numbers follow the original syllabus.

| ID | Title | Domain | Topic # | Format | Difficulty | Primary bug types / gaps | Stack | Est. min |
|---|---|---|---|---|---|---|---|---:|
| Q01 | Workspace export permissions | SaaS | 1 | FIX | Med | Tenant scope and role checks | Spring Boot | 40 |
| Q02 | Claim file access | Insurance | 1 | FIX | Med-Hard | Inverted ownership predicate in method security | Spring Boot | 50 |
| Q03 | Gateway session expiry | API gateway | 2 | FIX | Med | JWT expiry boundary and claim mapping | Spring Boot | 45 |
| Q04 | Signed delivery callbacks | Logistics | 2 | TODO | Med-Hard | Filter continuation and 401/403 handling | Spring Boot | 55 |
| Q05 | Pickup address edits | Marketplace | 3 | FIX | Easy-Med | Path binding and JSON names | Spring Boot | 25 |
| Q06 | Policy amendment errors | Insurance | 3 | FIX | Med | Validation and exception mapping | Spring Boot | 35 |
| Q07 | Beneficiary activation | Banking | 4 | FIX | Med | Cooling period boundary and self-transfer | Plain Java | 35 |
| Q08 | Balanced settlement postings | Payments | 4 | TODO | Med | Balance checks and paired entries | Plain Java | 40 |
| Q09 | Cash withdrawal calendar | ATM network | 5 | FIX | Med | Local day window | Plain Java | 35 |
| Q10 | Monthly build minutes | Cloud CI | 5 | TODO | Med | Plan cap comparison and reset | Plain Java | 40 |
| Q11 | Blocked card authorizations | Cards | 6 | FIX | Easy-Med | Inverted block flag | Plain Java | 25 |
| Q12 | Login velocity lockout | Identity | 6 | TODO | Med-Hard | Rolling attempt window and expiry | Plain Java | 50 |
| Q13 | Subscription catch-up runs | SaaS billing | 7 | FIX | Med-Hard | Schedule drift and duplicate runs | Spring Boot | 50 |
| Q14 | Instalment collection dates | Lending | 7 | TODO | Med | End-date inclusion and skipped runs | Spring Boot | 40 |
| Q15 | Early repayment quote | Loans | 8 | FIX | Med | Binary floating point and rounding | Plain Java | 35 |
| Q16 | Broker commission bands | Trading | 8 | TODO | Med | Tier boundaries and marginal fees | Plain Java | 35 |
| Q17 | Archived workspace handles | SaaS | 9 | FIX | Med | Deleted-row filtering and uniqueness | Spring Boot | 35 |
| Q18 | Restore a retired edition | Library | 9 | FEATURE | Med | Restore conflicts and HTTP status | Spring Boot | 40 |
| Q19 | Refund replay protection | Payments | 10 | FIX | Med-Hard | Non-atomic idempotency lookup | Spring Boot | 55 |
| Q20 | Dispute reversal journal | Card disputes | 10 | TODO | Med | Duplicate references and amount reconciliation | Spring Boot | 45 |
| Q21 | Cart promotion eligibility | Commerce | 11 | FIX | Easy-Med | Inverted stacking condition | Plain Java | 25 |
| Q22 | Seat invoice totals | SaaS billing | 11 | TODO | Med | Tax rounding order | Plain Java | 35 |
| Q23 | Delivery bay reservations | Logistics | 12 | FIX | Med | Adjacent interval comparison | Plain Java | 40 |
| Q24 | Release expired ticket holds | Ticketing | 12 | FEATURE | Med-Hard | Stale hold identity and expiry | Plain Java | 50 |
| Q25 | Parcel scan history | Shipping | 13 | FIX | Med | Page origin and inclusive JPQL bounds | Spring Boot | 35 |
| Q26 | Merchant payout statements | Settlement | 13 | FIX | Med-Hard | N+1 reads and unstable ordering | Spring Boot | 55 |
| Q27 | Library copy membership | Library | 14 | TODO | Med | Entity equality and mutable hash codes | Spring Boot | 40 |
| Q28 | Remove a policy rider | Insurance | 14 | FIX | Med-Hard | Orphan removal and association ownership | Spring Boot | 50 |
| Q29 | Driver trip receipts | Ride sharing | 15 | FIX | Easy-Med | Null nested DTO and enum mapping | Spring Boot | 25 |
| Q30 | Workspace activity summary | SaaS | 15 | TODO | Med | Distinct counts and omitted fields | Spring Boot | 35 |
| Q31 | Payroll batch posting | Payroll | 16 | FIX | Med-Hard | Self-invocation and checked rollback | Spring Boot | 55 |
| Q32 | Regional capacity settings | Cloud | 16 | FIX | Med | Qualifier selection and property binding | Spring Boot | 35 |
| Q33 | Overnight shift premiums | Payroll | 17 | FIX | Med | DST duration and local midnight | Plain Java | 40 |
| Q34 | Leap-day renewals | Insurance | 17 | TODO | Easy-Med | Anniversary clamping | Plain Java | 30 |
| Q35 | Courier leaderboard | Delivery | 18 | FIX | Easy-Med | Comparator overflow and direction | Plain Java | 25 |
| Q36 | Merged subscription entitlements | SaaS | 18 | TODO | Med | Duplicate stream keys and flattening | Plain Java | 35 |
| Q37 | Concurrent stock reservations | Retail | 19 | FIX | Med-Hard | Non-atomic stock updates | Plain Java | 55 |
| Q38 | Cross-wallet transfers | Banking | 19 | FIX | Med-Hard | Lock ordering and exceptional release | Plain Java | 55 |
| Q39 | Edge response cache | CDN | 20 | FIX | Med | LRU recency and eviction | Plain Java | 35 |
| Q40 | Reachable pickup lockers | Logistics | 20 | TODO | Med | BFS visitation and distance ties | Plain Java | 40 |
| Q41 | Gateway audit lines | API gateway | 21 | FIX | Easy-Med | Escaping and malformed tokens | Plain Java | 25 |
| Q42 | Top incident signatures | Observability | 21 | FEATURE | Med | Top-K tie ordering and normalization | Plain Java | 40 |
| Q43 | Burst request admission | API gateway | 22 | FIX | Med-Hard | Token refill drift and shared state | Plain Java | 50 |
| Q44 | Partner retry planner | Integrations | 22 | TODO | Med | Backoff cap and deterministic jitter | Plain Java | 40 |
| Q45 | Exact cash dispenser | ATM network | 23 | FIX | Med | Greedy choice and denomination limits | Plain Java | 40 |
| Q46 | Cheapest fulfilment bundles | Commerce | 23 | TODO | Med-Hard | Overlapping offers and memoization keys | Plain Java | 50 |
| Q47 | Immutable fare quotes | Ride sharing | 24 | FIX | Easy-Med | Mutable collection aliasing | Plain Java | 25 |
| Q48 | Premium calculation strategies | Insurance | 24 | FEATURE | Med | Factory dispatch and default behavior | Plain Java | 35 |
| Q49 | Storage byte totals | Cloud | 25 | FIX | Easy-Med | Integer multiplication overflow | Plain Java | 25 |
| Q50 | Payout recipient matching | Payroll | 25 | FIX | Easy-Med | Boxed ID identity | Plain Java | 25 |
| Q51 | Manifest reader cleanup | Shipping | 26 | FIX | Med | Suppressed exceptions and resource lifetime | Plain Java | 35 |
| Q52 | Partner outage reporting | Payments | 26 | TODO | Med | Exception translation and cause preservation | Plain Java | 35 |
| Q53 | Order handoff states | Marketplace | 27 | FIX | Easy-Med | Inverted transition guard | Plain Java | 25 |
| Q54 | Assign waitlisted seats | Ticketing | 27 | FEATURE | Med | Slot reuse and queue precedence | Plain Java | 40 |
| Q55 | Regional compute placement | Cloud | 28 | TODO | Med-Hard | Capacity accounting and priority | Plain Java | 55 |
| Q56 | Emergency driver dispatch | Ride sharing | 28 | FIX | Med | Distance ties and reversed priority | Plain Java | 40 |
| Q57 | Verified product scores | Retail | 29 | FIX | Easy-Med | Empty aggregates and duplicate reviews | Plain Java | 25 |
| Q58 | Personalized service feed | Marketplace | 29 | TODO | Med | Ranking ties and exclusion sets | Plain Java | 35 |
| Q59 | Shipment event reconciliation | Logistics | 30 | FIX | Med-Hard | Stale sequence and replay handling | Spring Boot | 55 |
| Q60 | Webhook redelivery queue | Notifications | 30 | FEATURE | Med-Hard | Retry scheduling and delivery acknowledgement | Spring Boot | 50 |
| Q61 | Per-minute request counts | API gateway | 31 | FIX | Easy-Med | Window boundary and bucket key | Plain Java | 25 |
| Q62 | Regional latency rollups | Analytics | 31 | TODO | Med | Nearest-rank p95 indexing | Plain Java | 40 |
| Q63 | Payroll CSV rejection report | Payroll | 32 | FIX | Med | Quoted delimiters and row numbers | Spring Boot | 35 |
| Q64 | Import claim events | Insurance | 32 | FEATURE | Med | JSONL validation and structured errors | Spring Boot | 45 |

## Angular index

| ID | Title | Domain | Topic # | Format | Difficulty | Primary bug types / gaps | Stack | Est. min |
|---|---|---|---|---|---|---|---|---:|
| FE01 | Cart quantity editor | Commerce | FE01 | FIX | Easy-Med | Component event wiring and stale totals | Angular | 25 |
| FE02 | Live route search | Transit | FE02 | TODO | Med | Service cancellation with switchMap | Angular | 40 |
| FE03 | Ordered upload queue | Cloud | FE03 | FIX | Med | mergeMap ordering versus concatMap | Angular | 45 |
| FE04 | Workspace alert panel | SaaS | FE04 | FIX | Med | Subscription teardown and duplicate emissions | Angular | 35 |
| FE05 | Claim date range form | Insurance | FE05 | TODO | Med | Reactive cross-field validation | Angular | 35 |
| FE06 | Invoice display currency | Billing | FE06 | FIX | Easy-Med | Pure pipe and OnPush object identity | Angular | 30 |
| FE07 | Concurrent session refresh | Identity | FE07 | FIX | Med-Hard | 401 replay and header propagation | Angular | 55 |
| FE08 | Tenant navigation guard | Workspaces | FE08 | FEATURE | Med | Asynchronous route authorization and redirects | Angular | 40 |
