# Patient Appointment Portal — Shape Up Pitch

**Author** James MacWilliam  
**Date** August 2026  
**Appetite** Two weeks  
**Status** Draft

---

## Problem

Patients currently manage their appointments entirely through email. When a patient needs to cancel, they follow a UUID link embedded in a confirmation email — and that link grants both view access to appointment details and the ability to take action on it.

This creates two problems in a healthcare context.

**Information disclosure.** If the email is forwarded, shared, or accessed by anyone other than the patient, that person has unrestricted access to sensitive health appointment details and the ability to cancel on the patient's behalf. The link carries no identity — possession is the only credential.

**Non-repudiation.** Without authentication, there is no audit trail for cancellations. Cancellation is a consequential action: it affects the time and money of both the patient and the practitioner. Without a verified record of who cancelled, either party can plausibly deny responsibility. A dispute becomes unresolvable.

The current implementation also carries a correctness bug: both an `after_create` callback and an `after_save` status-change callback fire on appointment creation, generating a duplicate confirmation email for every new booking.

> **Existing bug** — `after_save :notify_status_change` fires on create as well as update, triggering a second confirmation email alongside the intended `after_create :send_confirmation_email`. This must be resolved as part of any work in this area.

---

## Appetite

Two weeks. Fixed.

---

## Solution

### 1. Magic link authentication

Patients enter their email and receive a one-time signed link valid for 24 hours. No passwords, no account recovery flows. This is appropriate for a context where patients visit infrequently and will not memorise credentials.

It establishes a verified identity — the patient proves ownership of the email address before any appointment data is shown or any action is taken.

### 2. Appointment list

On login, the patient sees their upcoming and recent appointments in a single view. This is a lightweight list to support the cancellation flow, not a full appointment history dashboard.

### 3. Cancellation with `cancelled_by`

The patient can cancel an upcoming appointment from the portal. Every cancellation records who initiated it — `patient` or `practitioner`. Because the action is taken from an authenticated session, `cancelled_by` is a trustworthy, auditable field, not a nominal one that can be contested.

Patient-initiated cancellations apply a fixed policy: full refund if more than 48 hours before the appointment; deposit forfeit if within that window. Refund amounts are calculated and flagged for manual disbursement — no Stripe automation in this cycle.

### 4. Audit trail

Model state changes on `Appointment` are tracked with `audited`. Session and page-level access is tracked with `ahoy`. Together, these give the practice a verifiable record: what changed, when, and who was authenticated at the time.

### 5. Backward-compatible UUID links

Existing UUID links in confirmation emails continue to resolve, but redirect to the magic link login prompt. Possession of a UUID link alone grants no access — the patient must authenticate before seeing or acting on appointment data.

### 6. Duplicate notification fix

The `after_save` status-change callback is guarded against firing on record creation. Confirmation on create and status-change notifications on subsequent saves are cleanly separated. Ships regardless of anything else.

---

## Rabbit Holes

**Magic link edge cases.** Scope strictly to a signed token with 24-hour expiry and single-use invalidation. No account recovery, no resend throttling beyond a basic rate limit.

**The `cancelled_by` actor list.** Two values: `patient` and `practitioner`. No `admin`, no `system` in this cycle.

**UUID link redirect scope.** The redirect is dumb: URL resolves, magic link flow begins, nothing more. No preview mode for unauthenticated visitors. No pre-populating the magic link form with the patient's email derived from the UUID.

**Notification deduplication fix.** The guard on `notify_status_change` must not silently suppress legitimate status-change emails — for example, a practitioner manually updating status from the admin interface. Verify the fix covers all update paths before shipping.

**Ahoy scope.** Track login events and cancellation actions. Don't instrument everything — scope to what gives the audit trail meaningful signal.

---

## No-gos

- **Automatic Stripe refund processing.** Calculated and flagged; disbursement is manual.
- **Practitioner-initiated cancellations.** Out of scope this cycle. Practitioners manage cancellations through the existing admin interface.
- **Rescheduling.** Deferred entirely.
- **Password-based authentication.** Magic link only.
- **SMS notifications.** Email only.
- **Calendar integration.** No iCal export, no Google or Outlook sync.
- **Full appointment history.** The portal is a lightweight list in support of cancellation, not an appointment management dashboard.
