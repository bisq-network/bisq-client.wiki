This page covers technical aspects and considerations for implementing the application.

## Native vs Cross-Platform Framework
It makes sense to utilize a cross-platform framework for building the application in order to get support for multiple platforms out of the box from a single code base. Implementing a native application (i.e. Swift for iOS, Kotlin for Java) would double the amount of work required to support each platform. Additionally, some frameworks provide support for web and desktop so this could potentially become a universal UI for Bisq, not just for mobile.

There are numerous frameworks available so an evaluation and comparison is necessary of the most popular frameworks, for which I found the following:
| Framework | Supported Platforms`*` | Language | Mature | Popular | Longevity | Support |
| :-------- | :--------------------: | :------: | :----: | :-----: | :-------: | :-----: |
| [React Native](https://reactnative.dev/) | Android, iOS | JavaScript | :heavy_check_mark: | :question: | :question: | :question: |
| [Flutter](https://flutter.dev/) | Android, iOS, web, desktop | Dart | :question: | :question: | :question: | :question: |
| [Ionic Framework](https://ionicframework.com) | Android, iOS, web, desktop | Typescript | :question: | :question: | :question: | :question: |
| [Xamarin](https://dotnet.microsoft.com/apps/xamarin) | Android, iOS, Windows | C# | :question: | :question: | :question: | :question: |
| [Cordova](https://cordova.apache.org/) | Android, iOS, Windows | HTML5, CSS3, JavaScript | :question: | :question: | :question: | :question: |

`*` Native support, no external frameworks or third party projects required.

Based on the above comparison:
- If we also want to support web and desktop platforms, we should choose either Flutter or Ionic Framework.
- Flutter uses a relatively obscure programming language (Dart), so may not be the best choice since finding contributors experienced with it may prove challenging.
- Since it is a lot easier to find contributors experienced with Javascript/Typescript, it would make sense to choose Ionic Framework.

## UI Design
Ideally, we should attempt to incorporate the UI designs provided by Pedro, as shown in [this proposal](https://github.com/bisq-network/proposals/issues/139).
**Where are the full designs located?**

## Communicating with the Bisq Client
- Should we utilize the Bisq GRPC or HTTP API?
- What functionality is missing from the API that would be needed for the mobile app? (is authentication implemented?)
- How would the pairing process work? We should be able to scan a QR code from the desktop application, but what about when running a headless client?

## Push Notifications
- We should be able to utilize the existing mobile relay node to send iOS and Android push notifications, but are there any changes required to the service?
- How can we support non-Google Android devices that do not have the Google Play services installed (i.e. CalyxOS, GrapheneOS, LineageOS) which are unable to utilize the Google push notification service?

## Integrating a Bisq Client into the App
What would be needed to support a truly independent app without the need of an external Bisq client? It might be possible to embed the current Bisq headless app into Android, since it is written in Java, but do we have any options for iOS?