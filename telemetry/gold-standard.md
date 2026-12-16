# Gold standard — how Ana M instruments a journey

**Status:** normative method (owner decisions 2026-12-09, first applied in catalog 0.9.1 – 0.11.0)
**Audience:** engineering, product, and coding agents instrumenting a new journey
**Index:** [`README.md`](./README.md)

The other files in this folder say *what* exists (catalog, naming, identity, destinations,
isolation). This one says *how* a journey is instrumented so its funnel can be trusted: the
method used for the first-use journey (signup → first real session) and the payment path, written
so the next journey is done the same way.

It follows the practice of mature product-analytics teams (a tracking plan kept as code, an
object–action taxonomy, server-side facts, identity resolution, governance and data-quality gates)
and adapts it to the Ana M contracts. When this file and a specific contract disagree, the
specific contract wins: [`naming.md`](./naming.md), [`identity.md`](./identity.md),
[`destinations.md`](./destinations.md), [`isolation.md`](./isolation.md), [`signup.md`](./signup.md).

---

## 1. Start from the question, not from the screen

A journey is instrumented to answer questions that change a decision. Write them down before
naming any event, and keep them in the PR description.

| Step | Output |
| --- | --- |
| Goal | One sentence: what outcome the journey leads to (e.g. "a new account runs its first real session"). |
| Questions | 3–8 questions the funnel must answer ("did they create a patient before or inside the new-session flow?"). |
| Outcome event | The committed business fact that means the journey succeeded. Server-side whenever one exists. |
| Steps | The ordered, observable steps between entry and outcome, including the ways out (cancel, fail, block, abandon). |
| Segments | The dimensions every funnel will be split by (see §4). |

A step that answers no question is not instrumented. A question that no step can answer is a gap
to close before release.

## 2. Event layers

| Layer | Meaning | Source | Naming | Example |
| --- | --- | --- | --- | --- |
| **Business fact** | Something committed happened | Server (or the system of record, e.g. Stripe webhooks) | `*_created`, `*_completed`, `*_paid` | `anam_customer_created`, `anam_signed_up` |
| **Journey step** | The person reached or finished a step | Browser | `*_viewed`, `*_opened`, `*_submitted`, `*_selected` | `anam_session_form_opened` |
| **Intent** | The person pressed something | Browser | `*_clicked` | `anam_session_start_clicked` |
| **Way out** | The step ended without progress | Browser or server | `*_cancelled`, `*_failed`, `*_blocked`, `*_abandoned`, `*_stalled` | `anam_customer_form_failed` |

Rules:

- **Facts are counted once, at the source of truth.** A browser `*_submitted` never replaces the
  server fact; the docs name the fact next to the step (`anam_customer_form_submitted` → fact
  `anam_customer_created`).
- **Every step that can end badly has its way out.** Opened without submitted is ambiguous; opened
  + cancelled / failed (with a bounded `reason`) explains the drop. Page unload is unreliable: a
  closed tab sends nothing, so measure the drop between two steps instead of inventing an
  abandonment event.
- **Intent and fact are paired** when the gap matters: `anam_session_start_clicked` →
  `anam_session_start_completed` / `_failed`.
- **One outcome per attempt.** When an action has several endings, exactly one is sent
  (e.g. generate → processed | failed | cancelled).

## 3. Naming and the property allowlist

Full rules: [`naming.md`](./naming.md). The ones that break builds or reports:

- English `snake_case`, `anam_` prefix, `object_action[_qualifier]`, market participles.
- **Web event ids have at most 5 underscore segments** and none of the forbidden segments
  (`test`, `tmp`, `event`, `do`, `thing`, `foo`, `bar`). The browser tracker throws otherwise
  (`apps/anam-web/src/observability/event-tracker/EventTracker.interface.ts`). Use
  `voice_*`, not `*_test_*`.
- **GA4 names are at most 40 characters.** Set an explicit `ga4_name` when the canonical name is
  longer; otherwise the adapter truncates it.
- Do not reuse reserved prop names with another meaning: `source` (adapter envelope) and `stage`
  (signup failure stages) are taken.
- **Every event declares its `props` allowlist in `events.yaml`.** Adapters drop any prop that is
  not listed, and a live event with no list sends no host props. Bounded enums go in the docs
  and, when they are shared or sensitive, in `packages/telemetry/src/catalog/allowlistProps.ts`.
- **Bounded labels only.** No names, e-mail, phone, patient or session ids, titles, times,
  transcripts, coupon codes, prices, addresses or free text. Continuous values become buckets
  (`duration_bucket`, `trial_days_left_bucket`, `account_age_bucket`). Routes become templates
  (`/patients/:id`).

## 4. Funnel context on every journey event

Every journey event carries the context *as it was when the event happened*, so funnels split by
point-in-time state, not by what the profile says today:

| Prop | Values | Source |
| --- | --- | --- |
| `account_id` | active Account | `journeyContext` |
| `subscription_status` | `trialing`, `active`, `past_due`, `canceled`, `unpaid`, `incomplete`, `none`, `other` | `subscriptionStatusLabel` |
| `account_age_bucket` | `0_7d`, `8_30d`, `31_90d`, `91_180d`, `181d_plus`, `unknown` | `accountAgeBucket` |

Source: `apps/anam-web/src/observability/journeyContext.ts` and `productJourney.ts`
(`trackJourney`). Events sent before the context is known are held and flushed when it is set.
Up to 90 days of account age is the churn-risk window; trial vs paid is the other default split.

Add a journey-specific dimension only when a question needs it, as a bounded enum
(`entry_point`, `surface`, `mode`, `reason`).

## 5. Identity: one person from the website to the app

Model: [`identity.md`](./identity.md). What the gold standard adds:

- **Anonymous → known.** With analytics consent, the website sends its Mixpanel device id with the
  signup request. The server adds it as `$device_id` on `anam_signed_up` and
  `anam_account_created`, with the Ana M UID as `distinct_id`, so Mixpanel merges the anonymous
  funnel into the person.
- **Profile at creation.** The server sets People `anam_account_id`, `anam_signup_channel` and
  `anam_member_*` at account creation, so a person who never opens the app is still segmentable.
- **Drop-offs are findable.** Signup answers (profession, sessions per month, session value and
  currency) travel on every signup step event once answered, including drop-offs. Owner decision
  2026-12-09 (revisit later): the anonymous visitor profile keeps `$email` and the answers in
  Mixpanel; name and phone stay out. GA4 never receives contact data.
- Account = Mixpanel Group `anam_account_id` (singular active account). Person = Ana M UID.

## 6. Destinations and release

- **A requested event ships live.** An event Christian asks for goes to `events.yaml` with its real
  destination (`both` = Mixpanel + GA4 for journey events, with `ga4_name` when needed), a `live`
  row in [`status-checklist.md`](./status-checklist.md) (`Requested YYYY-MM-DD`), and is
  instrumented in the same delivery. Unrequested or legacy events stay `in review` /
  `destinations: none`.
- **Same KPI, one source of truth.** Product funnels and retention read Mixpanel; acquisition and
  ads read GA4. Never add the same count from both.
- Telemetry is fail-open ([`isolation.md`](./isolation.md)): a reporting failure never reaches the
  person, auth, payment or access.

## 7. Where the change goes (tracking plan as code)

| Repo | What | PR target |
| --- | --- | --- |
| `anam-telemetry-docs` | `telemetry/events.yaml` (bump `catalog.version`), `events.md`, `status-checklist.md`, `CHANGELOG.md`, and a section explaining the journey | `main` |
| `anam-monorepo` | Same YAML in `packages/telemetry/catalog/events.yaml`, then `npm run catalog:generate` in `packages/telemetry` (writes `src/catalog/generated.ts`); allowlist enums; instrumentation; tests | `develop` |
| `anam-website` | Website steps and the device id handoff (vendored telemetry package) | `main` |

Both catalogs carry the same version and the same entries. Additive change = minor bump; a change
that removes or renames a prop or event = major, with an `aliases:` entry for renames.

## 8. Quality gates before calling it done

1. **Tests:** catalog test (every emitted name exists, props are allowlisted, web ids pass the
   segment rule), behaviour tests for each step and way out, and a failure test proving the
   action still completes when the tracker throws.
2. **Staging (Mixpanel 4076052):** walk the journey once and see each event with its props and
   funnel context in Live View / Events. Check the merge: website events and server signup on the
   same person.
3. **Production (Mixpanel 4075218), after deploy:** confirm the new events arrive before building
   any report. A funnel built on events that are not arriving shows a false zero.
4. **Lexicon:** add descriptions so report builders read the same meaning as `events.md`.
5. **Reports:** build them only after step 3, and say from which date the data is valid (events
   are not backfilled: see [`roadmap.md`](./roadmap.md) § Backfill vs corte).

## 9. Reports

For each journey, one dashboard with:

- the **gold funnel**: entry → each step → outcome, with a conversion window that fits the
  journey, split by `subscription_status` and `account_age_bucket`;
- one breakdown per question in §1 (where they left, which entry point, which mode, which reason);
- a text card with the date the data starts and how to filter the risk window.

Reference implementation: the first-use journey (catalog 0.10.0 and 0.11.0), dashboard
"Primeiro uso — signup até a primeira sessão real" (Mixpanel production board 11699075), with the
"Funil ouro: signup → prontuário" report: signup → welcome → patient → session → start session →
listening → clinical record, split by trial and account age.

## 10. Reference deliveries

| What | Where |
| --- | --- |
| Signup answers on every step, device id merge, People at creation (0.9.1) | anam-monorepo #1049, anam-website #70, anam-telemetry-docs #19 |
| First-use journey with funnel context (0.10.0) | anam-monorepo #1053, anam-telemetry-docs #20 |
| Where new accounts get stuck and the path to payment (0.11.0) | anam-telemetry-docs #21 |

## Checklist

- [ ] Goal, questions, outcome fact, steps and ways out written in the PR
- [ ] Facts server-side; browser steps name their fact
- [ ] Names: ≤5 segments, no forbidden segment, `ga4_name` ≤40
- [ ] `props` allowlist per event; bounded labels only; no PII or clinical content
- [ ] `account_id`, `subscription_status`, `account_age_bucket` on every journey event
- [ ] Identity: anonymous id merged at signup when the journey starts before login
- [ ] YAML (both copies, same version), `events.md`, checklist `live`, CHANGELOG in the same delivery
- [ ] Tests incl. tracker failure; staging walk-through; events seen in production before reports
- [ ] Dashboard with the gold funnel split by trial and account age
