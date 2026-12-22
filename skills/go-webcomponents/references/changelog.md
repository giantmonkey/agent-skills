# Changelog

What changed for integrators, newest first. Each entry lists New / Changed / Deprecated / Breaking → migration for one library version.

---

# v4.40.0

_Released 2026-12-22_

Buyers of annual passes now see what happened after they personalized them.

## New

- `<go-annual-ticket-personalization>` shows a `.go-annual-ticket-status` line for a pass that needs
  no more data: that all data is in (`ready_to_send`), or when the pass was sent (`sent_at`). Texts
  from `ticket.annual.personalization.list.allPersonalized.description` and
  `ticket.annual.personalization.list.sentAt.title`.
- Each `.go-annual-ticket` carries `data-status` (`not_ready_to_send`, `ready_to_send` or `sent_at`)
  for styling.
- `<go-annual-ticket-personalization-form>` fires `go-success` and shows the
  `ticket.annual.personalization.list.allPersonalized.description` text in a `<go-success-feedback>`
  inside its `<go-form>` after a successful submit.

## Changed (behavior)

- If you render your own status text next to `<go-annual-ticket-personalization>`, the buyer now
  sees it twice. Remove yours, or hide `.go-annual-ticket-status`.

## Fixed

- `<go-annual-ticket-personalization-form>` no longer looks idle after a successful submit when
  `urls.annualTicketPersonalizationFormSubmit` is not set: it stays on the page and shows the success
  message. The message needs a `<go-success-feedback>` inside the outer `<go-form>`: add one to your
  markup if it has none. Set the URL to send the buyer back to your list page.
- A second click on the form's submit button, while the data is being sent or after it was sent, no
  longer sends the holder data twice (which created duplicate holders or showed "already sent"
  right after a success). After a failed submit the form can still be sent again.
- `<go-annual-ticket-personalization>` shows a pass's new status after it was personalized, also when
  the shop goes from the form back to the list without a page load (hash routes). Before, it kept
  showing the "Personalize" link.

---

# v4.39.2

_Released 2026-12-18_

This release stops the empty states from saying "no tickets" while the tickets are still loading.

## Fixed

- `<go-ticket-segment-empty>` and `<go-tickets-empty>` showed your empty-state content while a segment's tickets were still loading, so every visitor saw it for a moment before the tickets appeared. They now stay hidden until the tickets have loaded, also when the tickets load again after the visitor picks another date or time, and show only when no tickets came back. A load that fails still shows the empty state. The `is-empty` class on `<go-ticket-segment>` is unchanged: it is set while the segment has no tickets to show, loading included.

---

# v4.39.1

_Released 2026-12-18_

This release lets the bundle load again in Chrome below 94 and Safari below 16.4.

## Fixed

- In Chrome below 94 and Safari below 16.4, the browser rejected the whole gomus-webcomponents bundle because of one piece of newer syntax, so no `<go-*>` component rendered at all. This includes Android in-app browsers that run on older Chrome versions. That syntax is gone and the build now stops if it comes back, so the bundle loads in these browsers again. Single features can still need a newer browser. The built-in `<go-form form-id="…">` forms are unchanged: `addressCreate`, `addressUpdate`, `profileUpdate`, `passwordUpdate` and `passwordResetRequest` work as before, and your own `go.config` form overrides still take precedence.

---

# v4.39.0

_Released 2026-12-17_

English shops now show dates and times in British format.

## Changed (behavior)

- With `locale="en"`, dates and times are shown in British English instead of US English: day
  before month (`18/09/2026`, was `9/18/2026`) and a 24-hour clock (`14:30`, was `2:30 PM`). This
  applies to the date fields in forms (the visitor types the day first), the ticket calendar (weeks
  now start on Monday), the timeslot pickers, and the dates and times in `<go-cart>` and
  `<go-order>`. The locale sent to go~mus stays `en`, so texts and ticket PDFs are unchanged.

---

# v4.38.0

_Released 2026-12-17_

You can now change the ticket titles the components show, for example a shorter title in the
ticket list and the full title in the cart. Without the new setting your pages work as before.

## New

- `go.config({ ticketTitle })`: a callback that changes the ticket title a component shows. It
  is called as `ticketTitle(title, { element })` and returns the title to show. `element` says
  where the title is shown: `'tickets'` (`<go-tickets>`), `'cart'` (`<go-cart>`) or `'order'`
  (`<go-order>`). It applies to ticket titles and to the price title of event tickets. Subtitles,
  bundle sub-tickets, coupons, tours, merchandise, donations and event titles stay as they are.
  If the callback throws or returns something that is not a string, the original title is shown
  and the error is logged to the console. The callback only changes what the components show:
  the order and the confirmation email keep the title from go~mus.

  ```js
  // "Admission Ticket Upper Belvedere" is listed as "Admission Ticket";
  // the cart and the order keep the full title
  go.config({
    ticketTitle: (title, { element }) => (element === 'tickets' ? title.replace(' Upper Belvedere', '') : title),
  })
  ```

---

# v4.37.2

_Released 2026-12-17_

Calendar fixes: picking a date in `<go-calendar>` now sends a single `go-date-select` event, and
a `selected-date` you change later is followed.

## Fixed

- Clicking a day in `<go-calendar>` (inside `<go-ticket-selection>`) used to fire
  `go-date-select` more than once. Your listener got the same date several times in a row. It
  now fires once per click, so handlers that track analytics or load data on date change no
  longer run again. It also no longer fires again later when state your listener
  reads changes, such as the headcount.
- Changing the `selected-date` attribute of `<go-ticket-selection>` after the visitor had picked
  a day used to snap back to the picked day. The calendar now follows the new date and fires
  `go-date-select` once. A `selected-timeslot` of the old day is cleared; one you set for the
  new day in the same step stays.

---

# v4.37.0

_Released 2026-12-02_

`<go-calendar>` now opens on the first month that has a bookable day, so a seasonal or sold-out offer no longer starts on an empty month.

## Changed (behavior)

- `<go-calendar>` always opened on the current month, also when that month had no bookable day. A seasonal offer or a
  sold-out period left the visitor paging forward through empty months. The only way around it was `selected-date` on
  `<go-ticket-selection>`, which also selects that day. Now, when the current month has no bookable day from today on, the
  calendar moves to the first month that has one, up to 12 months ahead. This is on by default for tickets, events and group
  tours (`filters="tour"`). Your markup stays as it is.

  - Only the shown month moves. No day is selected and no `go-date-select` fires.
  - With `selected-date` the calendar opens on that date's month, as before. A visitor who has already changed the month or
    picked a day is never moved. If no day is bookable within 12 months, the calendar stays on the current month.
  - A sold-out day does not count as bookable. Your `availability-override` function has the last word here too: a day it
    returns `'available'` for counts, a day it closes does not. For this it is now also called for days in months the
    calendar does not show.
  - The calendar shows the current month first and moves a moment later, once the availability has loaded.
  - A bookable day in the current month or the two after it costs no extra request. Beyond that the calendar asks further
    ahead, one request after the other, at most five, and stops at the first bookable day. After the move it loads the
    months around the new month, as it does when a visitor pages there.
  - For a group tour the month is chosen once, for the headcount and language the calendar first loads with. A later change
    of either does not move the month.

---

# v4.36.2

_Released 2026-12-02_

A time-slot ticket is now offered only at its own start times, also when it shares a quota with a ticket that has a shorter time window.

## Fixed

- With the `ticket:timeslot` filter, `<go-ticket-segment>` no longer lists a ticket at a time slot that lies between its own start times. Tickets with time windows of different lengths can share one quota, for example a 15-minute and a 30-minute ticket. The time slots then come every 15 minutes, and the 30-minute ticket was also listed at 10:15 and 10:45. The visitor could put it in the cart there, and the order was then refused. Now a ticket is listed only at its own start times: its first entry, then one time window after the other, up to its last entry. `<go-timeslots>` lists the same slots as before.

---

# v4.36.1

_Released 2026-11-24_

An event price whose event date has already started can no longer be added to the cart.

## Fixed

- `<go-add-to-cart-button>` no longer adds an event price, or a seat of a seating plan, once its event date has started (by the visitor's clock). The event dates on a page are loaded once, so a page that was left open kept showing such a date, and its price went into the cart although it could not be ordered anymore. Now nothing is added, the cart page is not opened, and an error shows under the button (`.go-add-to-cart-error`) until the visitor clicks the button again or picks another time slot. The error text is the new translation key `events.started`, with English and German defaults.

---

# v4.36.0

_Released 2026-11-23_

A day-ticket shop can now offer the events of the chosen day next to its day tickets, with the new `events:price:day` filter.

## New

- `events:price:day` filter for `<go-ticket-selection>` and `<go-ticket-segment>`. It lists the events on the day the visitor picks
  in `<go-calendar>` and sells them at their date prices, flat or scaled. The visitor picks no timeslot. Every event date that
  day that has not started yet and still has free seats is listed. Add it as a second segment next to `ticket:day`, and list
  `ticket:day` first in the selection's `filters` so that the calendar shows the days when day tickets are on sale:

  ```html
  <go-ticket-selection filters="ticket:day,events:price:day" museum-ids="2">
    <go-calendar></go-calendar>
    <go-tickets>
      <go-ticket-segment filters="ticket:day">
        <go-ticket-segment-body></go-ticket-segment-body>
      </go-ticket-segment>
      <go-ticket-segment filters="events:price:day">
        <go-ticket-segment-body></go-ticket-segment-body>
      </go-ticket-segment>
    </go-tickets>
    <go-add-to-cart-button></go-add-to-cart-button>
  </go-ticket-selection>
  ```

  The filter supports the same narrowing attributes as `events:price`: `museum-ids`, `event-ids`, `exhibition-ids` on the selection,
  and `museum-ids`, `query`, `language-ids`, `catch-word-ids`, `limit` on the segment. If you use it on its own, the calendar shows
  the days that have bookable events.

---

# v4.35.0

_Released 2026-11-19_

Visitors can now book a group tour on your page: `<go-ticket-selection>` takes a `tour-id`, and four new components let them choose the headcount, the language, a start time and the prices.

## New

- `<go-ticket-selection filters="tour" tour-id="…">` books one group tour. The visitor chooses the headcount and the language,
  picks a day and a start time, sees the prices and adds the booking to the cart:

  ```html
  <go-ticket-selection filters="tour" tour-id="188">
    <go-participants></go-participants>
    <go-select data="tour:language"></go-select>
    <go-select data="tour:age-group"></go-select>
    <go-select data="tour:grade"></go-select>
    <go-calendar></go-calendar>
    <go-tour-timeslots></go-tour-timeslots>
    <go-tour-prices></go-tour-prices>
    <go-add-to-cart-button></go-add-to-cart-button>
  </go-ticket-selection>
  ```

  - `<go-participants>` is a select for the headcount, from the tour's smallest group to its largest.
  - `<go-select>` is a select for one choice of the booking. Its `data` attribute names it: `tour:language`, `tour:age-group`
    or `tour:grade`. A tour that offers nothing for a choice shows no select; a single entry is picked already.
  - `<go-calendar>` opens the days the tour has a start time on, for the chosen headcount and language.
  - `<go-tour-timeslots>` lists the start times of the picked day.
  - `<go-tour-prices>` shows the group price or the prices per person, the surcharges and the subtotal. The visitor splits the
    group over several prices per person there and takes optional surcharges.
  - `<go-add-to-cart-button>` adds the booking as one cart line. A blank `<go-select>` stops the click: it shows its error and
    takes the focus. After a booking the start time, the split and the optional surcharges are cleared, so the same tour
    can be booked again. A booking the cart refuses keeps its start time and shows an error (`tour.booking.failed`).

- `go-tour-price-change` fires on `<go-tour-prices>` and bubbles, whenever the prices of the booking change. Its `detail` is
  `{ totalPriceCents, quantities, surcharges }`, all `undefined` when the booking has no price any more.
- `<go-ticket-selection>`'s `details` (`data.ticketSelection` in `<go-if>`) has `participants`, the chosen headcount, and
  `tourId`.
- Tour lines in `<go-cart-items>` name the booking's language, age group and school class
  (`.go-cart-item-booking-detail`) and list the optional surcharges taken with quantity and amount (`.go-cart-item-surcharge`).
  A surcharge is named by its kind and its own name, e.g. `Zuschlag Audioguide × 3 · 9,00 €`.
- Tour rows in `<go-order-breakdown>` name the language and the age group (`.go-order-item-booking-detail`), and each price
  line names the price by its kind and its own name and ends with its amount, e.g. `3 x Zuschlag Audioguide · 9,00 €`.
- `go.cart.addItem({ filter: 'tour', … })` takes three more optional display fields: `ageGroup`, `grade` and
  `pickedSurcharges` (`[{ title, description?, quantity, totalPriceCents }]`). The cart line shows them.
- Translation keys `tour.participants.*`, `tour.select.*`, `tour.timeslots.*`, `tour.prices.*` and `tour.booking.failed`. The built-in texts cover en
  and de. A shop can override them in its translations.

## Changed (behavior)

- The `tour` filter name was only for `go.cart.addItem`. It now also works in the `filters` attribute of
  `<go-ticket-selection>`, together with `tour-id`. Next to `tour` every other filter of the selection is ignored.

## Fixed

- Tour lines in `<go-cart-items>` and tour rows in `<go-order-breakdown>` showed the raw key `cart.item.participants` when
  your shop had no translation for it, so the headcount was missing. They now show a built-in en/de text ("Participants: 12").
  Your shop's own translation still wins.

---

# v4.34.2

_Released 2026-11-17_

The `<go-ticket-selection>` calendar now follows the experimental `includeCustomerCategoryTickets` setting.

## Fixed

- With `experimental.includeCustomerCategoryTickets` on, the `<go-ticket-selection>` calendar for the `ticket:timeslot` and `ticket:day` filters now also opens days that only have tickets for the signed-in customer's own category. Before, those days stayed closed, so the customer could not reach these tickets. With the setting off, nothing changes.

---

# v4.34.1

_Released 2026-11-16_

A time-slot ticket whose entry window has ended can no longer be added to the cart.

## Changed (behavior)

- `<go-add-to-cart-button>` rendered only its `<button>`. It now always renders an empty `<div class="go-add-to-cart-error-live" role="alert">` after the button, also when no error ever shows. The error is put into it so screen readers announce it. If you lay out the button's children with flex or grid gaps, or style them with `go-add-to-cart-button > *`, check that the extra element does not shift your layout.

## Fixed

- `<go-add-to-cart-button>` no longer adds a time-slot ticket once its entry window has ended (slot start plus the ticket's entry duration, by the visitor's clock). A page that was left open kept showing such a slot, and the ticket went into the cart although it could not be ordered anymore. Now nothing is added, the cart page is not opened, and an error shows under the button (`.go-add-to-cart-error`) until the visitor picks another time slot or clicks the button again. The error text is the new translation key `timeslots.ended`, with English and German defaults.

---

# v4.34.0

_Released 2026-11-05_

You can now let visitors pick their seats on a room plan with the new `<go-seating-plan>`. The cart shows and holds the picked seats.

## New

- `<go-seating-plan>` shows the room plan of one seating date, with `event-id` and `date-id` attributes.
  Place it inside `<go-ticket-selection filters="event:price" event-ids="…">`, in place of the price list.
  Picked seats count in `<go-tickets-sum>`, and `<go-add-to-cart-button>` moves them into the cart:

  ```html
  <go-ticket-selection filters="event:price" event-ids="280">
    <go-seating-plan event-id="280" date-id="1234"></go-seating-plan>
    <go-tickets-empty><p>No seats for this date.</p></go-tickets-empty>
    <p>Selected: <go-tickets-sum></go-tickets-sum></p>
    <go-add-to-cart-button></go-add-to-cart-button>
  </go-ticket-selection>
  ```

  - A click or Enter on a free seat holds it for the visitor. When a seat has more than one price, a dialog asks which price.
    The arrow keys move between free seats. The plan zooms with its buttons or ctrl/⌘ + wheel, and you drag it to move it.
  - The plan checks the seats every few seconds, so seats that other visitors take turn grey.
  - Below the plan you see the picked seats with their prices and the total. It also shows the event's limit of seats per order,
    and the cart's seats count toward that limit.
  - `<go-ticket-selection>` does not switch to the seating plan by itself. For a date with a seating plan, your page places
    `<go-seating-plan>`.

- Styling hooks for `<go-seating-plan>`: CSS custom properties `--go-seat-selected`, `--go-seat-blocked`, `--go-seat-focus`,
  `--go-seating-surface`, `--go-seating-border`, `--go-seating-muted` and `--go-seating-radius`. Seat shapes carry
  `data-go-seat` with `data-state="available"`, `"selected"` or `"blocked"`, and the parts use `.go-seating-plan__*` classes.
  All default rules sit in `:where()`, so your own CSS wins.
- `<go-tickets-empty>` also shows when the date of a `<go-seating-plan>` has no seats.
- Seat lines in `<go-cart-items>` show the seat (`.go-cart-item-title-seat`) and its category
  (`.go-cart-item-title-seat-category`) next to the event title. Each line is one seat, with a fixed quantity and no stepper.
  You change seats on the plan.
- Seats stay held while the visitor is on your shop, in the cart and on the plan, across pages.
  A seat whose hold ran out leaves the cart, and the plan names it. A seat removed from the cart is freed for other visitors
  right away.
- Translation keys `seatingPlan.*` (legend, zoom, loading, error, selection, seat limit, notices and the price dialog). The
  built-in texts cover en and de. A shop can override them in its translations.

## Fixed

- `<go-order-breakdown>` and `<go-add-to-cart-button>` showed raw keys such as `common.download` or `common.table.total`
  when your shop had no translation for them. They now show built-in en/de texts ("Download", "Personalize", "Calendar",
  "Quantity", "Product", "Price", "Total: …", "Add to cart"). Your shop's own translations still win.

---

# v4.32.0

_Released 2026-11-04_

The cart can now hold the seats of the tickets in it, so no one else can book them while the
customer shops. You can show the customer a countdown and let them extend the hold. This is off
by default, so your current pages work as before.

## New

- `go.config({ ticketReservations: true })`: while a ticket for a set date and time is in the
  cart, the cart holds its seats on the backend and sends the hold with the order. Annual tickets,
  bundle tickets (Mantelticket) and service-voucher tickets are never held. All holds in the cart
  end at the same moment (5 minutes by default). Adding a ticket or changing a quantity restarts
  all of them, and so does opening `<go-checkout-guest>`, `<go-checkout-user>` or
  `<go-checkout-form>`. While holds are active, `<go-tickets>` and `<go-timeslots>` still show
  the correct number of free places.
- `go.config({ ticketReservationExpiry })` and the `go-reservation-expired` event: when the
  first hold in the cart runs out, `go-reservation-expired` fires on `document` with
  `detail.expiry`. With `'keep'` (the default) the cart stays as it is, and an order still goes
  through as long as the tickets are available. With `'clearCart'` the whole cart is emptied.
- `<go-reservation-timer>` shows the time left on the hold as `m:ss`
  (`.go-reservation-timer-time`). It gets `data-expiring` in the last minute and `data-expired`
  once the hold has run out, so you can style each state. `<go-reservation-refresh>` wraps its
  content in a button that restarts every hold (`button-class` sets the button's classes). Both
  tags work anywhere on the page. Each held line in `<go-cart-items>` also shows its own
  countdown (`.go-cart-item-reservation`).
- `<go-if>` handles `data.cart.reservations.expiresAt`, `data.cart.reservations.remainingMs` and
  `data.cart.reservations.expired`, plus the translation keys `ticket.reservations.timer`,
  `ticket.reservations.expiresSoon`, `ticket.reservations.expired` and
  `ticket.reservations.extend`.

  ```html
  <go-if when="data.cart.reservations.expiresAt">
    Your tickets are reserved for <go-reservation-timer></go-reservation-timer>
    <go-reservation-refresh>More time</go-reservation-refresh>
  </go-if>
  ```

---

# v4.31.6

_Released 2026-11-03_

The month buttons in `<go-calendar>` now show the month they go to, in the shop language. Their screen-reader name starts with that same text.

## New

- Translation keys `calendar.previousMonth` and `calendar.nextMonth`: the screen-reader names of
  the month buttons. `{{month}}` is the month the button shows. Keep it at the start, so the name
  begins with the visible text (WCAG 2.5.3). The built-in texts cover de, en, fr, it, nl and lb,
  e.g. "Oktober, vorheriger Monat". Any other language gets English. A shop can override them in its
  translations.

## Changed (behavior)

- In `<go-calendar>`, the previous-month and next-month buttons (`.go-calendar-prev-button`,
  `.go-calendar-next-button`) now show the name of the month they go to. Under "November 2026"
  they show "Oktober" and "Dezember". Before, they always showed the English "Prev" and "Next".
  The labels are longer than before. If your CSS sizes these buttons or swaps their text for icons,
  check how they look.
- The screen-reader names of these buttons now come from `calendar.previousMonth` and
  `calendar.nextMonth`. `<go-calendar>` no longer reads `datepicker.aria.previousMonth` and
  `datepicker.aria.nextMonth`. Before, the visible "Prev"/"Next" did not match the name a screen
  reader announced, so voice-control users could not say what they saw. If your shop overrode the
  `datepicker.aria.*` month texts for the calendar, add the same override to the new keys and
  include `{{month}}`. The form date picker still uses the `datepicker.aria.*` keys.

---

# v4.31.5

_Released 2026-10-30_

Arrow Up and Arrow Down in the calendar keep the weekday within the shown month.

## Fixed

- In `<go-calendar>`, Arrow Down and Arrow Up now move to the same weekday one week later or
  earlier, also when a closed day lies in between. Before, they counted only open days. With
  Mondays closed, Arrow Down from Tuesday 13 October landed on Wednesday 21 October. Across the
  month edge they still count only open days. Arrow Down from Tuesday 27 October lands on
  Wednesday 4 November. This waits for a bits-ui fix
  ([bits-ui#2246](https://github.com/huntabyte/bits-ui/issues/2246)).

---

# v4.31.4

_Released 2026-10-30_

`<go-profile-details>` now fills the account form with the signed-in customer's saved data, salutation included.

## Fixed

- `<go-profile-details>`: the form could try to fill itself before its salutation and
  language options had loaded. When that happened, the customer's saved `salutation` was
  rejected and the fields after it stayed empty. A customer who had never saved a salutation
  had the same problem every time. The form now waits for both option lists, then shows the
  saved salutation and language along with the name and email fields. A customer who never
  saved a salutation now gets a filled form, with the `salutation` select left empty.

---

# v4.31.3

_Released 2026-10-29_

Screen readers now tell a sold-out day in the calendar apart from a day that cannot be booked.

## Fixed

- In `<go-calendar>` a screen reader read a sold-out day and a blocked day the same way, by the
  date alone. A sold-out day now adds the shop translation `ticket.timeSlot.noAvailable` after the
  date. In Dutch it reads "donderdag 5 november 2026, Uitverkocht". A shop without that text gets
  "Ausverkauft" in German and "Sold out" in any other language. A blocked day keeps the plain
  date. This also holds for a day an `availability-override` callback marks `'sold_out'`. The
  visible calendar and the `is-unavailable` / `is-disabled` classes stay as they were.

---

# v4.31.2

_Released 2026-10-29_

Choosing a time slot with the keyboard keeps the focus on the chosen slot.

## Fixed

- In `<go-timeslots>`, choosing a time slot with Space or an arrow key moved the keyboard focus
  to the top of the page, so keyboard and screen reader users lost their place (WCAG 2.4.3).
  The focus now stays on the chosen slot, and the arrow keys keep moving between slots. You do not
  need to change any markup or attributes.

---

# v4.31.1

_Released 2026-10-29_

Screen readers now read the calendar's month buttons and the calendar's name in the shop's language.

## Fixed

- `<go-calendar>` and the calendar of a `date` field in `<go-form>` name their month buttons
  from the shop translations `datepicker.aria.previousMonth` and `datepicker.aria.nextMonth`.
  Before, a screen reader read "Previous" and "Next" in every language. In Dutch it now reads
  "vorige maand" and "volgende maand". The visible "Prev" / "Next" text of `<go-calendar>`
  stays as it was.
- The same calendars are named from `datepicker.aria.select` plus the shown month, for example
  "Kies een dag oktober 2026". Before, a screen reader read "Event oktober 2026".

---

# v4.31.0

_Released 2026-10-28_

A new experimental setting lets signed-in customers see the tickets reserved for their own customer category in ticket selection.

## New

- `experimental.includeCustomerCategoryTickets` config option (experimental) — by default the
  admission ticket lists leave out every ticket assigned to a customer category. Turn this on to
  show a signed-in customer the tickets for their own category next to the general ones:

  ```js
  go.config({ experimental: { includeCustomerCategoryTickets: true } })
  // or, before the bundle loads:
  window.customOptions = { experimental: { includeCustomerCategoryTickets: true } }
  ```

  It affects the ticket lists that `<go-ticket-selection>` loads for the `ticket:*` filters and
  the `event:admission*` / `events:admission*` filters, and to tickets added with `go.cart.addItem`.
  Tickets for other customer categories stay hidden. Off by default, so existing shops see no change. This setting is experimental, so its
  name or behavior can change, or it can be removed, in any release.

---

# v4.30.3

_Released 2026-10-26_

A ticket in the cart stays adjustable after a ticket for a different date is added, and each date gets
its own free places.

## Fixed

- When the cart held a ticket for one date and a ticket for another date was added, and both
  dates share the same capacity limit, the first ticket's `+` button in `<go-cart>` and
  `<go-tickets>` got disabled even though places were still free. Free places are now kept for
  every loaded date, also across page reloads, and a new load for the same date and time still
  updates them. No markup or attribute changes are needed.
- Tickets in the cart for one date no longer use up the free places of another date. With 8 tickets
  on one day and 2 on the next, both limited to 10 per time slot, each day can now go up to 10 in
  `<go-cart>`, `<go-tickets>` and the `<go-timeslots>` picker, instead of the two days sharing one 10.
- Tickets that share one capacity limit but are loaded separately (two `<go-ticket-segment>`s with
  different ticket groups, or `go.cart.addItem()` for a single ticket) now count against each
  other's free places, and loading one of them no longer shows the others as sold out.

---

# v4.30.2

_Released 2026-10-26_

Keyboard users can reach the calendar's days by Tab again, even when today is closed.

## Fixed

- `<go-calendar>` lets you Tab into the day grid when today, or the day you land on after
  Next / Previous, is closed (a past day, or one marked `'unavailable'`). Before, Tab skipped
  the whole grid, so keyboard users could not pick a date. Now Tab lands on the first open day
  of the shown month. When the day you land on is open, Tab stays on it, as before. This also
  works when the open days load after the calendar is already showing, and when an
  `availability-override` closes the day.

---

# v4.30.1

_Released 2026-10-19_

Two translation keys the backend never ships now have built-in English and German defaults,
so shops that never translated them no longer render the raw key in the form error summary or
the ticket table header.

## Fixed

- `<go-errors-feedback>` ships a built-in English and German default for the
  `forms.errorSummary` message (`Failed to save because {{count}} fields are invalid.`).
  Before, a shop whose translations lacked that key rendered the literal text
  `forms.errorSummary` as the error summary and announced it to screen readers on every
  failed submit.
- `<go-tickets>` ships a built-in default for the `product.detail.table.title` column header
  (`Ticket` in English and German). Before, a shop whose translations lacked that key rendered
  the literal text `product.detail.table.title` as the title column header
  (`.go-tickets-header-title` / `data-go-tickets-title`) — unlike the description, price and
  quantity headers, which the backend already provides.

Shops that already provide their own translation for either key are unaffected — your
translation still takes precedence over the shipped default.

---

# v4.30.0

_Released 2026-10-19_

A checkout can no longer be submitted twice. A failed backend request no longer empties the
shop or leaves it hanging, and a new `go-fetch-error` event lets you show your own error
state. You can also add your own steps to the submit of any `<go-form>`.

## New

- `go-fetch-error` document event — fires on `document` when a data request the
  components make fails, either with an HTTP error status or at the network level
  (offline, DNS, CORS). `event.detail` carries `{ endpoint, status, at }`. `status` is
  the HTTP status and is missing for network-level failures. `at` is a millisecond
  timestamp. Answers that are normal outcomes do not fire it: a signed-out customer
  (401), an unknown voucher code in `<go-coupon-redemption>`, or an old order token on
  the order and personalization pages (404). Those still resolve to "signed out" or
  "nothing found", as before. Use the event to show your own error or retry hint:

  ```js
  document.addEventListener('go-fetch-error', e => {
    console.warn('gomus request failed', e.detail.endpoint, e.detail.status)
  })
  ```

- Form services — add your own steps to the submit of a `<go-form>`. Extend
  `go.FormSubmitService` and register the class under the form's `form-id` with
  `go.config({ forms: { <form-id>: { services: [...] } } })`. Each `<go-form>` creates
  its own instance. Override only the steps you need: `beforeValidation`, `validation`,
  `afterValidation`, `beforeSubmit`, `submit`, `afterSubmit`, `finally`. Each step
  returns `{ status: 'ok' | 'stop', outcome: '…' }`, or a Promise of it, and
  `<go-form>` waits for it. A `'stop'` ends the submit. Your services run after the
  form's own validation and before an `api-action` form sends its data. The form is
  locked from the first step on (`is-submitting`, `<go-submit>` disabled), so a
  second submit is ignored the whole time.
  The `submit` event goes out at the start of `beforeSubmit`, so to stop a form whose
  `submit` event a listener handles (e.g. `<go-sign-in>`), return `'stop'` in
  `afterValidation` or earlier. On the checkout tags, your `afterSubmit` runs once the
  order exists, before the redirect to payment. If a service throws, the generic
  `form.error` message shows on the form.

  ```js
  class BlockWhenClosed extends go.FormSubmitService {
    beforeSubmit() {
      return window.shopIsClosed ? { status: 'stop', outcome: 'shop closed' } : { status: 'ok', outcome: 'shop open' }
    }
  }

  go.config({ forms: { myForm: { services: [BlockWhenClosed] } } })
  ```

## Fixed

- `<go-checkout-guest>`, `<go-checkout-user>`, and `<go-checkout-form>` now block a
  second submit while the checkout request is running, so a double-click or a repeated
  Enter no longer creates two orders. As with every other `<go-form>`, the wrapping
  `<go-form>` gets the `is-submitting` class and `<go-submit>` is disabled. Unlike other
  forms, the checkout stays locked once the order exists, through the redirect to
  payment, because the page can still be clicked until the browser has actually left
  it. When the customer comes back with the browser's Back button (e.g. from the payment
  provider), the form is usable again.
- When a checkout request fails at the network level, the generic `form.error` message
  now shows on the form and the customer can retry. Before, it failed silently with no
  feedback.
- A failed data request (HTTP 4xx/5xx or a network failure) no longer wipes data that
  was already loaded, and no longer shows the error response as if it were data.
  Components keep showing what they last loaded. Before, a short error could leave, for
  example, the ticket selection empty for the length of the cache window (up to ~16
  minutes), with nothing saying what went wrong.
- A data request that fails at the network level or with a server error (5xx) is tried
  again right away, up to three times. A 4xx answer is not tried again. If every try
  fails, the next read after 10 seconds tries again. When the backend is back, the shop
  picks it up without a page reload.
- A network failure during a data request no longer leaves the shop waiting forever.
  Components and `go.api.get*()` calls waiting on that request now finish instead of
  hanging until reload. The `go.api` getters resolve to `undefined`, as documented.

## Changed

- The checkout tags now send the order through the `<go-form>` submit steps. If a
  `submit` listener on a checkout tag calls `preventDefault()`, the checkout no longer
  happens. Before, the checkout ignored it.

## Deprecated

- The `beforeSubmit` callback in `go.config({ forms: { … } })`, used by the checkout
  tags and the annual-ticket personalization form, still works the same way. It now
  logs a deprecation warning in the browser console and will be removed in a future
  major. On the checkout tags, use a form service (`go.FormSubmitService`, see above)
  instead: its `afterSubmit` runs at the same point as `beforeSubmit`, after the order
  exists and before the redirect to payment. The personalization form has no matching
  service step yet, so keep `beforeSubmit` there for now.

---

# v4.29.1

_Released 2026-10-19_

A `<go-if>` placed inside another `<go-if>` now keeps the content it is hiding when the outer one hides it and shows it again.

## Fixed

- Nested `<go-if>`: say an inner `<go-if>` was hiding its content (for example a postcode
  `<go-field>` that only shows for one country). If an outer `<go-if>` then hid the inner one
  and showed it again, that hidden content was lost. It never came back, even after the inner
  condition became true again. Now the content returns as soon as the inner condition is true.

---

# v4.29.0

_Released 2026-10-16_

Visitors can now enter a real birth date in the `dateOfBirth` field. You can also choose, per custom date field, whether the calendar offers past or future days.

## New

- Custom `date` fields registered via `go.config({ fields: { … } })` accept a
  `selectableDates: 'past' | 'future'` option. It sets which side of today the calendar
  lets the visitor pick, today included. `'future'` is the default and keeps the existing
  behavior: past days are disabled and the field starts on today. `'past'` disables future
  days and starts the field empty. Either way the calendar can't page to a month on the
  disabled side.
- A date field with `selectableDates: 'past'` (such as `dateOfBirth`) shows a month select and
  a year select in the calendar header instead of the month heading, so a date decades back
  is a few clicks away. Style them via `.go-datepicker-month-select` and
  `.go-datepicker-year-select`; their accessible names come from the new
  `forms.datePicker.month` / `forms.datePicker.year` keys (built-in English and German text).

## Fixed

- `<go-field key="dateOfBirth">`: the calendar disabled every day before today, so a
  visitor could not pick a birth date at all. Now past days are selectable and future days
  are disabled. The field starts empty instead of on today's date, so a `required`
  `dateOfBirth` is no longer satisfied before the visitor enters anything; left empty, it
  shows `common.fieldErrors.required`. A future date typed straight into the input fails
  validation with `user.fieldErrors.dateOfBirthFuture`.
- `date` fields: the date segments now carry `aria-required`, and once the field fails
  validation `aria-invalid` plus an `aria-describedby` pointing at the inline error list, so
  screen readers announce that the field is required and why it is invalid.
- `<go-field key="startAt">`: a past date typed straight into the input was accepted,
  even though the calendar disables past days. It now fails validation with
  `user.fieldErrors.startAtPast`.
- The `dateOfBirth` label (`user.registration.form.dateOfBirth`) and the new
  `user.fieldErrors.dateOfBirthFuture` / `user.fieldErrors.startAtPast` messages now come
  with built-in English and German text. If the shop's backend has no translation for
  them, they no longer render as raw keys. A backend translation still overrides them.

---

# v4.28.2

_Released 2026-10-14_

Opening the calendar on a date field no longer scrolls the page away from the form.

## Fixed

- `<go-field>` date fields (`startAt`, `dateOfBirth`, or any custom field with
  `type: 'date'`): clicking the `.go-calendar-button` trigger scrolled the page to the top
  before the calendar was positioned next to the input, so the visitor lost their place in the
  form and did not see the calendar they had just opened. The calendar now opens in place,
  with today's day cell focused, and the page keeps its scroll position.

---

# v4.28.1

_Released 2026-10-08_

Annual and flex ticket quantities now count what the cart already holds of that ticket.

## Changed (behavior)

- `ticket:annual` and `ticket:flex`: the quantity stepper in `<go-ticket-segment>` now offers
  only the ticket's maximum persons minus what the cart already holds of that ticket, and
  `go.cart.addItem()` with either filter rejects (`only N left`) a quantity that would take the
  cart line above the maximum. Before, each selection or call was checked on its own, so repeated
  adds merged into one cart line above the maximum and gomus refused the order at checkout. The
  quantity stepper in `<go-cart>` still goes up to the maximum, and bundle tickets (Mantelticket)
  are not affected: each add becomes its own cart line.

---

# v4.28.0

_Released 2026-10-08_

You can now sell flex tickets (tickets with _Flex Ticket_ enabled in gomus, booked without a
date or entry time) with the new `ticket:flex` filter. The dated day-ticket filters stop
offering them.

## New

- `ticket:flex` filter for `<go-ticket-selection>` / `<go-ticket-segment>` sells flex tickets
  directly, with no `<go-calendar>` and no timeslots. The quantity is limited only by the
  ticket's minimum and maximum persons. No quota or timeslot capacity applies.

  ```html
  <go-ticket-selection filters="ticket:flex">
    <go-tickets>
      <go-ticket-segment filters="ticket:flex">
        <go-ticket-segment-body></go-ticket-segment-body>
      </go-ticket-segment>
    </go-tickets>
    <go-add-to-cart-button></go-add-to-cart-button>
  </go-ticket-selection>
  ```

- `go.cart.addItem({ filter: 'ticket:flex', id, quantity })` adds a flex ticket from a script,
  with no `date` or `time`. It rejects unknown or non-bookable ticket IDs, and quantities above
  the ticket's maximum persons.

## Changed (behavior)

- `ticket:day`, `event:admission`, `event:admission:day`, `events:admission` and
  `events:admission:day` no longer list flex tickets, and flex tickets no longer make a date
  look available in the day-ticket `<go-calendar>`. `go.cart.addItem({ filter: 'ticket:day', … })`
  now rejects a flex ticket ID. Before, a flex ticket was offered and sold as a dated day ticket.
  Use `ticket:flex` to sell these tickets:

  ```html
  <!-- before: flex tickets showed up in the day list as dated day tickets -->
  <go-ticket-selection filters="ticket:day">
    <go-calendar></go-calendar>
    <go-tickets>
      <go-ticket-segment filters="ticket:day"><go-ticket-segment-body></go-ticket-segment-body></go-ticket-segment>
    </go-tickets>
  </go-ticket-selection>

  <!-- after: sell them in their own segment -->
  <go-ticket-selection filters="ticket:day,ticket:flex">
    <go-calendar></go-calendar>
    <go-tickets>
      <go-ticket-segment filters="ticket:day"><go-ticket-segment-body></go-ticket-segment-body></go-ticket-segment>
      <go-ticket-segment filters="ticket:flex"><go-ticket-segment-body></go-ticket-segment-body></go-ticket-segment>
    </go-tickets>
  </go-ticket-selection>
  ```

## Fixed

- `<go-order>` no longer fails on a flex ticket sale, which has no start time. Before, it tried
  to format the missing date. The row now shows no date and no iCal link.

---

# v4.27.1

_Released 2026-10-05_

Day tickets that cannot be booked on the selected date are no longer offered, so checkout no
longer fails on them.

## Fixed

- With the `ticket:day` or `event:admission:day` filter, a day ticket that has no slot on the
  selected date is now hidden. Before, it was still listed, most often after you switched from
  a date where it did have a slot. If a visitor added it, the cart line had no time and
  checkout failed. `events:admission:day` is not affected: there such a ticket still uses the
  event date's start time.

---

# v4.27.0

_Released 2026-09-28_

Ticket segments can now sort the products they load, so a coupon or ticket list comes out in a
deterministic order you choose instead of the API's.

## New

- `<go-ticket-segment>` gains an `order-by` attribute — sort the segment's loaded products by
  `title`, `price_cents` or `value_cents` (coupons only), ascending by default or descending
  with a `:desc` suffix (e.g. `order-by="value_cents:desc"`). The sort runs once after every
  filter of the segment has resolved, so a multi-filter segment gets a single stable order, and
  it re-applies whenever the attribute changes. Products missing the field are listed last.
  Without `order-by` nothing changes — the list keeps the order the filters loaded it in (for
  `ticket:*` filters that is the backoffice shop order, which `order-by` overrides). Any other
  field or direction is ignored with a console warning.

  ```html
  <go-ticket-selection filters="coupon">
    <go-tickets>
      <go-ticket-segment filters="coupon" order-by="price_cents">
        <go-ticket-segment-body></go-ticket-segment-body>
      </go-ticket-segment>
    </go-tickets>
  </go-ticket-selection>
  ```

---

# v4.26.0

_Released 2026-09-10_

Checkbox labels now render HTML, so the AGB consent checkbox can link to your terms page
straight from the shop translation.

## Changed (behavior)

- `<go-field>` labels of `checkbox` fields now render as sanitized HTML instead of plain text.
  The built-in `acceptTerms` checkbox (`<go-checkout-form>`, `<go-checkout-guest>`,
  `<go-checkout-user>`, `<go-sign-up>`) reads the `user.registration.form.accept` translation,
  so that translation can carry the link to your terms page directly, e.g.
  `Ich akzeptiere die <a href="https://example.org/agb" target="_blank">AGB</a>.` Only inline
  text markup and links are kept (`a`, `b`, `strong`, `i`, `em`, `u`, `span`, `br`; attributes
  `href`, `target`, `rel`, `title`, `class`); scripts, event handlers, and block elements are
  stripped. A translation without markup renders exactly as before, and a translation that
  already contained markup no longer shows the tags as literal text. Labels of every other
  field type are unchanged.

---

# v4.25.0

_Released 2026-09-09_

Coupon rows now show their subtitle and description — in the ticket list and in the cart — through
the same hooks ticket rows already have.

## Changed (behavior)

- In `<go-tickets>` with the `coupon` filter, a coupon row now fills `.go-tickets-item-description`
  with the coupon's shop description (sanitized HTML) and, when the coupon has a subtitle, renders
  it inside the title cell as `span.go-tickets-item-subtitle` — exactly like a ticket row.
  Previously a coupon row's description cell was always empty and it never showed a subtitle.
- In the cart, a coupon line with a subtitle renders it beneath the title as
  `.go-cart-item-subtitle`, like a ticket line. A coupon without a subtitle renders no extra
  element, so existing layouts are unaffected.
- Both texts come from the coupon's shop content in gomus. When no shop description is set, the
  backend falls back to the coupon's plain description — so a coupon row that showed no text
  before may show one after upgrading. Review your coupons' descriptions in gomus if you do not
  want them displayed.

---

# v4.24.0

_Released 2026-09-09_

Forms now tell you when a submit does not succeed: the new cancelable `go-form-failed` event lets
you react to, rewrite, or take over rendering of API errors. A submit rejected with a field-level
error no longer blocks every later attempt.

## New

- `go-form-failed` event — fires on the `<go-form>` element when a submit does not succeed (the
  API rejected it, or — for a self-submitting `<go-form api-action="…">` — the request itself
  failed), **before** the messages render. Client-side validation never fires it. `detail` is `{ formId, apiAction, errors, fieldErrors }`:
  `formId` is the registered form id (`checkoutGuest`, `signIn`, `addressCreate`, …),
  `apiAction` is set for self-submitting forms and `undefined` for wrapper components, `errors`
  holds the form-level messages `<go-errors-feedback>` would render, and `fieldErrors` the inline
  messages keyed by `<go-field key="…">`. It bubbles, so you can listen on wrappers such as
  `<go-checkout-form>`, `<go-sign-in>`, `<go-sign-up>`, `<go-coupon-redemption>`,
  `<go-withdrawal-form>` or on `document`. Three ways to use it:
  - **React** — read `e.detail` (e.g. track a rejected checkout).
  - **Rewrite** — `e.detail` is live: replace an entry in `e.detail.errors` /
    `e.detail.fieldErrors` and the rewritten text renders instead.
  - **Own the rendering** — `e.preventDefault()` renders nothing; you then own the messages and
    their accessibility (the library's `aria-live` regions stay silent).

  ```js
  document.querySelector('go-checkout-form').addEventListener('go-form-failed', e => {
    if (e.detail.fieldErrors.email?.includes('has already been taken')) {
      e.detail.fieldErrors.email = ['This email already has an account. Sign in instead.']
    }
  })
  ```

  Client-side validation messages are unaffected, and a canceled event still clears the previous
  attempt's API errors. See "Handling API errors" in the Forms documentation.

## Changed

- API errors sent by Rails as `{ errors: { attribute: [...] } }` — the shape of a rejected
  checkout (`POST /api/v4/orders`) — now render, and fire `go-form-failed`; before, the response
  was silently dropped and the visitor saw nothing. Messages under the record-level `base` key
  render at form level as-is (previously prefixed `base: …`).

## Fixed

- After the API rejected a submit with a field-level error, the form silently ignored every later
  submit — the stale API error still counted against validity, so no request was sent and no
  `go-submit` fired. Each submit attempt now starts clean, so re-submitting works.

---

# v4.23.0

_Released 2026-09-01_

Password fields can now render a show/hide visibility toggle, opt-in per field.

## New

- `passwordToggle` field option — opt a password field into a show/hide toggle button rendered
  after its input:

  ```js
  window.customOptions = {
    fields: {
      password: { passwordToggle: true },
      newPassword: { passwordToggle: true },
    },
  }
  ```

  The button is unstyled and carries the `.go-password-toggle` class for your CSS (e.g. an eye
  icon). Clicking it switches the input between masked and plain text without losing the typed
  value, and it follows the toggle-button accessibility pattern (`aria-pressed` tracks the state,
  `aria-controls` points at the input). Its label uses the `forms.password.show` translation key,
  with built-in English and German defaults. Off by default — existing markup is unaffected until
  a field opts in.

---

# v4.22.0

_Released 2026-08-31_

Maintenance release — no integration-facing changes.

---

# v4.21.0

_Released 2026-08-25_

Coupon redemption gets a dedicated event and now handles vouchers for exclusive-group tickets.

## New

- `<go-coupon-redemption>` dispatches `go-coupon-redeemed` after a successful redemption. Its `detail` carries `{ code, kind }`, where `kind` is `actionToken`, `serviceVoucher` or `valueVoucher` — react per coupon type without inspecting the cart.

## Fixed

- A coupon voucher whose ticket belongs to an exclusive ticket group can now be redeemed; previously the redemption failed with the generic coupon error because the ticket could not be resolved.

## Deprecated

- `go-success` on `<go-coupon-redemption>` — listen to `go-coupon-redeemed` instead. It still fires alongside the new event and will be removed in a future release. (Other components' `go-success` events are unaffected.)

---

# v4.20.1

_Released 2026-08-25_

The `selected-date` attribute on `<go-ticket-selection>` now actually preselects the date in a nested `<go-calendar>`.

## Fixed

- A `selected-date` set on `<go-ticket-selection>` was ignored (and silently cleared) once a nested `<go-calendar>` mounted. The calendar now renders that day as selected and opens at its month, and later changes to the attribute update the calendar too.
- A `selected-timeslot` provided alongside `selected-date` is no longer wiped while the calendar initializes; it is still cleared when the visitor picks a different day.

---

# v4.20.0

_Released 2026-08-24_

The order breakdown's Apple Wallet pass is now a headless text link you style yourself, instead of a hard-coded icon.

## New

- `.go-ticket-passbook` — class on the Apple Wallet pass link in `<go-order-breakdown>` ticket rows; use it to style the link or add an icon with pure CSS (e.g. a `::before` mask or background image).
- `common.wallet` translation key — the pass link's label. Defaults to "Add to wallet" (de: "Zum Wallet hinzufügen"); override it via your shop's translations.

## Changed (behavior)

- `<go-order-breakdown>` no longer renders the Apple Wallet pass as an icon image loaded from the gomus CDN — it renders a plain, translated text link instead. If your CSS targeted the old image (`.go-order-breakdown-passbook img`), restyle against the `.go-ticket-passbook` link.

---

# v4.19.1

_Released 2026-08-20_

Screen readers now announce post-submit form feedback.

## Fixed

- Screen readers now announce post-submit feedback: `<go-success-feedback>` renders its `.go-success-feedback` div permanently (empty when idle — style the message state via the `is-successful` class, not the div's mere presence), and `<go-errors-feedback>` wraps form-level API errors in an always-present `.go-error-feedback-api-errors-live` container. Both are `aria-live` regions that must already exist in the DOM when the message arrives — regions mounted together with their content are not announced.

---

# v4.19.0

_Released 2026-08-20_

Forms can now submit themselves: a form definition carries a whitelisted write action, and `<go-form>` calls the endpoint, renders the result, and locks itself while the call is in flight — no JavaScript needed.

## New

- Self-submitting forms: a form definition (or the new `api-action` attribute) names a whitelisted write action — `createCustomerAddress`, `updateCustomerAddress`, `updateCustomer`, `updatePassword`, or `requestPasswordReset` — and `<go-form>` calls it after client-side validation. Success renders in `<go-success-feedback>` and fires `go-success` on the host; errors render form-level in `<go-errors-feedback>` or inline on the matching fields. A failure with no usable message — an error response without a body, or a network failure — renders a generic form-level message (translatable via the `form.error` key).
- Five pre-registered form ids work with a single tag, e.g. `<go-form form-id="addressCreate"></go-form>`: `addressCreate`, `addressUpdate`, `profileUpdate`, `passwordUpdate`, `passwordResetRequest`. All overridable via `go.config({ forms })`.
- `<go-form>` gains `api-action` (override the definition's action per element) and `record-id` (the record for id-based writes, e.g. `<go-form form-id="addressUpdate" record-id="42">`).
- New field keys for the customer-write payloads: `customerAddressee`, `customerStreet`, `customerZip`, `customerCity`, `customerCountry`, `addressType`, and `tel` — their payload keys match the write endpoints (`adressat`, `street`, `zip`, `city`, `country_id`, `adress_type_id`, `tel`), unlike the checkout-shaped `addr_*` fields. `addressType` is a static select (`0` customer address — the backend default when omitted, `1` invoice, `2` delivery) and leads the `addressCreate` form.
- In-flight state you can style and rely on: the `<go-form>` host carries the `is-submitting` class while a call runs, `<go-submit>`'s button is disabled, and repeat submits are ignored.
- Form definitions in `go.config({ forms })` accept `apiAction` and `successMessage` (translated; falls back to the endpoint's own message, then a generic one).

## Changed (behavior)

- The `submit` event on the `<go-form>` host is now cancelable: calling `event.preventDefault()` in a listener suppresses the built-in endpoint call so you can take over submission. Existing listeners keep working unchanged — forms without an api action behave exactly as before.
- Per-field API errors that match no mounted field (e.g. a custom layout omitting a required field) now appear as form-level errors in `<go-errors-feedback>`, prefixed with the field's payload key, instead of being silently dropped. Error shapes carrying a single message per field (not a list) render correctly too.
- An optional field left empty no longer runs its format validator — an empty optional email no longer blocks submission. A value the user actually entered is still validated.

---

# v4.18.0

_Released 2026-08-18_

`go.api` can now write customer data: manage the signed-in customer's saved addresses, update their profile, and change or reset their password from your own scripts.

## New

- `go.api.createCustomerAddress(params)` — creates a saved address for the signed-in customer. `street`, `zip`, and `city` are validated client-side; missing fields come back as a per-field `error.errors` map.
- `go.api.updateCustomerAddress(id, params)` — updates a saved address; only the fields you pass are applied.
- `go.api.deleteCustomerAddress(id)` — deletes a saved address. Success is `204 No Content` — gate on `res.response?.ok`.
- `go.api.updateCustomer(params)` — updates the signed-in customer's account profile (name, salutation, phone, default address fields, newsletter groups, …). Profile fields only — passwords go through `updatePassword()`, and avoid changing `email` here: once the customer confirms the change by e-mail, the stored session stops working until they sign in again (see the method docs).
- `go.api.updatePassword(params)` — changes the signed-in customer's password; `current_password` is required.
- `go.api.requestPasswordReset(params)` — sends a password-recovery e-mail, with an optional `redirect_url` for the e-mail's link. Works signed-out.
- After a successful write the matching cached read (`go.api.getCustomerAddresses()`, `go.api.getCustomer()`) refetches automatically on its next call — no page reload needed to see the fresh data.
- The writes follow the same auth contract as the customer getters: without a local sign-in token they resolve the not-signed-in shape without contacting the backend (except `requestPasswordReset()`, which works signed-out).

## Changed (behavior)

- `<go-profile-password>` no longer sends a password change when there is no local sign-in token — it now reports a not-signed-in error straight away instead of making the request. Previously the form posted regardless and surfaced whatever the backend answered.

---

# v4.17.1

_Released 2026-08-14_

Text-typed form fields keep their values as strings — a postcode like `01067` is no longer submitted as the number `1067`.

## Changed (behavior)

- Form submissions and `data.formData` no longer convert numeric-looking values of text-typed fields to numbers. Previously, a `<go-field>` of a text-like type (`text`, `email`, `tel`, `textarea`, …) whose value happened to look numeric — a postcode (`addr_zip`), a phone number, a house number — was posted as a number, silently dropping leading zeros. Now only option-valued field types (`select`, `radio`, `number`, `paymentMode`) coerce to numbers; everything else stays a string. `'true'`/`'false'` still become booleans. If a `<go-if>` inside a `<go-form>` compares a text field's value against a number, use loose equality (`data.formData?.addr_zip == 12345`) or compare against a string — strict equality with a number no longer matches.

---

# v4.17.0

_Released 2026-08-12_

The cart quantity stepper's behavior at a line's minimum quantity is now configurable.

## New

- `go.config({ quantityStepperAtMinimum: 'remove' | 'disable' })` — chooses what the cart stepper's `−` button does once a line is at its minimum quantity. `'remove'` (the default, unchanged) turns it into the `✕` remove control that deletes the line. `'disable'` keeps a plain `−` that renders `aria-disabled` at the minimum; a typed `0` then clamps back to the minimum instead of removing, and removal goes only through the line's standalone ✕ button. Ticket selection and the legacy `<select>` are unaffected.

---

# v4.16.1

_Released 2026-08-12_

A small checkout-routing fix: your configured failure URL is now actually used.

## Fixed

- The checkout forms (`<go-checkout-form>`, `<go-checkout-guest>`, `<go-checkout-user>`) ignored a `go.config({ urls: { checkoutFailure } })` override and always redirected failed checkouts (order status `fail`, or a payment response with no payment target) to the legacy built-in failure page. The override is now honored, mirroring `checkoutSuccess`: the function receives the error message (may be empty) and returns the target URL.

---

# v4.16.0

_Released 2026-08-12_

Donations become first-class cart citizens: a new opt-in checkbox adds a fixed donation that rides the cart, its totals, and the submitted order.

## New

- `<go-donation-checkbox>` — a standalone opt-in checkbox for a single fixed-amount donation, synced live with the cart. Attributes: `campaign-id` (shop-config donation campaign), `amount-cents` (fixed amount), `describedby` (id of your own description element, forwarded to the input as `aria-describedby`). Renders nothing for unknown campaigns, non-positive amounts, or guests over the campaign's guest limit.
- Custom labels for `<go-donation-checkbox>` — any markup placed inside the element becomes the checkbox label (adopted into the rendered `<label>`, so it stays the accessible name and click target); with no children the `donations.checkbox.label` translation renders.
- Donations held in the cart render as removable rows inside `<go-cart-items>` — styling hooks `.go-cart-donation` and `.go-cart-donation-title`, fallback title via the `cart.donation.title` translation. The amount shows in the sum column only; the unit-price and quantity cells stay empty.
- Translation keys `donations.checkbox.label` (placeholders `{{campaign}}`, `{{amount}}`) and `cart.donation.title`, both with shipped defaults.

## Changed (behavior)

- `<go-cart-subtotal-amount>` and `<go-cart-total-amount>` now include held donations in their amounts.
- Donations persist with the cart in local storage, so a checked `<go-donation-checkbox>` survives a page reload.
- `<go-order>` clears held donations along with items and coupons after a completed purchase — a paid donation no longer re-checks its checkbox or rides into the next order.

## Fixed

- `<go-checkout-form>` submitted orders with an empty `donations` array regardless of the customer's choice — donations held in the cart are now carried on the order (`donations: [{ value, campaign_id }]`) and included in the order total.

---

# v4.15.0

_Released 2026-08-05_

The order confirmation now lists every paid position: donations, coupon and merchandise items render as breakdown rows.

## Fixed

- Coupon and merchandise order items now render in `<go-order-breakdown>` instead of being silently dropped.

---

# v4.14.2

_Released 2026-08-04_

You can now point the post-checkout success redirect at your own page via `go.config`.

## New

- `go.config({ urls: { checkoutSuccess: token => '/order-complete?token=' + token } })` — overrides the URL the checkout forms (`<go-checkout-form>`, `<go-checkout-guest>`, `<go-checkout-user>`) redirect to when an order completes directly on submit, without an external payment step (e.g. a zero-total order). The order token is passed to your function. Without the override, the shop's built-in success URL is used, as before.

---

# v4.14.1

_Released 2026-08-03_

Coupon discounts now show up correctly in the cart for tickets with per-timeslot pricing.

## Fixed

- `<go-cart>` now renders coupon discounts for timeslot tickets whose slots carry their own prices: the discounted unit price, the `<go-cart-discounted-amount>` row, and `<go-cart-total-amount>` previously kept showing the un-discounted figures for such tickets (checkout already charged the correct amount).
- The struck-through original price on a discounted cart line now shows what the selected timeslot actually cost, not the ticket's base price, when the two differ.

---

# v4.14.0

_Released 2026-08-03_

Programmatic cart adds are now one generic call: `go.cart.addItem({ filter, … })` adds
admission tickets and guided-group-tour bookings from your own page scripts, replacing
`go.cart.addTour`.

## New

- `go.cart.addItem(options)` — one method for every product kind. `options.filter` names
  the kind; the remaining fields are that kind's own arguments. Resolves with the new
  cart line's `uuid`.

  | `filter`            | Adds                       | Fields besides `filter`                                     |
  | ------------------- | -------------------------- | ----------------------------------------------------------- |
  | `'ticket:annual'`   | Annual admission ticket    | `id`, `quantity`                                            |
  | `'ticket:day'`      | Day admission ticket       | `id`, `quantity`, `date` (`YYYY-MM-DD`)                     |
  | `'ticket:timeslot'` | Time-slot admission ticket | `id`, `quantity`, `time` (ISO date-time of the chosen slot) |
  | `'tour'`            | Guided-group-tour booking  | same options as the former `go.cart.addTour`                |

- Programmatic **ticket** adds (the three `ticket:*` filters above) are new. Tickets are
  resolved live against the shop API — price and availability come from the backend,
  never your page. The call rejects when the ticket is unknown or sold out
  (`not available`) and when `quantity` exceeds the remaining capacity (`only N left`).
  Identical ticket lines merge by id + time, exactly as if added through
  `<go-ticket-selection>`.

  ```javascript
  const uuid = await go.cart.addItem({
    filter: 'ticket:timeslot',
    id: 13,
    quantity: 2,
    time: '2026-08-01T10:00:00+02:00',
  })
  ```

## Breaking → migration

### `go.cart.addTour` is replaced by `go.cart.addItem`

`go.cart.addTour(options)` (since `v4.3.0`) no longer exists. Call
`go.cart.addItem` with `filter: 'tour'` — the remaining options, validation,
return value (`Promise<string>` uuid), and one-line-per-call semantics are
unchanged.

Before:

```js
const uuid = await go.cart.addTour({
  id: 42,
  time: '2026-07-22T13:00:00+02:00',
  participants: 12,
  languageId: 1,
  totalPriceCents: 18000,
  title: 'Highlights Tour',
})
```

After:

```js
const uuid = await go.cart.addItem({
  filter: 'tour',
  id: 42,
  time: '2026-07-22T13:00:00+02:00',
  participants: 12,
  languageId: 1,
  totalPriceCents: 18000,
  title: 'Highlights Tour',
})
```

### Loader snippet: the `cart.addTour` stub is now `cart.addItem`

If your page embeds the inline loader snippet, update its `cart` stub — a snippet
still stubbing `cart.addTour` cannot queue `go.cart.addItem` calls made before the
bundle loads (`go.cart.addItem` is undefined pre-load, so calling it throws), and any
`cart.addTour` calls it queues are reported on load as unknown commands.

Before:

```js
cart: { addTour: stub('cart.addTour') },
```

After:

```js
cart: { addItem: stub('cart.addItem') },
```

---

# v4.13.1

_Released 2026-07-28_

Rendered times now follow the shop locale instead of a hardcoded 24-hour format.

## Changed (behavior)

- All rendered times — cart item titles, order breakdown lines, ticket rows, quantity-stepper labels and the `<go-timeslots>` picker — now follow `shop.locale` conventions: `en` shops render `2:30 PM` where they previously always showed `14:30`; `de` and `fr` shops keep the 24-hour clock. Date renderings are unchanged.
- `<go-timeslots>` labels are now formatted through the shared time formatter instead of being sliced out of the raw ISO string, so they respond to the shop locale like every other time.

## Fixed

- A missing shop locale no longer falls back to the visitor's system locale for dates and times; the shop default (`de`) applies until the shop config is loaded.

---

# v4.13.0

_Released 2026-07-28_

In the cart, the quantity stepper's `−` button now removes a line once it is at its lowest
quantity, so a visitor can drop a line with the same control instead of hunting for the
separate remove button. Ticket selection is unchanged.

## New

- `.go-quantity-stepper-remove` — a styling hook added to the cart stepper's `−` button while
  it is acting as a remove control (a line at its lowest quantity). Target it alongside the
  existing `.go-cart-remove` to style the remove affordance; the library ships no styles for it.
- Three translation keys let you relabel the remove controls (a word like `Remove`, or a custom
  glyph). Each ships a built-in English and German default, so the button never renders a raw
  key; your backend translations override them as usual.
  - `quantity.remove` — accessible name for the stepper's `−`-as-remove button (default `Remove item` / `Artikel entfernen`).
  - `quantity.remove.label` — visible text of that button (default `✕`).
  - `cart.item.remove` — visible text of the cart's `✕` remove button (default `✕`).

## Changed (behavior)

- **Cart stepper `−` at the minimum now removes the line.** Previously the cart stepper's `−`
  stepped a line down to an empty `0` and left it in the cart; only the `✕` button removed it.
  Now, once a line is at its lowest quantity (`1`, or the ticket's group minimum), the `−`
  button turns into a remove control (`✕`) and pressing it removes the line — a cart line never
  sits at quantity `0`. Existing markup is unchanged. The ticket-selection stepper is
  unaffected (it still steps down to "none selected"), and the keyboard (`↓` / `Home`) never
  removes a line — only clicking the button does.
- **Cart `✕` remove button is now translation-driven.** Its visible glyph changed from `⨉` to
  `✕` and now comes from the new `cart.item.remove` key; its accessible name now comes from the
  existing `cart.item.aria.removeItem` key (previously the button's accessible name was drawn
  from `cart.item.remove`). The `.go-cart-remove` styling hook is unchanged. If your backend
  overrides `cart.item.remove`, review it — that text is now the button's visible label rather
  than its accessible name.

---

# v4.12.0

_Released 2026-07-28_

You can now overrule `<go-calendar>` per date, instead of taking the gomus availability as final.

## New

- `availability-override` attribute on `<go-calendar>` — names a global function that is asked about
  every rendered date and can overrule gomus. It receives the date as `YYYY-MM-DD` plus the
  availability gomus arrived at, and returns `'available'`, `'sold_out'`, `'unavailable'` or
  `'pass_through'` (keep what gomus decided). Use it to open a date gomus sells nothing for — e.g. a
  box-office-only date you want to annotate with your own note — or to block a date gomus considers
  bookable.

  ```html
  <script>
    window.shopAvailability = function (date, defaultAvailability) {
      if (date.endsWith('-12-24')) return 'unavailable'
      return 'pass_through'
    }
  </script>

  <go-ticket-selection filters="ticket:timeslot">
    <go-calendar availability-override="shopAvailability"></go-calendar>
  </go-ticket-selection>
  ```

  The same function can be set as a property instead, which keeps it out of the global scope. Use
  one or the other on a given calendar, not both:

  ```html
  <script>
    customElements.whenDefined('go-calendar').then(function () {
      document.getElementById('calendar').availabilityOverride = function (date, defaultAvailability) {
        return boxOfficeOnly.indexOf(date) !== -1 ? 'available' : 'pass_through'
      }
    })
  </script>
  ```

  The function must be synchronous — it runs a few times per visible date on every render, and the
  calendar only repaints when the function itself is reassigned. Dates before today stay blocked
  either way. An override that throws or returns something else logs to the console and the gomus
  default is used, so the calendar never breaks.

- `.go-calendar-day.is-disabled`, `.go-calendar-day.is-unavailable` and
  `[data-calendar-cell][data-value]` are now documented — they already shipped, but
  `availability-override` is what makes them worth styling.

---

# v4.10.0

_Released 2026-07-23_

Prices everywhere now render in the shop's configured currency and follow the `locale` you set on `<go-init>`, instead of being hardcoded to EUR with German number formatting.

## Changed (behavior)

- Price formatting follows the `locale` attribute of `<go-init>`: with `locale="en"` an amount renders as `€12.50` instead of the previously hardcoded German `12,50 €`.
- The `<go-donations>` amount buttons no longer special-case CHF with automatic Swiss formatting (`CHF 12.50`); like every other price they follow the shop locale. Set `locale="de-CH"` (or another regional tag) to keep Swiss conventions.
- An invalid or unknown `locale` on `<go-init>` now logs a console warning at startup, instead of surfacing only later as broken or fallen-back price and date formatting.

## Fixed

- Cart prices (`<go-cart>` item rows, `<go-cart-subtotal-amount>`, `<go-cart-discounted-amount>`, `<go-cart-total-amount>`), the `<go-tickets-sum>` running total, and the `<go-order-breakdown>` order prices were always formatted as EUR — they now render the shop's configured currency (e.g. CHF for Swiss shops).

---

# v4.9.1

_Released 2026-07-20_

Checkout fixes: after submitting `<go-checkout-form>`, `<go-checkout-guest>`, or
`<go-checkout-user>`, the customer is now routed correctly for every payment outcome,
not only the plain redirect-URL case.

## Fixed

- Orders that need no payment step (e.g. zero-total orders) now send the customer
  straight to the shop's checkout success page. Previously the checkout dead-ended
  because no payment redirect URL was returned.
- Orders the backend reports as failed now send the customer to the checkout failure
  page instead of leaving the form stuck after submit.
- Payment providers that return a POST form descriptor instead of a redirect URL
  (e.g. Computop Paygate) are now supported: the customer is forwarded to the provider
  via an automatically submitted hidden form.
- A checkout response with no payment target at all now lands the customer on the
  checkout failure page instead of nothing happening.

---

# v4.9.0

_Released 2026-07-16_

The password-reset flow is now complete: a new `<go-set-password>` element handles the
reset-mail landing step, and `<go-password-reset>` can point the mail link back to your
own page.

## New

- `<go-set-password>` — the set-new-password form for the reset-mail landing page. Pass
  the `access-token`, `client`, and `uid` query parameters from the reset link as
  attributes; the visitor picks a new password (no current password needed) and is
  signed in automatically on success. Fires `go-success`.

  ```html
  <go-set-password id="set-password"></go-set-password>

  <script>
    var params = new URLSearchParams(location.search)
    if (params.get('reset_password') === 'true') {
      var el = document.getElementById('set-password')
      el.setAttribute('access-token', params.get('access-token'))
      el.setAttribute('client', params.get('client'))
      el.setAttribute('uid', params.get('uid'))
    }
  </script>
  ```

- `redirect-url` attribute on `<go-password-reset>` — where the reset-mail link sends
  the visitor back to (the page hosting `<go-set-password>`). Must be on your shop's
  domain. Without it the shop's configured password-reset page is used, falling back to
  the shop root.

---

# v4.8.2

_Released 2026-07-16_

Day-ticket fix: day tickets in `<go-ticket-selection>` now resolve their entry time individually, so every bookable day ticket is shown and reserved at its own time.

## Fixed

- Day tickets rendered by the `ticket:day`, `event:admission:day`, and `events:admission:day` filters now derive their entry time from their own capacity instead of a single time taken from the first quota. Previously, when day quotas keyed capacity at different times, some bookable day tickets were wrongly hidden and others were added to the cart with the wrong entry time. Sold-out day tickets (no remaining capacity) are still hidden.

---

# v4.8.1

_Released 2026-07-16_

Form-feedback fixes: stale error and success messages in `<go-form>`-based forms no longer linger across submits or coupon redemptions.

## Fixed

- Form-level API error messages (the `.go-error-feedback-api-errors` list) from a
  previous failed submit are now cleared when the form is submitted again with valid
  input. Previously only per-field errors were reset, so a stale form-level error could
  stay visible next to a fresh success message.
- A success message from a previous submit (`.go-success-feedback`) is now cleared when
  the form is re-submitted, instead of remaining visible while the new submission is
  still in flight or has failed.
- `<go-coupon-redemption>`: when a coupon token that was typed but not submitted is
  applied automatically at checkout and succeeds, an error message left over from an
  earlier failed attempt is now cleared instead of lingering next to the emptied field.

---

# v4.8.0

_Released 2026-07-15_

Annual-ticket personalization forms can now collect a date of birth.

## New

- `dateOfBirth` field key for `<go-field>` — a birth-date input for annual-ticket
  personalization, submitted as the customer `date_of_birth` param. Renders the same
  datepicker as `startAt`, uses `autocomplete="bday"`, and validates an ISO date
  (`YYYY-MM-DD`). Use it inside `<go-personalization-form>`:
  `<go-field key="dateOfBirth" required></go-field>`.

## Fixed

- The `language` field no longer errors when it renders before the shop's locales have
  loaded — it shows an empty option list until they arrive.

---

# v4.6.2

_Released 2026-07-14_

Accessibility fix: the quantity control on flat-price event lines now carries a proper accessible name.

## Fixed

- The quantity control on flat-price event lines in `<go-cart>` and `<go-tickets>` now
  has an accessible name derived from the event title — plus the time, and the audience
  for scaled-price rows (e.g. `Öffentliche Führung - 12:00`). Previously these lines
  carried an empty title, so the stepper (and the legacy `<select>` when `quantityStepper`
  is `false`) rendered with no accessible name, which screen readers and accessibility
  audits flagged as an unlabeled control.

---

# v4.6.1

_Released 2026-07-14_

`<go-order>` now resets the shopping session whenever it switches to a new order, not
only when the page first loads.

## Fixed

- `<go-order>` empties the cart and ends a guest session again whenever its `token`
  attribute changes to a new order. Previously this only happened on the initial mount,
  so in single-page shops that keep `<go-order>` mounted, a follow-up purchase could
  land on the confirmation view with the previous cart items still present.

---

# v4.6.0

_Released 2026-07-14_

A fourth `go.api` endpoint — `go.api.getCustomerMemberships()` — lists the signed-in
customer's memberships from your own page scripts. Service-voucher redemption (a
barcode that grants a specific free ticket, such as an annual pass) now stays
consistent through cart edits, reloads, and checkout.

## New

- `go.api.getCustomerMemberships()` — fetches the signed-in customer's memberships
  (`/api/v4/customer/memberships`, not paginated). Resolves to one of:
  - `{ memberships: [...] }` when a customer is signed in — each membership carries
    `title`, `membership_type_id`, `membership_type_name`, `ticket_name`, `valid_from`,
    and `valid_until`,
  - an object carrying an `error` key when nobody is signed in,
  - `undefined` when the shop could not fetch.

  ```javascript
  const res = await go.api.getCustomerMemberships()
  if (res?.memberships) {
    res.memberships.forEach(m => console.log(m.membership_type_name, m.valid_from, m.valid_until))
  }
  ```

  Same auth contract and ~5 second result cache as the other `go.api` endpoints.

## Fixed

- Redeeming a service-voucher barcode now creates a fixed quantity-1 grant line that
  never merges with a paid ticket for the same product or with a second voucher;
  re-entering the same code is a no-op instead of stacking a second free ticket the
  voucher cannot cover.
- Removing a redeemed voucher — via its coupon or by removing the granted line —
  clears both together, so a free ticket is no longer left orphaned in checkout with
  a dangling coupon.
- A voucher-granted line shows a fixed count; its quantity can no longer be edited
  (the voucher binds to exactly one ticket).
- A €0 voucher grant stays free — a cart discount can no longer re-price it above zero.
- An unrecognized, voided, or already-redeemed voucher barcode now surfaces the coupon
  error instead of breaking the cart or being accepted from a stale lookup.
- A redeemed voucher survives a page reload — the restored cart keeps the grant linked
  to its coupon, so it can still be removed cleanly.

---

# v4.5.0

_Released 2026-07-13_

Checkout is now two auth-specific components you gate yourself with `go-if`: a guest
flow and a signed-in flow. Sign-in state is reactive and readable from `go-if`.

## New

- `<go-checkout-guest>` — standalone guest checkout: collects the identity fields
  (`firstName`, `lastName`, `email`, `confirmEmail`, `acceptTerms`, `paymentMode`),
  creates a guest account on submit, then checks out. Render it for signed-out visitors.
- `<go-checkout-user>` — standalone signed-in checkout: only `acceptTerms` and
  `paymentMode`, straight to checkout with no guest signup. Render it for authenticated
  customers.
- `<go-if>` exposes the current auth state as `data.auth.isAuthenticated`,
  `data.auth.isLoggedIn`, and `data.auth.isGuest`, so you pick which checkout to show:

  ```html
  <go-if when="!data.auth.isLoggedIn">
    <go-checkout-guest></go-checkout-guest>
  </go-if>

  <go-if when="data.auth.isLoggedIn">
    <go-checkout-user></go-checkout-user>
  </go-if>
  ```

- `forms.checkoutUser.beforeSubmit` config hook — runs before the payment redirect on
  the signed-in flow, mirroring the existing `forms.checkoutGuest.beforeSubmit`.

## Changed (behavior)

- Sign-in state is now reactive: content gated on auth (e.g. via `go-if`) updates live
  on sign-in / sign-out with no page reload. An expired token now reports as signed-out
  (and is cleared from storage) instead of lingering.

## Deprecated

- `<go-checkout-form>` is kept as a backward-compatible alias of `<go-checkout-guest>`
  (identical guest flow, `custom` included). Prefer `<go-checkout-guest>` for new
  integrations and pair it with `<go-checkout-user>` behind `go-if`.

---

# v4.4.0

_Released 2026-07-13_

A third `go.api` endpoint: `go.api.getCustomerAddresses()` lists the signed-in customer's
saved addresses from your own page scripts.

## New

- `go.api.getCustomerAddresses()` — fetches the signed-in customer's saved addresses
  (`/api/v4/customer/customer_addresses`, not paginated). Resolves to one of:
  - `{ customer_addresses: [...] }` when a customer is signed in — each address carries
    `adressat`, `street`, `zip`, `city`, `country_id`, and institution/invoice fields,
  - an object carrying an `error` key when nobody is signed in,
  - `undefined` when the shop could not fetch.

  ```javascript
  const res = await go.api.getCustomerAddresses()
  if (res?.customer_addresses) {
    res.customer_addresses.forEach(a => console.log(a.adressat, a.street, a.zip, a.city))
  }
  ```

  Same auth contract and ~5 second result cache as the other `go.api` endpoints.

---

# v4.3.0

_Released 2026-07-13_

Programmatic guided-group-tour booking: `go.cart.addTour()` books a tour into the
cart from your own page scripts, and the booking flows through `<go-cart>`, checkout and
the `<go-order>` breakdown like any other product.

## New

- `go.cart.addTour(options)` — adds a guided-group-tour booking to the cart from your
  own scripts, for shops that book tours outside `<go-ticket-selection>`. Returns a
  `Promise<string>` (the new cart line's `uuid`). **Every call adds a new line** — identical
  options create two bookings; keep the `uuid` to deduplicate or remove a line yourself.

  ```javascript
  const uuid = await go.cart.addTour({
    id: 42,
    time: '2026-07-22T13:00:00+02:00',
    participants: 12,
    languageId: 1,
    totalPriceCents: 18000,
    title: 'Highlights Tour',
  })
  ```

  - **You supply the price.** The cart endpoint does not price tours — `totalPriceCents`
    (base + all mandatory surcharges, from `GET /api/v4/tours/:id/prices`) is what the cart
    shows, and a wrong total is rejected at checkout, not silently accepted.
  - `languageId` is required; scale-priced tours also require `quantities` (which must sum
    to `participants`), and mandatory `surcharges` must be included.
  - Unlike other `go.api` methods, `go.cart.*` is stubbed by the snippet, so bookings
    can be **queued before the bundle loads**. A queued call is fire-and-forget (no returned
    `uuid`, errors go to the console); call `addTour` after load when you need either. Update
    your pasted snippet to pick up `go.cart`.

  The booking renders as a cart line (participant count, date/time, custom fields) and in the
  post-checkout order breakdown, with an iCal link.

- Live integrator demos are published with the documentation site at
  [`/demos`](https://webcomponents.platform.gomus.de/demos/) — including an `addTour`
  walkthrough (real tours, server-computed prices, real checkout against the edge sandbox).

---

# v4.2.0

_Released 2026-07-09_

A new single-field form web component for activating a shop membership by email.

## New

- `<go-membership-activation>` — a headless form that activates a customer's membership
  for the online shop. The visitor enters the email address used for their membership
  personalization and submits; on success the component dispatches a bubbling
  `go-success` event. A non-matching email surfaces a generic error through
  `<go-errors-feedback>` and does not dispatch `go-success`. Renders a single required
  `email` field plus submit by default; pass the `custom` attribute to supply your own
  layout (`<go-field key="email" required>`, `<go-success-feedback>`,
  `<go-errors-feedback>`, `<go-submit>`) while the component keeps owning submission and
  validation. Standalone — no required parent.

---

# v4.1.1

_Released 2026-07-09_

Checkout now works on shops configured with a single payment mode, and payment modes without an icon show a readable label.

## Fixed

- `<go-checkout-form>` (and any `<go-form>` using the `paymentMode` field) could not be submitted on a shop that offers exactly one payment mode. The single mode is auto-selected and its radio hidden, but its value was never applied to the field, so the required validation always failed and no order was ever sent. The single mode is now selected for real and checkout proceeds without the customer having to interact with the (hidden) payment control.
- A payment mode that has no icon configured now renders its name as a visible label instead of an empty, unlabelled radio, so it stays selectable when more than one mode is available.

---

# v4.0.0

_Released 2026-07-08_

Adds **Mantelticket** (bundle-ticket) support — `<go-ticket-selection>` and `<go-cart>` now let a visitor compose a bundle from its sub-tickets — fixes a shared-quota over-add, and unifies the quantity control markup (one hook for the legacy `<select>`, breaking its old per-surface classes).

## New

- **Mantelticket support** — when the backend serves a ticket that wraps sub-tickets, `<go-ticket-selection>` and `<go-cart>` render an editable row per sub-ticket beneath the bundle line, so the visitor picks the mix (e.g. 2 adults + 1 child). Checkout sends **one** order item carrying the chosen composition. No new markup is required — it renders automatically for bundle tickets.
- Stylable sub-ticket markup: `.go-sub-tickets` (the row container) and `.go-sub-ticket` (each row), with state classes `.is-fixed` (a sub fixed at one quantity), `.is-empty` (a sub set to 0), and `.is-preview` (read-only cart). Inner parts: `.go-sub-ticket-title`, `.go-sub-ticket-description`, `.go-sub-ticket-quantity`.

## Changed (behavior)

- Sub-ticket rows use the same quantity control as ticket rows and cart lines: the accessible `− qty +` stepper by default, or the legacy `<select>` with `go.config({ quantityStepper: false })`. Unlike ticket rows, a sub-ticket row enforces its `min_persons` as a hard bottom on both controls — only a sub with a minimum of `0` can be deselected from the mix.

## Fixed

- Shared-quota **over-add**: a quantity selector now subtracts tickets of the same type already in the cart — and sibling lines sharing the quota — from the amount it offers. Previously the selector re-offered the full quota on top of what the cart already held, so a visitor could select more than a shared contingent allowed and the whole order was rejected at checkout.

## Breaking → migration

### Legacy quantity `<select>` classes unified to `.go-quantity-select`

The quantity control is now one shared component everywhere (ticket rows, cart lines, sub-ticket rows). When the legacy `<select>` is enabled via `go.config({ quantityStepper: false })`, it renders as `.go-quantity-select` on every surface — the old per-surface hooks `.go-tickets-item-select` and `.go-cart-item-select` no longer match. (Scope styles with the surrounding markup if a surface needs its own look.) The select's accessible name is now the product / sub-ticket title instead of the generic edit label.

Before:

```css
.go-tickets-item-select {
  /* … */
}
.go-cart-item-select {
  /* … */
}
```

After:

```css
.go-quantity-select {
  /* … */
}
/* per-surface, when needed: */
.go-tickets-item-quality .go-quantity-select {
  /* … */
}
.go-cart-item-count .go-quantity-select {
  /* … */
}
```

---

# v3.12.0

_Released 2026-07-07_

A new `go.api` namespace on the `window.go` integrator interface exposes curated gomus
API endpoints to your own page scripts. The first endpoints: `go.api.getCustomer()`
resolves the signed-in customer, `go.api.getOrders()` lists their order history with
pagination.

## New

- `window.go.api` — an integrator scripting API for calling curated gomus endpoints from
  your own JavaScript. All methods return promises. Unlike `go.init` / `go.config`, api
  calls are **not** queued by the snippet: `go.api` exists only after the library bundle
  has loaded, so call it from event handlers or guard with `window.go?.api` first.

- `go.api.getCustomer()` — fetches the currently signed-in customer
  (`/api/v4/auth/validate_token`). It resolves to one of:
  - `{ success: true, data: <customer> }` when a customer is signed in,
  - an object carrying an `error` key when nobody is signed in,
  - `undefined` when the shop could not fetch (not initialized, or the request failed).

  ```javascript
  const res = await go.api.getCustomer()
  if (res?.success) {
    console.log('signed in as', res.data.email)
  }
  ```

  Behavior notes:
  - **Reflects the components' own auth, not the browser session.** When there is no
    local sign-in token (empty `go-auth` storage), the call resolves the not-signed-in
    shape **without hitting the backend** — so a same-origin session cookie cannot
    authenticate the request and make a signed-out visitor look signed in.
  - A call made while `go.init()` is still in flight waits for it to finish.
  - A call made without any prior `go.init()` rejects with a clear
    `[go.api] Shop not initialized` error.
  - The result is cached for up to 5 seconds — a call made right around signing in (e.g.
    via `<go-sign-in>`) may return a briefly stale result.

- `go.api.getOrders({ page, per_page })` — fetches the signed-in customer's order
  history (`/api/v4/orders`), paginated. Resolves to one of:
  - `{ orders: [...], meta: { total_count, page, per_page } }` when a customer is
    signed in — `meta` is what you build a pager from,
  - an object carrying an `error` key when nobody is signed in,
  - `undefined` when the shop could not fetch.

  ```javascript
  const PER_PAGE = 5
  const res = await go.api.getOrders({ page: 1, per_page: PER_PAGE })
  if (res?.orders) {
    const totalPages = Math.ceil(res.meta.total_count / PER_PAGE)
    console.log(`page 1 of ${totalPages}`, res.orders)
  }
  ```

  Behavior notes:
  - Same auth contract as `getCustomer()`: no local sign-in token → resolves the
    not-signed-in shape without hitting the backend; no prior `go.init()` → rejects.
  - Each `page` / `per_page` combination is cached independently for up to 5 seconds,
    so flipping back to an already-loaded page is instant and costs no request.

---

# v3.11.0

_Released 2026-07-06_

A new `go.api` namespace on the `window.go` integrator interface exposes curated gomus
API endpoints to your own page scripts. The first endpoint, `go.api.getCustomer()`,
resolves the signed-in customer.

## New

- `window.go.api` — an integrator scripting API for calling curated gomus endpoints from
  your own JavaScript. All methods return promises. Unlike `go.init` / `go.config`, api
  calls are **not** queued by the snippet: `go.api` exists only after the library bundle
  has loaded, so call it from event handlers or guard with `window.go?.api` first.

- `go.api.getCustomer()` — fetches the currently signed-in customer
  (`/api/v4/auth/validate_token`). It resolves to one of:
  - `{ success: true, data: <customer> }` when a customer is signed in,
  - an object carrying an `error` key when nobody is signed in,
  - `undefined` when the shop could not fetch (not initialized, or the request failed).

  ```javascript
  const res = await go.api.getCustomer()
  if (res?.success) {
    console.log('signed in as', res.data.email)
  }
  ```

  Behavior notes:
  - **Reflects the components' own auth, not the browser session.** When there is no
    local sign-in token (empty `go-auth` storage), the call resolves the not-signed-in
    shape **without hitting the backend** — so a same-origin session cookie cannot
    authenticate the request and make a signed-out visitor look signed in.
  - A call made while `go.init()` is still in flight waits for it to finish.
  - A call made without any prior `go.init()` rejects with a clear
    `[go.api] Shop not initialized` error.
  - The result is cached for up to 5 seconds — a call made right around signing in (e.g.
    via `<go-sign-in>`) may return a briefly stale result.

---

# v3.10.1

_Released 2026-07-02_

Fixes stale capacity in `<go-ticket-selection>` when the cart changes on the same page.

## Fixed

- `<go-ticket-selection>`: ticket rows and the timeslot picker now refresh their available capacity live when the cart changes. Previously, on a page embedding the selection next to `<go-cart>`, editing or removing a cart item never re-derived the selection's capacity: a row that went booked-out stayed at quantity `0` even after the visitor freed the seats (until a date change or reload), and the timeslot picker kept showing already-consumed slots as available — and freed slots as sold-out. No markup or attribute changes — embeds need no updates.

---

# v3.10.0

_Released 2026-07-01_

Item quantities in `<go-tickets>` and `<go-cart>` are now picked with an accessible `− qty +` stepper instead of a `<select>` dropdown — on by default, with a config flag to opt back out.

## New

- `go.config({ quantityStepper })` — toggles the item quantity control library-wide. Defaults to `true` (the new stepper); set it to `false` to keep the legacy `<select>` dropdown in `<go-tickets>` and `<go-cart>`.

## Changed (behavior)

- The per-item quantity control in `<go-tickets>` and `<go-cart>` is now a `− qty +` stepper built to the WAI-ARIA spinbutton pattern: the value is an editable `role="spinbutton"` field (type a number, or use `↑` / `↓` / `Home` / `End`) and the `−` / `+` buttons disable at the available bounds. Pressing `+` from `0` jumps to the ticket's minimum party size; `−` at that minimum returns to `0`.
- In `<go-cart>`, `−` can now take a line down to `0` without removing it — the line stays in the cart at `0`, and only the ✕ button removes it. (The legacy `<select>` had no `0` option; removal was ✕-only.)

## Breaking → migration

### Quantity control markup changed from `<select>` to a stepper

`<go-tickets>` and `<go-cart>` now render the quantity control as a `− qty +` stepper by default, so the old `<select>` style hooks (`.go-tickets-item-select`, `.go-cart-item-select`) no longer match. Restyle against the new hooks, or opt back out of the stepper.

Before:

```css
.go-tickets-item-select {
  /* … */
}
.go-cart-item-select {
  /* … */
}
```

After:

```css
.go-quantity-stepper {
  /* the − qty + wrapper (role="group") */
}
.go-quantity-stepper-decrement,
.go-quantity-stepper-increment {
  /* the − and + buttons */
}
.go-quantity-stepper-value {
  /* the editable spinbutton input */
}
```

Or, drop-in (restore the old `<select>` and its classes):

```js
go.config({ quantityStepper: false })
```

---

# v3.9.0

_Released 2026-06-30_

A new opt-in per-ticket info button: a `<go-ticket-segment>` can now fetch and show
each ticket's extra content — such as a reduction reason — behind an accessible toggle.

## New

- `<go-ticket-segment>` gains a `with-content` attribute — an opt-in per-ticket info
  button for any segment that loads standard tickets: the `ticket:*` filters
  (`ticket:timeslot`, `ticket:day`, `ticket:annual`) and the event-admission filters
  (`event:admission`, `event:admission:day`, `event:admission:timeslot`, and their
  `events:` multi-date variants). The price filters (`event:price`, `events:price`)
  are excluded — those tickets carry no content. When a ticket carries a reduction
  reason, the row renders an accessible toggle button (`button.go-ticket-info-icon`,
  with `aria-expanded` / `aria-controls`) that expands a panel showing the translated
  reason. Off by default — no extra request is made unless you add the attribute, and
  the content is best-effort, so a failed fetch simply renders no info buttons and
  never blanks the ticket list.

---

# v3.8.3

_Released 2026-06-30_

Loading the components under a strict Content Security Policy no longer triggers a violation — you no longer need `'unsafe-eval'` in your `script-src`.

## Fixed

- Embedding the components on a page with a strict CSP (`script-src` without `'unsafe-eval'`) no longer raises a `securitypolicyviolation`. The bundle previously probed for runtime code evaluation as it loaded, which strict policies reported as a violation; it no longer does. If `'unsafe-eval'` was in your `script-src` only for the gomus components, you can remove it.

---

# v3.8.2

_Released 2026-06-22_

Fixes an `event:admission` segment listing tickets that don't belong to the event.

## Fixed

- `event:admission`: the segment now offers **only the selected event's own admission tickets**. Previously its product loader fetched every bookable shop ticket valid that day (other events, general admission), so an unrelated ticket sharing the event's timeslot could appear in the segment — and could be added to the cart as if it admitted to the event. The loader now scopes its request to the event's tickets, matching the timeslot picker and the `event:admission:day` / `event:admission:timeslot` filters. No markup or attribute changes — embeds need no updates.

---

# v3.8.1

_Released 2026-06-22_

Fixes the timeslot picker showing slots that belong to a different ticket segment or selection on the page.

## Fixed

- `<go-timeslots>`: the picker no longer shows timeslots that belong to another segment or to a different `<go-ticket-selection>` on the page. Previously, when a selection combined a timeslot segment with a day-ticket segment (e.g. an audio guide), the day ticket's quota — typically a single slot at midnight — surfaced in the timeslot picker as a bogus selectable time; slots from a second selection or a previous page could leak in the same way. The picker now shows only the timeslots loaded for that selection. No markup or attribute changes — embeds need no updates.

---

# v3.8.0

_Released 2026-06-22_

Gift-card vouchers (Wertgutschein) can now be redeemed in the cart, and their credit is deducted from the amount left to pay.

## New

- `<go-coupon-redemption>` now redeems **Wertgutschein** (value-voucher) codes — gift-card credit applied toward the cart total — in addition to action tokens and service vouchers.

## Changed (behavior)

- Cart totals now account for value-voucher credit: `<go-cart-total-amount>` shows the amount left to pay after subtracting any redeemed Wertgutschein balance, and that credit is included in `<go-cart-discounted-amount>`.
- A value voucher always renders active in `<go-cart-coupons>` (never `go-cart-coupon-inactive`), because it is applied client-side and the backend never echoes it back.
- `go-submit` no longer fires when a coupon redemption fails. An invalid code now blocks checkout — `<go-coupon-redemption>` shows the error inline and the cart stays put. (Previously `go-submit` fired with `detail.ok === false`, leaving each integrator to detect and abort.)

---

# v3.5.0

_Released 2026-06-15_

Fixes a deep-link dead end in `<go-ticket-selection>` and a wrong-day bug in cart and order dates for visitors outside Central European Time, and reflects `selected-timeslot` back to the DOM attribute.

## Changed (behavior)

- `<go-ticket-selection>` now reflects `selected-timeslot` back to the DOM attribute as the selection changes — it updates when a timeslot is picked and clears when the visitor changes the day (parity with `selected-date`). Read the live selection via `el.getAttribute('selected-timeslot')`.

## Fixed

- `<go-ticket-selection>`: a deep-linked `selected-timeslot` was silently re-applied after the visitor picked a different day, flipping the ticket section visible and filtering the new day's tickets against the previous day's slot — stranding the visitor on a visible-but-empty ticket list until reload. The slot is now cleared on a day change, so the ticket section stays hidden until a timeslot for the new day is picked.
- Cart lines and the order confirmation now show the visit date in the museum's timezone (Europe/Berlin). Previously the date was formatted in the visitor's browser timezone while the time stayed pinned to Berlin, so visitors outside Central European Time could see a day that disagreed with the time shown next to it (e.g. an 08:30 slot showing the previous day).

---

# v3.4.0

_Released 2026-06-15_

Documentation and tooling release — no changes to the `<go-*>` components themselves.

## Fixed

- Documentation examples corrected: the cart event listener uses `event.detail` (not `event.details`); the password component is `<go-profile-password>` (the doc previously showed a non-existent tag name); the checkout-form custom example uses `<go-submit>` (not a non-existent `<go-submit-button>`).
- The `<go-sign-in>` documentation now covers the `custom` attribute and the `go-success` event (both available since `v1.1.0`) alongside styling, nesting, and `<go-if>` usage.

---

# v3.3.4

_Released 2026-06-08_

Patch release fixing a blank title on scaled event tickets.

## Fixed

- Scaled event ticket titles now render correctly in `<go-tickets>`. The event name was previously blank for any `event:price` ticket backed by a scale price; it now displays as intended.

---

# v3.3.3

_Released 2026-06-04_

Fixes timeslot availability state: slots that were never offered (zero total capacity) are now correctly distinguished from sold-out slots.

## New

- `<go-timeslots>` gains an `is-unavailable` class on slots whose total capacity is 0 — slots that were never offered, as opposed to slots that sold out. Style it independently of `is-sold-out` if needed.

## Fixed

- `<go-timeslots>` previously marked slots with zero total capacity as `is-sold-out`. They are now marked `is-unavailable` instead — `is-sold-out` is reserved for slots that had capacity and are now exhausted.

## Changed (behavior)

- On `<go-timeslots>`, `is-sold-out` is no longer applied to slots whose total capacity is 0. If your CSS targets `.go-timeslot.is-sold-out` to suppress these slots, add a matching rule for `.go-timeslot.is-unavailable`.

---

# v3.3.2

_Released 2026-06-03_

Patch fixing a sold-out false positive in `<go-timeslots>` when an unrelated ticket type had zero capacity.

## Fixed

- A timeslot could appear sold out in `<go-timeslots>` when one ticket type on that slot
  had zero remaining capacity, even if other ticket types still had availability. The slot
  is now shown as bookable whenever any of its ticket types can still be booked.

---

# v3.3.1

_Released 2026-06-02_

Patch release removing two components that were unintentionally included in the production bundle.

## Fixed

- `<go-mainnav>` and `<gomus-paypal>` are no longer registered by the bundle. Both were accidentally bundled in v3.3.0 and have been removed; they are not part of the supported integration surface.

---

# v3.3.0

_Released 2026-06-02_

Adds `<go-withdrawal-form>` — a ready-made form for customers to submit an order-cancellation (withdrawal) request.

## New

- `<go-withdrawal-form>` — renders a withdrawal request form collecting the customer's first name, last name, email address, order number, and an optional note. Submits to the gomus withdrawal endpoint and dispatches `go-success` on a 2xx response.
- `custom` attribute on `<go-withdrawal-form>` — suppresses the default field layout; compose your own children (`<go-field>`, `<go-submit>`, `<go-success-feedback>`, `<go-errors-feedback>`) while the component still owns submission, validation, and event dispatching.

## Fixed

- `<go-field>` with `type="textarea"` now renders a `<textarea>` element instead of nothing. This was a prerequisite for the `withdrawalNote` field in `<go-withdrawal-form>` but also affects any custom form that uses a textarea field.

---

# v3.2.0

_Released 2026-06-02_

Security fix: ticket descriptions are now sanitized before rendering.

## Fixed

- Ticket descriptions rendered inside `[data-go-tickets-description]` are now
  sanitized with DOMPurify — `<script>` tags and inline event handlers (`onerror`,
  `onclick`, etc.) are stripped. Safe formatting markup (`<p>`, `<strong>`, `<em>`,
  `<img>` without handlers) is preserved.

---

# v3.1.1

_Released 2026-05-26_

Patch release: stale cart items are now reliably purged on page load regardless of ticket type.

## Fixed

- Day tickets and event tickets whose date has passed are now removed from the persisted cart on page load, instead of reappearing as stale items. Previously only timeslot tickets were evicted; day and event tickets with a past date survived across sessions.

---

# v3.1.0

_Released 2026-05-26_

Coupon codes are now normalized to uppercase on entry, and cross-tab auth sync fires immediately instead of with up to a one-second delay.

## Changed (behavior)

- `<go-coupon-redemption>` now stores coupon codes as uppercase — a user who types
  `promo2024` will have `PROMO2024` recorded in the cart. The backend treats codes as
  case-insensitive, so this is transparent for most users, but any code displayed back
  to the user (e.g. via `<go-if>` or a custom summary) will appear in uppercase.

## Fixed

- Cross-tab authentication sync now fires immediately when another tab signs in or
  out, instead of waiting up to one second. No markup change required.

---

# v3.0.0

_Released 2026-05-26_

`<go-cart>` is now a composable shell: you assemble the cart from subcomponents instead of one self-rendering tag. Coupon styling hooks were renamed, and `<go-if>` can read the cart projection.

## New

- `<go-cart-items>`, `<go-cart-coupons>`, `<go-cart-subtotal-amount>`, `<go-cart-discounted-amount>`, `<go-cart-total-amount>` — place these as children of `<go-cart>` to compose the cart layout yourself. Each renders one slice and renders nothing when its data is absent (an empty coupon list or a zero discount stays empty).
- `<go-if>` placed inside `<go-cart>` exposes the cart projection as `data.cartView`, with fields `isDiscounted` (true when a coupon reduced the total), `subtotalPriceCents`, `totalPriceCents`, and `discountedAmountCents`. Use it to show rows conditionally, e.g. `data.cartView.isDiscounted`.
- `<go-cart>` dispatches a `go-submit` event on its own host when an inner `<go-submit>` is clicked. Before dispatching it flushes any pending `<go-coupon-redemption>` so an unsubmitted token is applied first; `event.detail.ok === false` signals a coupon was rejected. The cart does not navigate on its own — wire the next step in your listener.

## Changed (behavior)

- Coupon codes are validated on `go-after-validation`, not only on form submit. A user who enters a bad coupon alongside a missing required field now sees the invalid-coupon error immediately, instead of only after fixing the field and resubmitting.
- Coupons the backend ignores now render with the `go-cart-coupon-inactive` class on their row, so you can grey out or strike through coupons that did not apply.

## Breaking → migration

### `<go-cart>` is now a composable shell

`<go-cart></go-cart>` no longer renders the standard layout on its own — it coordinates subcomponents you place inside it. There is no drop-in attribute; compose the subcomponents you need.

Before:

```html
<go-cart></go-cart>
```

After:

```html
<go-cart>
  <go-cart-items></go-cart-items>
  <go-cart-coupons></go-cart-coupons>
  <go-cart-subtotal-amount></go-cart-subtotal-amount>
  <go-cart-discounted-amount></go-cart-discounted-amount>
  <go-cart-total-amount></go-cart-total-amount>
</go-cart>
```

### Coupon row classes renamed

Coupon rows are no longer rendered as cart-item rows. Update your CSS selectors: the row, the code label, and the remove button each have dedicated classes, and the remove button also carries the shared `.go-cart-remove` class (used by item and coupon remove buttons alike).

Before:

```css
.go-cart-item.go-cart-coupon-inactive {
} /* inactive coupon row */
.go-cart-item-title {
} /* coupon code (shared with item titles) */
.go-cart-item-remove button {
} /* coupon remove button */
```

After:

```css
.go-cart-coupon {
} /* coupon row */
.go-cart-coupon.go-cart-coupon-inactive {
} /* coupon the backend ignored */
.go-cart-coupon-code {
} /* coupon code label */
.go-cart-coupon-remove {
} /* coupon remove button (also carries .go-cart-remove) */
```

---

# v3.0.0-next.3

_Released 2026-05-21_

Preview release on the `next` channel. This increment drops the short-lived `default`
attribute on `<go-cart>` introduced in the previous preview — you now always compose
the cart from its subcomponents — and hardens the order ticket-download view against a
missing barcode.

## Fixed

- The `<go-order>` ticket list no longer crashes rendering a sale line when a ticket has
  no barcode for a given slot; the download link is simply omitted for that entry.

## Breaking → migration

### `<go-cart default>` removed

The `default` attribute (shipped in `v3.0.0-next.2`) is gone. `<go-cart>` no longer
injects a standard layout — always compose the subcomponents yourself.

Before:

```html
<go-cart default></go-cart>
```

After:

```html
<go-cart>
  <go-cart-items></go-cart-items>
  <go-cart-coupons></go-cart-coupons>
  <go-cart-total-amount></go-cart-total-amount>
</go-cart>
```

---

# v3.0.0-next.2

_Released 2026-05-21_

Preview release on the `next` channel — no integration-facing changes since v3.0.0-next.1.

---

# v3.0.0-next.1

_Released 2026-05-11_

Preview release on the `next` channel — the first cut of the v3.0.0 composable-cart rewrite. `<go-cart>` becomes a shell you fill with subcomponents instead of one self-rendering tag, coupon styling hooks are renamed, and `<go-if>` can read the cart projection.

## New

- `<go-cart-items>`, `<go-cart-coupons>`, `<go-cart-subtotal-amount>`, `<go-cart-discounted-amount>`, `<go-cart-total-amount>` — place these as children of `<go-cart>` to compose the cart layout yourself, in any order. Each renders one slice and renders nothing when its data is absent (an empty coupon list, or a zero discount, stays empty rather than printing `0,00 €`).
- `<go-cart>` gains a `default` attribute — `<go-cart default>` injects the standard subcomponents (items, coupons, total) when it has no children, so existing single-tag usage keeps working.
- `<go-if>` placed inside `<go-cart>` exposes the cart projection as `data.cartView`, with fields `isDiscounted` (true when a coupon reduced the total), `subtotalPriceCents`, `totalPriceCents`, and `discountedAmountCents`. Use it to show rows conditionally, e.g. `data.cartView.isDiscounted`.

## Changed (behavior)

- Coupon codes are validated on `go-after-validation`, not only on form submit. A user who enters a bad coupon alongside a missing required field now sees the invalid-coupon error immediately, instead of only after fixing the field and resubmitting.
- Coupons the backend ignores now render with the `go-cart-coupon-inactive` class on their row, so you can grey out or strike through coupons that did not apply.

## Fixed

- A coupon token typed into `<go-coupon-redemption>` but not submitted is now flushed before checkout, instead of being silently dropped — the discount is applied, or an invalid token aborts checkout with the error surfaced on the form and the typed value left intact for correction.

## Breaking → migration

### `<go-cart>` is now a composable shell

`<go-cart></go-cart>` no longer renders the standard layout on its own — it coordinates subcomponents you place inside it. Compose the subcomponents you need, or add the `default` attribute as a drop-in.

Before:

```html
<go-cart></go-cart>
```

After:

```html
<go-cart>
  <go-cart-items></go-cart-items>
  <go-cart-coupons></go-cart-coupons>
  <go-cart-subtotal-amount></go-cart-subtotal-amount>
  <go-cart-discounted-amount></go-cart-discounted-amount>
  <go-cart-total-amount></go-cart-total-amount>
</go-cart>
```

Or, drop-in:

```html
<go-cart default></go-cart>
```

### Coupon row classes renamed

Coupon rows are no longer rendered as cart-item rows. Update your CSS selectors: the row, the code label, and the remove button each have dedicated classes, and the remove button also carries the shared `.go-cart-remove` class (used by item and coupon remove buttons alike).

Before:

```css
.go-cart-item.go-cart-coupon-inactive {
} /* inactive coupon row */
.go-cart-item-title {
} /* coupon code (shared with item titles) */
.go-cart-item-remove button {
} /* coupon remove button */
```

After:

```css
.go-cart-coupon {
} /* coupon row */
.go-cart-coupon.go-cart-coupon-inactive {
} /* coupon the backend ignored */
.go-cart-coupon-code {
} /* coupon code label */
.go-cart-coupon-remove {
} /* coupon remove button (also carries .go-cart-remove) */
```

---

# v2.1.1

_Released 2026-05-21_

Patch fixing a crash in the order confirmation breakdown when a ticket's barcode list is shorter than its quantity.

## Fixed

- `<go-order>` no longer crashes when rendering the ticket breakdown for an order where
  the number of barcodes returned is less than the ticket quantity — the download link
  now renders safely for each ticket row.

---

# v2.1.1-next.1

_Released 2026-05-08_

Preview release on the `next` channel — no integration-facing changes.

---

# v2.1.0

_Released 2026-05-05_

Maintenance release — no integration-facing changes.

---

# v2.0.0

_Released 2026-05-05_

The ticket-selection filter system was reworked into per-filter modules. Every filter token was renamed, the standalone `event:ticket`/`*-scaled-price` filters became the new `*:admission`/`*:price` set, a segment can now run several filters at once, and a segment without `filters` now inherits from its parent instead of erroring.

## New

- `event:admission` — sells one event's own admission tickets (Adult, Reduced, …); the time-slot capacity is scoped to that event's ticket IDs. Replaces the old `event:ticket`.
- `events:admission` — multi-event "what's on today" listing of each event's admission tickets for a selected date and time window.
- `event:admission:day` and `event:admission:timeslot` — split a single event's admission flow by ticket type: day tickets vs timed-entry tickets. Pair them in two `<go-ticket-segment>`s when an event sells both.
- `events:admission:day` and `events:admission:timeslot` — the same day/timed split for the multi-event listing.
- `<go-ticket-segment filters="a,b">` accepts multiple comma-separated filter tokens — it runs each filter in parallel and merges the resulting tickets into one segment.
- `<go-ticket-segment>` may now omit `filters` entirely to inherit the tokens from the parent `<go-ticket-selection filters="…">`.

## Changed (behavior)

- A `<go-ticket-segment>` with no `filters` attribute now inherits the parent `<go-ticket-selection>` filters instead of throwing (see Breaking).
- Unknown filter tokens are now skipped with a console warning that lists the valid filter names, rather than silently doing nothing. This applies to both `<go-ticket-selection filters>` and `<go-ticket-segment filters>`.

## Deprecated

- The `mode` attribute on `<go-ticket-selection>` is deprecated and ignored; setting it logs a deprecation warning. Drive everything through `filters` instead (e.g. `filters="ticket:timeslot"`).

## Breaking → migration

### All ticket filter tokens were renamed

The flat/scaled-price split filters were dropped and every token was renamed to a namespaced form. Rename the tokens in both `<go-ticket-selection filters="…">` and `<go-ticket-segment filters="…">`. The mapping:

| Before                | After             |
| --------------------- | ----------------- |
| `timeslot`            | `ticket:timeslot` |
| `day`                 | `ticket:day`      |
| `annual`              | `ticket:annual`   |
| `event:ticket`        | `event:admission` |
| `event:scaled-price`  | `event:price`     |
| `events:scaled-price` | `events:price`    |

Before:

```html
<go-ticket-selection filters="timeslot" ticket-ids="12">
  <go-tickets>
    <go-ticket-segment filters="timeslot"></go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

After:

```html
<go-ticket-selection filters="ticket:timeslot" ticket-ids="12">
  <go-tickets>
    <go-ticket-segment filters="ticket:timeslot"></go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

### `event:ticket` is now `event:admission`

The single-event admission filter was renamed and now scopes time-slot capacity to the event's own ticket IDs.

Before:

```html
<go-ticket-selection filters="event:ticket" event-ids="258">
  <go-tickets>
    <go-ticket-segment filters="event:ticket"></go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

After:

```html
<go-ticket-selection filters="event:admission" event-ids="258">
  <go-tickets>
    <go-ticket-segment filters="event:admission"></go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

### A `<go-ticket-segment>` without `filters` no longer errors

Previously a `<go-ticket-segment>` with no `filters` attribute threw `filters is required`. It now inherits the parent `<go-ticket-selection>` filters. If you relied on the error to catch a missing attribute, set the segment filters explicitly; if you want inheritance, you can now drop the attribute.

Before:

```html
<!-- threw: "filters is required" -->
<go-ticket-selection filters="ticket:timeslot" ticket-ids="12">
  <go-tickets>
    <go-ticket-segment></go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

After:

```html
<!-- inherits ticket:timeslot from the parent -->
<go-ticket-selection filters="ticket:timeslot" ticket-ids="12">
  <go-tickets>
    <go-ticket-segment></go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

---

# v1.57.4

_Released 2026-06-08_

Fixes a rendering bug where scaled-price event ticket rows showed a blank event name.

## Fixed

- Scaled-price ticket rows now display the event name in the `.go-tickets-item-title-event-title` span. Previously the span rendered empty (showing only ` - HH:MM`) because the title was read from a non-existent property; it now reads the correct value from the API response.

---

# v1.57.3

_Released 2026-06-05_

Stale cart and seat-availability data persisted across sessions is now automatically discarded on load.

## Fixed

- Cart items and coupon codes stored in the browser are now expired after 15 minutes. A returning visitor whose stored cart is older than 15 minutes starts with a clean cart rather than seeing stale items or incorrect availability.
- Seat and quota data cached in the browser is expired by the same 15-minute window. Stale capacity no longer causes tickets to appear sold-out (or available) based on a session from a previous visit.

---

# v1.57.2

_Released 2026-06-04_

Fixes a timeslot CSS class misclassification where slots with zero total capacity were marked sold out instead of unavailable.

## Fixed

- `<go-timeslots>` now marks a timeslot with zero total capacity (a slot that never offered seats) as `.is-unavailable` rather than `.is-sold-out`. Previously both cases produced `.is-sold-out`, making it impossible to distinguish a never-available slot from one that sold out. The new `.is-unavailable` class is mutually exclusive with `.is-sold-out`.

---

# v1.57.1

_Released 2026-06-03_

Fixes a timeslot availability bug where a sold-out ticket's quota could incorrectly mark other bookable tickets' timeslots as unavailable.

## Fixed

- `<go-timeslots>` no longer shows a timeslot as sold out when only one of the tickets available at that slot is fully booked. The slot now stays selectable as long as any ticket with remaining capacity is offered at that time.

---

# v1.57.0

_Released 2026-05-04_

Annual ticket personalization gains optional photo upload support.

## New

- `<go-field key="photo">` — add this field inside `<go-personalization-form>` to collect a
  photo for each annual ticket holder. Renders as `<input type="file" accept="image/*">`.
  When the ticket sale requires a photo (`photo_mandatory`), the form uploads each image
  before finalizing; missing or failed uploads block submission and surface an error.
- After a file is selected, an image preview renders automatically below the input:
  `.go-file-preview` (the `<img>`) and `.go-file-preview-caption` (the filename) are the
  styling hooks; the wrapping `<figure>` carries `data-field-preview="photo"`.

```html
<go-annual-ticket-personalization-form token="…" ticketSaleId="…">
  <go-form form-id="ticketPersonalization" custom>
    <go-field key="startAt" required></go-field>

    <go-personalization-form>
      <go-form form-id="personalization" custom>
        <go-field key="firstName" required></go-field>
        <go-field key="lastName" required></go-field>
        <go-field key="email" required></go-field>
        <go-field key="confirmEmail" required></go-field>

        <!-- Add when photo upload is required -->
        <go-field key="photo" required></go-field>
      </go-form>
    </go-personalization-form>

    <go-submit>Submit</go-submit>
  </go-form>
</go-annual-ticket-personalization-form>
```

---

# v1.56.1

_Released 2026-04-28_

Maintenance release — no integration-facing changes.

---

# v1.56.0

_Released 2026-04-28_

Event tickets now support flat (fixed) pricing in addition to scaled pricing — both
subtypes are handled transparently by the existing `event:price` and `events:price`
filters.

## Changed (behavior)

- `event:price` and `events:price` now load both flat and scaled event tickets. A
  flat event ticket has a single fixed price per ticket; a scaled one prices by
  attribute (e.g. age group). The subtype is determined automatically from the backend
  response — no filter or markup change is required.

---

# v1.55.3

_Released 2026-04-27_

Fixes a guest-session leak: `<go-order>` now clears the guest auth state on the order confirmation page.

## Fixed

- `<go-order>` now signs out guest accounts when it mounts, so a guest session created during checkout does not persist on the order confirmation page. Logged-in users are unaffected.

---

# v1.55.2

_Released 2026-04-21_

Fixes the checkout form sending the wrong payment ID to the order API.

## Fixed

- `<go-checkout-form>` now correctly passes the selected payment mode to the order. Previously the payment mode chosen in the form was not written to the cart before checkout, so the order was submitted without it.

## Changed (behavior)

- The `beforeSubmit` callback in `<go-checkout-form>` configuration may now return a `Promise`. Previously only synchronous (`void`) callbacks were supported; async hooks are now awaited before the form submits.

---

# v1.55.1

_Released 2026-04-20_

Patch fixing an incorrect date display on annual ticket cart items.

## Fixed

- Annual tickets in the cart no longer show a date next to the ticket title. A selected date was previously carried through to the cart item even though annual tickets are not date-specific.

---

# v1.55.0

_Released 2026-04-20_

`<go-if>` now evaluates `when` expressions with a parser-based engine — no `eval` or `new Function`, so you no longer need `script-src 'unsafe-eval'` in your CSP.

## New

- `<go-if>` is now CSP-safe: `when` expressions are evaluated without `eval` or `new Function`. Remove `'unsafe-eval'` from `script-src` if `<go-if>` was the only reason it was present.
- `when` supports optional chaining (`data.formData?.language_id`), `.length` checks (`data.cart.items.length === 0`), comparisons (`===`, `!==`, `>`, `<`, `>=`, `<=`), boolean operators (`&&`, `||`, `!`), and calls to global functions (`showAlert(data)`).

## Changed (behavior)

- Expressions that use unsupported JS constructs — `new Date()`, inline arrow functions, bracket notation (`data.a?.[0]`), assignments (`a = 1`), and similar — now return `undefined` and log a console error instead of executing. If you relied on any of these forms, move the logic into a global function and call it from `when`:

```html
<go-if when="isCheckoutReady(data)">...</go-if>
```

```js
window.isCheckoutReady = data => {
  return Boolean(data?.ticketSelection?.selectedDate && data?.ticketSelection?.selectedTimeslot)
}
```

---

# v1.54.2

_Released 2026-04-17_

Patch release with two cart fixes: fewer unnecessary network requests and cross-tab
cart sync disabled.

## Changed (behavior)

- `<go-cart>` no longer synchronises cart contents across browser tabs. Previously,
  opening the shop in a second tab would update the first tab's cart via a
  `localStorage` storage event; that sync is now off. Each tab holds its own cart
  state independently.

## Fixed

- `<go-cart>` no longer calls the backend to compute a coupon projection when no
  coupons are applied. The cart renders directly from local state in that case,
  eliminating a redundant network request on every page load.

---

# v1.54.1

_Released 2026-04-16_

Patch fix for cart display when an event uses multiple scale-price tiers.

## Fixed

- When an event offers multiple scale prices (e.g. "Adult" and "Reduced"), each
  price tier now shows its correct final price in `<go-cart>`. Previously, lines
  sharing the same product ID but different scale-price tiers could not be
  distinguished, causing some tiers to display the wrong price.

---

# v1.54.0

_Released 2026-04-16_

Timeslot picker now auto-selects when only one bookable slot is available, and correctly disables unavailable slots.

## Fixed

- `<go-timeslots>` now auto-selects the single available slot and fires `go-timeslot-select` without requiring a user click — single-slot offers (common for day tickets) no longer stall the selection flow. A lone slot with zero capacity is left unselected.
- `<go-timeslots>` now marks a slot as `disabled` (and adds `.is-disabled`) whenever it is unavailable, not only when its capacity is exactly zero. The `aria-disabled` attribute follows the same rule.

---

# v1.53.0

_Released 2026-04-14_

Cart gains live coupon and action-token support: active tokens now appear as removable rows in the cart, discounted lines show the original and final price side by side, and cross-tab cart sync switches from polling to the native `storage` event.

## New

- `<go-cart>` renders each active coupon/action-token as a row in the cart list. When
  coupons are present the cart fetches a projected view from the API and reflects the
  discounted pricing automatically.
- Discounted cart lines show a strikethrough original price (`.go-cart-item-price-original`)
  and the final price (`.go-cart-item-price-discounted`) side by side. Undiscounted
  lines render only `.go-cart-item-price-discounted`.
- `<go-coupon-redemption>` now handles action tokens that apply an order-level discount
  (tokens with `value_action: ApplyOrderDiscount`), in addition to the existing
  voucher-for-ticket flow.

## Fixed

- Cross-tab cart sync now uses the browser `storage` event instead of a one-second
  polling interval — changes made in another tab are reflected immediately.
- The `go-cart-item-removed` custom event name was corrected in the documentation
  (was previously listed with a typo as `go-cart-item-remoced`).

## Breaking → migration

### `data-go-cart-*` attribute selectors removed

The `data-go-cart-header`, `data-go-cart-item`, `data-go-cart-footer`, and their
child variants (`data-go-cart-header-title`, `data-go-cart-item-price`,
`data-go-cart-item-count`, `data-go-cart-item-remove`, `data-go-cart-item-sum`,
`data-go-cart-footer-sum`, `data-go-cart-sum`, etc.) are no longer rendered. Replace
any CSS rules or JS `querySelector` calls that target these attributes with their
class equivalents.

Before:

```css
[data-go-cart-item] {
}
[data-go-cart-item-price] {
}
[data-go-cart-item-count] {
}
[data-go-cart-item-remove] {
}
[data-go-cart-item-sum] {
}
[data-go-cart-footer-sum],
[data-go-cart-sum] {
}
```

After:

```css
.go-cart-item {
}
.go-cart-item-price {
}
.go-cart-item-count {
}
.go-cart-item-remove {
}
.go-cart-item-sum {
}
.go-cart-footer-sum {
}
```

---

# v1.52.0

_Released 2026-04-13_

Adds a built-in payment mode selector to the form system and wires it into the default guest checkout flow.

## New

- `paymentMode` field key — a new built-in field type that renders a radio group of payment modes
  configured in the gomus backend. Available via `<go-field key="paymentMode">` in any custom form.
  - When only one payment mode is configured, the radio input is auto-selected and hidden so the
    user never sees it.
  - Icons for each mode (e.g. `mastercard`, `apple_pay`, `google_pay`, `paypal`) are rendered from
    the CDN when configured in the backend.

## Changed (behavior)

- `<go-checkout-form>` (guest checkout) now includes `paymentMode` as a required field. Shoppers
  are prompted to select a payment mode before submitting. If you rely on the backend's default
  payment mode being selected silently, the checkout form will now require an explicit user
  selection instead.
- The `payment_mode_id` submitted at checkout now reflects the value the user selected in the
  `paymentMode` field, falling back to the shop's configured default only when no selection has
  been made.

---

# v1.51.1

_Released 2026-03-31_

Maintenance release — no integration-facing changes.

---

# v1.51.0

_Released 2026-03-30_

Fixes `go.config` form field overrides not applying when the library loads after the config call.

## Fixed

- `go.config({ forms: { signUp: { fields: [...] } } })` now reliably updates `<go-sign-up>`'s rendered fields even when the config is applied before the library has finished loading. Previously, fields defined via `go.config` were silently ignored and the default field set was rendered instead.

---

# v1.50.1

_Released 2026-03-30_

Fixes timeslot ordering in `<go-timeslots>` when the backend returns slots in non-chronological order.

## Fixed

- `<go-timeslots>` now always renders available time slots in chronological order, regardless of the order the server returns them.

---

# v1.50.0

_Released 2026-03-26_

Improves form accessibility: error announcements are now reliably read by screen readers, and `aria-describedby` on inputs is only set when it points to real content.

## Changed (behavior)

- `<go-errors-feedback>` always renders its screen-reader live region in the DOM (previously the entire element was conditionally rendered, so screen readers could miss errors added after initial paint).
- `<go-errors-feedback>` now reflects validation state on its own host element: the `is-invalid` and `go-feedback` CSS classes, and a new `data-num-errors` attribute, are set directly on `<go-errors-feedback>` instead of on an inner `<div>`. The inner `.go-error-feedback` div and its classes no longer exist. Update any CSS that targets `.go-error-feedback` or `go-errors-feedback > div.go-feedback`.
- `aria-describedby` on `<go-field>` inputs is now omitted when there is no description and no active errors, instead of always being present with IDs that pointed to non-existent elements.
- The field error list (`<ul class="go-field-errors">`) no longer carries `role="alert"`. Error announcement for screen readers is handled exclusively by `<go-errors-feedback>`.

## Fixed

- Screen readers now reliably hear the error summary count when a form is submitted with validation errors, because the `aria-live="assertive"` paragraph is permanently in the DOM rather than being injected on error.

---

# v1.49.0

_Released 2026-03-24_

Timeslot prices in the cart now reflect per-timeslot dynamic pricing, and stale past-dated tickets are reliably cleared on page reload.

## Changed (behavior)

- When a ticket has per-timeslot dynamic pricing configured, the price shown in the cart updates to the price for the selected timeslot. Previously the cart always displayed the ticket's base price regardless of the chosen time.

## Fixed

- Timeslot tickets from a previous session were not removed from the restored cart on page reload; the past-date check was reading from the wrong field. They are now correctly discarded when their timeslot has already passed.
- Event tickets with a past date were never checked on cart restore and would linger across page reloads. They are now removed on restore alongside timeslot tickets.

---

# v1.48.0

_Released 2026-03-19_

The cart quantity selector no longer offers "0" as a choice — items can only be removed via the delete button.

## Changed (behavior)

- The quantity `<select>` inside each cart item now starts at `1`, not `0`. Selecting a quantity of zero to remove an item is no longer possible; use the remove (×) button instead.

---

# v1.47.1

_Released 2026-03-19_

Maintenance release — no integration-facing changes.

---

# v1.47.0

_Released 2026-03-17_

Donations are now available: `<go-donations>` ships in the bundle and can be embedded in shop pages.

## New

- `<go-donations>` — displays all active donation campaigns as selectable cards, lets the
  customer pick a preset or custom amount, and adds the donation to the cart. Place it in the
  checkout flow where you want the donation prompt to appear:

  ```html
  <go-donations></go-donations>
  ```

  Default styles (`.go-donation-campaign`, `.donation-selection`, `.donation-options`) are
  included in the library CSS and can be overridden in your shop stylesheet.

## Fixed

- `<go-donations>` no longer throws when the component mounts before a campaign has been
  selected — optional-chaining guards were added to the campaign accessor, so the selector
  and amount inputs render safely in their empty state.

---

# v1.46.0

_Released 2026-03-06_

`<go-if>` gains access to annual-ticket personalization state via a new `data.personalizationDetails` property.

## New

- `<go-if>` now exposes `data.personalizationDetails` when placed inside a
  `<go-annual-ticket-personalization>` context — use it in `when` expressions to
  branch on personalization state, e.g.
  `when="data.personalizationDetails.isBmcTicket"`.

---

# v1.45.0

_Released 2026-03-04_

Adds `custom` layout support to the sign-in and sign-up forms, and fixes form
configuration merging so that a `fields` override fully replaces the previous
field list instead of being deep-merged.

## New

- `<go-sign-in>` gains a `custom` attribute — opt into fully custom layout by
  providing your own child `<go-field>` / `<go-submit-button>` elements, exactly
  as `<go-checkout-form custom>` already supports.
- `<go-sign-up>` gains a `custom` attribute — same composable layout support.

## Fixed

- When `go.defineConfig({ forms: { … } })` is called with a `fields` array, the
  array now fully replaces the previously configured fields for that form instead
  of being deep-merged. Calling `defineConfig` twice for the same form no longer
  produces a union of both field lists.

---

# v1.44.0

_Released 2026-03-04_

Order breakdown adds iCal download links per item and replaces all hardcoded English labels with locale-aware translations.

## New

- `<go-order-breakdown>` now renders a `.go-order-breakdown-ical` list item per order item. When the backend provides a calendar URL for that item, it contains an anchor you can style to let the visitor add the event to their calendar.

## Changed (behavior)

- Column headers ("Count", "Product", "Price") and the total row label ("Total:") in `<go-order-breakdown>` are now driven by the shop's active locale strings instead of hardcoded English. Sites that relied on those exact English strings for CSS content selectors should verify their selectors still match.
- The "Download" and "Personalize" link labels inside `<go-order-breakdown>` are now locale-translated. The links retain their existing classes (`.go-ticket-download`, `.go-ticket-personalization`) and behavior.

---

# v1.43.0

_Released 2026-03-03_

Maintenance release — no integration-facing changes.

---

# v1.42.0

_Released 2026-03-02_

Cart item quantities are now interactive dropdowns bounded by live capacity, capacity state is preserved across page reloads and browser tabs, and the date picker calendar button is now labelled for assistive technology.

## Changed (behavior)

- Cart item quantities are now rendered as a `<select>` dropdown inside `[data-go-cart-item-count]`, replacing the static text. The available options are bounded by the seat/quota capacity for that item. In `preview` mode the quantity remains a plain `<span>`.
- Capacity data is now persisted in `localStorage` (key `go-capacity`) when seats or quotas are loaded, and is restored on page reload. Changes in one tab are reflected in other open tabs via the browser `storage` event.

## Fixed

- The minimum quantity option in the cart item dropdown no longer appears blank when the backend omits the `min` field — it defaults to `0`, allowing removal via the selector.
- The calendar open button inside the date picker now carries `aria-labelledby`, so screen readers announce the field label when the button receives focus.

---

# v1.41.0

_Released 2026-02-25_

`<go-timeslots>` now exposes a booked-out count so you can conditionally show messaging when some timeslots on the selected date are sold out.

## New

- `<go-if>` expressions can now read `data.ticketSelection.timeslotDetails?.boockedOutCount` — the number of timeslots on the currently selected date whose capacity is zero. Use it to show a notice when at least one timeslot is sold out:

  ```html
  <go-ticket-selection mode="ticket" filter="timeslot">
    <go-timeslots></go-timeslots>
    <go-if when="data.ticketSelection.timeslotDetails?.boockedOutCount > 0" then="show">
      Some timeslots are fully booked.
    </go-if>
  </go-ticket-selection>
  ```

  The value is `0` before a date is selected, and updates reactively when the selected date changes.

---

# v1.40.0

_Released 2026-02-24_

Introduces the `go` snippet interface — a queue-based bootstrap pattern that lets you load, configure, and initialize the library before the bundle has finished loading.

## New

- **`go` snippet** — a lightweight inline script you embed before the bundle. Provides `go.load()`, `go.config()`, and `go.init()` as a command queue; commands issued before the bundle is ready are replayed in order once it arrives.

  ```html
  <script>
    ;(function (w) {
      let _queue = []
      let stub = method => options => _queue.push({ method, options })
      let go = { _queue, init: stub('init'), config: stub('config') }
      go.load = function (options) {
        let s = document.createElement('script')
        s.src =
          window._go_src ??
          'https://unpkg.com/@gomusdev/web-components@' + options.version + '/dist-js/gomus-webcomponents.iife.js'
        document.head.appendChild(s)
      }
      window.go = go
    })(window)

    go.load({ version: '1.40.0' })
    go.config({ navigateTo: url => window.location.assign(url) })
    go.init({ shop: 'your-shop', api: 'api.gomus.de', locale: 'de' })
  </script>
  ```

- `go.load({ version })` — loads the bundle from the unpkg CDN. Set `window._go_src` to a full URL to override the CDN path.
- `go.config(options)` — passes configuration options (same shape as the previous `defineConfig` call; see migration below).
- `go.init({ shop, api, locale })` — connects to the gomus API and initializes the shop.

## Breaking → migration

### `window.go.defineConfig()` replaced by `go.config()`

The `window.go` object previously exposed a `defineConfig(options)` method directly (set by the bundle at load time). It is now replaced by the snippet-based `go.config(options)` method, which works both before and after the bundle loads.

Before:

```js
window.go.defineConfig({
  navigateTo: url => window.location.assign(url),
  urls: {
    cart: () => '/cart',
  },
})
```

After:

```js
go.config({
  navigateTo: url => window.location.assign(url),
  urls: {
    cart: () => '/cart',
  },
})
```

The configuration object shape (`urls`, `navigateTo`, `forms`, `fields`) is unchanged — only the method name differs. If you call `go.config()` before the snippet is replaced by the real bundle, the call is queued and replayed automatically.

---

# v1.39.5

_Released 2026-02-17_

Patch fixing two display issues in scaled-price event ticket rows and improving date
field behavior.

## Fixed

- For `events:price` scaled-price tickets, the event start time is now shown next to
  the event title in each ticket row (e.g. "Concert - 14:00"). Previously only the
  event title appeared.
- For `events:price` scaled-price tickets, only events starting within 2 hours of the
  selected timeslot are now listed. Previously all events on the same day at or after
  the selected time were shown regardless of how far ahead they were.
- `<go-field>` date fields now respect the shop locale when formatting the date picker,
  disable past dates, and start weeks on Monday.

---

# v1.39.4

_Released 2026-02-16_

Patch release fixing a form error-display bug that caused spurious console errors when the backend returned field validation messages.

## Fixed

- Form components (`<go-form>`, `<go-field>`) no longer log a spurious "Field not found" console error when the backend error response includes a `full_messages` key. Previously a trailing space in an internal guard string prevented the key from being skipped, causing the error handler to try (and fail) to match it against a form field.

---

# v1.39.3

_Released 2026-02-12_

Patch fixing sold-out event dates showing as bookable in multi-date scaled-price ticket segments.

## Fixed

- Event dates with no available seats are no longer offered as bookable options in `event:price` segments — previously, sold-out dates could appear and be selected before failing at cart creation.

---

# v1.39.2

_Released 2026-02-05_

Fixes two places where text was hardcoded in English instead of using the shop's active locale.

## Fixed

- `<go-annual-ticket-personalization>` now renders the personalization count label and the "Personalize" link in the shop's active language, instead of always showing English text. Requires the translation keys `ticket.annual.personalization.detail.title` and `ticket.annual.personalization.list.personalize.add` to be present in your translations.
- The language selector in registration and profile forms now shows translated language names (e.g. "Deutsch", "English") instead of raw locale codes (e.g. `de`, `en`). Requires `languages.<locale>` keys in your translations.

---

# v1.39.1

_Released 2026-01-26_

Fixes a spurious Apple Wallet badge appearing in the order breakdown for tickets that have no Passbook URL.

## Fixed

- The Apple Wallet download link in `<go-order-breakdown>` no longer renders for tickets that do not have a Passbook URL — previously it appeared (with a broken link) whenever a barcode was present, regardless of whether a Passbook was available.

---

# v1.39.0

_Released 2026-01-23_

`<go-ticket-segment>` can now override the parent selection's `museum-ids` on a per-segment basis.

## New

- `<go-ticket-segment>` gains a `museum-ids` attribute — when set, it overrides the `museum-ids` on the enclosing `<go-ticket-selection>` for that segment only. Applies to the `timeslot`, `day`, and `events:scaled-price` filters. Useful when a single ticket selection needs to show tickets from different museums in separate segments.

---

# v1.38.0

_Released 2026-01-23_

Fixes a bug where `<go-timeslots>` could show the wrong capacity when the same start time was covered by more than one quota.

## Fixed

- `<go-timeslots>` now shows the correct timeslot capacity when multiple quotas cover the same start time — previously, the highest capacity could win, letting visitors attempt to book a slot that was actually constrained to fewer seats.

---

# v1.37.1

_Released 2026-01-23_

Fixes missing locale and shop-domain headers on all write requests (cart creation, checkout, form submissions, coupon redemption).

## Fixed

- The `locale` query parameter and `X-Shop-Url` header were not included in POST, PUT, and DELETE requests due to a parameter-nesting bug. All write operations — adding to cart, checkout, form submissions, coupon redemption — now correctly send these values to the backend.

---

# v1.37.0

_Released 2026-01-20_

The `date-id` attribute on `<go-ticket-segment>` now scopes ticket results to a
specific event date when using the `event:ticket` filter.

## Changed (behavior)

- `<go-ticket-segment date-id="…">` now forwards the date ID to the backend when
  loading tickets with the `event:ticket` filter. Previously the attribute was
  accepted but had no effect on the ticket query; tickets were returned across all
  dates for the event. Set `date-id` to a specific event date ID to restrict results
  to that date.

---

# v1.36.0

_Released 2026-01-19_

Form submit buttons are now localized: built-in forms display translated labels instead of the hard-coded "Submit" text, and you can set a custom label key on any form you define.

## New

- `submitLabel` option in `go.defineConfig({ forms: { myForm: { submitLabel: 'my.i18n.key' } } })` and the `Forms.defineForm()` call — sets the i18n key rendered as the submit button text for that form. Falls back to `"Submit"` when omitted.

## Changed (behavior)

- Submit buttons on the built-in forms now display localized text instead of the generic "Submit" string. The keys used by each form are:

  | Form                     | i18n key                                          |
  | ------------------------ | ------------------------------------------------- |
  | `<go-sign-in>`           | `common.actions.login`                            |
  | `<go-sign-up>`           | `common.actions.register`                         |
  | `<go-password-reset>`    | `user.passwordReset.actions.requestPasswordReset` |
  | `<go-checkout-form>`     | `cart.detail.actions.checkout`                    |
  | `<go-coupon-redemption>` | `cart.coupon.form.submit`                         |

  Override any of these via your i18n translation tables or by passing a `submitLabel` in your own `go.defineConfig`.

---

# v1.35.0

_Released 2026-01-16_

Adds a coupon-redemption form component and wires coupon tokens into the cart and checkout flow.

## New

- `<go-coupon-redemption>` — renders a token input form that validates a voucher barcode
  against the backend, adds the associated ticket to the cart at zero cost, and dispatches
  a `go-success` event on the host element when redemption succeeds.

## Changed (behavior)

- The `go-cart` `localStorage` key now stores `{ "items": [...], "coupons": [...] }` instead
  of a plain array. The library reads both the old (array) and new (object) formats on load,
  so existing carts are migrated transparently — but any code that reads or writes `go-cart`
  directly must handle the new shape.
- Coupon tokens collected via `<go-coupon-redemption>` are now included in the checkout
  payload automatically; no additional markup is required.

---

# v1.34.0

_Released 2026-01-16_

Introduces three profile components for authenticated users and extends `<go-ticket-segment>` with new filtering attributes and a bulk scaled-price filter token.

## New

- `<go-profile-overview>` — displays the authenticated user's full name and email. Renders the `user.login.desc.text` translation when no user is signed in. CSS hooks: `.go-profile-fullname`, `.go-profile-email`.
- `<go-profile-details>` — renders an editable account-details form (salutation, first/last name, email, language) pre-filled with the current user's data on mount. Requires the user to be authenticated.
- `<go-profile-password>` — renders a change-password form (current password, new password, confirmation). Requires the user to be authenticated.
- `<go-ticket-segment>` gains new optional attributes for narrowing ticket queries:
  - `ticket-group-ids` — comma-separated ticket-group IDs; restricts which tickets are loaded (applies to the `timeslot` filter).
  - `query` — free-text filter on ticket title (applies to the `events:scaled-price` filter).
  - `limit` — maximum number of tickets to load.
  - `language-ids` — comma-separated language IDs (applies to `events:scaled-price`).
  - `catch-word-ids` — comma-separated catch-word IDs (applies to `events:scaled-price`).
- `<go-ticket-segment filters="events:scaled-price">` — new filter token that loads scaled-price tickets across multiple event dates matching the selection's date and time. Combine with `query`, `language-ids`, and `catch-word-ids` to narrow results.
- `<go-ticket-segment-empty>` — new companion element that is visible when `<go-ticket-segment>` has no tickets to display (or when the ticket-selection's tickets panel is hidden). Place it alongside `<go-ticket-segment-body>` inside a `<go-ticket-segment>` to show a custom empty state.
- `<go-form>` now dispatches a native `submit` event (bubbling, composed) on the host element after all validations pass. You can listen for it on the surrounding element without any changes to existing markup.

## Changed (behavior)

- The auth session is now loaded immediately when the library initialises, instead of waiting for the first polling interval (up to 1 second). Components that display user data — including the new profile components — are populated faster on page load.

## Fixed

- `<go-form>` no longer fires its submit-related events when validation fails. Previously, a submit attempt with invalid fields could still propagate events before the validation state was settled.

---

# v1.33.1

_Released 2026-01-15_

Maintenance release — no integration-facing changes.

---

# v1.33.0

_Released 2026-01-08_

Maintenance release — no integration-facing changes.

---

# v1.32.0

_Released 2026-01-05_

Adds an `is-empty` styling hook to `<go-ticket-segment>` so you can style the segment differently when no tickets are selected.

## New

- `<go-ticket-segment>` gains an `is-empty` CSS class — applied when the segment has no tickets selected, removed when at least one ticket is selected. Use it to hide or restyle the segment in the empty state.

---

# v1.31.2

_Released 2026-01-05_

Patch fixing the calendar's selected-day highlight.

## Fixed

- `is-selected` is now correctly applied to the active day in `<go-ticket-selection>`'s
  calendar. Previously the class was never set after picking a date, so any CSS rules
  targeting `.is-selected` had no effect.

---

# v1.31.1

_Released 2026-01-05_

Patch release fixing unwanted whitespace in event cart item rows.

## Fixed

- Event cart item rows (`<go-cart>`) no longer render extra whitespace between the
  event title, ticket title, date, and time spans — the spans are now adjacent with
  no inter-element space nodes.

---

# v1.31.0

_Released 2026-01-05_

Adds a new empty-state slot component for the ticket list and aligns timeslot CSS class names with the rest of the library.

## New

- `<go-tickets-empty>` — place inside `<go-ticket-selection>` to render a slot-based
  empty state when no tickets are available for the selected date and time. Shows when
  `<go-tickets>` is hidden or its segments produce no items; hides otherwise.
  Carries `is-visible` / `is-hidden` classes and a `display` inline style
  matching the visibility state.

  ```html
  <go-ticket-selection filters="ticket:timeslot">
    <go-tickets>...</go-tickets>
    <go-tickets-empty>
      <p>No tickets available for the selected date and time.</p>
    </go-tickets-empty>
  </go-ticket-selection>
  ```

- `<go-tickets>` now toggles `is-visible` / `is-hidden` CSS classes alongside the
  existing inline `display` style — use these classes to drive CSS transitions or
  show/hide companion elements without a `MutationObserver` on the style attribute.

- Each timeslot `<li>` element inside `<go-timeslots>` now carries the `go-timeslot`
  base class, making it selectable without a positional CSS rule.

## Breaking → migration

### Timeslot state classes renamed

The bundled library CSS and rendered HTML previously used `.finished` (unavailable
timeslot) and `.available` (available timeslot). Both have been replaced with
semantic names that match the rest of the library. Update any custom CSS that
targeted these classes.

Before:

```css
go-timeslots li.finished {
  opacity: 0.4;
}
go-timeslots li.available {
  border-color: green;
}
```

After:

```css
go-timeslots li.is-sold-out,
go-timeslots li.is-disabled {
  opacity: 0.4;
}
```

The `.available` class is no longer applied — style the default (unmodified) `li`
or the `go-timeslot` base class instead:

```css
go-timeslots li.go-timeslot {
  border-color: green;
}
```

---

# v1.30.0

_Released 2025-12-29_

Event-price tickets now display both the event title and the price-tier title as separate, targetable spans in the ticket selector and cart; two data-attribute selectors were removed.

## New

- Event-price ticket rows in `<go-tickets>` now render the event title and the price-tier
  title as two separate spans inside `.go-tickets-item-title`:
  - `.go-tickets-item-title-event-title` — the parent event's name
  - `.go-tickets-item-title-product-title` — the scale-price tier name (e.g. "Standard", "Reduced")

- Event-price cart items now render the same split inside `.go-cart-item-title`:
  - `.go-cart-item-title-event-title` — the parent event's name
  - `.go-cart-item-title-ticket-title` — the scale-price tier name

## Changed (behavior)

- Ticket item rows in `<go-tickets>` and cart item rows no longer have
  `white-space: nowrap; overflow: hidden; text-overflow: ellipsis` applied by the
  bundled stylesheet. Long titles now wrap instead of truncating with an ellipsis.
  If your shop relied on the ellipsis truncation, add the following to your own CSS:

  ```css
  .go-tickets-item-title,
  [data-go-cart-item] > li {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  ```

## Breaking → migration

### `data-go-ticket` removed from ticket item `<article>` elements

The `<article>` elements rendered by `<go-tickets>` no longer carry the `[data-go-ticket]`
attribute. Use the `.go-tickets-item` class instead.

Before:

```css
go-tickets article[data-go-ticket] {
  /* custom styles */
}
```

After:

```css
go-tickets article.go-tickets-item {
  /* custom styles */
}
```

### `data-go-tickets-title` removed from ticket title `<li>` elements

The title `<li>` inside each ticket row no longer carries the `[data-go-tickets-title]`
attribute. Use the `.go-tickets-item-title` class instead.

Before:

```css
[data-go-tickets-title] {
  font-weight: bold;
}
```

After:

```css
.go-tickets-item-title {
  font-weight: bold;
}
```

---

# v1.29.0

_Released 2025-12-29_

Timeslot state is now expressed as CSS classes, calendar day cells gain state classes, and the add-to-cart button label is localizable.

## New

- `<go-calendar>` calendar day elements (`.go-calendar-day`) now carry `is-unavailable`, `is-disabled`, and `is-selected` state classes — you can style them directly with CSS.
- `<go-add-to-cart-button>` label is now driven by the translation key `common.actions.cart` (default: "Add to Basket"), so it respects your localization setup like other text in the library.

## Breaking → migration

### `<go-timeslots>` timeslot state moved from `data-*` attributes to CSS classes

Each timeslot `<li>` previously used a `data-go-selected` attribute for the selected state and a `sold-out` class for zero-capacity slots. These are replaced by the `is-selected`, `is-sold-out`, and `is-disabled` CSS classes on `<li>`. Every `<li>` also gains the `go-timeslot` base class. Update any CSS that targeted the old attribute or class names.

Before:

```css
li[data-go-selected] {
  font-weight: 600;
}
li.sold-out {
  opacity: 0.5;
}
label.disabled {
  color: grey;
}
```

After:

```css
li.go-timeslot.is-selected {
  font-weight: 600;
}
li.go-timeslot.is-sold-out {
  opacity: 0.5;
}
li.go-timeslot.is-disabled {
  color: grey;
}
```

### `<go-timeslots>` list selector changed

The `data-go-timeslots` attribute on the `<ul>` inside `<go-timeslots>` is removed. Update any CSS or JS that selected by that attribute.

Before:

```css
ul[data-go-timeslots] {
  max-width: 650px;
}
```

After:

```css
go-timeslots > ul {
  max-width: 650px;
}
```

---

# v1.28.0

_Released 2025-12-25_

Forms now handle conditional fields correctly and surface validation errors in real time.

## Changed (behavior)

- `<go-errors-feedback>` updates its error count and `is-invalid` class continuously
  as the user edits fields, instead of only on submit. The `data-num-errors` attribute
  and `.is-invalid` class on the element now reflect the live validation state.

## Fixed

- `<go-field>` elements inside `<go-if>` blocks are now correctly included in (or
  excluded from) form validation and submission as the condition changes. Previously,
  a field that appeared or disappeared at runtime could be missing from `formData` or
  hold a stale required-error after it was hidden.

---

# v1.27.2

_Released 2025-12-25_

Patch fixing two edge cases in form error handling: API field errors are now counted in the error summary, and a spurious backend key no longer triggers a console error.

## Fixed

- Fields that carry API-returned errors (e.g. from a failed checkout submission) are now included in the form's invalid-field count, so the `forms.errorSummary` message shows the correct number and the submit button state reflects all errors — not only client-side validation errors.
- A `full_messages` key with a trailing space, returned by some backend responses, is now silently skipped during API error mapping instead of emitting a console error about a field not found.

---

# v1.27.1

_Released 2025-12-25_

Fixes the checkout form ignoring async `beforeSubmit` callbacks.

## Fixed

- `<go-checkout-form>` now correctly awaits the `beforeSubmit` callback before
  redirecting to payment. Previously, if your `beforeSubmit` returned a `Promise`
  (e.g. an analytics call or a data-layer push), the redirect fired immediately
  without waiting for it to complete.

---

# v1.27.0

_Released 2025-12-24_

Form fields, cart headers, and ticket table headers are now driven by the shop's
translation layer; sold-out timeslots are now visible; and `<go-cart>` gains CSS
classes alongside its existing `data-*` hooks.

## New

- `<go-cart>` header and footer rows now carry CSS classes (`.go-cart-header`,
  `.go-cart-footer`, `.go-cart-header-title`, `.go-cart-header-price`,
  `.go-cart-header-count`, `.go-cart-header-remove`, `.go-cart-header-sum`,
  `.go-cart-footer-sum`) in addition to the existing `data-go-cart-*` attributes.
  Style with either; both are stable.
- `<go-cart>` item rows now carry CSS classes (`.go-cart-item`,
  `.go-cart-item-price`, `.go-cart-item-count`, `.go-cart-item-remove`,
  `.go-cart-item-sum`) alongside the existing `data-go-cart-item-*` attributes.
- `<go-tickets>` (ticket segment) rows now carry CSS classes (`.go-tickets`,
  `.go-tickets-header`, `.go-tickets-item`, `.go-tickets-header-title`,
  `.go-tickets-header-description`, `.go-tickets-header-price`,
  `.go-tickets-header-quality`, `.go-tickets-item-title`,
  `.go-tickets-item-description`, `.go-tickets-item-price`,
  `.go-tickets-item-quality`) alongside the existing `data-go-tickets-*` attributes.
- `<go-field>` now sets `data-testid` on its host element equal to the field `key`
  (e.g. `key="email"` → `data-testid="email"`), making scripting-layer queries easier.
- Sold-out timeslots in `<go-timeslots>` now receive `class="sold-out"` on their
  `<li>` and `disabled` / `aria-disabled` on their `<input>`, so you can style and
  target them in CSS without hiding them.

## Changed (behavior)

- Form field labels (salutation, first name, last name, email, password, address
  fields, etc.) are now resolved through the shop's translation layer. The rendered
  label text depends on the translations you provide; shops without a full translation
  set will see the i18n key string (e.g. `user.registration.form.name`) instead of the
  previous hardcoded English label.
- Form validation error messages (required-field, invalid email, password too short,
  passwords/emails do not match) are likewise now translation keys. Shops must supply
  the corresponding keys in their translations to show human-readable errors.
- Cart column headers ("Product", "Price", "Count", "Sum") are now filled from
  translations (`cart.content.table.*`). Shops without those keys will see the raw key.
- Ticket table column headers ("Title", "Description", "Price", "Quantity") are now
  filled from translations (`product.detail.table.*`).
- `select`-type fields now render a disabled placeholder option at the top of the
  dropdown. Its label is resolved from the `common.choose` translation key.
- When a translation key is missing, `shop.translate()` now returns the key string
  itself instead of an empty string. This means missing translations surface as visible
  key tokens rather than blank text — useful for debugging, but verify your translation
  coverage before upgrading.

## Fixed

- Sold-out timeslots are now displayed in `<go-timeslots>`. Previously they were
  filtered out entirely; they are now shown as disabled so the user can see the full
  day's schedule.

## Breaking → migration

### Built-in `<go-field key="rememberMe">` removed

The `rememberMe` built-in field definition has been removed from the default field
registry. If your checkout or sign-in form uses `<go-field key="rememberMe">`, the
field will no longer render.

Before:

```html
<go-form>
  <go-field key="rememberMe"></go-field>
</go-form>
```

After — register a custom field that matches your needs:

```js
window.go.defineFields({
  rememberMe: {
    key: 'rememberMe',
    type: 'checkbox',
    label: 'Remember me',
    required: false,
    placeholder: '',
    description: '',
    autocomplete: 'off',
  },
})
```

```html
<go-form>
  <go-field key="rememberMe"></go-field>
</go-form>
```

### `<go-cart>` no longer renders a built-in checkout button

The "Checkout" anchor link (`.go-cart-checkout-button`) that `<go-cart>` previously
rendered at the bottom of a non-preview cart has been removed. If you relied on this
element being present — or on its click navigating to the checkout URL — you must add
your own control.

Before (implicit, rendered automatically):

```html
<go-cart></go-cart>
<!-- ↳ rendered a <a class="go-cart-checkout-button"> at the bottom -->
```

After — add your own checkout control inside `<go-cart>`:

```html
<go-cart>
  <!-- …items, coupons, totals… -->
  <go-submit>Checkout</go-submit>
</go-cart>
```

---

# v1.26.3

_Released 2025-12-16_

The calendar now distinguishes fully-booked dates from unavailable dates using separate styling hooks.

## Changed (behavior)

- `[data-calendar-cell][data-unavailable]` is now set only on **fully-booked** dates (sold
  out, no remaining capacity). Previously it was set on all non-bookable dates.
- `[data-calendar-cell][data-disabled]` is now set on dates that are unavailable for
  booking (outside the event's date range or otherwise not offered), in addition to
  past dates. Previously only past dates received `data-disabled`.

If you styled all non-bookable dates identically, no change is needed. If you styled
`[data-unavailable]` expecting it to cover every non-bookable day, update your CSS to
also target `[data-disabled]`.

---

# v1.26.2

_Released 2025-12-15_

Fixes day tickets showing incorrect availability when a venue's quota capacity starts at a time other than 10:00.

## Fixed

- Day tickets with `ticket:day` now read capacity from the correct time slot. Previously, capacity was checked against a hardcoded `10:00` start time, causing tickets to appear sold out (or with wrong remaining capacity) at venues whose day-ticket quotas begin at a different time.

---

# v1.26.1

_Released 2025-12-15_

Patch release fixing a checkout submission failure that could occur after the cart was reset during a session.

## Fixed

- `<go-checkout-form>` no longer silently fails to submit when the cart has been replaced during the session. Previously the form held a stale reference to the old cart object, causing checkout to do nothing or use outdated order data; it now always reads the current cart.

---

# v1.26.0

_Released 2025-12-15_

Fixes seat availability counts for events where the cart contains multiple different ticket types.

## Fixed

- `<go-tickets>` no longer shows artificially low seat availability when the cart contains items from a different ticket type sharing the same seat pool. Previously the entire cart quantity was deducted from available seats regardless of ticket type; now only quantities of matching tickets are counted.

---

# v1.25.4

_Released 2025-12-11_

Fixes missing event date and time display in both the cart and the order confirmation.

## Fixed

- Event ticket items in `<go-cart>` now show the booked date and time next to the ticket title, matching the behaviour already present for standard timeslot tickets.
- Event ticket items in `<go-order>` (order confirmation breakdown) now show the event's date and start time next to the item title; they were previously omitted entirely.

---

# v1.25.3

_Released 2025-12-11_

Patch fixing a cart rendering bug and removing debug log noise from the browser console.

## Fixed

- `<go-cart>` no longer renders stale item lists or totals when the cart object is replaced or
  first initialised — items and the `[data-go-cart-sum]` total now always reflect the current
  cart state.
- `<go-cart-counter>` no longer throws when rendered before the cart has been initialised; it
  safely renders nothing instead.
- Internal debug messages (`console.log`) that were leaking into the browser console during
  ticket selection, timeslot loading, quota calculation, and quantity-option generation have
  been removed from the shipped bundle.

---

# v1.25.2

_Released 2025-12-10_

Fixes a stale-timeslot display bug: `<go-timeslots>` now always reflects the selected date.

## Fixed

- `<go-timeslots>` was showing timeslots from the previously selected date after the user picked a new date. Timeslots are now correctly refreshed whenever the date changes.

---

# v1.25.1

_Released 2025-12-09_

Fixes a PDF download bug: every ticket in a multi-ticket order now gets its own correct Download link.

## Fixed

- In the order breakdown, only the first ticket in a multi-ticket line item had a Download link; the rest were silently omitted. Every ticket now shows its own Download link, and each link correctly downloads that specific ticket's PDF.

---

# v1.25.0

_Released 2025-12-09_

Introduces centralized capacity management: ticket quantity selectors are now capped by live quota data, sold-out tickets are hidden automatically, and a new `selected-timeslot` attribute lets you pre-select a timeslot via markup.

## New

- `<go-ticket-selection>` gains a `selected-timeslot` attribute — sets the initially selected timeslot on mount (accepts an ISO datetime string, e.g. `"2025-12-09T10:00:00+01:00"`).

## Changed (behavior)

- Ticket rows with no remaining capacity for the selected timeslot are now hidden entirely instead of rendering with a full quantity range. Previously all tickets were always rendered.
- The quantity selector on each `[data-go-ticket]` row is now bounded by the real remaining quota capacity. Selecting a quantity in one ticket row reduces the available maximum in other rows that share the same quota.
- `[data-go-ticket]` articles now receive the `is-booked-out` CSS class when the ticket's quota is exhausted by other in-progress selections (capacity is 0 but the row is still rendered). Previously no such class was applied.

## Fixed

- The `.is-unavailable` utility class (`pointer-events: none; cursor: not-allowed; opacity: 0.5`) is now included in the default stylesheet. Elements that receive this class (e.g. disabled ticket controls) are styled consistently without requiring custom CSS from the integration.

---

# v1.24.1

_Released 2025-12-03_

Patch release fixing timeslot ticket visibility when a specific timeslot is selected.

## Fixed

- Timeslot tickets with no capacity at the selected timeslot are now hidden from the
  ticket list, instead of appearing as unavailable options alongside valid tickets.

---

# v1.24.0

_Released 2025-12-02_

Adds stable CSS class hooks to the calendar, reflects `filters` and `selected-date` back onto `<go-ticket-selection>`, and improves calendar pre-fetching to cover three months at once.

## New

- `<go-ticket-selection>` now reflects `filters` and `selected-date` back to the DOM attribute as the user interacts — you can read the current selection state directly from the element (e.g. `el.getAttribute('selected-date')`).
- Calendar elements expose stable CSS class hooks: `go-calendar-root`, `go-calendar-prev-button`, `go-calendar-heading`, `go-calendar-next-button`, `go-calendar-grid`, `go-calendar-grid-head`, `go-calendar-grid-row`, `go-calendar-grid-body`, `go-calendar-cell`, `go-calendar-day` — use these to style the date picker from your own stylesheet.

## Changed (behavior)

- The calendar now pre-fetches three months of availability data on each render (previously one month), reducing visible loading gaps when the user pages forward or backward.
- A `<go-link>` pointing to an unconfigured route now logs a `console.warn` and cancels navigation instead of silently invoking an undefined URL handler.

---

# v1.23.0

_Released 2025-11-30_

Adds an `event:ticket` segment filter for loading flat event tickets by date, renames the
`scaled-price` segment filter to `event:scaled-price`, and fixes the quantity selector for
scaled-price event tickets to respect the event's actual seat limits.

## New

- `<go-ticket-segment filters="event:ticket">` — loads the regular tickets attached to a
  single event for the selected date, filtered to those with available capacity. Requires
  `event-ids` on the parent `<go-ticket-selection>` and a `selected-date` on the selection.

## Fixed

- The quantity selector on scaled-price event ticket rows now correctly reflects the event's
  `max_per_registration` and `available` seat values, instead of always capping at 18.

## Breaking → migration

### `scaled-price` filter token renamed to `event:scaled-price`

The `filters` attribute value `scaled-price` on `<go-ticket-segment>` has been renamed to
`event:scaled-price`. Update every `<go-ticket-segment>` and `<go-ticket-selection>` that
passes this token.

Before:

```html
<go-ticket-selection filters="timeslot, scaled-price" mode="event" event-ids="123">
  <go-tickets>
    <go-ticket-segment filters="scaled-price" date-id="17">
      <go-ticket-segment-body></go-ticket-segment-body>
    </go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

After:

```html
<go-ticket-selection filters="timeslot, event:scaled-price" mode="event" event-ids="123">
  <go-tickets>
    <go-ticket-segment filters="event:scaled-price" date-id="17">
      <go-ticket-segment-body></go-ticket-segment-body>
    </go-ticket-segment>
  </go-tickets>
</go-ticket-selection>
```

### `event:scaled-price` now requires `selected-date`

Previously the `scaled-price` segment would render tickets regardless of whether a date
was selected on `<go-ticket-selection>`. Now `event:scaled-price` (and `event:ticket`)
only shows tickets once `selected-date` is set; without it the segment renders empty.

Before:

```html
<!-- tickets appeared even without selected-date -->
<go-ticket-selection filters="event:scaled-price" mode="event" event-ids="123"></go-ticket-selection>
```

After:

```html
<!-- selected-date is required; segment stays empty until a date is chosen -->
<go-ticket-selection
  filters="event:scaled-price"
  mode="event"
  event-ids="123"
  selected-date="2025-12-21"
></go-ticket-selection>
```

---

# v1.22.3

_Released 2025-11-26_

Fixes `<go-order-breakdown>` silently dropping event line items from the order summary.

## Fixed

- `<go-order-breakdown>` now renders event items (title, scale-price quantities, and download link) alongside ticket items. Previously, any order item of type `Event` was silently omitted from the breakdown.

---

# v1.22.2

_Released 2025-11-26_

Patch release fixing stale cart contents persisting after checkout.

## Fixed

- `<go-order>` now clears the cart when it mounts, so items from a completed purchase no longer linger if the order confirmation page is displayed on the same browsing session.

---

# v1.22.1

_Released 2025-11-26_

Patch release fixing crashes in the ticket quantity selector and in the auth store when `localStorage` is unavailable.

## Fixed

- The ticket quantity dropdown inside `<go-ticket-selection>` and `<go-cart>` no longer throws an error when a ticket's effective capacity is zero or below its minimum (e.g. a fully-booked timeslot). The selector now renders an empty/disabled state instead of crashing.
- The auth store no longer throws a reference error on page load in environments where `localStorage` is unavailable (e.g. server-side rendering or restrictive iframe sandboxes).

---

# v1.22.0

_Released 2025-11-25_

Adds a `selected-date` attribute to `<go-ticket-selection>` so you can pre-seed the
selected date from your markup instead of waiting for user interaction.

## New

- `<go-ticket-selection>` gains a `selected-date` attribute — an optional `YYYY-MM-DD`
  date string that initializes the component with that date already selected. The
  attribute stays in sync as the user picks a different date via the calendar, so you
  can also read it back to track the current selection.

  ```html
  <go-ticket-selection mode="ticket" filters="timeslot" selected-date="2025-11-27"> … </go-ticket-selection>
  ```

---

# v1.21.0

_Released 2025-11-25_

Adds a new `<go-link>` navigation tag, introduces scaled-price event support in ticket segments, and fixes form API-error handling on repeated submissions.

## New

- `<go-link>` — renders an anchor to a named URL registered in the go config. Set the `to` attribute to the route name (e.g. `to="checkoutForm"`). The element uses your configured `navigateTo` handler on click and updates its `href` reactively when the config changes.
- `<go-ticket-segment>` gains a `date-id` attribute — required when using the new `scaled-price` filter to identify which event date the segment loads prices for.
- `scaled-price` filter token for `<go-ticket-segment>` — loads per-date scaled event prices. Use in combination with `event-ids` on the enclosing `<go-ticket-selection>`.

## Fixed

- Submitting a form a second time now clears API errors from the previous submission before showing the new ones. Previously, stale field errors from a prior failed submission could linger alongside new errors.

## Breaking → migration

### `event-id` renamed to `event-ids` on `<go-ticket-selection>`

The attribute now accepts a comma- or space-separated list of IDs (consistent with `museum-ids`, `ticket-ids`, etc.). Single-event usage works by passing one ID.

Before:

```html
<go-ticket-selection event-id="42" ...></go-ticket-selection>
```

After:

```html
<go-ticket-selection event-ids="42" ...></go-ticket-selection>
```

### Form validation event renamed from `after-validation` to `go-after-validation`

If you listen for the form validation event to run custom logic after the form validates (e.g. to inspect field errors or guard a custom submit flow), update your listener name.

Before:

```js
form.addEventListener('after-validation', handler)
```

After:

```js
form.addEventListener('go-after-validation', handler)
```

---

# v1.20.1

_Released 2025-11-24_

Patch fixing two rendering bugs in the date-picker field and the donation campaign card.

## Fixed

- `<go-field>` with a date-picker input: values passed to `label-class` and `input-class` were not applied — the rendered elements received a literal `$labelClass` / `$inputClass` string instead of the actual class names. CSS selectors targeting those classes now match correctly.
- The title inside each `.go-donation-campaign` card now shows the campaign's configured headline (from the campaign's translation data) instead of the raw internal campaign name.

---

# v1.20.0

_Released 2025-11-19_

Introduces three new `<go-order>` components for rendering a completed order's details on a confirmation or receipt page.

## New

- `<go-order token="...">` — root context element for a completed order. Supply the
  order `token` attribute; all child `<go-order-*>` components read from it.
- `<go-order-breakdown>` — renders the full item list for the order, including ticket
  title, date/time (for timeslot and day tickets), per-item price, a download link for
  each ticket, and an Apple Wallet passbook link where available. The footer row shows
  the order total. Must be placed inside `<go-order>`.
- `<go-order-invoice-id>` — renders the order's invoice ID as inline text. Must be
  placed inside `<go-order>`.

---

# v1.19.0

_Released 2025-11-18_

Maintenance release — no integration-facing changes.

---

# v1.18.0

_Released 2025-11-18_

Timeslot buttons now show an outline ring on hover and when selected.

## Changed (behavior)

- `<go-timeslots>` timeslot labels now display `--outline-hover` on hover and when a
  timeslot is selected (checked), matching the outline style already applied to other
  interactive elements. If you have overridden `--outline-hover` in your theme, that
  value will now be visible on these states.

---

# v1.17.0

_Released 2025-11-18_

Visual style overhaul: square corners throughout, theming variables consolidated, and calendar/timeslot interactive states updated to use the primary color.

## New

- `--primary-hover`, `--bg`, `--border`, `--outline-hover` — four new CSS custom properties you can override to control hover/focus outlines, background colors, and border defaults across all components.

## Changed (behavior)

- Form inputs and textareas now also respond to `:hover` and `:active` with a `--primary`-colored border and `--outline-hover` ring, not only `:focus`.
- Calendar selected-date and today cells now use `--primary` for highlights instead of a hardcoded blue (`#274779`). If you rely on the old blue, override `--primary`.
- The timeslot list (`<go-timeslots>`) switches from a flex-wrap row to a CSS grid (`repeat(auto-fill, minmax(90px, 1fr))`); timeslot labels now fill their cell width.
- Timeslot label hover no longer changes the background color — it now highlights the `border-color` with `--primary` only.
- Border-radius removed (set to `0`) on buttons, form inputs, timeslot labels, and calendar cells; if you rely on rounded corners, add your own `border-radius` override.

## Fixed

- Calendar day-number font size increased from `0.875rem` to `1rem`, matching the body text baseline.

## Breaking → migration

### `--color-contrast` CSS variable renamed to `--fg`

The `--color-contrast` custom property (used for text and border color on form fields) is renamed to `--fg`. If you override `--color-contrast` in your site CSS to customize component text color, rename it.

Before:

```css
:root {
  --color-contrast: #333333;
}
```

After:

```css
:root {
  --fg: #333333;
}
```

---

# v1.16.2

_Released 2025-11-13_

Improves debuggability when a `when` expression on `<go-if>` is invalid.

## Fixed

- Invalid `when` expressions on `<go-if>` are now logged to the browser console
  instead of failing silently. If your `when` expression contains a syntax error or
  references an unknown value, you will see an error message in the console rather
  than the element rendering nothing with no indication of why.

---

# v1.16.1

_Released 2025-11-12_

Patch release fixing a JavaScript error thrown by `<go-if>` when its `when=` expression could not be evaluated.

## Fixed

- `<go-if>` no longer throws a JavaScript error when the `when=` expression fails to evaluate — the element now hides its content silently instead of crashing.

---

# v1.16.0

_Released 2025-11-12_

Adds a password-reset form component, renames the single event-id attribute to accept multiple IDs, and fixes several rendering issues in form feedback and ticket-selection context resolution.

## New

- `<go-password-reset>` — renders a form that sends a password-reset email. Accepts a `custom` attribute (same semantics as `<go-form>`). Dispatches a `go-success` event on the host element when the request succeeds, and shows the API-returned confirmation message in the form's success feedback area.

## Changed (behavior)

- `<go-success-feedback>` now shows the message text returned by the API instead of the hard-coded string "Form submitted successfully!". The element is no longer rendered at all when there is no success message.
- `<go-error-feedback>` no longer renders when `apiErrors` is an empty array; previously the block could render with empty content.

## Fixed

- Child components of `<go-ticket-selection>` (`<go-timeslots>`, `<go-calendar>`, `<go-ticket-segment>`, `<go-add-to-cart-button>`, and others) now reliably resolve their parent context even when they initialize before the parent element is fully mounted — previously this could fail silently and leave the components in a broken state.

## Breaking → migration

### `event-id` attribute replaced by `event-ids`

`<go-ticket-selection>` no longer accepts the `event-id` attribute (a single numeric event ID). Use `event-ids` instead, which accepts a comma-separated string of one or more event IDs.

Before:

```html
<go-ticket-selection mode="event" event-id="42" filters="event:admission"> ... </go-ticket-selection>
```

After:

```html
<go-ticket-selection mode="event" event-ids="42" filters="event:admission"> ... </go-ticket-selection>
```

---

# v1.15.0

_Released 2025-11-11_

The cart now dispatches events on `document` when items are added or removed, so external scripts can react to cart changes without polling.

## New

- `go-cart-item-added` — fired on `document` when a cart item is added. `event.detail` is the updated item count.
- `go-cart-item-removed` — fired on `document` when a cart item is removed. `event.detail` is the updated item count.

```js
document.addEventListener('go-cart-item-added', event => {
  console.log('Cart now has', event.detail, 'item(s)')
})

document.addEventListener('go-cart-item-removed', event => {
  console.log('Cart now has', event.detail, 'item(s)')
})
```

---

# v1.14.0

_Released 2025-11-11_

Maintenance release — no integration-facing changes.

---

# v1.13.0

_Released 2025-11-10_

Forms gain cross-field confirmation validation and a fix for error feedback not appearing when form subcomponents mount before the form is ready.

## Changed (behavior)

- `confirmEmail` and `confirmPassword` fields now cross-validate against their base fields on submit and on blur: if the values differ, the confirmation field shows an inline "Emails do not match" or "Passwords do not match" error. No markup change is needed — any form that includes `<go-field key="confirmEmail">` or `<go-field key="confirmPassword">` picks this up automatically.

## Fixed

- `<go-errors-feedback>` and other form subcomponents no longer fail to display errors when they are mounted before the parent `<go-form>` element is fully initialized — error messages now appear correctly on first render.

---

# v1.12.0

_Released 2025-11-10_

New styling-hook attributes on `<go-field>` and `<go-submit>` let you pass CSS classes directly to the rendered label, input, and button elements.

## New

- `<go-field>` gains a `label-class` attribute — the value is added as a CSS class on the `<label>` rendered inside the field, for all input types (text, checkbox, select, date, radio).
- `<go-field>` gains an `input-class` attribute — the value is added as a CSS class on the `<input>` (or `<select>`) rendered inside the field.
- `<go-submit>` gains a `button-class` attribute — the value is added as a CSS class on the `<button>` rendered inside the element.

---

# v1.11.0

_Released 2025-11-04_

Adds a dedicated empty-cart tag, exposes cart state to `<go-if>`, and adds CSS class hooks to cart item fields.

## New

- `<go-cart-empty>` — wraps its slotted content in a conditional that shows only when the cart
  has no items. Place it alongside `<go-cart>` to render an empty-state message without writing
  a custom `<go-if>` expression.

  ```html
  <go-cart></go-cart>
  <go-cart-empty>
    <p>Your cart is empty.</p>
  </go-cart-empty>
  ```

- `<go-if>` now exposes `data.cart` in `when` expressions — use it to branch on cart state,
  for example `when="data.cart.items.length === 0"` or `when="data.cart.items.length > 0"`.

- Cart item fields gain explicit CSS class hooks you can target in your stylesheet:
  - `.go-cart-item-title` — the ticket name span inside `[data-go-cart-item-title]`
  - `.go-cart-item-date` — the date span (timeslot items only)
  - `.go-cart-item-time` — the time span (timeslot items only)

## Changed (behavior)

- The checkout button (`.go-cart-checkout-button`) is no longer rendered when `<go-cart preview>`
  is set. Previously it was visible even in preview mode.

---

# v1.10.0

_Released 2025-11-04_

Adds two new components for annual ticket personalization: a list view that shows purchased annual tickets and their status, and a composable form that collects personalization details for one or more holders.

## New

- `<go-annual-ticket-personalization token="...">` — lists the annual tickets in an order. For
  each ticket sale it renders the title, personalization count, and — when the ticket is not yet
  personalized — a link to the form page.

  ```html
  <go-annual-ticket-personalization token="YOUR_ORDER_TOKEN"></go-annual-ticket-personalization>
  ```

- `<go-annual-ticket-personalization-form token="..." ticket-sale-id="...">` — collects start
  date and holder details for a single annual ticket sale. Place a `<go-personalization-form>`
  template inside it; the component clones it automatically to match the number of personalizations
  on the ticket sale.

  ```html
  <go-annual-ticket-personalization-form token="YOUR_ORDER_TOKEN" ticket-sale-id="19515">
    <go-form form-id="ticketPersonalization" custom>
      <go-field key="startAt" required></go-field>

      <go-personalization-form>
        <go-form form-id="personalization" custom>
          <go-field key="firstName" required></go-field>
          <go-field key="lastName" required></go-field>
          <go-field key="email" required></go-field>
          <go-field key="confirmEmail" required></go-field>
        </go-form>
      </go-personalization-form>

      <go-submit>Submit Personalizations</go-submit>
    </go-form>
  </go-annual-ticket-personalization-form>
  ```

  Submission navigates to the URL returned by `go.config.urls.annualTicketPersonalizationFormSubmit`
  after a successful API call. A `go-submit` event on the host triggers the submit flow.

- Three new URL config hooks for `go.defineConfig({ urls: { … } })`:
  - `annualTicketPersonalizationForm(token, ticketSaleId)` — URL for the form page for one ticket
    sale. Used by `<go-annual-ticket-personalization>` to build the "Personalize" link.
  - `annualTicketPersonalizationList(token)` — URL for the list page for an order. Used by the
    order component when redirecting after a post-checkout flow.
  - `annualTicketPersonalizationFormSubmit(token?)` — URL to navigate to after a successful
    personalization form submission.

- `<go-if>` gains `data.personalizationDetails` when nested inside
  `<go-annual-ticket-personalization-form>` — use it in `when` expressions to branch on
  personalization state, for example `when="data.personalizationDetails.ticketSale"`.

---

# v1.9.0

_Released 2025-11-03_

The ticket-group family of tags is renamed to ticket-segment; update your markup before upgrading.

## Breaking → migration

### `<go-ticket-group>`, `<go-ticket-group-body>`, `<go-ticket-group-sum>` renamed

The three ticket-group tags are renamed to `<go-ticket-segment>`, `<go-ticket-segment-body>`, and `<go-ticket-segment-sum>`. The old names are no longer registered in the bundle and will silently do nothing if left in place.

Before:

```html
<go-tickets>
  <go-ticket-group filters="ticket:timeslot">
    <go-ticket-group-body></go-ticket-group-body>
    <go-ticket-group-sum></go-ticket-group-sum>
  </go-ticket-group>
</go-tickets>
```

After:

```html
<go-tickets>
  <go-ticket-segment filters="ticket:timeslot">
    <go-ticket-segment-body></go-ticket-segment-body>
    <go-ticket-segment-sum></go-ticket-segment-sum>
  </go-ticket-segment>
</go-tickets>
```

---

# v1.8.6

_Released 2025-10-28_

Patch that fixes `window.customOptions` being silently ignored when set before the bundle loads.

## Fixed

- `window.customOptions` set before the bundle script tag was discarded; it is now
  merged into the initial configuration so all pre-load options take effect.

---

# v1.8.5

_Released 2025-10-28_

Patch that registers `<go-cart-counter>` in the bundle so the tag now renders for all integrators.

## Fixed

- `<go-cart-counter>` was missing from the bundle and silently produced no output; it is now registered and renders correctly.

---

# v1.8.4

_Released 2025-10-23_

Fixes the language selector to show all locales configured in your gomus instance instead of a hardcoded two-item list.

## Fixed

- `<go-field key="language">` now populates its options from the gomus locales endpoint, so it reflects the full set of languages configured for your instance rather than always showing only German and English.

---

# v1.8.3

_Released 2025-10-21_

Fixes `<go-if>` failing to read form field values when placed inside `<go-checkout-form>`.

## Fixed

- `<go-if when="data.formData...">` now works correctly inside `<go-checkout-form>`. Previously, `data.formData` was always `undefined` when `<go-if>` was a child of a checkout form, so any conditional expression that accessed `data.formData` never evaluated correctly. The component now waits for the parent form context to become available before evaluating the `when` expression.

---

# v1.8.2

_Released 2025-10-17_

Patch fixing crashes and incorrect behavior in forms and the `<go-if>` conditional element.

## Fixed

- `<go-if>` attributes `when` and `then` are now correctly reflected as DOM properties,
  so reading `element.when` / `element.then` returns the current attribute value.
- Nested `<go-form>` elements now resolve their parent correctly; without this fix,
  a child form inside another form could pick up the wrong parent's context.
- Form validity (`isValid`) was computed from a stale field list, causing the form to
  report valid when it was not (or vice versa). It is now derived from the live field
  list.
- Components that call into the shop API before the shop is fully configured no longer
  throw an uncaught error; they return an empty result and log a warning instead.

---

# v1.8.1

_Released 2025-10-14_

Patch fix for password field payload keys being swapped in registration forms.

## Fixed

- `newPassword` and `confirmPassword` fields now submit under the correct payload keys. Previously, `newPassword` sent its value as `password_confirmation` and `confirmPassword` sent nothing, causing registration via `<go-sign-up>` (or any custom `<go-form>` using those fields) to fail.

---

# v1.8.0

_Released 2025-10-14_

Maintenance release — no integration-facing changes.

---

# v1.7.0

_Released 2025-10-14_

Introduces `<go-field>` as the new way to place individual form fields in custom layouts, and removes the older `<go-input>` and `<go-signup-form>` elements.

## New

- `<go-field>` — places a single field inside a `<go-form custom>` layout. Accepts `key` (the field's registered key, e.g. `"email"`) and `required` (boolean). Renders the input, label, description, and inline error list.

## Changed (behavior)

- `<go-all-fields>` now renders `<go-field>` elements instead of `<go-input>` elements — existing auto-rendered forms are unaffected in appearance, but any CSS targeting the rendered internals should be re-verified.
- `<go-if when="...">` inside a form now throws a JavaScript error when the `when` expression cannot be evaluated, instead of silently logging and continuing. Invalid expressions will surface as uncaught errors in the browser console.

## Breaking → migration

### `<go-input>` removed — replace with `<go-field>`

`<go-input field="...">` no longer exists. Use `<go-field key="..." required>` inside a `<go-form custom>` block.

Before:

```html
<go-checkout-form custom="">
  <go-input field="email" />
  <go-input field="newsletter" />
  <go-submit-button>Submit</go-submit-button>
</go-checkout-form>
```

After:

```html
<go-checkout-form custom="">
  <go-field key="email" required></go-field>
  <go-field key="newsletter" required></go-field>
  <go-submit-button>Submit</go-submit-button>
</go-checkout-form>
```

### `<go-signup-form>` removed — replace with `<go-sign-up>`

The `<go-signup-form>` element is no longer registered. Use `<go-sign-up>` instead.

Before:

```html
<go-signup-form></go-signup-form>
```

After:

```html
<go-sign-up></go-sign-up>
```

---

# v1.6.0

_Released 2025-10-13_

Adds a sign-up element, wires `<go-checkout-form>` into the full guest-checkout flow, introduces a cart checkout button, and changes how `<go-if>` hides its content.

## New

- `<go-sign-up>` — new element that renders the registration form and dispatches `go-success` on successful account creation. Accepts a `custom` attribute to opt into a custom form layout (same as `<go-checkout-form custom>`).
- `<go-checkout-form>` now drives the complete guest-checkout flow on `go-submit`: creates a guest account, submits the cart as an order, then navigates to the payment URL returned by the backend.
- `go.defineConfig({ forms: { checkoutGuest: { beforeSubmit } } })` — optional callback invoked with the submitted form data just before the payment redirect. Useful for analytics or pre-payment side effects.
- `<go-cart>` now renders a checkout button (class `go-cart-checkout-button`) that calls `go.config.urls.checkoutForm()` and navigates to the returned URL.
- `go.defineConfig({ urls: { checkoutForm: () => '...' } })` — new URL slot that controls where the cart's checkout button sends the user.
- `<go-if>` inside a `<go-form>` now receives `data.formData` — the current form's field values, keyed by API field name. Use it in `when` expressions to show or hide fields conditionally based on what the user has entered (e.g. `when="data.formData.addr_country_id === 1"`).

## Changed (behavior)

- `<go-if>` now **removes its content from the DOM** when the `when` expression is falsy, instead of setting `display: none` on the host element. Content is restored to the DOM when the expression becomes truthy again. CSS rules that targeted children of a hidden `<go-if>` (relying on the element being present but invisible) will no longer apply while it is hidden.
- `<go-if>`'s `then` attribute is no longer documented or required. Previously you had to write `then="show"` for the element to display its content; now showing content when `when` is truthy is the default behavior. Existing `then="show"` markup continues to work.
- `<go-checkout-form>` guest form fields changed: `currentPassword` is removed; the default field set is now `firstName`, `lastName`, `email`, `confirmEmail`, `acceptTerms`.
- `formData` exposed to `beforeSubmit` (and to `<go-if>` expressions via `data.formData`) uses **API-side keys** and coerces select values to numbers. For example, `firstName` is exposed as `name`, `salutation` as `customer_salutation_id` (numeric), and `country` as `addr_country_id` (numeric). If you read `formData` by field label, update your keys.

---

# v1.5.0

_Released 2025-10-07_

Adds scripting access to form field values and hardens auth token expiry handling.

## New

- `<go-form>` scripting handle gains `formData` — `element.details.formData` returns
  a `{ [fieldId]: value }` snapshot of all current field values, keyed by field ID.
  Also accessible inside `<go-if>` as `data.formData` for conditional rendering.

## Changed (behavior)

- All `<go-field>` controls now render with a `name` attribute set to the field's ID.
  This enables native browser form serialization and autofill matching by field name.

## Fixed

- Auth sessions whose token has passed its expiry time are now automatically signed
  out on next access, instead of remaining active with stale credentials.
- Corrupt or invalid auth JSON in storage now correctly triggers a sign-out, instead
  of leaving the auth state in an inconsistent condition.

---

# v1.4.0

_Released 2025-10-07_

Adds day-ticket support to `<go-ticket-selection>` and a new `ticket-group-ids` attribute for filtering tickets by group.

## New

- `<go-ticket-selection>` and `<go-ticket-group>` now support `filters="day"` — loads
  day-admission tickets for a selected date without requiring a timeslot.
- `<go-ticket-selection ticket-group-ids="1,2,3">` — optional comma-separated list of
  ticket group IDs; when set, only tickets belonging to those groups are shown.

## Changed (behavior)

- `<go-if when="data.ticketSelection.isCalendarVisible">` now evaluates to `true` when
  `filters` includes `day`, not only when it includes `timeslot`.

---

# v1.3.0

_Released 2025-10-06_

`<go-cart>` gains a read-only preview mode, and its header/footer CSS hooks were renamed for clarity.

## New

- `<go-cart>` gains a `preview` attribute — when set, the cart renders without remove buttons, making it a non-editable summary view.

## Breaking → migration

### Cart header and footer `data-*` hooks renamed

The `data-go-cart-item-*` hooks on the header and footer rows were renamed to distinguish them from per-item row hooks. Update any CSS that targets these attributes.

Before:

```css
[data-go-cart-item-title] {
}
[data-go-cart-item-price] {
}
[data-go-cart-item-count] {
}
[data-go-cart-item-remove] {
}
[data-go-cart-item-sum] {
}
```

After:

```css
/* header row */
[data-go-cart-header-title] {
}
[data-go-cart-header-price] {
}
[data-go-cart-header-count] {
}
[data-go-cart-header-remove] {
}
[data-go-cart-header-sum] {
}

/* footer row */
[data-go-cart-footer-title] {
}
[data-go-cart-footer-price] {
}
[data-go-cart-footer-count] {
}
[data-go-cart-footer-remove] {
}
[data-go-cart-footer-sum] {
}
```

Note: `[data-go-cart-item-*]` attributes on individual cart item rows are unchanged.

---

# v1.2.0

_Released 2025-09-30_

Maintenance release — no integration-facing changes.

---

# v1.1.0

_Released 2025-09-30_

Adds `<go-sign-in>` and `<go-checkout-form>` tags, introduces a `forms` config section for adding extra fields, and fixes form submission to fire `go-submit` on success; the `form-id` values for sign-up and login forms changed.

## New

- `<go-sign-in>` — renders the sign-in form; fires `go-success` on the host element when authentication succeeds.
- `<go-checkout-form>` — renders the guest checkout form. Accepts a `custom` boolean attribute; when set, you supply your own `<go-input>` children instead of the default field set.
- `go.defineConfig({ forms: { checkoutGuest: { additionalFields: [...] } } })` — extend the checkout form with additional fields (e.g. a newsletter checkbox) defined in your page script.

## Changed (behavior)

- `<go-form>` now fires `go-submit` on the form element when validation passes, instead of `success`. Update any listeners attached to the form element accordingly.
- API-level error messages returned from the server are now rendered inside the form's error block, below field-level errors.

## Fixed

- Clicking the "Add to cart" button no longer throws when `go.config.urls.cart` is set — the navigation function was misnamed in the previous release and never ran.

## Breaking → migration

### `form-id="signup"` renamed to `form-id="signUp"`

The `<go-form>` sign-up form identifier changed to camelCase. Update any `<go-signup>` or directly-authored `<go-form>` markup.

Before:

```html
<go-signup></go-signup>
<!-- or -->
<go-form form-id="signup"></go-form>
```

After:

```html
<go-signup></go-signup>
<!-- or -->
<go-form form-id="signUp"></go-form>
```

### `form-id="login"` renamed to `form-id="signIn"`

The login form identifier was renamed to `signIn` for consistency with the new `<go-sign-in>` tag.

Before:

```html
<go-form form-id="login"></go-form>
```

After:

```html
<go-form form-id="signIn"></go-form>
```

### `go.config.navigatoTo` renamed to `go.config.navigateTo`

The navigation callback was misspelled in v1.0.0. Any page script that read or overrode the function by name must be updated.

Before:

```js
go.defineConfig({ navigatoTo: url => myRouter.push(url) })
```

After:

```js
go.defineConfig({ navigateTo: url => myRouter.push(url) })
```

---

# v1.0.0

_Released 2025-09-25_

Initial release of the gomus-webcomponents library — a set of `<go-*>` custom elements covering the full museum ticketing flow from ticket selection through cart and checkout.

## New

**Ticket selection**

- `<go-ticket-selection filters="…">` — outer wrapper; set one or more filter tokens to control which ticket types and UI panels are active.
- `<go-ticket-segment filters="…">` — a bookable segment (one product group + date) inside a selection. Nest one or more inside `<go-ticket-selection>`.
- `<go-calendar>` — date picker driven by availability; appears when the active filter exposes a calendar.
- `<go-timeslots>` — time-slot picker for timeslot-based tickets; appears when the active filter exposes timeslots.
- `<go-tickets>` — quantity selectors for available tickets in the current segment.
- `<go-tickets-empty>` — rendered when no tickets are available for the selected date/time.
- `<go-tickets-sum>` — displays the running total across all ticket segments.
- `<go-ticket-segment-body>`, `<go-ticket-segment-sum>`, `<go-ticket-segment-empty>` — composable sub-parts of a segment.
- `<go-add-to-cart-button>` — add-to-cart trigger; disabled automatically when capacity is zero or no time is selected.

**Filter tokens** (pass to the `filters` attribute):

| Token                       | Use case                                       |
| --------------------------- | ---------------------------------------------- |
| `ticket:timeslot`           | Admission tickets with time-slot selection     |
| `ticket:day`                | Admission tickets valid for a full day         |
| `ticket:annual`             | Annual / membership tickets                    |
| `event:admission`           | Event admission (no separate date picker)      |
| `event:admission:day`       | Event admission with day-level date selection  |
| `event:admission:timeslot`  | Event admission with timeslot selection        |
| `event:price`               | Date-level prices for a single event           |
| `events:admission`          | Multi-event admission listing                  |
| `events:admission:day`      | Multi-event admission with day selection       |
| `events:admission:timeslot` | Multi-event admission with timeslot selection  |
| `events:price`              | Date-level prices across a multi-event listing |

**Cart**

- `<go-cart>` — cart shell; renders a self-contained cart layout by default.
- `<go-cart-items>` — list of cart line items.
- `<go-cart-coupons>` — coupon input and applied-coupon list.
- `<go-cart-subtotal-amount>` — subtotal before discount.
- `<go-cart-discounted-amount>` — discount amount applied.
- `<go-cart-total-amount>` — final total.
- `<go-cart-empty>` — shown when the cart has no items.
- `<go-cart-counter>` — item count badge (for embedding in nav/header areas).

**Checkout & order**

- `<go-checkout-form>` — collects visitor data and submits the order; wraps standard booking fields.
- `<go-order>` — order confirmation view.
- `<go-order-breakdown>` — itemized price breakdown inside the order confirmation.
- `<go-order-invoice-id>` — displays the invoice reference number.

**Authentication**

- `<go-sign-up>` — visitor registration form.
- `<go-sign-in>` — login form.
- `<go-password-reset>` — password-reset request form.

**Profile**

- `<go-profile-overview>`, `<go-profile-details>`, `<go-profile-password>` — account management views for signed-in visitors.

**Forms**

- `<go-form>`, `<go-field>`, `<go-all-fields>`, `<go-submit>`, `<go-form-feedback>`, `<go-errors-feedback>`, `<go-success-feedback>` — composable form primitives for custom booking forms.

**Utility**

- `<go-init>` / `<gomus-init>` — initializes the shop connection (set `shop-url` and `locale` here).
- `<go-if>` — conditional rendering driven by cart / session state.
- `<go-link>` — navigation link that respects the shop's locale and base URL.
- `<go-donations>` — optional donation selector for checkout flows.
- `<go-coupon-redemption>` — standalone coupon code entry (outside the cart).
- `<go-annual-ticket-personalization>`, `<go-annual-ticket-personalization-form>` — personalization fields for annual/membership tickets.
