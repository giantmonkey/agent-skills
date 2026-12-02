# `<go-calendar>`

Since `v1.0.0`

The `<go-calendar>` component renders a calendar widget to select dates with available tickets.
Place it inside `<go-ticket-selection>`.

## Examples

Basic:

```html
<go-calendar></go-calendar>
```

Inside a ticket selection (calendar + timeslots + tickets):

```html
<go-ticket-selection filters="ticket:timeslot" event-ids="263">
  <go-calendar></go-calendar>
  <go-timeslots></go-timeslots>
  <go-tickets></go-tickets>
</go-ticket-selection>
```

## Attributes

| Attribute               | Type   | Default | Description                                                                   | Since     |
| ----------------------- | ------ | ------- | ----------------------------------------------------------------------------- | --------- |
| `availability-override` | string | —       | Name of a global function that overrides each date's availability — see below | `v4.12.0` |

### availability-override

By default a date is clickable when gomus has tickets on sale for it, and blocked otherwise.
`availability-override` lets you overrule that, one date at a time.

Your function is called for every rendered date. It receives the date as `YYYY-MM-DD` plus the
availability gomus arrived at on its own, and returns one of:

| Return value     | Effect                                                                           |
| ---------------- | -------------------------------------------------------------------------------- |
| `'available'`    | Date is clickable                                                                |
| `'sold_out'`     | Date is shown but not selectable — gets `data-unavailable` and `.is-unavailable` |
| `'unavailable'`  | Date is blocked — gets `data-disabled` and `.is-disabled`                        |
| `'pass_through'` | Don't override this date — keep what gomus decided                               |

There are two ways to supply it. As an attribute naming a global function — use this when your page
is plain HTML or comes out of a CMS:

```html
<script>
  window.shopAvailability = function (date, defaultAvailability) {
    // keep Christmas Eve closed, whatever gomus says
    if (date.endsWith('-12-24')) return 'unavailable'
    return 'pass_through'
  }
</script>

<go-ticket-selection filters="ticket:timeslot">
  <go-calendar availability-override="shopAvailability"></go-calendar>
</go-ticket-selection>
```

Or as a property on the element, which keeps the function out of the global scope:

```html
<go-ticket-selection filters="ticket:timeslot">
  <go-calendar id="calendar"></go-calendar>
</go-ticket-selection>

<script>
  var boxOfficeOnly = ['2026-08-01', '2026-08-02']

  customElements.whenDefined('go-calendar').then(function () {
    document.getElementById('calendar').availabilityOverride = function (date, defaultAvailability) {
      // open the dates that are bookable at the box office only, so you can show your own note
      if (boxOfficeOnly.indexOf(date) !== -1) return 'available'
      return 'pass_through'
    }
  })
</script>
```

Use **one or the other** on a given calendar, not both. Setting the attribute _and_ assigning the
property to the same element leaves the two fighting over one value, and which one wins depends on
when your script runs relative to the component bundle.

Things to know:

- The function must be **synchronous and fast**. It is asked about every cell of the grid, including
  the neighbouring-month days that fill out the first and last week, more than once each per render —
  a few hundred calls for one month view. Never fetch inside it.
- **It also has a say in the [opening month](#opening-month).** While the calendar looks for the
  first bookable month, your function is asked about days that are not on screen, up to 12 months
  ahead. A day it returns `'available'` for counts as bookable, a day it closes does not.
  _(Since `v4.37.0`)_
- **The calendar only repaints when the value you gave it changes.** If your rule depends on data you
  load yourself, the calendar will not notice that data arriving — assign the property again, with a
  new function, once you have it:

  ```html
  <script>
    fetch('/my/closed-days.json')
      .then(function (r) {
        return r.json()
      })
      .then(function (closed) {
        document.getElementById('calendar').availabilityOverride = function (date, defaultAvailability) {
          return closed.indexOf(date) !== -1 ? 'unavailable' : 'pass_through'
        }
      })
  </script>
  ```

  Replacing the **global function** the attribute names does not repaint anything. The name is looked
  up again on every call, so a swapped global only takes effect the next time the calendar repaints
  for some other reason. Use the property form when your rule depends on data you load.

- `defaultAvailability` is what gomus knows **at that moment**. Any date gomus has said nothing about
  — the availability request is still in flight, or the date is outside the range it loaded — comes
  through as `'available'`; the calendar re-renders with the real values once the response arrives.
  Rules that branch on `defaultAvailability` see both passes.
- **Dates before today stay blocked.** The calendar disables them regardless of your override, so
  returning `'available'` for a past date has no effect.
- **Opening a date does not create tickets for it.** A date gomus has nothing on sale for becomes
  clickable with an empty timeslot picker and an empty ticket list — which is the point. Use
  `<go-if>` to render your own "please call us" note for those dates.
- A function that **throws**, or returns anything else — including nothing at all, or a `Promise` from
  an `async` function — falls back to the gomus default for that date. A faulty override never breaks
  the calendar. Each kind of problem is reported with a **single** `console.error`, not one per date,
  so one message stands for the whole grid.
- An `availability-override` that does not name a function on `window` logs a single `console.warn`;
  the gomus defaults are used.

## Events

| Event            | Description                                                                                               | `detail`                                                                | bubbles |
| ---------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------- |
| `go-date-select` | The selected date changes; also fires once when the calendar preselects from the parent's `selected-date` | `{ selected }` — the picked date; `String(selected)` gives `YYYY-MM-DD` | yes     |

Picking a **different** date resets the surrounding selection's selected timeslot; re-picking the
already-selected date keeps it.

## Styling

The `<go-calendar>` component provides multiple data attributes for styling and customization.

### CSS Selectors

- `[data-calendar-root]`: Root container.
- `[data-calendar-header]`: Calendar header area.
- `[data-calendar-grid]`: Grid layout for dates.
- `[data-calendar-cell]`: Each date cell.
- `[data-calendar-cell][data-unavailable]`: Marks sold-out dates.
- `[data-calendar-cell][data-disabled]`: Marks disabled dates.
- `[data-calendar-cell][data-value]`: The cell's date as `YYYY-MM-DD`.
- `[data-calendar-cell][data-selected]`: Styles for the selected date.
- `[data-calendar-cell][data-today]`: Highlights the current day.
- `[data-calendar-cell][data-outside-month]`: Days from the previous/next month that fill out the grid.

### Class hooks

Each part carries a class: `.go-calendar-root` (root), `.go-calendar-heading` (month/year heading),
`.go-calendar-prev-button` / `.go-calendar-next-button` (month navigation), `.go-calendar-grid`,
`.go-calendar-grid-head`, `.go-calendar-grid-body`, `.go-calendar-grid-row` and `.go-calendar-cell`.

Each day also carries classes, which `availability-override` drives:

- `.go-calendar-day`: Every day.
- `.go-calendar-day.is-disabled`: Blocked day (`'unavailable'`).
- `.go-calendar-day.is-unavailable`: Sold-out day (`'sold_out'`).
- `.go-calendar-day.is-selected`: The selected day.

### CSS Example

```css
[data-calendar-cell][data-selected] {
  background-color: #12826a;
  color: #fff;
}
```

## Nesting

Must be placed inside `<go-ticket-selection>`. The calendar renders only while one of the active
`filters` uses a calendar (e.g. `ticket:timeslot`, `ticket:day`, `event:admission`). `ticket:flex`
doesn't — flex tickets are sold without a date _(Since `v4.28.0`)_.

With `ticket:day`, flex tickets don't count towards a date's availability. A date is offered only
when a dated day ticket is on sale for it. _(Since `v4.28.0`)_

If the surrounding `<go-ticket-selection>` carries a `selected-date` attribute, the calendar opens
at that date's month with the day preselected, and follows later changes to the attribute. The
preselection is announced with a single `go-date-select` event. _(Since `v4.20.1`)_

## Subcomponents

None.

## Conditional rendering with `<go-if>`

A date you opened with `availability-override` has no timeslots and no tickets behind it, so pair it
with your own note. Give `<go-if>` a global function and it gets the current selection:

```html
<go-ticket-selection filters="ticket:timeslot">
  <go-calendar availability-override="shopAvailability"></go-calendar>
  <go-if when="isBoxOfficeDate(data)" then="show">
    <p>This date is only bookable at our box office — please call us.</p>
  </go-if>
  <go-timeslots></go-timeslots>
  <go-tickets></go-tickets>
</go-ticket-selection>
```

```js
window.boxOfficeOnly = ['2026-08-01', '2026-08-02']

window.isBoxOfficeDate = function (data) {
  var selected = data.ticketSelection.selectedDate
  return !!selected && window.boxOfficeOnly.indexOf(String(selected)) !== -1
}
```

## Opening month

Since `v4.37.0`

The calendar opens on the current month. When that month has no bookable day from today on, it
moves to the first month that has one, so a seasonal or sold-out offer does not start on an empty
month. This is on by default and needs no attribute. It works with every filter that shows a
calendar: tickets, events and group tours.

- **What counts as bookable:** a day that is not in the past and is `'available'` after your
  `availability-override`. Sold-out and blocked days do not count.
- **Only the shown month moves.** No day is selected and no `go-date-select` fires.
- **The calendar renders the current month first** and moves a moment later, once the
  availability has loaded.
- **How far it looks:** first in the current month and the two after it, which the calendar loads
  anyway. After that it asks for later days, one request at a time and at most five, up to 12
  months from today. With no bookable day in that time the calendar stays on the current month.
- **With `selected-date`** on the surrounding `<go-ticket-selection>` the calendar opens on that
  date's month and does not look further.
- **The visitor comes first.** Once the visitor pages to another month or picks a day, the
  calendar never moves the month on its own.
- **The month is decided once.** After that, a new `availability-override` function or, for a
  group tour, another headcount or language changes the days but does not move the month again.
- **A group tour calendar** decides once the tour has loaded, for the headcount and language set
  at that moment.

## Group tours

Since `v4.35.0`

Inside a selection with `filters="tour"`, a day is clickable when the tour has a start time on it
for the chosen headcount and, once one is picked, the language. The days are asked for again when
either changes, so a day can become blocked while it is selected — `<go-tour-timeslots>` then lists
no start time for it. Without a `tour-id` on the selection the calendar renders nothing.
`availability-override` works as for tickets.

## Localization

Since `v4.31.1`

`datepicker.aria.select` and `ticket.timeSlot.noAvailable` ship with gomus in every shop language.
A shop can override any key below in its translations. A shop without the sold-out text gets the
built-in "Ausverkauft" in German and "Sold out" in any other language.

The month buttons show the name of the month they go to, e.g. "Oktober" and "Dezember" under
"November 2026", in the shop language. Their screen-reader name is the month name followed by
what the button does, e.g. "Oktober, vorheriger Monat". A shop without those texts gets built-in
ones in de, en, fr, it, nl and lb, and English in any other language. _(Since `v4.31.6`)_

| Key                           | Purpose                                                                                                                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `calendar.previousMonth`      | Screen-reader name of the previous-month button (`.go-calendar-prev-button`). `{{month}}` is the month the button shows. Keep it at the start, so the name begins with the visible text (WCAG 2.5.3). _(Since `v4.31.6`)_ |
| `calendar.nextMonth`          | Screen-reader name of the next-month button (`.go-calendar-next-button`). `{{month}}` is the month the button shows. Keep it at the start. _(Since `v4.31.6`)_                                                            |
| `datepicker.aria.select`      | Screen-reader name of the calendar, followed by the shown month.                                                                                                                                                          |
| `ticket.timeSlot.noAvailable` | Added to a sold-out day's screen-reader name after the date, e.g. "donderdag 5 november 2026, Uitverkocht". Blocked days keep the plain date. _(Since `v4.31.3`)_                                                         |
