# `<go-annual-ticket-personalization>`

Since `v1.10.0`

The annual-ticket personalization journey. `<go-annual-ticket-personalization>` lists the
annual tickets in an order and links each one to its personalization page;
`<go-annual-ticket-personalization-form>` collects the start date and the holder data for every
personalization on a ticket. For the end-to-end journey — offer, checkout, confirmation, then
personalization — see **Flows / Annual Passes**.

## Examples

List the annual tickets in an order (one block per ticket, with a “Personalize” link for tickets
that still need data, and a status line for the others):

```html
<go-annual-ticket-personalization token="YOUR_ORDER_TOKEN"></go-annual-ticket-personalization>
```

Personalization form. You supply **one** `<go-personalization-form>` template; the component
duplicates it once per personalization on the ticket (so a ticket with three holders renders three
copies of your block). The outer `startAt` field is the ticket’s valid-from date:

```html
<go-annual-ticket-personalization-form {token} {ticketSaleId}>
  <go-form form-id="ticketPersonalization" custom>
    <section class="form-section">
      <h3>Start date of the annual ticket</h3>
      <go-field key="startAt" required></go-field>
    </section>

    <go-personalization-form>
      <go-form form-id="personalization" custom>
        <section class="form-section">
          <h3>Personal Information</h3>
          <go-field key="firstName" required></go-field>
          <go-field key="lastName" required></go-field>
          <go-field key="dateOfBirth" required></go-field>
          <go-field key="email" required></go-field>
          <go-field key="confirmEmail" required></go-field>
        </section>

        <section class="form-section">
          <h3>Address</h3>
          <go-field key="addressee"></go-field>
          <go-field key="street" required></go-field>
          <go-field key="postcode" required></go-field>
          <go-field key="city" required></go-field>
          <go-field key="country" required></go-field>
          <go-field key="language" required></go-field>
        </section>
      </go-form>
    </go-personalization-form>

    <go-success-feedback></go-success-feedback>
    <go-submit>Submit Personalizations</go-submit>
  </go-form>
</go-annual-ticket-personalization-form>
```

When the ticket requires a photo, add a file `<go-field key="photo" required>` inside
`<go-personalization-form>`. A photo is uploaded per personalization and the submit is blocked
until every required photo is present.

The address fields are optional _(Since `v4.37.1`)_. For a `street`, `postcode` or `city` that
the form leaves out, or that is not `required` and stays empty, the component sends `n/a`, as the
guest checkout does.

## Attributes

`<go-annual-ticket-personalization>`:

| Attribute | Type   | Default | Description                                        |
| --------- | ------ | ------- | -------------------------------------------------- |
| `token`   | string | —       | Order token whose annual tickets should be listed. |

`<go-annual-ticket-personalization-form>`:

| Attribute        | Type   | Default | Description                                           |
| ---------------- | ------ | ------- | ----------------------------------------------------- |
| `token`          | string | —       | Order token the personalization belongs to.           |
| `ticket-sale-id` | number | —       | ID of the ticket within the order being personalized. |

## Events

`<go-annual-ticket-personalization>` emits no custom events.

`<go-annual-ticket-personalization-form>`:

| Event            | Description                                                                                                                                                                                                                                                       | `detail`                                                                                        | bubbles | Since        |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------- | ------------ |
| `go-form-failed` | Fires when a photo upload or the final submit is rejected, **before** the message renders in `<go-errors-feedback>`. Cancelable; `detail` is live — bubbles from the outer `<go-form>` through this element. See "Handling API errors" in the Forms documentation | `{ formId: 'ticketPersonalization', apiAction: undefined, errors: [message], fieldErrors: {} }` | yes     | `v4.24.0`    |
| `go-success`     | Fires on this element when the holder data was sent, before the form navigates (if a submit URL is set)                                                                                                                                                           | —                                                                                               | yes     | `v4.40.0` |

The form submits when the nested `<go-submit>` button fires
its built-in submit (see the `<go-form>` component). On success it shows the
`ticket.annual.personalization.list.allPersonalized.description` text in a `<go-success-feedback>` you place inside the
outer `<go-form>`, fires `go-success`, runs the optional, deprecated `forms.personalization.beforeSubmit(data)` hook (see
Configuration), then navigates to the URL returned by `urls.annualTicketPersonalizationFormSubmit(token)` (both set via
`go.config`). Without that URL the form stays on the page and shows the message. While the data is being sent, and after it was sent, a second click sends nothing; after a failed submit
the form can be sent again. This counts per ticket: when you change `ticket-sale-id` on a mounted form, its messages are
cleared and the new ticket can be sent. If a submit is still running at that moment, it finishes for the old ticket, but
shows no message, fires no `go-success` and does not navigate _(Since `v4.40.0`)_.

## Styling

`<go-annual-ticket-personalization>` renders one list per ticket:

- `.go-annual-ticket` — the `<ul>` for one ticket; carries `data-ticket-sale-id` and `data-status`:
  `not_ready_to_send`, `ready_to_send` or `sent_at` _(Since `v4.40.0`)_
- `.go-annual-ticket-title` — the ticket title
- `.go-annual-ticket-personalization-count` — the “Personalization #n” count line
- the “Personalize” link only renders while a ticket still needs personalizing (`not_ready_to_send`)
- `.go-annual-ticket-status` — once a ticket needs no more data, the line that says all data is in
  (`ready_to_send`) or when the ticket was sent (`sent_at`) _(Since `v4.40.0`)_

`<go-annual-ticket-personalization-form>` adds no wrapper of its own — it composes `<go-form>`,
`<go-field>` and `<go-submit>` (style those via the forms component) and tags each cloned
`<go-personalization-form>` with `data-personalization-id`.

```css
.go-annual-ticket-title {
  font-weight: 600;
}
```

## Nesting

Both are standalone — no required parent. `<go-annual-ticket-personalization-form>` requires a
specific child structure instead: a `<go-form form-id="ticketPersonalization">` containing the
`startAt` field, exactly one `<go-personalization-form>` template, and a `<go-submit>`.

## Subcomponents

`<go-annual-ticket-personalization>` exposes none.

`<go-annual-ticket-personalization-form>` is composed from:

- `<go-personalization-form>` — your repeated-per-holder template (cloned by the form, not a
  registered element)
- `<go-form>`, `<go-field>`, `<go-submit>` — from the forms component

## Conditional rendering with `<go-if>`

Since `v1.46.0`

Inside either element, `<go-if>` reads `data.personalizationDetails` (`order`, `ticketSale`).
Show content only once the order has loaded:

```html
<go-annual-ticket-personalization token="YOUR_ORDER_TOKEN">
  <go-if when="data.personalizationDetails.order">
    <p>Pick a ticket below to personalize it.</p>
  </go-if>
</go-annual-ticket-personalization>
```

## Configuration

Set these with `go.config({ urls: { … }, forms: { … } })` to wire the journey together:

| Option                                       | Purpose                                                                                                                                                                                                 |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `urls.annualTicketPersonalizationForm`       | `(token, ticketSaleId) => url` — target of the list’s “Personalize” link                                                                                                                                |
| `urls.annualTicketPersonalizationFormSubmit` | `(token) => url` — where the form navigates after a successful submit. Unset, the form stays on the page and shows its success message                                                                  |
| `forms.personalization.beforeSubmit`         | `(data) => void` — optional hook run after a successful finalize. **Deprecated:** it still runs as before, but logs a deprecation warning to the browser console every time it runs _(Since `v4.30.0`)_ |

## Localization

| Key                                                              | Purpose                                                                       |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ticket.annual.personalization.detail.title`                     | “Personalization #n” count label (with count)                                 |
| `ticket.annual.personalization.list.personalize.add`             | “Personalize” link text in the list                                           |
| `ticket.annual.personalization.list.allPersonalized.description` | Status line of a ticket that is ready to send, and the form’s success message |
| `ticket.annual.personalization.list.sentAt.title`                | Status line of a sent ticket (with `ticketTitle` and `sentAt`)                |
| `ticket.annual.personalization.photo.missing`                    | Error when a required photo is not provided                                   |
| `ticket.annual.personalization.photo.upload_failed`              | Error when a photo upload fails                                               |
