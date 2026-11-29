# Almanac: data model today

What the Almanac records as it is built today, inside the main FunDive
application ([github.com/fundive/fundive](https://github.com/fundive/fundive)).
Every shop that runs FunDive has these tables in its own database. Nothing has
moved to this repository's central database yet; see [roadmap.md](roadmap.md).

FunDive documentation: the `almanac_records` section of
[data-model.md](https://github.com/fundive/fundive/blob/main/docs/data-model.md)
and [wildlife-taxa.md](https://github.com/fundive/fundive/blob/main/docs/wildlife-taxa.md)
(also at [fundive.github.io/fundive](https://fundive.github.io/fundive/)).

## What a record is

One record is one diver's observation of one dive site on one date. Records are
filed against the shared dive-site catalog (`dive_sites`, see the
[Ocean Data](https://github.com/fundive/ocean-data) project) and read back by
calendar day.

## `almanac_records`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | uuid | Primary key |
| `created_at`, `updated_at` | timestamptz | |
| `diver_id` | uuid → `auth.users` | The diver who filed it |
| `site_id` | uuid → `dive_sites` | `ON DELETE RESTRICT`: a site with records is retired, not deleted |
| `obs_date` | date | The day observed |
| `air_temp_c`, `water_temp_c` | numeric(4,1) | Optional |
| `visibility_m` | numeric(4,1) | Optional |
| `current_strength` | text | `calm`, `light`, `moderate`, `strong`, `very_strong` |
| `wave_height_m` | numeric(3,1) | Optional |
| `wave_period_s` | numeric(3,1) | Optional |
| `weather` | text | `clear`, `partly_cloudy`, `cloudy`, `overcast`, `rain`, `thunderstorm`, `windy`, `fog`, `typhoon` |
| `coral_health` | text | One overall impression: `excellent`, `good`, `fair`, `poor`, `bleaching`. Colony-level coral measurement is the [Coral Tracker](https://github.com/fundive/coral-tracker) |
| `elevation_m`, `route_condition`, `summit_visible` | | Only for adventure (non-dive) sites. `route_condition`: `dry`, `wet`, `muddy`, `icy`, `snow`, `rockfall` |
| `status` | text | `pending`, `approved`, `rejected` |
| `approved_by`, `approved_at`, `staff_notes` | | Set when staff rule on it |

One record per diver, site and day: `unique (site_id, obs_date, diver_id)`. A
second submission for the same site and day revises the first while it is
still pending.

Trash readings used to be columns on this table. Migration
`20261129100000_trash_logs` moves them to the
[Trash Tracker](https://github.com/fundive/trash-tracker) and drops them here.
That migration is on FunDive branch `modular-ocean-features`
([pull request #1](https://github.com/fundive/fundive/pull/1)), not yet merged.

## Wildlife sightings

What a diver saw is not stored on the record. It is one row per animal in
`almanac_sightings`, pointing at the species catalog:

- **`taxa`**: one row per organism, keyed on its scientific name, at any rank
  from phylum to species (a diver who is sure it was a ray but not which one
  files at the rank they can honestly reach).
- **`taxon_names`**: common names, any number per taxon, each tagged with its
  language (English, Traditional Chinese, Japanese).
- **`almanac_sightings`**: a record's animals, each either a `taxon_id` or a
  `raw_label` (free text filed before the catalog existed, waiting for staff to
  map it).

A sighting filed in any language counts toward the same animal. Divers can
propose a missing taxon by scientific name; staff approve, reject or merge it,
and a record that names an unreviewed taxon cannot be approved. Migrations:
`20260909100000_wildlife_taxa`, `20260909110000_seed_wildlife_taxa` (about 100
starter taxa), `20260909120000_almanac_wildlife_backfill`. The species catalog
is planned to move to [Ocean Data](https://github.com/fundive/ocean-data).

## Writes and reads

Signed-in users may only read the table. Every write goes through a
`SECURITY DEFINER` function:

| Function | Who | What |
| --- | --- | --- |
| `submit_almanac_record` | any signed-in diver | Files or revises the caller's own record, always as `pending`. Refuses a future date (one day of slack for time zones) and a record staff have already ruled on |
| `withdraw_almanac_record` | the record's author | Deletes the caller's own pending record |
| `moderate_almanac_record` | staff and admins | Approves or rejects, with an optional note |
| `almanac_records_in_range` | any signed-in diver | Approved records for a range of days, with site and contributor names |
| `almanac_pending_records` | staff and admins | The review queue |

Row-level security: a diver reads their own records (any status) and every
approved record; staff and admins read all records.

## Turning it on and off

A shop includes the Almanac with `features.almanac` in its `fundive.config.ts`
(on unless set to `false`). The flag is on FunDive branch
`modular-ocean-features`, not yet merged. The tables exist in every shop's
database either way.

## Migration history

`20260818000000_almanac_records`, `20260820000000_almanac_by_dive_site`,
`20260827200000_almanac_trash`, `20260905100000_almanac_trash_bands`,
`20260905110000_almanac_withdraw`, `20260909100000`–`20260909140000` (wildlife
catalog), `20260923100000_drop_profile_nickname`, and, unmerged,
`20261129100000_trash_logs`.
