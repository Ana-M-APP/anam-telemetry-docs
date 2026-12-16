# Changelog

## Unreleased — Gold standard method

- Add `telemetry/gold-standard.md`: the method used for the first-use and payment journeys (questions first, event layers with ways out, per-event allowlist, funnel context on every journey event, identity from website to app, live release, tracking plan as code, quality gates and the reference dashboard). No event, property or destination changed; catalog version stays `0.11.0`.

## Unreleased — Live feed capacity is not reported

- Describe when the inbox and calendar stream events are sent after anam-monorepo #1079: an inbox outage is reported once, with its real cause, and a tab refused because the person's live feeds are all in use is not reported. Descriptions only: no event, property or destination changed; catalog version stays `0.11.0`.

## Unreleased — Session Replay off

- Record the owner's decision of 2026-12-09: Mixpanel Session Replay and heatmaps are off, and click events carry no element labels, links or page path. A recording copies element attributes, which hold patient names in the app. No event, property or destination changed; catalog version stays `0.11.0`.

## 0.11.0 — First use and payment, the steps without an event

- Add 25 events requested by Christian on 2026-12-09, live from first delivery in Mixpanel and GA4: the agenda of a new account being prepared, patient and session forms that did not save, blocked listening and interrupted recordings, notes, the record copied, plans, billing period, coupon result, checkout, support, subscription management, blocked screens, plan gates and the error screen. `anam_calendar_booking_action_clicked` gains `surface` and `anam_session_listening_failed` gains `reason`. Bounded labels only: no coupon code, price, address, id or free text.

## 0.9.0 — Welcome onboarding sandbox

- Add thirteen welcome onboarding sandbox events requested by Christian on 2026-12-03, live from first delivery in Mixpanel and GA4 (GA4 names `anam_welcome_*`): steps viewed, completion and dismissal, microphone check, voice test disabled, takes recorded and re-recorded, generate clicked, the processed / failed / cancelled outcome of each generate, test skipped and record viewed. Names stay within the web tracker's five segments without `test` (`voice_*`, `generate_clicked`). Bounded labels only: never audio, transcript, excerpt, names or free text.

## 0.8.1 — App navigation links

- Reconcile the monorepo catalog: add `top_nav_link_clicked` (header, mobile menu and user menu links, `both`, `ga4_name: top_nav_link_clicked`, prop `destination`). It was liberated on 2026-12-02 and already emitted by `@anam/telemetry` but missing from this catalog.

## 0.8.0 — Calendar usage

- Add ten Calendar usage events, live from first delivery and sent to Mixpanel only: bookings created, rescheduled and cancelled, request decisions, settings saved, public page visibility, provider connections, blocked time, view changes and copied booking links. Bounded labels only.

## Unreleased — Requested events ship live

- Change the release policy. An event Christian asks to implement is `live` from its first delivery: real destination in the YAML, checklist row and instrumentation ship together. Legacy, HOLD, pageview, stub and unrequested events stay `in review` with `destinations: none` until he selects them. No event, property or destination changed; catalog version stays `0.7.0`.

## 0.7.0 — Calendar welcome and migration

- Add calendar welcome, setup and migration-window events with bounded labels. Six reach Mixpanel and GA4; setup failures stay `ops_only`. Committed start and completion stay in `anam_calendar_adoption_changed`.
- Reconcile the monorepo catalog: add `portal_error_boundary` (public calendar portal anonymous error boundary, `both`, `ga4_name: portal_error_boundary`). It was already defined and consumed by `@anam/telemetry` but missing from this catalog. Status `in review` until release.

## 0.6.5 — Account geography and Ana M 2.0

- Deliver Calendar use and committed adoption to Mixpanel and GA4 with the operation Account country and resolved hosting region. Support regional profiles and a person-level confirmed production connection marker. Exclude names, email addresses and phone numbers from GA4.

## 0.6.4 — Ana M 2.0 agenda rollout

- Add Mixpanel usage and server-confirmed adoption events with separate reporting for preview, legacy migration, and native Account creation.

## 0.6.1 — prepared 2026-11-05

- Add the approved, consent-gated website signup step funnel and strict property allowlists.
- Use `intended_billing_cycle` (1, 6, 12) with `intended_plan_key` on existing signup events; no new plan-selection event.
- Document Member-owned intention, signed Intercom attributes and website-owned pre-account Customer.io capture.

## 0.5.0 — 2026-11-03

### Added

- Approved signup channel and membership currency event/profile fields, bounded failure stages and explicit user/account deduplication semantics.

### Changed

- Reconcile the reviewed monorepo 0.4.4 catalog and human mirror, including existing prop allowlists, Group identity and subscription lifecycle events. Preserve live/HOLD decisions and existing event names.
