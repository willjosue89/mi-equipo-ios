# Mi Equipo

Software Requirements Specification

William Salvador  /  12 December 2026  /  Draft 0.1

## Purpose

One soccer coach in Mexico needs to collect fees for several teams, identify unpaid balances and explain where the money went. Mi Equipo should let the coach record a group of payments on an iPhone without retyping every amount.

## What this document establishes

R01–R51 capture the decisions made during requirements gathering. Later decisions supersede earlier ones. Part of R51 depends on external providers. R52, the destination of team deposits, remains open.

## How to read the draft

Pages 2–5 describe intended behavior. Page 6 gives acceptance scenarios with expected results. Page 7 identifies decisions and dependencies.

## Current status

An earlier web prototype explored the interface. This document describes the proposed iPhone product. The scenarios have not been run against a finished app. No live payment integration, production security review or recovery test is claimed.

## First review question

If the coach runs two teams, should both teams’ electronic payments land in the same bank account? Keep each team’s ledger separate regardless of the answer.

# Teams and players

Scope, roster and season lifecycle

**R01** — One coach administers the app. Players and guardians do not need accounts to receive messages.

**R02** — The coach can manage multiple teams with separate rosters, charges, payments, expenses and reports.

**R03** — Record team name, category, season, team color and an optional crest.

**R04** — Require only the player’s full name. Allow photo, date of birth, nationality, jersey number, primary and secondary positions, dominant foot, registration date and active status. Calculate age from birth date when supplied.

**R05** — Add one player at a time to the selected team. Allow optional details to be filled in later.

**R21** — Allow an optional WhatsApp number, guardian name, guardian phone and email. Disable direct WhatsApp actions when no usable number is available.

**R15** — Deactivation stops new charges and preserves history. Allow reactivation without duplicating the player.

**R16** — On deactivation, let the coach retain or forgive outstanding debt. Record the decision and amount in the player history.

**R27** — Exclude attendance tracking. The app focuses on finances.

**R30** — Archive completed seasons with their history. Let the coach carry selected players and balances into a new season. A carried debt must not count as a second charge.

## Example

Two players may share a name. The coach should be able to distinguish their records without making phone numbers or photos mandatory. The display method remains a design choice.

# Charges and collections

Rules for each team’s ledger

**R06** — Configure payment frequency independently for each team.

**R07** — Apply a standard team fee with individual overrides for players.

**R08** — Accept partial payments. Subtract only the amount applied and carry the unpaid remainder into the next period.

**R09** — Reject entries above the total currently owed, including past debt. Do not credit future periods. See page 7 for unexpected external transfers.

**R10** — Record Efectivo or Transferencia bancaria. R51 expands the available methods.

**R11** — Record the player, amount, date, method and optional notes for each payment.

**R12** — Preserve the original transaction, date of correction and changes made. Recalculate affected balances.

**R13** — Show Pagado in green, Pago parcial in yellow, Vencido in red and Pendiente in gray. Include the text label alongside the color.

**R14** — Configure a grace period per team. Mark unpaid amounts overdue once the grace period ends. Resolve overlapping player statuses on page 7.

**R28** — Create a one-time charge with amount, description and due date for the team or selected players.

**R29** — Apply payment to the oldest outstanding charge first. Let the coach override the allocation without changing the total paid.

**R44** — Prefill the outstanding amount beside each player. Allow a smaller amount and selection of several players. Confirm before posting.

**R45** — Apply one default payment method to a batch with individual overrides.

**R46** — For suspected duplicates, show the previous amount, date and time. Allow cancellation or confirmation within the balance limit.

# Receipts and expenses

Communication, reporting and financial history

**R19** — Export PDF and Excel financial reports for a custom date range.

**R20** — Prepare a personalized WhatsApp reminder with player, team and amount owed. The coach chooses whether to send it.

**R22** — Offer a WhatsApp text receipt with team, receipt number, player, date, purpose, amount, method and balance remaining.

**R23** — Number receipts separately per team and year. For example, HAL-2026-0001. Restart the sequence annually and keep historical identifiers unique.

**R24** — Record each expense with team, category, date, amount and description. Recalculate available team funds.

**R25** — Offer Arbitraje, Renta de cancha, Uniformes, Material deportivo, Transporte, Inscripciones a torneos, Hidratación and Otros. Allow new categories.

**R26** — Allow an optional receipt photo from the camera or gallery.

**R48** — Keep a chronological financial log of payments, expenses, corrections, fee changes, debt forgiveness, extra charges and refunds.

**R49** — Link full or partial refunds to the original payment. Require a reason and update funds and history. Prevent cumulative refunds exceeding the original payment.

**R50** — Offer a WhatsApp text refund receipt with date, amount, reason and original receipt reference.

**R51** — Support cash, manually verified direct transfers, automated transfers, in-person contactless cards and remote payment links. Update balances after verified electronic confirmation. Show the total and any permitted player-paid fee before payment.

## Accounting example • proposed for review

A team with zero opening funds collects $500 MXN in cash and spends $120 on equipment. Available funds are $380. A separate unpaid $200 charge increases the amount owed, not cash available.

# Experience and safeguards

iPhone navigation, account access and recovery

**R17** — Show expected fees, collections, outstanding and overdue amounts, collection percentage, active player count and the player list with payment status.

**R18** — On Inicio, show team cards with crest, name, category, team color and financial summary.

**R31** — Use email and password for initial login, email recovery and Face ID or PIN for subsequent access.

**R32** — Allow offline viewing, payment entry and expense entry. Sync automatically after reconnection. An offline entry alone cannot verify a bank or card transaction.

**R33** — Back up daily and allow manual download and restoration of a complete backup.

**R34** — Send daily encrypted backups to Google Drive. Save optional encrypted downloads through iPhone Files. Require AES-256 for every backup. Never export an unencrypted backup.

**R35** — Support restoration with either a separate backup password or a unique recovery key. Store neither in plaintext.

**R36** — Lock after a configurable period of inactivity, defaulting to five minutes. Require Face ID or PIN to unlock.

**R37** — Give separate notification controls for upcoming deadlines, overdue payments, backup failures and synchronization problems.

**R38** — Offer light, dark and system appearance modes.

**R39** — Use Mexican Spanish, MXN and DD/MM/YYYY throughout the app.

**R40** — Use the name Mi Equipo.

**R41** — Retain the prototype’s forest green, white, lime accents and rounded controls.

**R42** — Use a minimalist green shield with lime accents for the icon.

**R43** — Provide bottom tabs for Inicio, Equipos, Finanzas, Reportes and Ajustes.

**R47** — Search by name, filter by payment status and sort by name or outstanding amount.

# Acceptance scenarios

Proposed tests • all pending execution • amounts in MXN

## T01   Partial payment and carryover   /   R07–09, R29

Charge $500. Record $300. The player owes $200. Add next month’s $500 fee. The balance becomes $700. A $400 payment clears the old $200 and pays $200 of the new fee. Reject a subsequent $301 entry.

## T02   Group payment   /   R11, R44–46

Select two players owing $500 each. Set cash as the default and change the second player to transfer. Confirm once. Expect two separate records totaling $1,000 with the selected methods.

## T03   Repeated payment   /   R09, R46

Record $100 against $500. Attempt the same entry immediately. Check the warning’s date, time and amount. Cancel and confirm the balance stays at $400.

## T04   Correction and refund   /   R12, R48–50

Correct a $300 entry to $250. Verify both values remain visible. Refund $50 with a reason. Net collected is $200. Confirm the refund receipt references the original payment.

## T05   Team separation   /   R02, R16, R30

Create a player named Alex in two teams. Forgive a $100 balance for one Alex. Check the other record is unchanged. Archive the first season and verify its history is still readable.

## T06   Offline sync   /   R32, R51

Offline, record $500 cash and a $120 expense. Reconnect twice. Verify one entry of each type and $380 net funds. An unverified online payment must remain unconfirmed.

## T07   Recovery   /   R33–36

Back up a fictional team with a receipt photo. Restore separately with each recovery method. Compare counts, balances and photo. Reject an incorrect key. Verify the default five-minute lock.

# Decisions before development

These items need approval or technical validation

## R52   Where should deposits go?

A. One account for every team. B. A different account per team. C. A default account with optional overrides. No option has been chosen. Verify payout capabilities before promising multiple destinations.

## Payment providers   /   R51

Stripe is a candidate for automated transfers. Verify eligibility, fees, payout timing, payment matching and native Tap to Pay support in Mexico. A direct transfer to the coach’s BBVA account requires manual confirmation unless a verified integration is available.

## Fees and unexpected transfers   /   R09, R51

The coach prefers players to cover permitted processing fees. Confirm current rules and provider terms before enabling this. Decide who covers restricted fees and how to handle unmatched or excess deposits. Keep fees separate from a player’s outstanding principal.

## Balances and reporting   /   R13–14, R17, R49

Decide whether overdue takes priority over partial payment, how grace days are counted, when a refund reopens debt, and how to calculate collection percentage after corrections or debt forgiveness.

## Offline conflicts   /   R23, R32, R46

Define how to avoid duplicate receipt numbers and repeated payment confirmations, and what happens when two devices edit the same balance offline.

## Privacy and recovery   /   R04, R21, R34–35

Review guardian consent, contact selection, retention and deletion for minors’ records. Specify how keys are protected, how daily backup failures are retried and how long backups are retained. Reports are separate from full backups and need their own sharing policy.

