# Objective
To develop a mobile application capable of interacting with the Bisq network. Ultimately the mobile application should not be required to connect to a running Bisq client/daemon, though it will need to during initial phases of development.

# Goals
- Support the major mobile platforms: iOS and Android
- Support privacy focused Android-based alternatives, primarily CalyxOS and GrapheneOS
- Allow users to perform most actions from within the mobile app

# Phases
Three phases are defined to achieve the objective and goals. Phase 1 is intended to be completed first, with the subsequent phases potentially being worked on in parallel.

## Phase 1: Minimum viable product (MVP)
To be considered an MVP, we need the equivalent feature set to the existing mobile app (receiving notifications), as well as the capability of managing open trades (deemed a high priority feature).
- Connect to and communicate with an externally running Bisq client/daemon
- Receive notifications of important events (e.g. offer alert, offer taken, trade status changed, message received, etc)
- View open trades (i.e. status)
- Manage open trades (confirm payment received, acknowledge payment sent)

## Phase 2: Support the most common "actions"
Additional actions may be included in this phase, but as of now the following will be included:
- Edit open offer
- Disable open offer
- View trade history including failed trades
- Take offer
- Make offer
- Add account
- Remove account
- Receive funds
- Send funds

## Phase 3: Remove dependency on external Bisq client/daemon
This will be a major undertaking and require significant effort to achieve.