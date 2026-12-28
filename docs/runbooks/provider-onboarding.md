# Provider onboarding and first work

- **Owner:** Provider operations with the identity, fleet and dispatch teams
- **Status:** Operational guidance for consumer build 323
- **Last exercised:** [Build 323 device check](../current-baseline.md#build-323-verification) covered driver and courier status on one Android phone. A full onboarding exercise remains open.
- **Related architecture:** [Service Provider platform](../architecture/service-provider-platform.md), [notifications](../architecture/notification-delivery-lifecycle.md) and [documents](../architecture/documents-media-voice.md)

## From exploring to applying

A visitor can compare driving, courier work and renting out a vehicle.
Opening a checklist does not submit an application. Ask which service
they chose and whether they reached a saved step.

1. **Looking at requirements.** Choose the earning card for the intended
   service. Start setup or use the existing account link. Keep an existing
   provider in the same country and workspace.
2. **Left during registration.** Try **Finish setup**. Check the service
   and individual or organization choice in the editable summary.
   If the shortcut has expired, choose the service again. Look for a
   saved application before creating another.
3. **Signed in as a customer.** Exploring earnings leaves the current
   role in place. Check the provider workspace and its approval state
   before diagnosing missing work or fleet controls.
4. **Submitted evidence.** Use the saved document decision below. A
   completed checklist alone cannot authorize dispatch or publication.

[Driver checklist](https://kilodrive.com/jm/manuals/transportation-provider#plan-driver-307) ·
[Courier checklist](https://kilodrive.com/jm/manuals/transportation-provider#plan-courier-307) ·
[Rental owner checklist](https://kilodrive.com/jm/manuals/transportation-provider#plan-owner-307)

If registration was interrupted, follow [account setup recovery](customer-and-provider-workflows.md#resume-account-setup)
or the [provider registration guide](https://kilodrive.com/jm/manuals/transportation-provider#resume-signup-323).
Check the role the applicant confirmed on the review screen. Once they
have an account, use **My Services** to resume the intended application.

## Files on record and service approval

A provider can see **Driver documents and photos · 8 of 8 on file** and
still need to finish the application. The count tells you which files
arrived. The service status tells you who needs to act.

| What appears in My Services | Next action |
| --- | --- |
| **Finish your driver application to request approval.** | Choose **Continue setup** when offered. Review the remaining checks, finish the application and submit once. Keep saved files in place. |
| **Waiting for review** | Check the submitted application and wait for a reviewer. Escalate a delayed decision through provider operations. |
| A correction is requested | Open the [current item](#driver-application-and-corrections). Check whether a newer replacement is already pending before asking for another photo. |
| Courier **Ready to work** and driver setup incomplete | Open the courier workspace for deliveries. Finish passenger approval separately before accepting passenger trips. |
| Status could not be checked | Refresh in the same country and workspace. Treat readiness as unknown until the service responds. |

Check duty status, vehicle assignment and dispatch separately after
approval. A completed-step count can help someone find their place.
Use the [service decision](https://kilodrive.com/jm/manuals/transportation-provider#service-approval-323)
to decide whether the person can work.

## Start with the last saved action

Ask what the provider last completed and which label is visible now.
Use the selected country, service and authorized workspace. Read the current
application and decision before changing anything. Record the platform, build,
approximate time and safe support reference. Keep identity documents,
verification codes, receipts and payment information out of support chat.

| Symptom | First check | Next useful action |
| --- | --- | --- |
| Email verified elsewhere | Latest contact status for this account | Use **Check status**. Correct a wrong address through the account flow. If a new code is needed, respect the resend timer and use the latest message. |
| Checklist ticked but file missing | Was this **Get ready while you wait** or the actual application? | Explain the local checklist. After verification, open the service and save the file there. |
| First upload appears lost | Last saved side of the licence and original operation status | If the front is saved, continue with the back. An unconfirmed upload needs recovery before another attempt. |
| Vehicle details returned without the photos | Was this a [device draft](#resume-a-vehicle-draft) or a confirmed save? | Check for a submitted vehicle first. Choose the files again for a local draft. |
| **All files saved** | Has the provider submitted the application? | Submit once. Check for **Sent for review**. Do not ask for another upload while the item is pending. |
| **Replace file** | Service, vehicle, current revision, item and rejection reason | Replace that file, resubmit and refresh. If already accepted, close the old notice and follow the current decision. |
| Courier seems stuck on setup | First outstanding mandatory courier check | Resolve consent, the selected vehicle or the named evidence. Send pending checks to the reviewer. |
| Rental review pending | Fleet permission, organization and active pickup branch | Prepare a private listing. Resolve the branch first where required. |
| Approved but no work | Service permission, duty status and vehicle assignment | While parked, check location, connectivity and alert readiness. Verify actual demand separately. |

## Driver application and corrections

[Fast driver setup](https://kilodrive.com/manuals/transportation-provider#express-306) ·
[Replace one document](https://kilodrive.com/manuals/transportation-provider#correction-306)

Use [the Fast Track checklist](../architecture/release-1.0.0-307.md#start-a-driver-application-with-one-photo)
to locate the next item. A reviewer should compare only the authorized
application and evidence for this driver. Record the decision against the
current item. Give one concrete instruction for a replacement, such as
“Retake the rear photo with the full plate visible.” Keep accepted items in
place. A new submission needs a fresh decision.

If a decision changes while the correction screen is open, refresh and
follow the latest decision. An accepted item can stay as it is. If the
replacement is still pending, the reviewer owns the next step.

For example, if insurance is rejected on one of two vehicles, open that
vehicle from the notice. Compare its current insurance decision with the
notice. A later upload may already be in review. If the notice opens the
other vehicle, stop before displaying or replacing evidence and escalate
the routing error.

Where staff help create a profile or vehicle, check for an existing record
and an unfinished save first. Use only verified details and the authorized
review tools. Leave personal agreements and confirmations to the applicant.
Recheck vehicle, insurance, assignment and service readiness independently.

## Resume a vehicle draft

1. When leaving a new vehicle form, choose **Save for later** if offered.
   This keeps vehicle details on this device for up to 23 hours or until
   sign-out, whichever comes first. It submits nothing.
2. Return with the same account and check the restored details, including
   the plate. Choose the required photos and documents again. Check the
   insurer and expiry. If adding optional policy details, copy the number
   and start date together from the policy.
3. If the app could not confirm a previous submission, check that original
   save before sending anything else. Reopen a confirmed vehicle and check
   its photos, insurance and document decisions there.
4. For a private rental vehicle, open the **Listing checklist** to submit
   evidence and review the prices and terms for this vehicle. Check any
   terms copied from another listing before confirming.

[Vehicle draft and evidence guide](https://kilodrive.com/jm/manuals/transportation-provider#vehicle-draft-323)

## Courier setup without duplicate work

[Courier setup and duties](https://kilodrive.com/manuals/transportation-provider#provider-courier) ·
[Job and handoff recovery](customer-and-provider-workflows.md#courier-jobs-and-handoffs)

Open courier readiness even if the account also drives passengers. After
saving a requested driving licence, return to courier setup and check the
next required item. If the licence is on file, check its decision before
repeating that step. Outstanding courier consent or agreement
takes priority. Rejected or expired evidence comes before missing items.
If the selected vehicle changes, recheck capacity and the applicable
documents. A pending decision requires a reviewer. A suspended service
requires the authorized review path.

If an existing delivery is in custody, keep its handoff and return path
available to the responsible team. Use the [chain of custody runbook](courier-chain-of-custody.md)
for an interrupted or disputed handoff. Keep new-work eligibility separate.

## Rental vehicle saved but missing from search

[Listing checklist](https://kilodrive.com/manuals/transportation-provider#listing-306) ·
[Team and renter checks](customer-and-provider-workflows.md#team-access-and-rentals)

1. Verify that the owner or team member can manage the intended fleet. With
   multiple organizations, select the correct one explicitly. A branch
   manager may need to complete the primary pickup location.
2. Open the saved vehicle. Check the **Listing checklist** for a profile
   image, current documents, insurance, pricing, terms and availability.
   Preview the rental terms. If the app was in the background while the
   owner chose a photo, return to the same listing. Let the upload finish
   and refresh the checklist before selecting another image.
3. Check provider and vehicle approval separately. Approval leaves the
   owner in control of publication. Confirm rental use and directory
   visibility, then refresh.
4. Use **Check renter view**. Check the public details and a fresh quote
   for the requested interval. If a different day works, inspect pickup
   and return hours, closures, maintenance and existing bookings. Keep
   quoted charges, refundable deposits and reservation deadlines distinct.

For maintenance or personal use, follow the [fleet calendar checks](rental-booking-recovery.md#a-vehicle-is-unavailable).
For a missing booking control, check the [staff member's access](customer-and-provider-workflows.md#team-access-and-rentals).

## Reminder missing or addressed to the wrong person

1. Confirm the account still needs action. Check the first service and
   the most recent actual setup change. Signing in alone does not restart
   the inactivity period. Drivers can receive one automatic reminder per
   inactive period after 48 hours where enabled. Courier and rental
   reminders follow their own policy.
2. Check for an existing submission, completed work, an inactive account,
   a pending deletion, a cooldown or a delivery preference. A case awaiting
   a reviewer needs a review decision. Avoid sending a missing-work prompt.
3. Match the country record to a single active global identity for the
   selected workspace. The two identifiers can differ. Stop on an ambiguous
   match or an account switch. Recheck access before opening any file.
4. Inspect the reminder record, queue result and allowed delivery channel.
   Provider acceptance alone cannot confirm that the alert reached the
   device. Use a designated test destination and follow the
   [notification checks](notification-canaries.md) before retrying.
5. Opening a reminder must return to the latest authorized task. If that
   task is complete, follow the new state. Never reopen an old correction
   merely because the notification is still visible.

## Contain and recover

Stop on a wrong recipient, an unexpected document, conflicting approvals,
a duplicate vehicle or an unintended public listing. Restrict the affected
notification or listing through the authorized controls. Preserve the
original operation and decision history, alert the service owner and follow
[security incident handling](security-incident.md) for possible exposure.

If a change introduced the failure, the release owner should pause the
affected rollout and restore the previous compatible configuration or
artifact. Keep in-flight applications and approved records intact. Restore
delivery only after checking fresh status and recipient binding. Replaying a
notification must never repeat a review decision or payment.

## Verify and follow up

Use isolated records for approvals, offers, bookings and money. Reopen the
application after each action. Confirm that submitted records survive
sign-out and that signing out clears an unsent vehicle draft.
Check a second account cannot see the first person's files. Include distinct
global and country identifiers, two vehicles, a late correction notice and
a provider with multiple services in regression checks.

Measure progress in comparable cohorts by country, service and app version.
Count people once per service and exclude test accounts. Keep incomplete
cases in the denominator and separate time waiting for the applicant from
time waiting for staff.

| Question | Measure |
| --- | --- |
| Can people start? | Verified providers with a first saved upload, divided by verified starters in the same observation window |
| Where do they pause? | Count and age by last saved step, corrections requested, replacements submitted and decisions still pending |
| Can approved providers work? | Approved providers with a first eligible online session, then a first completed job, shown separately |
| Can renters book? | Private saves, approved vehicles, visible listings, successful dated quotes and confirmed bookings counted separately |

Review the largest drop with the service owner. Check whether a missing
instruction, failed save or review delay explains it before changing any
requirement. Report the result and the remaining untested cases.
