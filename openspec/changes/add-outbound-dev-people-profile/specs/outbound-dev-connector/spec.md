# outbound-dev-connector (delta)

## ADDED Requirements

### Requirement: One person by LinkedIn profile URL
`outbound-dev#people/profile` SHALL send `POST /people/search` with the
caller's `linkedinUrl` and `limit: 1`, stated by `input.toRequest`. It SHALL
require `linkedinUrl` and accept no other field. It SHALL price a leaf
`PER_UNIT` in `RESULT` units at 0.002 dollars, with evidence counting the
rows in `data`, and estimate one. It SHALL remove the same six workspace
fields from its output as the three searches, with the same
`output.fromResponse`.

#### Scenario: A profile is found
- **WHEN** the answer's `data` holds one person
- **THEN** usage is `{credits: {default: 0.002}, evidence: {RESULT: 1}}`

#### Scenario: A profile is not found
- **WHEN** the answer is `200` with an empty `data`
- **THEN** usage is `{credits: {}, evidence: {RESULT: 0}}` and
  `isProviderError` is false

#### Scenario: A search is sent to the lookup
- **WHEN** the body carries `query`, `filters`, `limit` or `cursor`
- **THEN** the input gate refuses it and no request is sent
