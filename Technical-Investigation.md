## Native vs Cross-Platform Framework
It makes sense to utilize a cross-platform framework for building the application in order to get support for multiple platforms out of the box from a single code base. Implementing a native application (i.e. Swift for iOS, Kotlin for Java) would double the amount of work required to support each platform. Additionally, some frameworks provide support for web and desktop so this could potentially become a universal UI for Bisq, not just for mobile.

There are numerous frameworks available so an evaluation and comparison is necessary of the most common/popular frameworks, for which I found the following:
| Framework | Supported Platforms`*` | Language | License | Mature | Popular | Active Development |
| :-------- | :--------------------: | :------: | :-----: | :----: | :-----: | :----------------: |
| [React Native](https://reactnative.dev) | Android, iOS | JavaScript | MIT | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Flutter](https://flutter.dev) | Android, iOS, web, desktop | Dart | BSD-3-Clause | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Ionic Framework](https://ionicframework.com) | Android, iOS, web, desktop | JavaScript | MIT | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Xamarin](https://dotnet.microsoft.com/apps/xamarin) | Android, iOS, Windows | C# | MIT | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Cordova](https://cordova.apache.org) | Android, iOS, Windows | JavaScript | Apache 2.0 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [NativeScript](https://nativescript.org) | Android, iOS | JavaScript | MIT | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Framework7](https://framework7.io) | Android, iOS, web, desktop | Javascript | MIT | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Meteor](https://www.meteor.com) | Android, iOS, web, desktop | Javascript | MIT | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

`*` Native support, no external frameworks or plugins required.

Based on the above comparison, the following conclusions can be made:
- If we also want to support web and desktop platforms, in addition to mobile, that limits our selection as not all frameworks support them natively. Some may have external frameworks or plugins to provide support for additional platforms, but that poses a potential risk of abandonment or incomplete support.
- Most frameworks use Javascript. It would be wise to stick with Javascript since it would allow for easier migration between frameworks if necessary. Additionally, it would make finding contributors easier as Javascript is very common.

## UI Design
Ideally, we should attempt to incorporate the UI designs provided by Pedro, as shown in [this proposal](https://github.com/bisq-network/proposals/issues/139).

## Communicating with the Bisq Client
- Should we utilize the Bisq GRPC or HTTP API?
- What functionality is missing from the API that would be needed for the mobile app? (is authentication implemented?)
- How would the pairing process work? We could scan a QR code from the desktop GUI application, but what about when running a headless client?

## Push Notifications
- We should be able to utilize the existing mobile relay node to send iOS and Android push notifications, but are there any changes required to the service?
- How can we support non-Google Android devices that do not have the Google Play services installed (i.e. CalyxOS, GrapheneOS, LineageOS) which are unable to utilize the Google push notification service?

## Integrating a Bisq Client into the App
What would be needed to support a truly independent app without the need of an external Bisq client? It might be possible to embed the current Bisq headless app into Android, since it is written in Java, but do we have any options for iOS?