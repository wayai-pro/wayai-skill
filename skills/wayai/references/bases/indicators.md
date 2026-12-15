# Indicators computed from a base

An organization's indicator can take its values from a base instead of from people entering them: the
base counts or measures one record type's records, period by period. Connecting one, in the web app:
[performance.md](../performance.md#an-indicator-computed-by-a-base). Open this when an indicator's
values come from a base, when one reads "source unavailable", or before a base change that might stop
one.

## What the base computes

An indicator bound to a base states, once, at the bind:

- **One record type**, and **a filter** in the [Filter DSL](records.md) (no `search`) over its
  `data.<field>` paths and the record's own metadata (`id`, `external_id`, `created_at`, `archived`, …).
- **One measure**: the number of records, the number of distinct values of a field, or the sum,
  average, minimum or maximum of a `number` or `integer` field.
- **A time field** that places each record in a period: `created_at`, `updated_at`, or a `data.<field>`
  declared `format: date-time` or `date`. A `date` value falls on its own day.
- **A period** (a day, an ISO week from Monday, or a month) **in an IANA time zone**.
- **Up to 3 dimensions** to slice by: top-level `string`, `number`, `integer` or `boolean` fields.

Archived records count; deleted ones do not. A record whose time field holds no date counts in no period.

Each period answers its total, and when sliced, its largest slices by record count, at most 20. **A slice
of fewer than 5 records is never named**: it folds into "other" with every slice past the top. "Other" is
measured over its own records, so its average or distinct count is exact, not derived from the named
slices.

That threshold counts records, not people, and it hides only a small slice's name: a period's total
and "other" are answered whatever their size, and comparing reads sliced different ways can narrow a
figure down. A period with one record still shows that record's value. Choose the record type, filter
and period so that no figure describes one person, and treat what an indicator shows as visible to
everyone who can see the indicator.

The figures lag record writes by moments: each answer states the instant through which every write is
counted, and a period is final only once that instant is past its end.

## Access rules

A dimension or filter field that an access rule of the record type names (`x-access`, see
[access.md](access.md)) slices or selects records by person or by access value, which can expose a
per-person figure to everyone who sees the indicator. The bind is refused until the person binding
confirms each such field.

## What stops an indicator's source

The source stands only while everything the bind stated still holds. Each of these makes the
indicator show "source unavailable"; none is an error in the base.

Until the indicator is bound again:

- A promote removes the record type or a field the indicator names, or changes a field's type or
  `format` so it no longer fits (a measured field no longer numeric, the time field no longer a date).
- An access rule starts naming a dimension or filter field the binder never confirmed.
- The base is destroyed, even if a new base later takes its id.
- Someone revokes its binding at the base, on the base's **Bindings** tab in the web app or with
  `wayai bases bindings`: `list` names each indicator the base computes, by its id and its area's, and
  `revoke <record_id>` cuts one off. On the tab, a revoke by an admin of the indicator disconnects it
  instead: the values the base computed are removed, and new ones are entered by hand.

For as long as it lasts:

- The base keeps its data on the local analytics tier, which computes no indicator.
- The organization's plan does not include bases, or its base operations for the period are used up.

Archiving the indicator pauses its source; restoring it resumes the same bind.

## Cost

Each read of an indicator's values from a base counts on the plan's base operations as one
`wayai bases sql` query does, never on a hub's operations.
