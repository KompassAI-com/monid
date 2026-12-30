# Proposal: add-outbound-dev-people-profile

## Why

An agent that already holds a LinkedIn URL has no direct way to ask
outbound.dev who that person is. `outbound-dev#people/search` accepts a
`linkedinUrl`, but it reads as a search: the lookup is one optional field
among five, and its default page holds ten people's worth of balance for one
person.

## What Changes

- **One new id, `outbound-dev#people/profile`** ("Look Up LinkedIn
  Profile"). It takes a required `linkedinUrl` and nothing else, and
  `toRequest` states `limit: 1`. The native route is `POST /people/search`,
  shared with the search, so the endpoint declares its own `endpoint`
  (contactout's twins).
- **Billing**: leaf `PER_UNIT` in `RESULT` at 0.002 dollars, evidence
  counting the rows in `data`, estimate 1. A profile not found is free.
  0.002 is outbound.dev's published price per person returned
  (`docs.outbound.dev/billing`).
- **Output**: the same six workspace fields are dropped as on the searches
  (add-connector-outbound-dev design D5).

## Not changed

The three existing searches keep the 0.001 they pin. outbound.dev's
published price for them is now 0.002 per record; that is a price change for
existing callers, so it is left to its own change.

No schema or engine change, so there is no `design.md`.
