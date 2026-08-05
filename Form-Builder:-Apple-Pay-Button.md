> `ApplePayFormView` is a standalone, embeddable Apple Pay button. Drop it anywhere in your own screen — under your checkout button, inside a cart summary, in a bottom sheet — and it runs the complete RozetkaPay payment: the Apple Pay sheet, the payment request, 3D Secure, and the status polling. It renders **only** the button; the loader and the error UI stay yours.
>
> Part of the 🧱 [Form Builder](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder) section.

> ⚡ **Not using SwiftUI?** The same flow is available as a single function call, with no SDK view at all — see [Apple Pay without SwiftUI](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-without-SwiftUI) for UIKit and React Native hosts.

## Quick start

```swift
import SwiftUI
import RozetkaPaySDK

struct CartScreen: View {
    @State private var isLoading = false
    @State private var errorMessage: String?

    var body: some View {
        VStack {
            checkoutButton

            ApplePayFormView(
                parameters: ApplePayFormParameters(
                    client: ClientAuthParameters(
                        token: "<YOUR_AUTH_TOKEN>",
                        widgetKey: "<YOUR_WIDGET_KEY>"
                    ),
                    applePayConfig: ApplePayConfig.Production(
                        merchantIdentifier: "merchant.your.app",
                        merchantName: "Your Store"
                    ),
                    amountParameters: AmountParameters(
                        amount: 149_900,          // in coins
                        currencyCode: "UAH"
                    ),
                    externalId: order.id
                ),
                onResultCallback: { result in
                    switch result {
                    case .complete(let externalId, let paymentId, _):
                        showSuccess(externalId: externalId, paymentId: paymentId)
                    case .pending:
                        showPendingScreen()
                    case .failed(let error):
                        errorMessage = error.localizedDescription
                    case .cancelled:
                        break
                    }
                },
                stateUICallback: { state in
                    switch state {
                    case .startLoading: isLoading = true
                    case .stopLoading:  isLoading = false
                    case .success:      break
                    case .error(let message): errorMessage = message
                    }
                }
            )
            .padding(.horizontal)
        }
    }
}
```

## Initializers

Single payment:

```swift
public init(
    parameters: ApplePayFormParameters,
    onResultCallback: @escaping PaymentResultCompletionHandler,
    stateUICallback: @escaping ApplePayFormUIStateCompletionHandler
)
```

Batch payment — several orders paid in one transaction:

```swift
public init(
    batchParameters: BatchApplePayFormParameters,
    onResultCallback: @escaping BatchPaymentResultCompletionHandler,
    stateUICallback: @escaping ApplePayFormUIStateCompletionHandler
)
```

The two initializers mirror `PayView(paymentParameters:)` and `PayView(batchPaymentParameters:)`, so an existing integration keeps the same result-handling code.

## Parameters

### `ApplePayFormParameters` — single payment

```swift
public init(
    client: ClientAuthParameters,
    themeConfigurator: RozetkaPayThemeConfigurator = RozetkaPayThemeConfigurator(),
    applePayConfig: ApplePayConfig,
    amountParameters: AmountParameters,
    externalId: String,
    callbackUrl: String? = nil
)
```

| Parameter | Default | Description |
|---|---|---|
| `client` | — | `ClientAuthParameters(token:widgetKey:)`. Payments need both keys. |
| `themeConfigurator` | `RozetkaPayThemeConfigurator()` | Drives the button style and the 3DS screen appearance. |
| `applePayConfig` | — | **Required.** No card form is rendered, so Apple Pay must be configured. |
| `amountParameters` | — | Amount, tax and currency, in coins. |
| `externalId` | — | Your unique order identifier. |
| `callbackUrl` | `nil` | Optional server-to-server callback invoked when the payment finishes. |

Unlike `PaymentParameters`, there is no `paymentType` and no `errorDismissButtonTitle`: the component never shows a card form and never shows an error screen.

### `BatchApplePayFormParameters` — batch payment

```swift
public init(
    client: ClientAuthParameters,
    themeConfigurator: RozetkaPayThemeConfigurator = RozetkaPayThemeConfigurator(),
    applePayConfig: ApplePayConfig,
    amountParameters: AmountParameters,
    externalId: String,
    callbackUrl: String? = nil,
    orders: [BatchOrder]
)
```

Identical to the single-payment variant plus `orders`. `externalId` here is the **batch** external id; each `BatchOrder` carries its own `externalId`:

```swift
public init(
    apiKey: String,
    amountInCoins: Int64,
    description: String,
    externalId: String,
    unifiedExternalId: String? = nil,
    products: [BatchProduct]? = nil
)
```

### `AmountParameters`

```swift
public init(
    amount: Int64,
    tax: Int64? = nil,
    total: Int64? = nil,
    currencyCode: String
)
```

All values are **in coins** (minor units): `149_900` means `1 499.00`. When `total` is omitted (or zero) it is derived as `amount + (tax ?? 0)`. The Apple Pay sheet shows an amount line, a tax line when `tax` is non-zero, and the total.

## Button appearance

The button is a native `PKPaymentButton`, so it always follows Apple's own rendering rules. Two things are configurable.

**Label** — via `ApplePayConfig.buttonType`:

```swift
ApplePayConfig.Production(
    merchantIdentifier: "merchant.your.app",
    merchantName: "Your Store",
    buttonType: .buy          // "Buy with  Pay"
)
```

`buttonType` is a `PKPaymentButtonType` and defaults to `.plain` (the bare " Pay" mark). Common values are `.plain`, `.buy`, `.checkout`, `.order`, `.subscribe`, `.book`, `.donate`, `.continue`, `.setUp`. Pick the one that matches what actually happens when the user taps — Apple's [Human Interface Guidelines for Apple Pay](https://developer.apple.com/design/human-interface-guidelines/apple-pay/) describe when each label is appropriate, and using a misleading one is a common App Review rejection.

**Color and size** — via the theme:

| Setting | Where | Default |
|---|---|---|
| Button style (black / white / white-outline) | `DomainColorScheme.applePayButtonStyle` | `.black` in light, `.white` in dark |
| Button height | `DomainSizes.applePayButtonFrameHeight` | `50` |
| Corner radius | `DomainSizes.buttonCornerRadius` | `16` |

```swift
RozetkaPayThemeConfigurator(
    mode: .system,
    lightColorScheme: RozetkaPayDomainThemeDefaults.lightColors(applePayButtonStyle: .black),
    darkColorScheme: RozetkaPayDomainThemeDefaults.darkColors(applePayButtonStyle: .whiteOutline),
    sizes: RozetkaPayDomainThemeDefaults.sizes(applePayButtonFrameHeight: 56)
)
```

The width is whatever your layout gives the view — wrap it in `.padding(.horizontal)` or a fixed frame as needed.

> ⚠️ **The view renders nothing when Apple Pay is unavailable.** Availability is evaluated once, when the view is created, using the networks and capabilities from your `ApplePayConfig`. On a device or simulator without a usable card, the component collapses to zero height rather than showing a disabled button — so your own layout must still look correct without it.

## Behaviour

- **While a payment is running** the button is disabled, so a second tap cannot start a parallel payment.
- **3D Secure** is presented by the SDK as a `fullScreenCover` over your screen. You do not need to route anything: when the issuer page finishes, the SDK polls the payment until it reaches a terminal status and only then calls back.
- **After a failure the button stays usable.** Nothing is reset or hidden — the user can simply tap again, and each attempt delivers its own result.
- **When Apple Pay itself rejects the payment** it keeps its own failure state on screen until the user closes it. `.error` and the terminal result arrive only afterwards, so your alert never appears underneath the sheet.
- **Dismissing the Apple Pay sheet** without authorizing (swipe down, Cancel) returns the user to your screen and emits `.stopLoading` only. No terminal result is delivered, because nothing was attempted — the user is simply back where they were, with the button still on screen. (The [imperative API](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-without-SwiftUI) behaves differently here: having no button to return to, it delivers `.cancelled`.)

## Results

The single-payment initializer delivers `PaymentResult`:

```swift
public enum PaymentResult: Error, Decodable {
    case pending(externalId: String, paymentId: String?, message: String?, error: PaymentError?)
    case complete(externalId: String, paymentId: String, tokenizedCard: TokenizedCard?)
    case failed(error: PaymentError)
    case cancelled(externalId: String?, paymentId: String?)
}
```

The batch initializer delivers `BatchPaymentResult`:

```swift
public enum BatchPaymentResult: Error {
    case pending(batchExternalId: String, ordersPayments: [BatchOrderPaymentResult]?, message: String?, error: PaymentError?)
    case complete(batchExternalId: String, ordersPayments: [BatchOrderPaymentResult]?, tokenizedCard: TokenizedCard?)
    case failed(batchExternalId: String?, error: PaymentError, ordersPayments: [BatchOrderPaymentResult]?)
    case cancelled(batchExternalId: String?)
}
```

`tokenizedCard` is always `nil` in this flow — an Apple Pay token is single-use and is never turned into a stored card token.

> ℹ️ **`.pending` is not a failure.** It means the SDK polled the payment for 30 seconds without a terminal status. Show a neutral "we're confirming your payment" state and reconcile the outcome from your backend or the `callbackUrl`.

### `ApplePayFormUIState`

```swift
public enum ApplePayFormUIState: Equatable {
    case startLoading
    case stopLoading
    case success
    case error(String)
}
```

`.error` carries a ready-to-display message (`PaymentError.localizedDescription`) — the SDK renders no error UI of its own in this flow, so this is where your app takes over.

### Callback timing

| Moment | `stateUICallback` | `onResultCallback` |
|---|---|---|
| User taps the button | `.startLoading` | — |
| Apple Pay sheet dismissed without authorizing | `.stopLoading` | — |
| 3DS is required | `.stopLoading`, then `.startLoading` when polling begins | — |
| Payment succeeds | `.stopLoading`, `.success` | `.complete(...)` |
| Payment fails | `.stopLoading`, `.error(message)` | `.failed(error:)` |
| Polling times out | `.stopLoading` | `.pending(...)` |
| Apple Pay unavailable at tap time | `.stopLoading`, `.error(message)` | `.failed(error:)` with code `apple_pay_unavailable` |

## Batch example

```swift
ApplePayFormView(
    batchParameters: BatchApplePayFormParameters(
        client: ClientAuthParameters(
            token: Credentials.batchAuthToken,
            widgetKey: Credentials.widgetKey
        ),
        applePayConfig: ApplePayConfig.Production(
            merchantIdentifier: Credentials.merchantId,
            merchantName: "Your Store",
            buttonType: .checkout
        ),
        amountParameters: AmountParameters(
            amount: viewModel.totalNetAmountInCoins,
            tax: viewModel.totalVatAmountInCoins,
            total: viewModel.totalAmountInCoins,
            currencyCode: "UAH"
        ),
        externalId: viewModel.batchExternalId,
        callbackUrl: Config.callbackUrl,
        orders: viewModel.orders.map { order in
            BatchOrder(
                apiKey: order.apiKey,
                amountInCoins: order.totalAmountInCoins,
                description: order.description,
                externalId: order.externalId
            )
        }
    ),
    onResultCallback: { result in viewModel.handle(result) },
    stateUICallback: { state in viewModel.handle(state) }
)
```

## Prerequisites

1. **Apple Pay capability** enabled for your app target, with your merchant identifier.
2. **A merchant identifier** registered with Apple and approved by RozetkaPay for production. Use `ApplePayConfig.Test(...)` for development builds and `ApplePayConfig.Production(...)` for released ones.
3. **`RozetkaPaySdk.initSdk(...)`** called before the view is created — the SDK reads the application context from it to present the Apple Pay sheet.

See [Examples: ApplePay Integration](https://github.com/rozetkapay/ios-sdk/wiki/Examples:-ApplePay-Integration) for the full Apple Pay configuration reference.

## See also

- ⚡ [Form Builder: Apple Pay without SwiftUI](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-without-SwiftUI) — the same flow for UIKit and React Native
- 🧩 [Form Builder: Card Tokenization Form](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Tokenization-Form)
- 💸 [Payments Flow](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow) — the full-screen `PayView`
- 🧾 [Examples: Batch Payments Flow](https://github.com/rozetkapay/ios-sdk/wiki/Examples:-Batch-Payments-Flow)