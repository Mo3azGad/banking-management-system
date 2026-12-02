# Banking Management System

Advanced OOP, Project 2. **Milestone 18: independent final review and submission handoff.**
All listed banking operations, final design views and the rendered/verified Word report now exist.
The technical review, timed defense material and submission instructions are complete.
Personal rehearsal, compulsory defense attendance and the UZEM upload remain your actions.

Start with [submission instructions](docs/SUBMISSION.md), the [final Word report](docs/final-report.docx)
and [independent review findings](docs/FINAL_REVIEW.md). The technical roadmap ends on 23 November;
no further automatic development or push is implied.

The final documentation update on 2 December synchronizes the student-supplied verified report
for **MOAZ GAD — 210303842**, its PDF preview and the public-repository submission instructions.
The supplied DOCX is the authoritative final report; do not replace it with the legacy draft
generator output. Its 8–23 November history statement describes 18 commits on 16 dates; this
later documentation update is a separate real-date commit.

## Run the tests

Install a **JDK 17 or later** (not just a Java runtime) and Maven 3.9.x, then run:

```sh
mvn clean verify
```

Tests are the only application entry point. There is no main method, UI, menu, Scanner,
console output or system-clock access. JUnit 5 and JaCoCo results appear under
`target/surefire-reports/` and `target/site/jacoco/index.html`. First build requires Maven Central.

## Implemented

- Immutable Customer; Bank customer registration, lookup and immutable customer snapshots.
- Bank `openCheckingAccount(accountId, customerId, openingBalance, openedOn)` and
  `openSavingsAccount(accountId, customerId, openingBalance, openedOn)` validate and register
  new accounts owned by the bank's canonical registered customer.
- `findAccount(accountId)` returns the registered instance; `getAccounts()` returns an immutable
  membership snapshot in opening order. The accounts themselves retain their mutable posting state.
- Account IDs are unique across checking/savings within each Bank. Failed openings change neither
  registry and do not reserve IDs; duplicate IDs and missing accounts have dedicated exceptions.
- Abstract Account; CheckingAccount and SavingsAccount with different balance floors/rates.
- Checking: minimum 0.00, no overdraft, monthly rate metadata 0.001 (0.1%).
- Savings: minimum 100.00 on opening and withdrawals, monthly rate metadata 0.003 (0.3%).
- Final `deposit(BigDecimal, LocalDate)` and `withdraw(BigDecimal, LocalDate)` return the posted
  Transaction. They now prepare an immutable replacement ledger and publish its reference only
  after validation. Balance and history change together; old snapshots remain immutable.
- Package-private preparation returns an account-bound `PreparedPosting` with immutable facts,
  `validate()` and guarded `commit()`. Preparing/validating does not reserve an ID or advance dates.
  Intervening postings and repeated commits raise `StalePostingException`; freezing after
  preparation raises `AccountFrozenException`. No new public preparation/commit API is exposed.
- `Bank.transfer(sourceId, targetId, amount, date)` moves a positive exact-cent amount between
  distinct accounts registered in that Bank. It returns an immutable two-entry receipt ordered
  `TRANSFER_OUT`, `TRANSFER_IN`, with one shared positive Bank-local transfer reference.
- Transfer preparation validates both sides and builds both complete ledgers/receipt before
  publication. Rejection preserves both balances/histories, posting IDs/dates and the Bank reference.
  Savings floors and frozen-state/chronology checks apply to the relevant transfer legs.
- Final `freeze()` permanently blocks postings; `isFrozen()` exposes status. Repeated freezing
  and all deposit/withdraw or transfer-leg attempts on frozen accounts throw `AccountFrozenException` before
  input validation. Access through Bank lookup or an existing account reference behaves alike.
- Freezing does not add a financial transaction, consume a sequence ID or alter balance/chronology.
  No date is needed because it records no timestamp. History and all read-only metadata remain
  available; balance above the minimum floor stays readable but grants no posting permission.
- Opening ledger entry plus dated postings; `getTransactionHistory()` returns an immutable snapshot.
- Posting dates cannot precede the latest entry; same-day postings and opening-day postings work.
- Amounts must be positive and exactly representable in cents. Trailing zeros are accepted;
  nonzero fractions of a cent are rejected instead of silently rounded.
- Custom exception hierarchy: invalid input, duplicate/missing customer or account, insufficient
  funds, frozen-account state, stale posting plans, and invalid posting chronology. Tests exercise every concrete custom exception.
- `InterestPolicy.calculate(balance)` is a one-operation pure calculation contract.
  `FixedRateInterestPolicy(monthlyRate)` validates a nonnegative monthly decimal rate, multiplies
  exactly and rounds the final result once to two decimals with `HALF_EVEN`. Zero rates/results
  are valid. Missing, negative, sub-cent balance input and unsupported decimal arithmetic fail
  with `InvalidBankingInputException`; rates retain their precision and have no invented cap.
- `Account.applyMonthlyInterest(date)` validates active state, supplied month-end and chronology,
  rejects a repeated YearMonth, calculates/validates the injected policy result, and publishes one
  `INTEREST` entry through the guarded immutable-ledger path. Zero credit is recorded too.
- Original four-argument concrete constructors preserve defaults: 0.001 checking, 0.003 savings.
  New five-argument constructors accept an explicit `InterestPolicy` override. Account depends on
  the interface; concrete account constructors compose default fixed-rate policies.
- `getMonthlyInterestRate()` is default product-rate metadata, not introspection of an injected
  custom algorithm. Null policies are rejected. Negative/null/sub-cent policy results are rejected;
  domain policy failures propagate and unexpected runtime failures become `InterestCalculationException`
  with their original cause. `InterestAlreadyAppliedException` identifies a duplicate month.
- Transaction is an immutable record; its construction alone never executes an operation.

Transaction IDs start at 1 for opening and increase within each account. The identifier is the
pair `(accountId, transactionId)`, not the sequence number alone. Failed operations consume no ID
and do not advance the latest posting date. This replaces the earlier proposed Bank-wide
sequence. Bank now coordinates separate cross-account transfer references: local posting IDs
can differ between outgoing and incoming entries while their transfer reference agrees.

Direct Account constructors still create standalone domain objects with opening history. They
are not implicitly registered. Use the Bank opening methods to enforce registered ownership and
unique account IDs. No external-account import API is introduced. Lookup uses normalized,
case-sensitive IDs, and customer/account IDs have separate namespaces. Different Banks may
use the same IDs independently.
Names may repeat and identifiers are case-sensitive. Accounts still expose rate metadata.
The pure policy can calculate a quote from metadata/balance; Account now also holds/invokes an
injected policy for dated posting. The fixed floors/rates are project choices,
not numerical requirements specified by the professor. Single-threaded, in-memory use only.

## Documentation

- `docs/REQUIREMENTS.md`: PDF obligations versus explicit implementation choices.
- `docs/ARCHITECTURE.md`: current design, Template Method, injected calculation Strategy and actual SOLID mapping.
- `docs/DEVELOPMENT_PLAN.md`: remaining work roadmap and actual progress; schedule versus execution distinguished.
- `docs/UML_GUIDE.md`: final class responsibilities, signatures, relationships, patterns and SOLID.
- `docs/current-uml.svg` / `.dot`: domain view; `docs/uml/`: posting-internal and exception views.
- `docs/history/`: clearly labelled superseded proposal, retained as historical material.
- `docs/TEST_MATRIX.md` and `docs/VERIFICATION.md`: current test/coverage evidence and limitations.
- `docs/MILESTONE_1_VERIFICATION.md` through `docs/MILESTONE_17_VERIFICATION.md`: earlier evidence.
- `docs/INTEREST_BOUNDARY_REVIEW.md`: 15 November findings, exact financial examples and 37 added cases; production code unchanged.
- `docs/INTEGRATION_REVIEW.md`: 16 November two-month worked example, 21 cross-operation cases and design conclusions.
- `docs/DESIGN_REVIEW.md`: 17 November shared contracts, source/test evidence for SOLID/patterns and limits of extension claims.
- `docs/API_EXCEPTION_AUDIT.md`: 18 November compiled public inventory, 67 verified named test selectors and a throw witness for each of the eleven custom exception types.
- `docs/INPUT_MUTATION_REVIEW.md`: 19 November operation-specific transfer diagnostic correction, guard/publication ordering and 20 new cases.
- [Final technical report](docs/final-report.docx): the five required sections, actual test evidence and three UML figures.
- [PDF preview](docs/final-report-preview.pdf): the rendered 13-page Word report for layout review; submit the DOCX required by the PDF.
- `docs/REPORT_BUILD.md` / `tools/build_report.py`: portable report regeneration, evidence and rendering checks.
- `docs/history/milestone-report-through-nov20.docx`: unchanged archived interim report, superseded by the final technical report.
- [Defense preparation](docs/DEFENSE.md): approximately 520-word timed explanation, source navigation, all five SOLID principles and likely Q&A.
- [Verified JUnit demo](docs/DEFENSE_DEMO.md): exact selected-method commands, expected balances/history/errors, setup and report-refresh instructions.
- [Independent modification exercise](docs/DEFENSE_EXERCISE.md): account-specific policy override, predicted success/rejection outcomes and a separate answer checklist; student practice is still required.
- [Final review](docs/FINAL_REVIEW.md): independent source/API/UML/report findings and precise limits.
- [Submission handoff](docs/SUBMISSION.md): deliverable paths, portable build/source-archive instructions and required personal actions.

## Git and GitHub

**PUBLIC repository:** https://github.com/Mo3azGad/banking-management-system

Original milestone-1 commit `dba37153be8867b854a1aade7f5b891c45ad27aa` and milestone-2 commit
`244a7b6ed03ddd42f6c262a583f04b9d146aa3d9` are preserved. Milestone 1 was independently checked
against GitHub's exact SHA and private visibility before further development. Credentials and
machine-specific tooling stay outside tracked source. On another computer use `gh auth login`
and `gh auth setup-git` before pushing.

Milestones 1–3 were genuinely developed on 8 November 2026; milestone 4 was developed on
9 November; milestone 5 freezing on 10 November; milestone 6 posting preparation on 11 November; milestone 7 transfers on 12 November; milestone 8 policy calculation on 13 November; milestone 9 monthly posting on 14 November; milestone 10 interest-boundary tests/review on 15 November; milestone 11 integration scenarios on 16 November; milestone 12 subtype/design review on 17 November; milestone 13 API/exception audit on 18 November; milestone 14 input/mutation review on 19 November; milestone 15 final UML/design presentation on 20 November; milestone 16 final technical report on 21 November; milestone 17 defense preparation on 22 November.
The 23 November independent final review refreshes the report and completes the technical roadmap.
Even before that final review, seventeen nonempty commits on fifteen dates spanned 8 November
16:23:30Z through 22 November 16:49:39Z, more than fourteen days. The final session's real commit,
push and preserved ancestry are checked separately; professor acceptance is not asserted.
Never change author/committer dates or invent activity. A work automation was saved and enabled
on 8 November for 9–23 November evenings in Europe/Istanbul. Saved scheduling is not proof of
future execution or pushes; verify each actual session and its result separately.

## Before submission

Follow SUBMISSION.md: rehearse, complete the independent exercise, confirm and attend your defense,
verify the public repository link, and upload the Word report/source material
on UZEM by 7 December 2026. No external upload/invitation or student attendance is claimed.
Further changes require a new request; do not manufacture activity beyond the completed roadmap.

## Internal preparation contract

Each plan is bound to its originating Account object and exact ledger version. Its constructor
and state are private; callers cannot forge a plan or commit it onto another Account. Plans are
not reservations or queued transactions. Same-balance round trips still invalidate old plans
because the ledger version/history changed. Frozen state is checked before stale state.

LedgerState is a private record containing balance and immutable history. Preparing a posting
copies history and allocates its result before publication: O(n) preparation cost and storage
for a retained plan, versus O(1) immutable history retrieval. This tradeoff is acceptable for the
small in-memory project. No concurrency, database transaction or distributed two-phase commit
is claimed. Bank transfer coordination enforces distinct accounts, prevalidates both plans before either
commit and allows no intervening mutations. Internal boundary tests remain separate from the
new BankTransferTest integration cases.

## Transfer validation and reference scope

Bank resolves both account IDs, rejects the same resolved account, then prepares the outgoing
leg before the incoming leg. Each preparer checks its own frozen status before amount/date/funds.
If multiple problems exist across accounts, the first reached failure wins; there is no global
error-priority rule across two accounts. All failures occur before any financial publication.
The immutable receipt is also allocated before commitment, with no application callbacks or
intervening mutations between final prevalidation and commits. Atomicity is limited to the
single-threaded in-memory model, not database durability or concurrent access.

References start at 1 per Bank and advance only after both commits succeed. They are neither
account posting IDs nor globally unique across Banks or process restarts. Different account
owners and different account types are allowed; foreign-bank accounts are not imported by ID.

## Interest calculation versus posting

A monthly rate is a decimal multiplier, e.g. 0.001 = 0.1%, not 1% and not an annual rate divided
by twelve. Balance input must be nonnegative and exactly representable in cents; extra trailing
zeros are allowed. Rate precision is not rounded before multiplication. HALF_EVEN is applied
only to the final result: 5.00 × 0.001 = 0.005 becomes 0.00, while 15.00 × 0.001 = 0.015 becomes
0.02. Unsupported BigDecimal scale arithmetic raises a custom input exception, not a raw error.

Calculation stores no dates, reads no clock, changes no ledger and decides no month eligibility.
It can quote a frozen account's balance because a quote is a read, not a posting permission.
The interface and fixed algorithm are implemented and exercised through InterestPolicy references;
Account-to-policy constructor injection and monthly posting are now implemented, with the
operation depending only on the InterestPolicy abstraction.

## Monthly application rules

Call `bank.findAccount(id).applyMonthlyInterest(date)` with an explicit month-end. Validation order
is frozen status, nonnull date, month-end, posting chronology, duplicate YearMonth, then policy
calculation/result checks and guarded publication. Dates before the latest posting fail chronology,
including a past already-processed month; same-current-month repetition has its dedicated exception.

Recorded INTEREST entries are the processed-month source of truth, independently of the latest
entry type. No separate mutable month flag is needed. A successful zero entry marks the month.
The first month earns a full calculation without proration, including opening on month-end.
Skipped months are not auto-credited; backdating remains forbidden. The amount uses balance
immediately before application on the supplied month-end. Ordinary later same-day postings remain
allowed and never trigger recalculation. Default rates describe product defaults; a custom policy
is an explicit algorithm override. There is no bulk Bank-wide monthly posting API.

Policies must obey the documented pure calculation contract: no clock or Account mutations.
Rejection-state guarantees apply to such policies; Account does not undo external side effects
of a contract-violating callback. Frozen/stale guards still prevent an invalid prepared interest
entry from overwriting changed state. No concurrency/database rollback or VM-failure guarantee.
