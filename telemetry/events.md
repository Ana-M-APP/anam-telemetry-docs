# Event catalog (human mirror)

**Catalog version:** `0.9.0`
**Machine SoT:** [`events.yaml`](./events.yaml) — typed codegen reads YAML only.
**Repo:** `Ana-M-APP/anam-telemetry-docs` (authoritative). Consumer package: `@anam/telemetry`.

**Policy:** only checklist `live` events fan out to Mixpanel/GA4. An event Christian asks
to implement is `live` from its first delivery: real destination, checklist row and
instrumentation ship together. Legacy, HOLD and unrequested events stay in review with
`destinations: none` (suspended) until Christian selects them.
**Prop allowlist (0.4.3):** each live event declares `props:` in YAML. Mixpanel/GA
adapters strip every host prop not on that list before track. Adapter envelope
(`environment`, `source`, `event_version`) and Mixpanel Group key
`anam_account_id` (list) are attached after the allowlist — never camel
`accountId` on product events.

## Ana M 2.0 Calendar adoption (0.6.5)

| Event                            | Owner / destination        | Allowed properties                                                                                                                                            |
| -------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `anam_calendar_opened`           | Browser / Mixpanel and GA4 | `account_id`, `calendar_version` (legacy, v2), `account_cohort` (legacy, migrating, migrated, adopted_empty, new_native), `account_country`, `routing_region` |
| `anam_calendar_adoption_changed` | Server / Mixpanel and GA4  | `account_id`, `adoption_stage` (migration_started, migration_completed, empty_opt_in, new_native), `account_country`, `routing_region`                        |

A preview is a successfully loaded v2 calendar on an existing Account whose cohort is still legacy. An existing Account that explicitly adopted Calendar with no sessions to import is `adopted_empty`. An Account created with the native Calendar is `new_native`, including an additional Account created by an existing user. Count distinct users for reach and distinct Accounts for adoption.

Account-scoped events accept the country recorded on the Account (`account_country`) and the hosting region selected by the service router (`routing_region`). Either value can be omitted when unknown. For example, a Portuguese Account could route to `eu`. The older calendar-opened property `service_region` is accepted for compatibility. It represents the Account country. IP-based geography describes the visitor.

Mixpanel Groups store `anam_account_country` and `anam_routing_region`. Mixpanel People and GA4 user properties mirror the active Account. The person-level boolean `anam_2_0_user` is set to true only after a confirmed production service connection. Creating an Account, previewing Calendar, adopting Calendar, or using staging is insufficient to set the marker.

## Calendar usage (0.8.0)

Requested by the catalog owner on 2026-11-29 and live from the first delivery. Mixpanel only: these describe product use, not acquisition. Server events are emitted once per accepted command of the application backend; a retried command keeps the same insert id. No booking, patient or session identifiers, titles, times or free text.

| Event | Owner | Allowed properties |
| --- | --- | --- |
| `anam_calendar_booking_created` | Server | `account_id`, `event_kind` (session, event), `recurring` (boolean), `account_country`, `routing_region` |
| `anam_calendar_booking_rescheduled` | Server | `account_id`, `event_kind`, `scope` (this, this_and_following, all), `account_country`, `routing_region` |
| `anam_calendar_booking_cancelled` | Server | `account_id`, `event_kind`, `scope` (occurrence, booking), `account_country`, `routing_region` |
| `anam_calendar_request_decided` | Server | `account_id`, `decision` (approved, declined), `account_country`, `routing_region` |
| `anam_calendar_settings_updated` | Server | `account_id`, `setting` (host_profile, weekly_schedule, session_rules, branding, tenant_defaults, notification_policy, notification_preferences, inheritance, queue_policy, sharing, connected_calendars, timezone, reset_defaults), `account_country`, `routing_region` |
| `anam_calendar_public_link_changed` | Server | `account_id`, `visibility` (public, private), `account_country`, `routing_region` |
| `anam_calendar_connection_changed` | Server | `account_id`, `action` (connect_started, reconnect_started, disconnected), `account_country`, `routing_region` |
| `anam_calendar_availability_block_changed` | Server | `account_id`, `action` (created, removed), `account_country`, `routing_region` |
| `anam_calendar_view_changed` | Browser | `account_id`, `view` (month, week, day, list) |
| `anam_calendar_booking_link_copied` | Browser | `account_id`, `link_type` (public, patient), `surface` (toolbar, settings, patient) |

`anam_calendar_booking_created` counts a booking accepted by the native Calendar. It is separate from `anam_session_created`, which the legacy session flow emits. A request that expires without an answer is decided by the Calendar service and has no event here. A provider connection completes in an unauthenticated OAuth callback, so only its start and its removal are attributed. A changed view counts a choice made in the toolbar, not the view restored on load.

## Customer + sessions (`0.4.0`)

`customer` = attended party (handbook/patient in current health product). Soft-delete session = `archived`. Session completeness = clinical record generation (`enhance` module → `anam_clinical_record_*`). Approving a registration form also emits `anam_customer_created`. No clinical content / patient IDs in props.

| Event | Destinations | Props |
| --- | --- | --- |
| `anam_customer_created` | both (BE SoT) | `account_id`, `source` |
| `anam_customer_create_failed` | Mixpanel | `account_id`, `error_code`, `error_message` |
| `anam_customer_updated` | Mixpanel | `account_id`, `fields_changed?` |
| `anam_customer_archived` | Mixpanel | `account_id` |
| `anam_customer_unarchived` | Mixpanel | `account_id` |
| `anam_customer_registration_form_approved` | Mixpanel | `account_id` |
| `anam_customer_registration_form_shared` | Mixpanel | `account_id`, `channel?` |
| `anam_session_created` | both (BE SoT) | `account_id`, `batch?`, `count?` |
| `anam_session_create_failed` | Mixpanel | `account_id`, `error_code`, `error_message` |
| `anam_session_updated` | Mixpanel | `account_id` |
| `anam_session_archived` | Mixpanel | `account_id`, `batch?`, `count?` |
| `anam_session_payment_updated` | Mixpanel | `account_id`, `payment_status` |
| `anam_clinical_record_requested` | Mixpanel | `account_id` |
| `anam_clinical_record_created` | both (BE SoT) | `account_id` |
| `anam_clinical_record_failed` | Mixpanel | `account_id`, `error_code` |
| `anam_session_recording_started` | Mixpanel (FE) | `account_id` |
| `anam_session_recording_completed` | Mixpanel (FE) | `account_id`, `duration` |
| `anam_session_transcription_completed` | Mixpanel (BE) | `account_id` |
| `anam_session_exported` | Mixpanel (FE) | `account_id`, `export_type` |

## Wave-1 product events (`anam_*`)

| Event | Destinations | Props (snake_case; may omit `anam_`) |
| --- | --- | --- |
| `anam_account_created` | both (BE SoT) | `source`, `account_id`, `profession?`, `field_of_work?`, `sessions_per_month?`, `session_value?`, `session_currency?`, `signup_channel?`, `intended_plan_key?`, `intended_billing_cycle?` |
| `anam_account_create_failed` | Mixpanel | `message`, `error_code` |
| `anam_user_email_change_requested` | Mixpanel | (none) |
| `anam_user_email_changed` | Mixpanel | (none) — NEW on confirm |
| `anam_user_password_changed` | Mixpanel | (none) |
| `anam_easter_egg` | both | `theme` (e.g. `halloween`) |
| `anam_login_completed` | both | (none); GA4 native `login` |
| `anam_login_failed` | Mixpanel | `error_code`, `error_message` |
| `anam_password_reset_email_sent` | Mixpanel | (none) |
| `anam_password_reset_completed` | Mixpanel | (none) |
| `anam_signed_up` | both (BE SoT) | `source`, `origin`, `signup_channel`; GA4 native `sign_up` |
| `anam_signup_failed` | Mixpanel | `source`, `origin`, `error_code`, `error_message`, `signup_channel`, `stage`; website adds the signup answers given so far (see below) |
| `anam_billing_invoice_paid` | both | `amount`, `currency`, `account_id`, `stripe_customer_id`, `source`; GA4 `purchase` |
| `anam_billing_invoice_payment_failed` | both | same billing props; no `plan` / `plan_id` |
| `anam_subscription_trial_started` | both | `operation`, `account_id`, `user_id`, `stripe_customer_id`, `source`, `reason` |
| `anam_subscription_trial_ended` | both | `account_id`, `stripe_customer_id`, `source`, `reason` (`expired` \| `converted`) |
| `anam_subscription_paid_started` | both | `account_id`, `stripe_customer_id`, `source`, `reason` |
| `anam_subscription_paid_ended` | both | `account_id`, `stripe_customer_id`, `source`, `reason` (`canceled` \| `unpaid` \| …) |

## Stripe subscription lifecycle stubs (HOLD)

| Event | Destinations | Notes |
| --- | --- | --- |
| `stripe_subscription_created` | none | HOLD — funnel events above are the liberated surface |
| `stripe_subscription_updated` | none | HOLD |
| `stripe_subscription_deleted` | none | HOLD |

Funnel + identity: `emitSubscriptionLifecycle` / host `emitSubscriptionProductTelemetry`.
Invoice billing: `trackStripeWebhookBilling` / `trackStripeBillingEvent`.

## Identity

Ana M UID = Mixpanel `distinct_id` / `$user_id` = GA4 `user_id` = Sentry `user.id`.
Account = Mixpanel Group key `anam_account_id` — never person identity.
Server HTTP attaches Group as `anam_account_id: [accountId]` (list = Group Analytics
wire form — expected in Live UI). Catalog event prop `account_id` is sent **only**
when that event’s `props` allowlist includes it. Never both camel `accountId` and
snake `account_id`. Conflicts → `anam_account_group_conflict` (no silent pick).
Intercom People `anam_account_id` ≠ Companies `company.company_id` (JWT nests
Company = Account ID). Intercom receives **identity / Companies only** — no
product event fan-out.
**Rule:** Ana-invented identity props use `anam_*`. Event props may omit `anam_`.
Portuguese in identifiers is forbidden. Platform reserved names stay vendor-native.

### Mixpanel People (`people.set` on identify)

Send **only** when non-empty (omit undefined / `''` / literal `"undefined"`):

| Prop | Kind | Source |
| --- | --- | --- |
| `$name` | Mixpanel reserved | `name` / `userName` |
| `$email` | Mixpanel reserved | `email` / `userEmail` |
| `$phone` | Mixpanel reserved | `phone` / `phoneNumber` |
| `$created` | Mixpanel reserved | `signupAt` / `userCreatedAt` |
| `anam_user_id` | Ana custom | Ana M UID |
| `anam_account_id` | Ana custom | Selected account (also Group key) |
| `anam_signup_channel` | Ana custom | Original server-assigned website/app channel |
| `anam_member_session_currency` | Ana custom | Currency of the active membership session value |
| `anam_signup_origin` | Ana custom | `Users.origin` |
| `anam_last_login_at` | Ana custom | ISO8601 `Users.lastLoginAt` |
| `anam_member_profession` | Ana custom | Active membership.params.profession |
| `anam_member_field_of_work` | Ana custom | Active membership.params.fieldOfWork |
| `anam_member_sessions_per_month` | Ana custom | Active membership.params.sessionsPerMonth |
| `anam_member_role` | Ana custom | `owner` \| `assistant` from membership.role |
| `anam_member_session_value` | Ana custom | Active membership.params.sessionValue |
| `anam_billing_provider` | Ana custom | Gateway (`stripe`, …) — Group SoT; People mirror |
| `anam_plan_key` | Ana custom | Stable plan key (`lookup_key` / Ana code) |
| `anam_billing_price_id` | Ana custom | Native provider price id |
| `anam_plan_name` | Ana custom | Display label only |
| `anam_subscription_status` | Ana custom | Stripe-like status on the **account** |

Same `anam_*` identity names as GA4 (and Intercom People for membership attrs).
Subscription commercial attrs mirror to Intercom **Company**, not People.
Do **not** emit `language` on People.
Email/name/phone belong on **People**, not on product event properties.
Mixpanel browser geo is on (`ip: true`) for Country/Region/City. Session Replay
and heatmaps are off: a recording copies element attributes, which hold patient
names. Autocapture sends no element text, labels, links or page path. GA4 browser geo depends on GTM + consent on the same `G-`
stream. Server GA4 MP `ip_override` / Mixpanel `ip` only on user-facing API
tracks with a real client IP — never Stripe webhooks.

### GA4 `user_properties` (gtag `set`)

| Prop | Kind | Notes |
| --- | --- | --- |
| `anam_user_id` | Ana custom (+ dual of `user_id`) | Same Ana M UID as gtag/MP `user_id` |
| `anam_account_id` | Ana custom | Selected account (Group key also `anam_account_id`) |
| `anam_signup` | Ana custom | Dual of Mixpanel `$created` |
| `anam_signup_origin` | Ana custom | `Users.origin` |
| `anam_last_login_at` | Ana custom | ISO8601 last product login |
| `anam_member_profession` | Ana custom | Active membership profession |
| `anam_member_field_of_work` | Ana custom | Active membership field of work |
| `anam_member_sessions_per_month` | Ana custom | Active membership sessions/month |
| `anam_member_role` | Ana custom | `owner` \| `assistant` |
| `anam_member_session_value` | Ana custom | Active membership session value |

### Dual naming (purpose → Mixpanel → GA4)

| Purpose | Mixpanel | GA4 |
| --- | --- | --- |
| Person id | `distinct_id` / `$user_id` + People `anam_user_id` | `user_id` (+ user_property `anam_user_id`) |
| Display name | People `$name` | Excluded |
| Email | People `$email` | Excluded |
| Phone | People `$phone` | Excluded |
| Signup / created at | People `$created` | user_property `anam_signup` |
| Signup origin | People `anam_signup_origin` | user_property `anam_signup_origin` |
| Last product login | People `anam_last_login_at` | user_property `anam_last_login_at` |
| Account | Group + People `anam_account_id` | user_property `anam_account_id` |
| Member profession / field / sessions / role / session value | People `anam_member_*` | user_property `anam_member_*` |
| Stripe invoice amount | event `amount` | event `amount` |
| Currency (ISO 4217) | event `currency` | event `currency` |

## Sentry

| Field | Value |
| --- | --- |
| `user.id` | Ana M Firebase UID |
| tag `anam_account_id` | selected / route account (singular; not `user.id`) |
| `sendDefaultPii` | `false` |

## Signup attribution (0.5.0)

`signup_channel` is `website` or `app` and is set by the owning server flow. `source` keeps its emitter meaning (`server` or `web`). Existing `origin` attribution is preserved independently. Historical missing channels stay absent and are reported as unknown.

`anam_signed_up` is a committed user/profile fact, emitted by the server with stable per-user deduplication. `anam_account_created` is a committed account fact with stable per-account deduplication. Both retain their current destinations. Failures use `anam_signup_failed` in Mixpanel and a bounded `stage` (`security`, `identity`, `profile`, `account`, `handoff`), with a safe `error_code`. Unknown network outcomes are recovery states.

`session_value` is the submitted major-unit amount. `session_currency` is BRL, EUR, GBP or USD, without conversion. `sessions_per_month` accepts the existing numeric value or the public signup's declared range.

Identity adds `anam_signup_channel` (original user acquisition channel) and `anam_member_session_currency` (active membership currency) alongside existing origin/profession/field/volume/value attributes. Intercom receives only signed identity attributes, never product event fan-out.

Success metrics count unique Ana M users by channel. Account creation and user signup are separate measures. Website form failure collection respects statistics consent, uses manual events, disables replay/autocapture and excludes field contents, passwords and tokens.

## Inbox / calendar realtime reliability — catalog 0.6.2

`destinations: ops_only`. These are **not** product Lexicon events. Adapters must not fan out to Mixpanel or GA4. Emit from the web app to Sentry (or equivalent ops) only when:

| Event | When |
| --- | --- |
| `anam_inbox_connection_unavailable` | Once per outage, at its sixth inbox stream failure with the page visible and the device online (`failure_count`; `error_code` names the step and its status or kind, such as `grant_503` or `stream_network`) |
| `anam_inbox_stream_rate_limited` | Inbox grant/stream returns 429 (`retry_after_seconds`) — not `notification_stream_capacity` |
| `anam_calendar_stream_grant_failed` | Calendar change-stream grant fails with rate limit / forbidden / unavailable (`error_code`) — not planned TTL renewals nor `stream_grant_capacity` |
| `anam_calendar_bookings_refresh_failed` | Bookings window refresh fails (`error_code`) — not every successful invalidation GET |

Do not emit on successful grant mint, intentional abort/reconnect, or coalesced bookings refreshes.

A capacity refusal (`notification_stream_capacity`, `stream_grant_capacity`) is an expected wait: the person's live feeds are all in use by other tabs. It sends nothing to Sentry. The server logs `stream_authority_capacity_reached` with `kind`, `purpose` and `retryAfterSeconds`.

## Website signup funnel — catalog 0.6.1

Approved by Christian on 2026-11-04. All three events are frontend-only and released for Mixpanel, subject to analytics consent. Properties are strictly limited to `step`, `step_index`, `locale`, `flow_version` and `signup_channel`. No form contents, contact details, consent choices or clinical profile fields are included.

| Event | Fact |
| --- | --- |
| `anam_signup_step_viewed` | A signup step became visible, `intended_plan_key?`, `intended_billing_cycle?` |
| `anam_signup_step_completed` | Validation succeeded and the visitor advanced, `intended_plan_key?`, `intended_billing_cycle?` |
| `anam_signup_submitted` | The visitor explicitly submitted the account request, `intended_plan_key?`, `intended_billing_cycle?` |

Committed account success remains server-owned. Abandonment is inferred from incomplete sequences, never asserted by page unload. See [signup](signup.md).

**Signup answers on funnel events (approved by Christian on 2026-12-09).** Once the visitor has answered, every later `anam_signup_step_viewed`, `anam_signup_step_completed`, `anam_signup_submitted` and website `anam_signup_failed` carries the answers given so far: `profession`, `sessions_per_month`, `session_value` or `session_value_range`, and `session_currency`. Values are bounded (see [signup](signup.md)); contact details, passwords and free text remain excluded. This replaces the 2026-11-04 rule that these events carry no profile answers, so drop-off can be segmented by profession and volume.

## Public calendar portal error boundary (catalog 0.7.0)

Anonymous frontend error boundary of the public calendar portal. Mixpanel and GA4 (`ga4_name: portal_error_boundary`). Carries no personal data, tokens or query secrets: only the route path, the error digest, the error name and the boundary source.

| Event | Where | Props |
| --- | --- | --- |
| `portal_error_boundary` | fe | `path`, `digest?`, `error_name`, `source` |

## Calendar welcome and migration (catalog 0.7.0)

Mixpanel and GA4, except `anam_calendar_setup_failed` (`ops_only`). `anam_calendar_adoption_changed` keeps the committed start and completion facts.

| Event                                      | Where | Fact                                                                                             |
| ------------------------------------------ | ----- | ------------------------------------------------------------------------------------------------ |
| `anam_calendar_welcome_step_viewed`        | fe    | A welcome step was shown for the first time in this visit (`step`, `step_index`, `flow_version`) |
| `anam_calendar_welcome_submitted`          | fe    | The person continued in the last step (`sessions_bucket`, `defaults_used`) — intent, not success |
| `anam_calendar_setup_applied`              | fe    | Every chosen setting was confirmed by the service                                                |
| `anam_calendar_setup_failed`               | fe    | Activation, one setting or the migration start was not confirmed (`stage`, `error_code`)         |
| `anam_calendar_migration_window_completed` | be    | A work window (`next`, `future`, `history`) was fully verified (`duration_bucket`)               |
| `anam_calendar_migration_status_opened`    | fe    | Migration status opened (`entry_point`, `migration_stage`)                                       |
| `anam_calendar_migration_retry_clicked`    | fe    | Retry or continue requested (`migration_stage`) — intent                                         |

## App navigation links (catalog 0.8.1)

Mixpanel and GA4 (`ga4_name: top_nav_link_clicked`). Liberated on 2026-12-02 in the monorepo catalog and reconciled here. Carries only the app route the link opens. The name predates the `anam_*` rule in `naming.md` and is kept as emitted; a rename needs an alias.

| Event                  | Where | Fact                                                                                                              |
| ---------------------- | ----- | ----------------------------------------------------------------------------------------------------------------- |
| `top_nav_link_clicked` | fe    | A navigation link in the header, the mobile menu or the user menu was clicked (`destination`: app route) — intent |

## Welcome onboarding sandbox (catalog 0.9.0)

Requested by Christian on 2026-12-03 and live from the first delivery in Mixpanel and GA4. GA4 receives the shorter `anam_welcome_*` names (for example `anam_welcome_step_viewed`). Every event also carries `account_id` and `flow_version` (`onboarding_welcome_v1`). Bounded labels only: never audio, transcript, excerpt, names or free text; durations and latencies travel as buckets.

GA4 also receives the UI-intent events here (steps viewed, generate clicked, record again, record viewed) because Christian asked for both destinations; this is a deliberate exception to "no UI clicks in GA4" in `destinations.md`. Mixpanel stays the source for onboarding KPIs, so never add the two counts. To report on the welcome parameters in GA4, register them as event-scoped custom dimensions in each property: `step`, `step_index`, `next_action`, `result`, `reason`, `ended_by`, `duration_bucket`, `outcome`, `latency_bucket`, `remaining`, `error`, `skip_stage`, `excerpt_kind`, `flow_version`.

The web app tracker accepts at most five underscore-separated segments and rejects the segment `test`, so the voice step events use `voice_*` (not `voice_test_*`) and `generate_clicked`.

| Event                                      | Where | Fact                                                                                                                                                                  |
| ------------------------------------------ | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `anam_onboarding_welcome_step_viewed`      | fe    | A step was shown for the first time in this visit (`step`: about, agendaTour, preSession, voiceTest, record, enjoy; `step_index` 0–5)                                 |
| `anam_onboarding_welcome_completed`        | fe    | The person finished on the last step (`next_action`: agenda, support)                                                                                                 |
| `anam_onboarding_welcome_dismissed`        | fe    | The welcome was closed or skipped before the end (`step`)                                                                                                             |
| `anam_onboarding_welcome_mic_checked`      | fe    | Once per visit to the voice step, when the microphone first settles (`result`: granted, denied, blocked, no_device, busy, unsupported)                                |
| `anam_onboarding_welcome_voice_disabled`   | fe    | Once per visit, the step disabled the test because the browser cannot run it (`reason`: insecure_context, no_microphone_api, no_recorder, no_format, recorder_failed) |
| `anam_onboarding_welcome_voice_recorded`   | fe    | A take ended in review (`ended_by`: manual, time_limit; `duration_bucket`: 0_10s, 10_20s, 20_30s)                                                                     |
| `anam_onboarding_welcome_voice_rerecorded` | fe    | "Record again" was chosen                                                                                                                                             |
| `anam_onboarding_welcome_generate_clicked` | fe    | "Generate record" was clicked (`duration_bucket`) — intent                                                                                                            |
| `anam_onboarding_welcome_voice_processed`  | fe    | The server answered (`outcome`: excerpt, silence; `latency_bucket`: 0_5s, 5_10s, 10_20s, 20_40s, 40s_plus; `remaining` 0–3 when the server sent it)                   |
| `anam_onboarding_welcome_voice_failed`     | fe    | Nothing came back (`error`: limit, unavailable, server, timeout, network, too_large, too_long, invalid, other; `latency_bucket`; `remaining` when known)              |
| `anam_onboarding_welcome_voice_cancelled`  | fe    | The step closed while the example was being prepared (`latency_bucket`)                                                                                               |
| `anam_onboarding_welcome_voice_skipped`    | fe    | "Skip the test" in the footer (`skip_stage`: before_recording, while_recording, after_recording, mic_unavailable)                                                     |
| `anam_onboarding_welcome_record_viewed`    | fe    | Every arrival at the record step (`excerpt_kind`: generated, silent, no_test)                                                                                         |

Each "Generate record" ends in exactly one of `anam_onboarding_welcome_voice_processed`, `anam_onboarding_welcome_voice_failed` or `anam_onboarding_welcome_voice_cancelled`. `skip_stage` and `excerpt_kind` avoid the reserved names `stage` (bounded to signup failure stages by the allowlist) and `source` (adapter envelope).

## First-use journey (catalog 0.10.0)

Requested by Christian on 2026-12-09: live in Mixpanel and GA4. The step-by-step path from signup to the first real session, so funnels can answer: did the person see the welcome to the end, did they create a patient before or inside the new-session flow, did they reach the session screen, did they press "Start session" and "Start listening", which listening mode, did they request the record.

Every event carries the **funnel context** `account_id`, `subscription_status` (trialing, active, past_due, canceled, unpaid, incomplete, none, other) and `account_age_bucket` (0_7d, 8_30d, 31_90d, 91_180d, 181d_plus, unknown; up to 90 days is the churn-risk window), as they were when the event happened. Bounded labels only: no names, patient or session ids, titles, times, transcripts or free text.

| Event | Where | Meaning (extra props) |
| --- | --- | --- |
| `anam_page_viewed` | fe | A page of the authenticated app (`page`: route with ids replaced by `:id`, no query string). GA4 `anam_page_viewed`. |
| `anam_customer_form_opened` | fe | The new patient form opened (`entry_point`: calendar_sidebar, app_sidebar, patients_page, session_picker, guest_association, booking_request, other). `session_picker` = inside the new-session flow. |
| `anam_customer_form_submitted` | fe | The form saved a patient (`entry_point`). The server fact stays `anam_customer_created`. |
| `anam_customer_form_cancelled` | fe | Closed without saving (`entry_point`). |
| `anam_customer_picker_opened` | fe | "Select patient" opened (`entry_point`: session_form, other). |
| `anam_session_form_opened` | fe | The new-session form opened (`entry_point`: calendar_button, calendar_slot, calendar_link, patient_page, legacy_agenda, other). |
| `anam_session_form_submitted` | fe | The form's booking was accepted (`entry_point`, `recurring`). The server fact stays `anam_calendar_booking_created`. |
| `anam_session_form_cancelled` | fe | Closed without saving (`entry_point`). |
| `anam_calendar_booking_details_opened` | fe | The session details popup on the calendar (`session_started`: the clinical record already exists). GA4 `anam_booking_details_opened`. |
| `anam_calendar_booking_action_clicked` | fe | A popup action (`action`: go_to_session, edit, close). GA4 `anam_booking_action_clicked`. |
| `anam_session_page_viewed` | fe | A part of the session page (`view`: preparation, session, report; `record_state`: scheduled, started). |
| `anam_session_preparation_action_clicked` | fe | A pre-session action (`action`: anamnesis, details, goals, go_to_session, start_with_session, add_venue, whatsapp, patient_profile). GA4 `anam_preparation_action_clicked`. |
| `anam_session_start_clicked` | fe | "Start session" pressed (`surface`: session_tab). |
| `anam_session_start_completed` | fe | The clinical record was created by that start (`surface`). |
| `anam_session_start_failed` | fe | The start did not create it (`surface`). |
| `anam_session_tab_changed` | fe | Transcription / highlights / notes / context tab (`tab`). Replaces the dropped legacy `session_tab_opened`. |
| `anam_session_listening_clicked` | fe | "Start listening" / "Continue listening" (`resume`). GA4 `anam_listening_clicked`. |
| `anam_session_listening_mode_selected` | fe | A listening card chosen (`mode`: online_tab, in_person_mic, desktop_app). GA4 `anam_listening_mode_selected`. |
| `anam_session_listening_confirmed` | fe | "Transcrever" started the capture (`mode`). The capture fact stays `anam_session_recording_started`. GA4 `anam_listening_confirmed`. |
| `anam_session_listening_cancelled` | fe | "Cancelar" in the modality dialog (`mode`, `unknown` before a choice). GA4 `anam_listening_cancelled`. |
| `anam_session_listening_failed` | fe | The capture could not start (`mode`). GA4 `anam_listening_failed`. |
| `anam_clinical_record_generate_clicked` | fe | "Generate report" pressed (`surface`: session_page, sessions_list). Replaces the dropped legacy `session_report_generate_clicked`. GA4 `anam_record_generate_clicked`. |
| `anam_subscription_banner_viewed` | fe | The trial / subscription banner shown, once per kind per visit (`banner_kind`: trial, trial_ending, trial_ended, past_due, other; `trial_days_left_bucket`: ended, 1d, 2_3d, 4_7d, 8_15d, 16d_plus, unknown). |
| `anam_subscription_banner_clicked` | fe | The banner clicked (`banner_kind`, `trial_days_left_bucket`). |
| `anam_settings_updated` | fe | A setting saved (`setting`: the legacy event name without its verb, e.g. profile_timezone, reminder_toggle, theme, approach; `surface` when known). Replaces ~30 dropped legacy `profile_*` / `account_*` / `reminder_*` signals. |
| `anam_onboarding_welcome_testimonial_clicked` | fe | A testimonial control on the welcome's first step (`control`: previous, next, pause, play; `flow_version`). GA4 `anam_welcome_testimonial_clicked`. |

Welcome additions: `anam_onboarding_welcome_step_viewed`, `_completed` and `_dismissed` also carry `subscription_status` and `account_age_bucket`; `_dismissed` carries `method` (skip: "Skip introduction"; close: close button, Escape or a click outside).

## First use and payment: the steps without an event (catalog 0.11.0)

Requested by Christian on 2026-12-09: live in Mixpanel and GA4. Completes 0.10.0 with where a new account can get stuck (agenda being prepared, refused forms, listening that does not start or is cut) and with the whole path to the payment. Same funnel context and the same limits: no names, ids, coupon codes, prices, addresses or free text.

| Event | Where | Meaning (extra props) |
| --- | --- | --- |
| `anam_calendar_preparation_viewed` | fe | A new account sees its agenda being prepared. |
| `anam_calendar_preparation_stalled` | fe | The preparation passed its time limit and the page repeats it by itself (`wait`: preparing, opening). |
| `anam_calendar_preparation_completed` | fe | The agenda opened after being prepared (`duration_bucket`: 0_5s, 5_10s, 10_20s, 20_40s, 40s_plus; `recovered`: it had stalled). Viewed without completed = the person left before the agenda opened. |
| `anam_customer_form_failed` | fe | The patient form did not save (`entry_point`; `reason`: missing_fields, server). |
| `anam_session_form_failed` | fe | The new-session form did not save (`entry_point`; `reason`: missing_fields, conflict, unavailable, recovery_required). |
| `anam_session_listening_blocked` | fe | A listening mode was chosen but the capture could not be set up (`mode`; `reason`: plan, browser, tab_audio_missing, permission, other). |
| `anam_session_recording_interrupted` | fe | A running capture ended without the normal finish (`reason`: cancelled, max_duration, source_lost, upload_failed, other). |
| `anam_session_notes_saved` | fe | Session notes saved by hand. Replaces the dropped legacy `session_notes_saved`. |
| `anam_session_note_processed` | fe | A note recorded or photographed was turned into text (`media`: audio, image; `outcome`: text, no_text, failed). |
| `anam_clinical_record_copied` | fe | The session record copied. Replaces the dropped legacy `session_report_copied`. |
| `anam_subscription_plans_viewed` | fe | The plans shown (`surface`: settings, blocked, inactive, change_plan; `offers_state`: ready, empty, failed). Empty or failed = the person cannot subscribe. |
| `anam_subscription_interval_selected` | fe | A billing period chosen (`surface`; `billing_interval`: monthly, biannual, annual). |
| `anam_subscription_promotion_checked` | fe | A coupon applied (`outcome`: applied, unavailable, offer_changed, failed). The code is never sent. |
| `anam_subscription_checkout_clicked` | fe | "Subscribe" pressed (`surface`: settings, blocked, inactive, past_due, change_plan, summary, paid_feature, other; `plan`: basic, pro, max; `billing_interval`). |
| `anam_subscription_checkout_opened` | fe | The payment form is on screen (`checkout_kind`: embedded) or the person was sent to Stripe (stripe_page). |
| `anam_subscription_checkout_completed` | fe | The payment form was finished (`checkout_kind`: embedded) or the plan changed with no form (in_place). A boleto is finished before it is paid: the payment fact stays `anam_billing_invoice_paid`. |
| `anam_subscription_checkout_abandoned` | fe | Left the embedded payment form for another page of the app without finishing. A closed tab sends nothing: measure the drop from opened to completed. |
| `anam_subscription_checkout_failed` | fe | The payment could not start (`failure_point`: request, form; `reason`: offer_changed, already_current, needs_attention, promotion_unavailable, promotion_changed, unavailable). |
| `anam_subscription_support_clicked` | fe | Asked for help with the subscription (`surface`: settings, checkout, past_due, inactive, renewal_banner, cancel). |
| `anam_subscription_manage_clicked` | fe | Sent to Stripe to manage the subscription (`action`: payment_method_update, subscription_cancel, portal_home, boleto_open_invoice). |
| `anam_subscription_block_viewed` | fe | The app was blocked or interrupted by the subscription (`block_kind`: canceled, past_due, inactive). |
| `anam_subscription_block_action_clicked` | fe | What the person did there (`action`: subscribe, plan_confirmed, view_alternatives, select_read_only, confirm_read_only, already_paid, leave). |
| `anam_subscription_reconcile_completed` | fe | The check for a payment already made ended (`trigger`: auto, manual; `outcome`: updated, no_change, not_found, failed). |
| `anam_subscription_gate_clicked` | fe | Tried something the plan does not include (`gate`: action, dialog; `capability`: the product capability id, or reminders). |
| `anam_app_error_viewed` | fe | The "something went wrong" screen replaced the app (`page`: as in `anam_page_viewed`). |

Changed events: `anam_calendar_booking_action_clicked` gains `surface` (details, edit, occurrence, managed, sessions_list); `anam_session_listening_failed` gains `reason` (permission, no_microphone, other); the listening `mode` gains `native_capture` (the new transcription service); `banner_kind` gains `renewal_overdue` and `read_only`.

Payment funnel: `anam_subscription_plans_viewed` → `anam_subscription_checkout_clicked` → `anam_subscription_checkout_opened` → `anam_subscription_checkout_completed` → `anam_subscription_paid_started` (server).
