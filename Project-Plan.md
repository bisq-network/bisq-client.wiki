# Objective
To develop a fully featured cross-platform mobile application capable of interacting with the Bisq network with the ultimate goal of integrating a Bisq instance natively and not require connecting to an external instance.

# Goals
- Support both major mobile platforms: iOS and Android.
- Support privacy focused Android-based alternatives, primarily CalyxOS and GrapheneOS.
- Allow users to perform actions deemed necessary directly from within the mobile app.

# Milestones
In order to deliver a fully featured app, milestones are defined to work towards a fully featured app. Each milestone is intended to be completed sequentially and may be delivered across several subsequent releases. Note, features not specifically mentioned in any milestone may be added during a milestone to complement another feature or on an as-needed basis.

## Milestone 1: Minimum viable product (MVP)
To be considered an MVP, we need the equivalent feature set to the existing mobile app. The following features are to be included in this milestone:
- Connect to and communicate with an externally running Bisq instance
- Receive notifications of important events (e.g. offer alert, offer taken, trade status changed, message received, etc)

## Milestone 2: Address concerns that may reduce support cases
Since a majority of support cases concern open trades, implement features that may help to reduce the amount of support cases. The following features are to be included in this milestone:
- View open trades (i.e. status)
- Manage open trades (confirm payment received, acknowledge payment sent)
- Request trade mediation/arbitration
- Initiate and respond to peer messages

## Milestone 3: Edit open offers
Based on market fluctuations or other conditions, users may have an urgent need to change an open offer as soon as possible and doing this via the mobile app may be the most convenient way. The following features are to be included in this milestone:
- Edit open offer
- Disable open offer
- Delete open offer

## Milestone 4: Take and make offers
Allowing users to take and make offers directly from within the mobile app may help improve liquidity. The following features are to be included in this milestone:
- View open offers
- Take offer
- Make offer

## Milestone 5: Manage funds
Being able to receive funds would allow users to quickly fund their wallet if they have insufficient funds for an offer. The following features are to be included in this milestone:
- Receive funds
- Send funds

## Milestone 6: Manage accounts
Being able to add an account would allow users to quickly add a new account type. The following features are to be included in this milestone:
- Add account (fiat and altcoin)
- Remove account