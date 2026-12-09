# Checklist de eventos por domínio

**SoT:** este arquivo em `Ana-M-APP/anam-telemetry-docs`. Edite **Edit** + **Comment**.
Índice: [`README.md`](./README.md).

Status `live` = **liberado por Christian** para Mixpanel/GA (develop pós [#730](https://github.com/Ana-M-APP/anam-monorepo/pull/730)/[#735](https://github.com/Ana-M-APP/anam-monorepo/pull/735)/[#737](https://github.com/Ana-M-APP/anam-monorepo/pull/737); catálogo `0.4.1` em [#742](https://github.com/Ana-M-APP/anam-monorepo/pull/742)). Status `in review` = **suspenso** de Mixpanel/GA (`destinations: none`) até liberação explícita — legado / HOLD / matriz pendente / pageviews / stubs.

Evento que Christian pede para implementar entra direto como `live` (Comment: `Requested AAAA-MM-DD`) e sobe na mesma entrega. A marcação manual vale só para legado e para eventos que ninguém pediu.

Só **eventos** neste arquivo. Identidade / People / Intercom / Sentry → [`identity.md`](./identity.md). Naming → [`naming.md`](./naming.md). Destinos → [`destinations.md`](./destinations.md). Roadmap → [`roadmap.md`](./roadmap.md). Machine SoT → [`events.yaml`](./events.yaml) · espelho [`events.md`](./events.md).

---

## 1. Auth / Account

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `anam_account_created` | `anam_account_created` |  | live |
| `anam_account_create_failed` | `anam_account_create_failed` |  | live |
| `anam_user_email_change_requested` | `anam_user_email_change_requested` |  | live |
| `anam_user_email_changed` | `anam_user_email_changed` |  | live |
| `anam_user_password_changed` | `anam_user_password_changed` |  | live |
| `anam_easter_egg` | `anam_easter_egg` |  | live |
| `anam_login_completed` | `anam_login_completed` |  | live |
| `anam_login_failed` | `anam_login_failed` |  | live |
| `anam_password_reset_email_sent` | `anam_password_reset_email_sent` |  | live |
| `anam_password_reset_completed` | `anam_password_reset_completed` |  | live |
| `anam_signed_up` | `anam_signed_up` |  | live |
| `anam_signup_failed` | `anam_signup_failed` |  | live |
| `anam_signup_step_viewed` | `anam_signup_step_viewed` | Website funnel approved 2026-11-04 | live |
| `anam_signup_step_completed` | `anam_signup_step_completed` | Website funnel approved 2026-11-04 | live |
| `anam_signup_submitted` | `anam_signup_submitted` | Website funnel approved 2026-11-04 | live |

---

## 2. Billing / Subscription

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `anam_billing_invoice_paid` | `anam_billing_invoice_paid` |  | live |
| `anam_billing_invoice_payment_failed` | `anam_billing_invoice_payment_failed` |  | live |
| `anam_subscription_trial_started` | `anam_subscription_trial_started` |  | live |
| `anam_subscription_trial_ended` | `anam_subscription_trial_ended` | Reconciled from reviewed develop 0.4.4 | live |
| `anam_subscription_paid_started` | `anam_subscription_paid_started` | Reconciled from reviewed develop 0.4.4 | live |
| `anam_subscription_paid_ended` | `anam_subscription_paid_ended` | Reconciled from reviewed develop 0.4.4 | live |

---

## 3. Customer (handbooks)

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `anam_customer_created` | `anam_customer_created` |  | live |
| `anam_customer_create_failed` | `anam_customer_create_failed` |  | live |
| `anam_customer_updated` | `anam_customer_updated` |  | live |
| `anam_customer_archived` | `anam_customer_archived` |  | live |
| `anam_customer_unarchived` | `anam_customer_unarchived` |  | live |
| `anam_customer_registration_form_approved` | `anam_customer_registration_form_approved` |  | live |
| `anam_customer_registration_form_shared` | `anam_customer_registration_form_shared` |  | live |

---

## 4. Sessions (+ clinical_record)

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `anam_session_created` | `anam_session_created` |  | live |
| `anam_session_create_failed` | `anam_session_create_failed` |  | live |
| `anam_session_updated` | `anam_session_updated` |  | live |
| `anam_session_archived` | `anam_session_archived` |  | live |
| `anam_session_payment_updated` | `anam_session_payment_updated` |  | live |
| `anam_clinical_record_requested` | `anam_clinical_record_requested` |  | live |
| `anam_clinical_record_created` | `anam_clinical_record_created` |  | live |
| `anam_clinical_record_failed` | `anam_clinical_record_failed` |  | live |
| `anam_session_recording_started` | `anam_session_recording_started` |  | live |
| `anam_session_recording_completed` | `anam_session_recording_completed` |  | live |
| `anam_session_transcription_completed` | `anam_session_transcription_completed` |  | live |
| `anam_session_exported` | `anam_session_exported` |  | live |

---

## Ana M 2.0 agenda rollout

| Event | Destination | Decision | Status |
| --- | --- | --- | --- |
| `anam_calendar_opened` | Mixpanel + GA4 | Count authenticated visitors and distinct active Accounts by calendar version and Account cohort. A v2 view by a legacy Account is a preview. | live |
| `anam_calendar_adoption_changed` | Mixpanel + GA4 | Count distinct Accounts by persisted adoption milestone. An Account created with the native agenda has its own milestone. | live |
| `anam_calendar_welcome_step_viewed` | Mixpanel + GA4 | First view of each welcome step in a visit. Liberated 2026-11-24. | live |
| `anam_calendar_welcome_submitted` | Mixpanel + GA4 | Intent to continue, not activation success. Liberated 2026-11-24. | live |
| `anam_calendar_setup_applied` | Mixpanel + GA4 | Every chosen setting was confirmed. Liberated 2026-11-24. | live |
| `anam_calendar_migration_window_completed` | Mixpanel + GA4 | Server only, once per Account, generation and window. Liberated 2026-11-24. | live |
| `anam_calendar_migration_status_opened` | Mixpanel + GA4 | Status opened from the toast or the sidebar. Liberated 2026-11-24. | live |
| `anam_calendar_migration_retry_clicked` | Mixpanel + GA4 | Intent to retry, not success. Liberated 2026-11-24. | live |
| `anam_calendar_setup_failed` | ops_only | Catalog 0.7.0; never Mixpanel or GA4. | ops |

### Calendar usage (0.8.0)

Requested 2026-11-29. Mixpanel only.

| Event | Destination | Decision | Status |
| --- | --- | --- | --- |
| `anam_calendar_booking_created` | Mixpanel | Server, once per accepted command. Session or personal event; recurring or not. Requested 2026-11-29. | live |
| `anam_calendar_booking_rescheduled` | Mixpanel | Server. Scope of the move. Requested 2026-11-29. | live |
| `anam_calendar_booking_cancelled` | Mixpanel | Server. One occurrence or the whole booking. Requested 2026-11-29. | live |
| `anam_calendar_request_decided` | Mixpanel | Server. Approved or declined by the professional; automatic expiry is not counted. Requested 2026-11-29. | live |
| `anam_calendar_settings_updated` | Mixpanel | Server. Which settings area was saved. Requested 2026-11-29. | live |
| `anam_calendar_public_link_changed` | Mixpanel | Server. Public page turned on or off. Requested 2026-11-29. | live |
| `anam_calendar_connection_changed` | Mixpanel | Server. Provider connection started, restarted or removed. Requested 2026-11-29. | live |
| `anam_calendar_availability_block_changed` | Mixpanel | Server. Blocked time created or removed. Requested 2026-11-29. | live |
| `anam_calendar_view_changed` | Mixpanel | Browser. View chosen in the toolbar. Requested 2026-11-29. | live |
| `anam_calendar_booking_link_copied` | Mixpanel | Browser. Public or patient link copied. Requested 2026-11-29. | live |

### App navigation (0.8.1)

Reconciled from the monorepo catalog 0.8.1. Mixpanel and GA4.

| Event | Destination | Decision | Status |
| --- | --- | --- | --- |
| `top_nav_link_clicked` | Mixpanel + GA4 | Browser. Header, mobile menu or user menu link clicked, with the app route. Liberated 2026-12-02. | live |

### Welcome onboarding sandbox (0.9.0)

Requested 2026-12-03. Mixpanel and GA4 (GA4 names `anam_welcome_*`). Christian asked for GA4 on the UI-intent events too; Mixpanel stays the KPI source (no double count).

| Event | Destination | Decision | Status |
| --- | --- | --- | --- |
| `anam_onboarding_welcome_step_viewed` | Mixpanel + GA4 | Browser. First view of each step in a visit. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_completed` | Mixpanel + GA4 | Browser. Finished on the last step; next action agenda or support. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_dismissed` | Mixpanel + GA4 | Browser. Closed or skipped before the end, with the step. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_mic_checked` | Mixpanel + GA4 | Browser. Microphone outcome, once per visit to the voice step. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_disabled` | Mixpanel + GA4 | Browser. Browser cannot run the voice test, once per visit. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_recorded` | Mixpanel + GA4 | Browser. A take ended in review; manual or time limit, duration bucket. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_rerecorded` | Mixpanel + GA4 | Browser. "Record again". Requested 2026-12-03. | live |
| `anam_onboarding_welcome_generate_clicked` | Mixpanel + GA4 | Browser. Intent to generate the record, not success. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_processed` | Mixpanel + GA4 | Browser. The server answered: excerpt or silence, latency bucket. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_failed` | Mixpanel + GA4 | Browser. Nothing came back: bounded error, latency bucket. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_cancelled` | Mixpanel + GA4 | Browser. Step closed while the example was being prepared. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_voice_skipped` | Mixpanel + GA4 | Browser. "Skip the test", with the stage it was skipped at. Requested 2026-12-03. | live |
| `anam_onboarding_welcome_record_viewed` | Mixpanel + GA4 | Browser. Every arrival at the record step, with the excerpt kind. Requested 2026-12-03. | live |

### First-use journey (0.10.0)

Requested 2026-12-09. Mixpanel and GA4. Signup to first real session, step by step. Every event carries `account_id`, `subscription_status` and `account_age_bucket` (funnels by trial status and Account lifetime, up to 90 days = churn risk). The welcome `step_viewed` / `completed` / `dismissed` events gain the same two props, and `dismissed` gains `method` (skip or close).

| Event | Destination | Decision | Status |
| --- | --- | --- | --- |
| `anam_page_viewed` | Mixpanel + GA4 | Browser. Page reached in the app, route label with ids as `:id`. Requested 2026-12-09. | live |
| `anam_customer_form_opened` | Mixpanel + GA4 | Browser. New patient form opened, with where from (sidebar, patients page, inside the new-session flow, …). Requested 2026-12-09. | live |
| `anam_customer_form_submitted` | Mixpanel + GA4 | Browser. Patient saved from the form, with where from. Requested 2026-12-09. | live |
| `anam_customer_form_cancelled` | Mixpanel + GA4 | Browser. Form closed without saving, with where from. Requested 2026-12-09. | live |
| `anam_customer_picker_opened` | Mixpanel + GA4 | Browser. "Select patient" opened from the new-session form. Requested 2026-12-09. | live |
| `anam_session_form_opened` | Mixpanel + GA4 | Browser. New-session form opened (button, calendar slot, link, patient page). Requested 2026-12-09. | live |
| `anam_session_form_submitted` | Mixpanel + GA4 | Browser. New-session form accepted, recurring or not. Requested 2026-12-09. | live |
| `anam_session_form_cancelled` | Mixpanel + GA4 | Browser. New-session form closed without saving. Requested 2026-12-09. | live |
| `anam_calendar_booking_details_opened` | Mixpanel + GA4 | Browser. Session details popup opened on the calendar. Requested 2026-12-09. | live |
| `anam_calendar_booking_action_clicked` | Mixpanel + GA4 | Browser. Popup action: go to session, edit, close. Requested 2026-12-09. | live |
| `anam_session_page_viewed` | Mixpanel + GA4 | Browser. Pre-session, session or report view of the session page; scheduled or started. Requested 2026-12-09. | live |
| `anam_session_preparation_action_clicked` | Mixpanel + GA4 | Browser. Pre-session action: anamnesis, details, goals, go to session, start with this session, add link, WhatsApp, patient profile. Requested 2026-12-09. | live |
| `anam_session_start_clicked` | Mixpanel + GA4 | Browser. "Start session" pressed. Requested 2026-12-09. | live |
| `anam_session_start_completed` | Mixpanel + GA4 | Browser. The start created the clinical record. Requested 2026-12-09. | live |
| `anam_session_start_failed` | Mixpanel + GA4 | Browser. The start failed. Requested 2026-12-09. | live |
| `anam_session_tab_changed` | Mixpanel + GA4 | Browser. Session tab (transcription, highlights, notes, context); replaces dropped `session_tab_opened`. Requested 2026-12-09. | live |
| `anam_session_listening_clicked` | Mixpanel + GA4 | Browser. "Start listening" / "Continue listening". Requested 2026-12-09. | live |
| `anam_session_listening_mode_selected` | Mixpanel + GA4 | Browser. Listening card chosen: online tab, in-person microphone, desktop app. Requested 2026-12-09. | live |
| `anam_session_listening_confirmed` | Mixpanel + GA4 | Browser. "Transcrever" started the capture. Requested 2026-12-09. | live |
| `anam_session_listening_cancelled` | Mixpanel + GA4 | Browser. "Cancelar" in the modality dialog. Requested 2026-12-09. | live |
| `anam_session_listening_failed` | Mixpanel + GA4 | Browser. The capture could not start. Requested 2026-12-09. | live |
| `anam_clinical_record_generate_clicked` | Mixpanel + GA4 | Browser. "Generate report" pressed; replaces dropped `session_report_generate_clicked`. Requested 2026-12-09. | live |
| `anam_subscription_banner_viewed` | Mixpanel + GA4 | Browser. Trial / subscription banner shown, kind and trial days left bucket. Requested 2026-12-09. | live |
| `anam_subscription_banner_clicked` | Mixpanel + GA4 | Browser. Banner clicked, kind and trial days left bucket. Requested 2026-12-09. | live |
| `anam_settings_updated` | Mixpanel + GA4 | Browser. A setting saved; replaces ~30 dropped `profile_*` / `account_*` / `reminder_*` signals. Requested 2026-12-09. | live |
| `anam_onboarding_welcome_testimonial_clicked` | Mixpanel + GA4 | Browser. Testimonial control on the welcome (previous, next, pause, play). Requested 2026-12-09. | live |

### First use and payment: the steps without an event (0.11.0)

Requested 2026-12-09. Mixpanel and GA4. Completes 0.10.0 with where a new account gets stuck and the whole path to the payment, with the same funnel context. `anam_calendar_booking_action_clicked` gains `surface`; `anam_session_listening_failed` gains `reason`.

| Event | Destination | Decision | Status |
| --- | --- | --- | --- |
| `anam_calendar_preparation_viewed` | Mixpanel + GA4 | Browser. A new account sees its agenda being prepared. Requested 2026-12-09. | live |
| `anam_calendar_preparation_stalled` | Mixpanel + GA4 | Browser. The preparation passed its time limit and the page repeats it by itself (`wait`: preparing, opening). Requested 2026-12-09. | live |
| `anam_calendar_preparation_completed` | Mixpanel + GA4 | Browser. The agenda opened after being prepared (`duration_bucket`: 0_5s, 5_10s, 10_20s, 20_40s, 40s_plus; `recovered`: it had stalled). Viewed without completed = the person left before the agenda opened. Requested 2026-12-09. | live |
| `anam_customer_form_failed` | Mixpanel + GA4 | Browser. The patient form did not save (`entry_point`; `reason`: missing_fields, server). Requested 2026-12-09. | live |
| `anam_session_form_failed` | Mixpanel + GA4 | Browser. The new-session form did not save (`entry_point`; `reason`: missing_fields, conflict, unavailable, recovery_required). Requested 2026-12-09. | live |
| `anam_session_listening_blocked` | Mixpanel + GA4 | Browser. A listening mode was chosen but the capture could not be set up (`mode`; `reason`: plan, browser, tab_audio_missing, permission, other). Requested 2026-12-09. | live |
| `anam_session_recording_interrupted` | Mixpanel + GA4 | Browser. A running capture ended without the normal finish (`reason`: cancelled, max_duration, source_lost, upload_failed, other). Requested 2026-12-09. | live |
| `anam_session_notes_saved` | Mixpanel + GA4 | Browser. Session notes saved by hand. Replaces the dropped legacy `session_notes_saved`. Requested 2026-12-09. | live |
| `anam_session_note_processed` | Mixpanel + GA4 | Browser. A note recorded or photographed was turned into text (`media`: audio, image; `outcome`: text, no_text, failed). Requested 2026-12-09. | live |
| `anam_clinical_record_copied` | Mixpanel + GA4 | Browser. The session record copied. Replaces the dropped legacy `session_report_copied`. Requested 2026-12-09. | live |
| `anam_subscription_plans_viewed` | Mixpanel + GA4 | Browser. The plans shown (`surface`: settings, blocked, inactive, change_plan; `offers_state`: ready, empty, failed). Empty or failed = the person cannot subscribe. Requested 2026-12-09. | live |
| `anam_subscription_interval_selected` | Mixpanel + GA4 | Browser. A billing period chosen (`surface`; `billing_interval`: monthly, biannual, annual). Requested 2026-12-09. | live |
| `anam_subscription_promotion_checked` | Mixpanel + GA4 | Browser. A coupon applied (`outcome`: applied, unavailable, offer_changed, failed). The code is never sent. Requested 2026-12-09. | live |
| `anam_subscription_checkout_clicked` | Mixpanel + GA4 | Browser. "Subscribe" pressed (`surface`: settings, blocked, inactive, past_due, change_plan, summary, paid_feature, other; `plan`: basic, pro, max; `billing_interval`). Requested 2026-12-09. | live |
| `anam_subscription_checkout_opened` | Mixpanel + GA4 | Browser. The payment form is on screen (`checkout_kind`: embedded) or the person was sent to Stripe (stripe_page). Requested 2026-12-09. | live |
| `anam_subscription_checkout_completed` | Mixpanel + GA4 | Browser. The payment form was finished (`checkout_kind`: embedded) or the plan changed with no form (in_place). A boleto is finished before it is paid: the payment fact stays `anam_billing_invoice_paid`. Requested 2026-12-09. | live |
| `anam_subscription_checkout_abandoned` | Mixpanel + GA4 | Browser. Left the embedded payment form for another page of the app without finishing. A closed tab sends nothing: measure the drop from opened to completed. Requested 2026-12-09. | live |
| `anam_subscription_checkout_failed` | Mixpanel + GA4 | Browser. The payment could not start (`failure_point`: request, form; `reason`: offer_changed, already_current, needs_attention, promotion_unavailable, promotion_changed, unavailable). Requested 2026-12-09. | live |
| `anam_subscription_support_clicked` | Mixpanel + GA4 | Browser. Asked for help with the subscription (`surface`: settings, checkout, past_due, inactive, renewal_banner, cancel). Requested 2026-12-09. | live |
| `anam_subscription_manage_clicked` | Mixpanel + GA4 | Browser. Sent to Stripe to manage the subscription (`action`: payment_method_update, subscription_cancel, portal_home, boleto_open_invoice). Requested 2026-12-09. | live |
| `anam_subscription_block_viewed` | Mixpanel + GA4 | Browser. The app was blocked or interrupted by the subscription (`block_kind`: canceled, past_due, inactive). Requested 2026-12-09. | live |
| `anam_subscription_block_action_clicked` | Mixpanel + GA4 | Browser. What the person did there (`action`: subscribe, plan_confirmed, view_alternatives, select_read_only, confirm_read_only, already_paid, leave). Requested 2026-12-09. | live |
| `anam_subscription_reconcile_completed` | Mixpanel + GA4 | Browser. The check for a payment already made ended (`trigger`: auto, manual; `outcome`: updated, no_change, not_found, failed). Requested 2026-12-09. | live |
| `anam_subscription_gate_clicked` | Mixpanel + GA4 | Browser. Tried something the plan does not include (`gate`: action, dialog; `capability`: the product capability id, or reminders). Requested 2026-12-09. | live |
| `anam_app_error_viewed` | Mixpanel + GA4 | Browser. The "something went wrong" screen replaced the app (`page`: as in `anam_page_viewed`). Requested 2026-12-09. | live |

## 5. Backlog / not live

HOLD wave-1 (ainda emitidos com nome inventário antigo), pageviews, stubs de catálogo / matriz pendente.

### Assistants / multi-account (HOLD)

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `account_assistant_access_suspended` | `account_assistant_access_suspended` |  | in review |
| `account_assistant_invite_accepted` | `account_assistant_invite_accepted` |  | in review |
| `account_assistant_invite_cancelled` | `account_assistant_invite_cancelled` |  | in review |
| `account_assistant_invite_sent` | `account_assistant_invite_sent` |  | in review |
| `account_assistant_login` | `account_assistant_login` |  | in review |
| `account_switched` | `account_switched` |  | in review |

### Account deletion (HOLD)

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `account_deleted_block_reactivate_failed` | `account_deleted_block_reactivate_failed` |  | in review |
| `account_deleted_block_reactivate_success` | `account_deleted_block_reactivate_success` |  | in review |
| `account_deletion_abandoned` | `account_deletion_abandoned` |  | in review |
| `account_deletion_confirmed` | `account_deletion_confirmed` |  | in review |
| `account_deletion_export_requested` | `account_deletion_export_requested` |  | in review |
| `account_deletion_failed` | `account_deletion_failed` |  | in review |
| `account_deletion_requested` | `account_deletion_requested` |  | in review |
| `account_deletion_reverted` | `account_deletion_reverted` |  | in review |

### Prefs + password reset errors (HOLD)

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `configuration_preferences_updated_error` | `configuration_preferences_updated_error` |  | in review |
| `configuration_preferences_updated_success` | `configuration_preferences_updated_success` |  | in review |
| `password_reset_email_sent_error` | `password_reset_email_sent_error` |  | in review |
| `password_reset_error` | `password_reset_error` |  | in review |

### Inbox / calendar realtime reliability (ops_only)

Catalogued for Sentry/ops — **not** Mixpanel/GA product lexicon. Emit only on terminal or capacity failures (never successful grant renewals or bookings GETs).

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `anam_inbox_connection_unavailable` | `anam_inbox_connection_unavailable` | Catalog 0.6.2; destinations `ops_only` | ops |
| `anam_inbox_stream_rate_limited` | `anam_inbox_stream_rate_limited` | Catalog 0.6.2; destinations `ops_only` | ops |
| `anam_calendar_stream_grant_failed` | `anam_calendar_stream_grant_failed` | Catalog 0.6.2; destinations `ops_only` | ops |
| `anam_calendar_bookings_refresh_failed` | `anam_calendar_bookings_refresh_failed` | Catalog 0.6.2; destinations `ops_only` | ops |

### Public calendar portal (in review)

Catalog 0.7.0 reconciliation with the monorepo `@anam/telemetry` catalog. Status stays `in review` until the owner releases it for Mixpanel/GA.

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `portal_error_boundary` | `portal_error_boundary` | Catalog 0.7.0; destinations `both`; anonymous FE error boundary | in review |

### Pageviews + stubs catálogo / matriz

| Event (Current) | Edit | Comment | Status |
| --- | --- | --- | --- |
| `page_viewed` | `page_viewed` |  | in review |
| `anam_page_viewed` | `anam_page_viewed` |  | in review |
| `signup_started` | `signup_started` |  | in review |
| `onboarding_step_completed` | `onboarding_step_completed` |  | in review |
| `onboarding_completed` | `onboarding_completed` |  | in review |
| `stripe_subscription_created` | `stripe_subscription_created` |  | in review |
| `stripe_subscription_updated` | `stripe_subscription_updated` |  | in review |
| `stripe_subscription_deleted` | `stripe_subscription_deleted` |  | in review |
| `first_subscription_paid` | `first_subscription_paid` |  | in review |
| `refund` | `refund` |  | in review |
| `subscription_cancelled` | `subscription_cancelled` |  | in review |
| `subscription_reactivated` | `subscription_reactivated` |  | in review |
| `subscription_plan_changed` | `subscription_plan_changed` |  | in review |
| `purchase` | `purchase` |  | in review |

## Signup attribution approval — 2026-11-03

Christian approved the existing signup/account/failure events with `signup_channel`, `session_currency`, bounded failure `stage`, and the `anam_signup_channel` / `anam_member_session_currency` identity attributes. Destinations remain those of the existing events. The website step events were subsequently approved in catalog 0.6.1. Catalog 0.5.0 reconciles the monorepo's reviewed 0.4.4 base before this additive extension.

## Signup intention contract — 0.6.1

Existing signup events only: `intended_plan_key=anam-complete` and numeric `intended_billing_cycle=1|6|12` travel together. Generic entry omits both. No new event is approved. `intended_billing_period` is retired from emitted props; the API accepts it only as an input migration alias. Member ownership and signed Intercom mapping are specified in [signup.md](signup.md). Contract approval does not claim live provider ingestion.
