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

## Necessary Libraries
We need to consider if there are necessary libraries available for Javascript, particularly for mobile.
| Library | Available? | Reference |
| :------ | :--------: | :-------- |
| gRPC | :heavy_check_mark: | https://www.npmjs.com/package/@grpc/grpc-js | 
| Tor | :heavy_check_mark: | https://start9labs.medium.com/introducing-capacitor-tor-a-capacitor-plugin-for-integrating-tor-into-ionic-apps-c783166067df |

## Security Concerns

### Malicious Third Party Packages
A major concern when using a Javascript based framework is malicious third party packages being included inadvertently, like have been introduced into npm in the past. Like is done with Bisq by utilizing Gradle Witness to verify dependencies, there is a tool that will verify npm packages, as described [here](https://hackernoon.com/what-if-we-could-verify-npm-packages-c2a319cff758). Also, [BitcoinJS](https://github.com/bitcoinjs/bitcoinjs-lib) is a popular Bitcoin Javascript library from which we could use as an example of how to include/verify dependent packages.

### Web Application Security Risks
When developing a web application, there are security risks to consider such as those detailed by the [OWASP top 10](https://owasp.org/www-project-top-ten/). These risks will need to be considered during development and undergo in depth security testing before we could be confident releasing a web application.

## UI Design
Ideally, we should attempt to incorporate the UI designs provided by Pedro, as shown in [this proposal](https://github.com/bisq-network/proposals/issues/139).

## Communicating with the Bisq Client
Communication will be done via the GRPC API using a localhost socket or over Tor to the Bisq client using password authentication. This will allow running Bisq either locally or remotely. To eliminate encryption concerns, there will be no support for non-localhost socket connections.

In terms of the pairing process, the user would need to input the Tor address (if running via Tor) and port of the Bisq client. This can be cumbersome and error-prone. Therefore we should utilize scanning a QR code from the Bisq desktop app, or when running a headless client we could generate a QR code using something like [qrencode](https://manpages.ubuntu.com/manpages/trusty/man1/qrencode.1.html) or some other library.

## Push Notifications
We should be able to utilize the existing mobile relay node to send iOS and Android push notifications without any changes required to the service. The only thing that should change is the method by which we send the device token and encryption key from the mobile app to the Bisq client. The existing method is done by scanning a QR code generated by the app into the Bisq client (or by emailing it from the app and entering it into the Bisq client). We should be able to utilize the GRPC API to send this info, though support for this will need to be added to the API.

In terms of supporting non-Google Android devices that do not have the Google Play services installed (i.e. CalyxOS, GrapheneOS, LineageOS, etc) which are unable to utilize the Google push notification service, we may be able to utilize something like https://unifiedpush.org/.

## Integrating a Bisq Client into the App
A truly independent app without the need of an external Bisq client is only possible on Android, since it is Java based. Integrating it into iOS would require rewriting the Bisq client in another language that is portable to iOS - this would be a major undertaking and likely not in scope for this project.