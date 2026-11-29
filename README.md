<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.svg">
  <img src="assets/logo-on-light.svg" alt="FunDive Almanac" width="560">
</picture>

# FunDive Almanac

**Crowdsourced dive-site conditions and wildlife sightings, shared by every FunDive deployment.**

Divers record what the weather, the water and the wildlife were like at a dive site on a given day: air and water temperature, visibility, current, waves, weather, and sightings keyed on scientific names. Pooled across every shop that turns it on, the record shows seasonal trends at each site and for particular species that no single shop's memory can.

Almanac is one of the crowdsourced ocean-data projects of
[FunDive](https://github.com/fundive/fundive), the free, open-source,
self-hostable platform for running a dive center. Each shop hosts its own
FunDive, with its own bookings and customer data. The ocean-data projects are
different: each has one central database that every FunDive deployment reads
from and contributes to, so observations from every participating shop add up
to one shared record.

## Status

**Planning.** Almanac works today, but inside FunDive: as the `almanac_records` and `almanac_sightings` tables, and the `/almanac` page, in each
shop's own database. This repository is where it moves to. It will hold:

- the schema and migrations for the central database;
- the API that FunDive deployments submit to and read from;
- moderation, so every record is reviewed before it is published;
- open-data exports of the approved, de-identified record.

A shop switches it on or off in its `fundive.config.ts`. The dive-site and
species catalogs that the ocean-data projects share live in a separate small
project, `ocean-data`.

## Documentation

- [docs/data-model.md](docs/data-model.md): what Almanac records today, as built inside FunDive
- [docs/roadmap.md](docs/roadmap.md): the move to this repository's central database, and the open design questions
- [CONTRIBUTING.md](CONTRIBUTING.md): license, sign-off, and where changes go today

## Hosting

The central database will be run by the FunDive project, and
[Fun Divers Taiwan](https://www.fundiverstw.com), the Taipei dive shop that
field-tests FunDive, has agreed to cover its hosting costs. It does not exist
yet. The hosting account is to be held by the project, with the shop as the
paying party: paying for hosting does not make the shop the owner of the
project or its data, and it owns no copyright in either.

## License

Copyright (C) 2026 Eric Odle and FunDive contributors

The code is free software under the **GNU Affero General Public License,
version 3 or later** (`AGPL-3.0-or-later`); see [LICENSE](LICENSE). The license
for the published data is still to be decided.

Contributions are welcome. Commits are signed off under the
[Developer Certificate of Origin](https://developercertificate.org/)
(`git commit -s`), as in the main FunDive repository.
