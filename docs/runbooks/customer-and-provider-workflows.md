# Customer and provider workflows

- **Owner:** Customer support with dispatch, safety, payments and provider operations
- **Status:** Guidance for consumer build 307. Available actions depend on country, service and permissions.
- **Last exercised:** [Build 307 verification](../current-baseline.md#build-307-verification) records the limited device checks. A complete exercise of these scenarios remains open.
- **Related architecture:** [Marketplace lifecycles](../architecture/marketplace-product-lifecycles.md), [financial systems](../architecture/financial-systems.md) and [safety](../architecture/rider-driver-safety.md)

## Before sign-in

| What the customer sees | Next action | What support should verify |
| --- | --- | --- |
| Trip alerts on the welcome screen | Continue to **Explore services** or sign in directly | Keep a previous opt-out intact. Ask about alerts only if delivery is the issue. |
| No route on first open | Type both places and request a preview | Verify the selected country and route response. Denying GPS still allows manual entry. |
| An account choice after preview | Sign in or register to continue. Use Back to edit the plan. | A preview creates no request. Look for a request reference before investigating dispatch. |
| A blank rental search | Set pickup and return, dates, times and age at pickup. Start the search. | Check branch hours and eligibility before concluding the fleet is empty. |
| A different price after sign-in | Read the refreshed quote. Accept the change or go back to comparison. | Confirm vehicle, dates and account. Never accept a new total on the customer's behalf. |
| Private details gone after a restart | Reopen the service and re-enter the trip | A short-lived setup hint can survive. Addresses, renter age and the selected vehicle stay out of preferences. |

## Find the last confirmed step

Start with the person's account, country and selected workspace. Ask what
they last confirmed and what the original record shows now. A screen can
close while the service is still processing a request. Reopen the original
request before creating another one.

| What someone sees | Where to start |
| --- | --- |
| “I have no offers” | [Rider search and driver readiness](#ride-requests-and-matching) |
| “The pickup changed” or “I shared the wrong link” | [Meeting point and safety](#pickup-and-trip-safety) |
| “The parcel changed hands” | [Delivery proof and expenses](#courier-jobs-and-handoffs) |
| “My teammate can’t see the car” | [Invitation, permissions and fleet](#team-access-and-rentals) |
| “I paid” or “My points are missing” | [Balances, fares and rewards](#payments-and-rewards) |
| “The plan or payout looks wrong” | [Store and payout status](#membership-and-payouts) |
| “I saved an event but got no reminder” | [Saved items and notification choices](#community-and-alerts) |
| “I don’t know whether it went through” | [Recovery and verification](#support-and-account-recovery) |

For first-time setup, use [provider onboarding](provider-onboarding.md).
For a current safety concern, prioritize the person's immediate safety and
local emergency help. Routine account checks can wait.

## Ride requests and matching

**Rider.** Check the pickup entrance, destination, stops, traveller and
payer before sending. If a place search fails, verify the map pin and
address manually where available. A fare estimate or map marker cannot
guarantee a driver.

1. If the connection drops, reopen the same request and check its status.
   A driver may already have accepted. If assigned, open the active trip.
2. While searching, check each offer's fare and pickup estimate. Use an
   extension only when the current search offers it and the rider wants
   to keep waiting. Avoid sending a second request in parallel.
3. When the search has ended without a match, review pickup and time
   before trying again. Use general help if there is no trip record.
4. To repeat an eligible trip, open its history or receipt and choose
   the same journey or a return. Check stop order, time, traveller, payer
   and the new fare. The earlier agreement ended with the original trip.

**Driver.** While parked, confirm the correct service and vehicle, online
status, location permission and connection. Open the bidding hall and
check alert readiness separately. If offers are visible there but alerts
are missing, follow [notification checks](#community-and-alerts). If no
eligible work appears, check [dispatch](dispatching.md) before requesting
more documents. A quiet shift alone does not establish a service fault.

[Set the pickup](https://kilodrive.com/manuals/rider#ride-306) ·
[Compare offers](https://kilodrive.com/manuals/rider#ride-offers) ·
[Driver offer checks](https://kilodrive.com/manuals/transportation-provider#offers)

## Pickup and trip safety

- **Different pickup.** A proposed change needs the driver's acceptance.
  Until then, the original pickup and fare stand. If arrival or trip start
  intervenes, check the live trip before agreeing on another safe meeting
  point. A new route estimate alone cannot start a trip.
- **Vehicle or driver mismatch.** Stay somewhere safe, compare the assigned
  driver and vehicle with the trip, and avoid boarding if they do not
  match. Use the safety tools on the trip. A safety report is separate
  from contacting local emergency services.
- **Shared by mistake.** Open **Share trip progress** and stop sharing.
  Anyone with a live link can see trip information. Check the old link no
  longer reveals the trip before creating a new one for a trusted person.
  Never paste a live link into public support material.
- **After the trip.** Reopen the receipt for a charge concern or the
  original trip for an incident. Record the event time privately. Keep
  [location and sharing recovery](active-trip-location-and-privacy.md)
  separate from a [fare dispute](support-dispute-cases.md).

[Safety and live sharing](https://kilodrive.com/manuals/rider#safety-advanced) ·
[Driver pickup recovery](active-navigation.md)

## Courier jobs and handoffs

**Sender.** Check both pins and choose the right work, such as sending
a parcel, collecting an item or buying goods. After switching job type,
review the purchase limit, payment, handling and protection choices again.
If the waiting screen closes, use **Check offers** on the existing job.

**Courier.** Open the current stop and check the intended recipient. Follow
the proof requested there, such as a handoff code, photo, signature or
original document count. If the recipient, items or evidence disagree,
pause the handoff and use the order's help option.

**Support.** After an interruption, check the last accepted stop and who
holds the item before requesting proof again. Confirm shopping expenses
against the receipt and agreed limit separately. A delivery confirmation
alone cannot settle an expense dispute.

[Customer recovery](https://kilodrive.com/manuals/rider#courier-recovery-current) ·
[Courier handoff](https://kilodrive.com/manuals/transportation-provider#courier-handoff) ·
[Custody investigation](courier-chain-of-custody.md)

## Team access and rentals

1. The authorized manager opens **Manage team → Invite team member**.
   Choose the required permissions. Managing vehicles, managing images,
   inspecting vehicles and managing payouts are separate responsibilities.
2. The invitee signs in with their own verified email in the invited
   country. Check the organization and permissions before accepting.
   A rider can keep the same account. Never share the owner's login.
3. If the invitation is missing, check the address, country and pending
   invitations. If the last edit timed out, use **Check original change**
   before resending. Refresh the team and confirm access from the
   member's workspace. Keep unrelated finance and payout access restricted.
4. If a staff member can see a vehicle but a renter cannot, compare the
   [listing checklist](provider-onboarding.md#rental-vehicle-saved-but-missing-from-search)
   with pickup branch, local opening hours, dates, availability and renter
   eligibility. A private vehicle record can exist during business review.

**Renter.** Keep the same dates and location when comparing **List View**,
**Image View** and **Map View**. Clear vehicle filters first. Check pickup
and return times against the selected branch. Review deposit, mileage,
fuel, cancellation terms and payment deadline before reserving. Reopen
the original booking after a timeout. Check return evidence and deposit
status separately after handback.

[Team invitations](https://kilodrive.com/manuals/transportation-provider#rental-unified-rental-team) ·
[Compare rentals](https://kilodrive.com/manuals/rider#rental-search) ·
[Booking recovery](rental-booking-recovery.md)

## Payments and rewards

| Situation | What to do | What confirms the result |
| --- | --- | --- |
| Wallet top-up interrupted | Open the original payment and refresh **Wallet ledger**. Avoid paying again while pending. | One matching credit in the intended wallet and currency. Refresh the fare before confirming the ride. |
| Splitting a fare | Where offered, invite saved wallet recipients and check accepted shares. The requester remains responsible for declined, expired or unpaid shares. | Compare each settled share and the remaining amount with the final receipt. An invitation alone settles nothing. |
| Referral missing | Under **Rewards & Referrals**, compare **My referrals** and **Points activity** with the local program rules. Check qualification before promising credit. | The activity records the award and the balance distinguishes pending from available points. |
| Converting points | Refresh the balance. Review the minimum, increment, rate, expiry and restrictions on the credit. A quote reserves no points. After an interruption, use **Check original outcome**. | Match one confirmed conversion to the points change and wallet credit. Check permitted uses before spending or withdrawing. |
| Reward request pending | Open **Your reward requests**. Accepted requests can reserve points. Where offered, phone credit needs review and fulfillment. | Check the request outcome and reserved balance. A cancellation must be confirmed before counting released points. |

**Referral or trip points.** Review an optional referral code at signup,
especially after changing countries. A shared invitation can precede
qualification. Points shown beside a fare are an estimate. Check the
final eligible fare and **Points activity** for the recorded award.
Where offered, **Ask about this decision** opens a draft. Read and send
it to request help. Keep the other person's details out of the case.

For a disputed charge, keep the receipt and open help from that record.
Follow [payment recovery](payment-operation-recovery.md) for an uncertain
payment and [wallet reconciliation](wallet-reconciliation.md) when a
completed payment and the ledger disagree. Do not promise a refund or
manually credit a balance based on a screenshot.

[Add money](https://kilodrive.com/manuals/rider#wallet-topup) ·
[Split a fare](https://kilodrive.com/manuals/rider#repeat-and-split) ·
[Rewards and referrals](https://kilodrive.com/manuals/rider#rewards-referrals)

## Membership and payouts

**Plan change.** Open **Money → Billing & Financial → Membership Plan**.
Check the beneficiary, platform, plan, period and localized price. If a
purchase was already confirmed, check its status before buying again.
Use **Manage → Restore purchases** with the original store account and
the intended KiloDrive account. An ownership warning on a shared phone
requires an account check. Never move a purchase to another person.

Compare the current entitlement, next renewal plan and effective date.
A scheduled downgrade can leave the higher tier active. Turning off
renewal can leave access until expiry. If store and app still disagree,
use [store reconciliation](store-entitlement-reconciliation.md).

**Cash out.** Confirm the correct business, available balance, destination,
fees and net amount. If a request stalls, reopen that payout and check
its status before retrying. Match the ledger entry to the payout result.
Escalate an unexplained difference to payments operations.

[Change or restore a plan](https://kilodrive.com/manuals/transportation-provider#store-306) ·
[Cash out](https://kilodrive.com/manuals/transportation-provider#provider-cashout-guide)

## Community and alerts

Use **Local Events** to select a date or map marker and open the event.
A bookmark keeps the event in **Bookmarks**. A reminder is a separate
choice. Check **My event reminders** and the enabled channel. A saved
**Community Notice Board** item stays with notices. Marking it unread
does not request another delivery.

For a missing alert, check the active account, country, event time and
audience eligibility. Review notification preferences in **Personalization**,
including immediate alerts or a daily digest where available. Check the
device's notification permission. Keep opt-outs intact. For an authorized
test, verify actual arrival and that the link opens the intended item.
Provider acceptance alone cannot establish delivery.

[Events and notices](https://kilodrive.com/manuals/rider#community-306) ·
[Notification checks](notification-canaries.md)

## Support and account recovery

- **Lost session.** Verify the signed-in person and workspace after
  reconnecting. If someone else's record is visible, stop, preserve
  minimal evidence privately and follow [security incident handling](security-incident.md).
- **Unknown result.** Use the [support code directory](https://kilodrive.com/help/codes),
  then check the original request, decision or payment. Use the existing
  case for follow-up. Include the time zone, build, service, last action
  and private reference. Exclude passwords, verification codes, identity
  photos, payment credentials and live sharing links.
- **Account closure.** **Account → Delete account** shows the consequences
  and confirmation steps. Check request status after submission. Manage
  store renewal separately. Use [deletion recovery](privacy-deletion.md)
  if the request cannot be confirmed.

**Verify and close.** Reopen the result as the intended participant. Check
that there is one expected trip, booking, credit or membership change
and that unrelated people cannot see it. Record any unverified step.
If a release causes duplicate charges, incorrect custody or unintended
access, pause the affected rollout, preserve the original records and
escalate to the service owner. Follow the approved rollback procedure.
Never reverse a completed payment or reassign a trip as a diagnostic step.

[Read an uncertain outcome](https://kilodrive.com/manuals/rider#outcome-recovery) ·
[Choose a support channel](https://kilodrive.com/manuals/rider#support-options) ·
[Export or delete an account](https://kilodrive.com/manuals/rider#account-close)
