# Tasks: add-outbound-dev-people-profile

- [x] 1. `endpoints/people-profile`: strict `linkedinUrl` body, `limit: 1`
      in `toRequest`, row-counted `PER_UNIT` at 0.002
- [x] 2. Replay tests (found, not found, refusal, estimate, gate), the wire
      test in `provider.test.ts`, and a gated live test
- [x] 3. The id added to `connectors/ids.lock.json`
- [ ] 4. Run the gated live test against outbound.dev's production API
