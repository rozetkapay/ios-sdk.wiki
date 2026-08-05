> The **Form Builder** is a set of embeddable SwiftUI components that let you build your own checkout screens from RozetkaPay building blocks. Unlike `PayView` and `TokenizationView` — which are full-screen flows the SDK owns end to end — Form Builder components are dropped *inside* your own layout, next to your own content, and are driven by your own navigation.

## When to use the Form Builder

Use the full-screen flows when you want the fastest integration and are happy with the SDK's own screen:

| Component | Kind | You get |
|---|---|---|
| [`PayView`](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow) | Full screen | Card form + Apple Pay + loader + error screen + 3DS |
| [`TokenizationView`](https://github.com/rozetkapay/ios-sdk/wiki/Tokenization-Flow) | Full screen | Card form + loader + error screen + success state |

Use the Form Builder when the payment UI has to live inside *your* screen — your header, your product summary, your buttons, your navigation stack:

| Component | Kind | You get |
|---|---|---|
| 🧩 [Card Tokenization Form](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Tokenization-Form) — `TokenizationFormView` | Embeddable SwiftUI view | Card fields + submit button + your own footer content |
| 🍏 [Apple Pay Button](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button) — `ApplePayFormView` | Embeddable SwiftUI view | Apple Pay button + 3DS, nothing else |
| ⚡ [Apple Pay without SwiftUI](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-without-SwiftUI) — `RozetkaPaySdk.payByApplePay` | Imperative call | The same Apple Pay flow with no SDK view at all |

A typical Form Builder integration puts the card form on one screen (to save a card) and the Apple Pay button on another (to charge the cart) — each embedded in a screen the host app fully controls.

If your screen is not SwiftUI — UIKit, React Native, or any other host that cannot mount a SwiftUI view — use the imperative Apple Pay API instead of the component. You draw the button, one function call runs the whole payment.

## What the SDK still handles for you

Even though you own the layout, you do **not** re-implement the payment internals. Every Form Builder component keeps:

- **Field validation and input masking** — card number (Luhn, 16–19 digits), expiry date, CVV, plus the optional cardholder/email/card-name fields.
- **Request signing and networking** — HMAC-signed requests against the environment selected by `RozetkaPaySdk.mode`.
- **3D Secure** — the 3DS web view is presented by the SDK itself, as a `fullScreenCover`, and the result is polled to a terminal status automatically.
- **Theming** — the same [`RozetkaPayThemeConfigurator`](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration) as the full-screen flows.

## What you take over

Form Builder components hand two responsibilities back to the host app.

**1. Progress and error presentation.** Both SwiftUI components emit a UI-state stream in addition to their terminal result, so your screen can show its own spinner, disable its own buttons, or render errors in your app's own style:

```swift
stateUICallback: { state in
    switch state {
    case .startLoading: isLoading = true
    case .stopLoading:  isLoading = false
    case .success:      showSuccessBanner()
    case .error(let message): showErrorAlert(message)
    }
}
```

How much the SDK still renders differs per component — the card form keeps its built-in loader and error view, the Apple Pay button renders neither. Each component page states exactly what it draws. The imperative Apple Pay API has no state stream at all: show your spinner before the call and hide it when the result arrives.

**2. Navigation.** The components never dismiss anything, never push a screen, and never present an alert. When a terminal result arrives, it is your code that decides where the user goes next.

## Results are always terminal enums

Each component delivers exactly one terminal result type through `onResultCallback`, matching the flow it belongs to:

| Component | Result type | Cases |
|---|---|---|
| `TokenizationFormView` | `TokenizationFormResult` | `.complete(tokenizedCard:)` `.failed(error:)` `.cancelled` |
| `ApplePayFormView` (single) | `PaymentResult` | `.complete` `.pending` `.failed` `.cancelled` |
| `ApplePayFormView` (batch) | `BatchPaymentResult` | `.complete` `.pending` `.failed` `.cancelled` |
| `payByApplePay` (single / batch) | `PaymentResult` / `BatchPaymentResult` | `.complete` `.pending` `.failed` `.cancelled` |

`.pending` exists only on the payment results: it means the SDK polled the payment for `30` seconds without reaching a terminal status. Treat it as "not yet decided" — never as a failure — and reconcile the final state from your backend.

## Prerequisites

Both components require the SDK to be initialized before any view is created, exactly as described in [Installation](https://github.com/rozetkapay/ios-sdk/wiki/Installation) and [Configuration](https://github.com/rozetkapay/ios-sdk/wiki/Configuration):

```swift
RozetkaPaySdk.initSdk(
    appContext: UIApplication.shared,
    mode: .development, // .production in a live environment
    enableLogging: false
)
```

The Apple Pay button additionally needs the Apple Pay capability and a merchant identifier — see [Examples: ApplePay Integration](https://github.com/rozetkapay/ios-sdk/wiki/Examples:-ApplePay-Integration).

## Next

- 🧩 [Form Builder: Card Tokenization Form](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Tokenization-Form)
- 🍏 [Form Builder: Apple Pay Button](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button)
- ⚡ [Form Builder: Apple Pay without SwiftUI](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-without-SwiftUI)