# Golden Wallet · React Native

An independent fork of the 2018 [Golden Wallet codebase](https://github.com/trangmaiq/golden-wallet-react-native) for iOS and Android. It illustrates how a React Native 0.55 client displayed Ethereum balances, ERC‑20 tokens, transaction history and a DApp browser.

**Historical source only.** Do not enter a real recovery phrase, connect funded accounts or install a build for everyday use. This fork has no current app release or verified service endpoints.

[View the original wallet screens](screen-shots/Golden-Wallet.png) · [Dependencies](package.json) · [License](LICENSE)

## Reading the code

| Area | Start here |
| --- | --- |
| Token state | [WalletToken store](app/AppStores/stores/WalletToken.js) |
| Transaction history | [Transaction API](app/api/Transaction.js) |
| Browser integration | [DApp browser screen](app/modules/DAppBrowser/DAppBrowserScreen.js) |

## Trace an iOS app-state change on paper

The [React Native AppState reference](https://reactnative.dev/docs/appstate) distinguishes an iOS interruption from a transition into the background. Read [`_handleAppStateChange`](App.js) with the previous state in one column and the incoming state in another.

| Previous → incoming | Behavior in this snapshot |
| --- | --- |
| `active → inactive` | Dismiss the keyboard and check whether the current screen needs the visual cover. |
| `inactive → background` | Record the background state in `NotificationStore`. |
| `background → active` | Hide the cover and schedule the notification state update after two seconds. |

Two state values can briefly differ. The handler sets `this.appState` to `active` at the end of the callback while `NotificationStore.appState` still shows `background` until the timer runs. This is a source-reading exercise only. No wallet data, device build or network access is needed.

## Build context

The original project used React Native, CocoaPods and an Android Gradle build. Its npm install step runs a legacy `rn-nodeify` postinstall script. Review the dependency tree and native build files before experimenting in an isolated environment.

The checked-in service identifiers for Infura, Etherscan and Mixpanel have been cleared. Analytics stays off without a project token. The Android and iOS targets expect private test-project copies of `android/app/google-services.json` and `ios/GoogleService-Info.plist`. These files are ignored here. Network features will not work as originally configured.
