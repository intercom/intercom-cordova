![Intercom](Example/www/img/Intercom_logo-github.png)

## ⚠️ May 1st Codesigning issue ⚠️ 
If you are running iOS SDK [v19.5.6](https://github.com/intercom/intercom-ios/releases/tag/19.5.6) or [v19.5.7](https://github.com/intercom/intercom-ios/releases/tag/19.5.7) and are experiecing a codesigning issue, [please follow these steps](https://github.com/intercom/intercom-ios/wiki/Codesigning-Issue) to resolve it.



## Onboard, retain and support mobile users at scale
Engage customers with email, push, and in‑app messages and support them with an integrated knowledge base and help desk.

### The Intercom Messenger
The [Intercom Messenger](https://www.intercom.com/help/en/articles/316-the-intercom-messenger-in-your-product-and-on-your-website) is the home for the conversations your customers have with you via Intercom, and the place where they can self-serve for support or to learn more about your product.

The Messenger works for both logged in and logged out users. It’s worth reading the detailed instructions in our [developer docs](https://developers.intercom.com/installing-intercom/docs/intercom-for-ios) on user management before you get started.

You can open the Intercom Messenger from a button in your app, programmatically when someone does something, or from a persistent button that sits over your app’s UI.

When you trigger the Intercom Messenger, your customer is presented with a home screen. This is configurable inside Intercom to change how it looks and what’s presented.

From there, your customer can search for help articles or start a conversation. A conversation goes to your inbox inside Intercom, and replies in both directions happen in real time. You can also send push notifications to your customers to let them know they have a reply after they’ve left your app.

![iOSREadme1](https://user-images.githubusercontent.com/3185423/84803321-c5e41c80-aff9-11ea-89b0-514332887066.jpg)

### [Outbound messaging features](https://www.intercom.com/mobile-carousels)
You can send messages to your customers from Intercom, and the mobile SDK will present them in your app. Messages can be targeted at specific users or groups of users, and can be scheduled to be sent during specific time windows.

Companies use this for many use cases, including onboarding new users, announcing features, proactive support, important notices etc.

The mobile SDK supports many different message formats, all of which can be created and configured inside Intercom. These include:

* **Push notifications** - these can open your app or follow a deep link.
* **Chats** - messages from someone in your team to your customer.
* **Mobile Carousels** - highly customizable, multi-screen messages with calls to action and device permissions.
* **Small posts** - a short announcement.
* **Large posts** - a full screen announcement.

We check for new messages when your app opens and whenever your customer or your app interacts with Intercom.

![iOS - Content types](https://user-images.githubusercontent.com/3185423/84890387-4191a800-b092-11ea-821e-e920ba7ef6a5.png)

## Installation

### Cordova

To install the plugin in your Cordova app, run the following:
```script
cordova plugin add cordova-plugin-intercom
```

The Intercom iOS SDK is no longer published to the CocoaPods trunk. When the plugin is added to the iOS platform, it downloads
`Intercom.xcframework.zip` for the exact iOS SDK version this release was built against from the
[intercom-ios GitHub release](https://github.com/intercom/intercom-ios/releases), verifies its SHA-256 checksum and embeds it
in your app. The download is cached in `~/Library/Caches/cordova-plugin-intercom`; set `INTERCOM_IOS_SDK_CACHE_DIR` to use
another directory, for example one your CI caches or one you pre-fill for offline builds. The download comes from `github.com`,
which redirects to `release-assets.githubusercontent.com`, so allow both hosts if your network only allows the CocoaPods CDN.

If you are upgrading from a version that installed the `Intercom` pod, remove and re-add the plugin
(`cordova plugin rm cordova-plugin-intercom`, then `cordova plugin add cordova-plugin-intercom`) so the pod is removed from
`platforms/ios/Podfile`, and remove `pod 'Intercom'` if you added it yourself. If the app still links the old pod afterwards,
remove and re-add the platform (`cordova platform rm ios`, then `cordova platform add ios`).

The pod-based plugin also added `use_frameworks!` to the generated Podfile. Pods from your other plugins are now built as
static libraries unless another plugin asks for frameworks, so duplicate symbol errors or missing resource bundles from those
pods after upgrading come from this change.

#### iOS: Location permission in Mobile Carousels

Intercom doesn't use CoreLocation itself, so your app doesn't need a location purpose string just because it includes Intercom.
Mobile Carousel screens that ask for location permission are only shown on iOS once the app gives Intercom a location
permission provider. Android needs no extra setup.

To show those screens, install the plugin with the `IOS_LOCATION_PERMISSION` variable. The plugin then adds a provider that
uses CoreLocation and registers it at launch:
```script
cordova plugin add cordova-plugin-intercom --variable IOS_LOCATION_PERMISSION=true
```

To turn it on for an app that already has the plugin, remove and re-add the plugin with the variable. Add the location
purpose strings to your `config.xml` too. `NSLocationAlwaysAndWhenInUseUsageDescription` is only needed if a carousel asks
for "Always" access:
```xml
<platform name="ios">
    <edit-config target="NSLocationWhenInUseUsageDescription" file="*-Info.plist" mode="merge">
        <string>Share your location when a message asks for it</string>
    </edit-config>
    <edit-config target="NSLocationAlwaysAndWhenInUseUsageDescription" file="*-Info.plist" mode="merge">
        <string>Share your location when a message asks for it</string>
    </edit-config>
</platform>
```

### PhoneGap

To add the plugin to your PhoneGap app, add the following to your `config.xml`:
```xml
<plugin name="cordova-plugin-intercom" version="17.0.0" />
```

### Requirements
| Name      | Required Version |
| ----------- | ----------- |
|   cordova   |     12.0.0  |
|   cordova-android   |     15.0.0  |
|   cordova-ios   |     7.1.1 |
|   iOS SDK  |     15.0.0 |
|   Android SDK   |     36 |

## Example App

An example app is provided [here](https://github.com/intercom/intercom-cordova/tree/master/Example) that shows a basic Cordova/Phonegap app integration with Intercom.

## Setup and Configuration

* Our [installation guide]((https://developers.intercom.com/installing-intercom/cordova-phonegap/installation/)) contains full setup and initialisation instructions.
* The [configuration guide](https://developers.intercom.com/installing-intercom/cordova-phonegap/configuration/) provides info on how to configure Intercom for Cordova/Phonegap.
* Read our guide on [Push Notifications](https://developers.intercom.com/installing-intercom/cordova-phonegap/push-notifications/) support.
* Learn how to handle [Deep Linking](https://developers.intercom.com/installing-intercom/cordova-phonegap/deep-linking) in your Cordova app.
* Choose a Messenger style with `intercom.setMessengerStyleId(styleId)` (see below).
* Please contact us on [Intercom](https://www.intercom.com/) with any questions you may have, we're only a message away!

### Messenger styles

By default, the Messenger shows the style whose App ID matches your app's package name (Android) or bundle ID (iOS), or
your default style if none matches. To show a different style, for example when one app serves several brands, set its
ID when your app launches:
```javascript
intercom.setMessengerStyleId('your-style-id');
```

A style ID that doesn't match one of your mobile Messenger styles is ignored. The ID is kept across app launches and when
the user logs out. If you change it while a user is logged in, the new style is shown the next time the Messenger opens.
Pass `null` or an empty string to go back to the default.

## Acknowledgements

Thanks to [Josh Dover](https://github.com/joshdover) from [AskU](http://www.asku.co/) for making a Cordova plugin for Intercom for iOS which helped lots of people to integrate Intercom in their iOS Cordova apps. 👍

## License

intercom-cordova is released under the [MIT License](http://www.opensource.org/licenses/MIT).
