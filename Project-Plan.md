# Objective
To develop a mobile application capable of interacting with the Bisq network. Ultimately the mobile application should not be required to connect to a running Bisq client/daemon, though it will need to initially.

# Goals
- Support the major mobile platforms: iOS and Android
- Support privacy focused Android-based alternatives, primarily CalyxOS and GrapheneOS
- Receive notifications of important events (e.g. offer alert, offer taken, trade status changed, message received, etc)
- View open trades (i.e. status)
- Manage open trades (confirm payment received, acknowledge payment sent)
- Manage open offers (disable, edit)
- View trade history including failed trades
- Take and make offers
- Manage accounts (add, remove)
- Manage funds (send, receive)

# Phases
Multiple phases will be needed in order to achieve the objective and goals.

## Phase 1: Minimum viable product (MVP)
To be considered an MVP, we need the equivalent feature set to the existing mobile app (receiving notifications), as well as the capability of managing open trades (deemed a high priority feature).
- Connect to a running Bisq client/daemon
- Receive notifications of important events (e.g. offer alert, offer taken, trade status changed, message received, etc)
- View open trades (i.e. status)
- Manage open trades (confirm payment received, acknowledge payment sent)

## Phase 2: Open offers and trade history
- Edit open offers
- Disable open offers
- View trade history including failed trades

## Phase 3: Taking and making offers
- Take offer
- Make offer

## Phase 4: Managing accounts
- Add account
- Remove account

## Phase 5: Manage funds
- Receive funds
- Send funds

## Phase 6: Remove dependency on a running Bisq client/daemon