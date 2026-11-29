# The business panel (CRM for the client)

When a site comes with a panel for running the business (orders, bookings, customers, reminders), leave it the way an agency would: every person sees only their part, everything called "automatic" actually runs by itself, and the owner can see how the business is doing month by month. These rules come from a bike shop's panel after its owner used it for a week (Nov 2026). Adapt the names to the trade; the method stays.

## 1. Roles: who sees what

Three roles by default. Propose them to the owner and adjust only if they ask:

| Role | Sees | Doesn't see |
|---|---|---|
| Owner / admin | Everything: money, cash, expenses, inventory, prices, stats, settings, staff | — |
| Front desk | Orders, customers, agenda, reminders, payments and sales, gallery, newsletter; a home page without money | Expenses, cash, inventory, prices, stats, settings |
| Technician | The board and the orders they work on (checklist, photos, parts, quote) | Payments, customer list, the business's money |

Enforce it in the database, not only on screen (`client-site-security`):
- One definer helper per group (`es_admin`, `puede_mostrador`) and **restrictive** policies on top of the members policy: payments and sales for the front desk, expenses for the admin only, writes to prices and catalog for the admin only, deleting appointments for the admin only.
- Shared functions strip the money for non-admins (rename the old one to `*_base`, revoke it, and wrap it with a definer function that checks membership and removes the money keys). Cash flow and stats raise an error for non-admins.
- Definer functions that write money (a counter sale) check the role themselves: they skip row-level security.
- The panel filters the menu by role, and a route guard sends a page the role can't see back to that role's home (a technician's home is the board).
- Ajustes → Equipo shows one line per role, so the owner knows what they're giving.
- Test it as each role inside one transaction that ends in an exception, so everything rolls back (`set local role authenticated` plus the JWT claims for that user). A role is done when every check passes, written down with the count. The Supabase MCP refuses any SQL that contains DELETE, even inside a rollback: test delete rules by checking `pg_policies` instead.

## 2. Reminders: one list for the week

The front desk wants a single place that says what to remind people about this week. Build it as one list grouped by day, with tabs for this week (overdue at the top), next week, later, and already notified, plus type chips:
- Services due (the next maintenance proposed when an order is delivered).
- Parts due by date or by km (section 5).
- Upcoming appointments.

Each row says how the reminder goes out: "the email goes out by itself at 9:00", "already emailed on …", or "no email: send it on WhatsApp", plus a WhatsApp button with the message ready. Tapping it marks the reminder as sent, so the email doesn't repeat it.

**Everything called automatic must be automatic.** Before an update brochure or a billable says something "goes out by itself", check its trigger: a cron, or an event at the moment it happens. Check that the sending domain is verified, and that one real message reached a real inbox (`email-marketing.md` §4). Reminders that fail stay pending and are retried the next morning; they're never marked sent without being sent. Send each email in the customer's language.

**WhatsApp can't be automatic for free.** Sending by itself needs the WhatsApp Business Platform (Meta): business verification, approved templates, and a fee per message. Offer it as a paid add-on with a quote, never as part of the base. Until then, WhatsApp is the one-tap manual button.

## 3. Stats: how did we do in January

An admin-only page that answers "how did we do each month, and when are we slow", so the owner, and the builder doing their marketing, can time promotions and the newsletter:
- A database function, admin-only, in the business's time zone, that returns:
  - **by month:** appointments, how many were booked online, cancelled, no-shows, jobs received and delivered, average ticket, revenue;
  - **by weekday:** appointments and jobs;
  - **by hour:** appointments and jobs.
- Record when an appointment is cancelled (`cancelada_at`, set by a trigger), so cancellations count by date.
- Mark the slowest month, weekday and hour, with these rules:
  - only among the days and hours the business is open (from its schedule);
  - only completed months;
  - only once there's enough data. Below that, say "not enough data yet" instead of guessing.
- Show one measure at a time, picked from a selector (jobs, appointments, revenue). Two scales on one axis are never right (`dataviz`).
- Add a table of every month, and an export to CSV in UTF-8 with a BOM, so Excel shows accents correctly.
- Agenda: a summary for the week (booked, came in, cancelled, no-shows, online), the list behind each count, and a weekly export. Cancel keeps an appointment in the stats; delete is admin-only, for tests and spam.

## 4. Before handoff: start from zero

Owners test with fake orders and payments, and then want the numbers back at zero. Do it without losing the record:
- Void test payments (`cancelado_at`, the way the panel cancels a payment). Never delete money rows directly.
- List the test customers and orders for the owner, who can delete them from the panel (admin), or have the builder delete them after the owner confirms. Deleting is permanent, and the MCP won't do it.
- Write the reset date in `pipeline-state.md`.

## 5. Parts by km

When the panel tracks parts on a customer's item (a bike's chain, a car's oil):
- The target is the km at install plus the interval. Show it ("change at 3,200 km"), not just a date.
- To estimate when that comes, use the item's own readings (km per day between two readings). With only one reading, use what the customer says they ride per week (a field on the item). Then show "at this pace, around Jan 12".
- When the type is picked, the form suggests a reference interval, labeled as a reference the technician adjusts.
- One shared module computes the wear for the panel and for the Worker's daily email, so the two never disagree. The part-due email goes out once per part (`aviso_at`).
- **Strava and similar apps:** new Strava API apps start limited to one athlete. The developer can raise that to 10 from the settings, and beyond that only at Strava's discretion. The policy also limits showing an athlete's data to anyone but that athlete. So a shop can't show customers' Strava km in its panel. Offer it only as a later, customer-side opt-in, and after reading the current API policy.

## 6. The main button opens instantly

The page behind the site's main action (book, quote, order) must open at once from every button on the site:
- It doesn't import the full database client. Use a small `fetch` to the public functions; the full client belongs to the panel.
- Its code downloads in the background once the page has loaded (`requestIdleCallback` after `load`).
- Measure from tap to ready on a throttled phone (4G-like network, CPU 4× slower), median of 5, before and after. Put the numbers in the update brochure. On a bike shop's site it went from 0.97 s to 0.28 s (Nov 2026).

## Deliverables

Each of these goes in the update brochure and on the billable (`update-brochure.md`, `billable.md`). Roles are a security selling point: "each person sees only their part, and the database enforces it". Stats are a marketing one: "you'll know your slowest day before you plan a promotion".
