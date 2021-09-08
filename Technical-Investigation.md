This page attempts to answers questions around technical aspects and considerations.

## Native vs Cross-Platform Framework
- Does it make sense to utilize a cross-platform framework in order to support multiple platforms from a single code base?
- If so, what framework makes the most sense? (based on deciding factors such as project maturity, popularity, support, performance, language)
- If we decide on using a framework, can we use it to develop a single UI that supports all platforms, not just mobile (i.e. desktop, web, and mobile)?

## UI Design
- How much effort would it be to incorporate the UI designs provided by Pedro, as shown in [this proposal](https://github.com/bisq-network/proposals/issues/139)?

## Communication with the Bisq Client
- Should we utilize the Bisq GRPC or HTTP API?
- What functionality is missing from the API that would be needed for the mobile app? (is authentication implemented?)
- How would the pairing process work? We should be able to scan a QR code from the desktop application, but what about when running a headless client?

## Push Notifications
- We should be able to utilize the existing mobile relay node to send iOS and Android push notifications, but are there any changes required to the service?
- How can we support non-Google Android devices that do not have the Google Play services installed (i.e. CalyxOS, GrapheneOS, LineageOS) which are unable to utilize the Google push notification service?

## Integrated Bisq Client
- What is needed to support a truly independent app without the need of an external Bisq client? It might be possible to embed the current Bisq headless app into Android, since it is written in Java, but do we have any options for iOS?