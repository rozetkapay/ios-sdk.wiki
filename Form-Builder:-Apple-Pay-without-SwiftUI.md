> `RozetkaPaySdk.payByApplePay(...)` is the imperative counterpart of [`ApplePayFormView`](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button). It runs the complete Apple Pay payment — sheet, payment request, 3D Secure, status polling — behind a single function call, without rendering any SDK view. Use it when your screen is UIKit, React Native, or anything else that cannot embed a SwiftUI component.
>
> Part of the 🧱 [Form Builder](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder) section.

> 📱 A working integration ships in the UIKit example app — see `CartViewController` (single payment) and `BatchCartViewController` (batch) in [ios-sdk-example-uikit](https://github.com/rozetkapay/ios-sdk-example-uikit).

## Quick start (UIKit)

```swift
import UIKit
import PassKit
import RozetkaPaySDK

final class CartViewController: UIViewController {

    private let applePayButton = PKPaymentButton(
        paymentButtonType: .buy,
        paymentButtonStyle: .black
    )

    private var applePayConfig: ApplePayConfig {
        ApplePayConfig.Production(
            merchantIdentifier: "merchant.your.app",
            merchantName: "Your Store"
        )
    }

    override func viewDidLoad() {
        super.viewDidLoad()

        // Draw the button only when Apple Pay can actually be used.
        applePayButton.isHidden = !RozetkaPaySdk.isApplePayAvailable(config: applePayConfig)
        applePayButton.addTarget(self, action: #selector(applePayTapped), for: .touchUpInside)
    }

    @objc private func applePayTapped() {
        setLoading(true)

        RozetkaPaySdk.payByApplePay(
            parameters: ApplePayFormParameters(
                client: ClientAuthParameters(
                    token: "<YOUR_AUTH_TOKEN>",
                    widgetKey: "<YOUR_WIDGET_KEY>"
                ),
                applePayConfig: applePayConfig,
                amountParameters: AmountParameters(
                    amount: 149_900,          // in coins
                    currencyCode: "UAH"
                ),
                externalId: order.id
            ),
            presentingViewController: self
        ) { [weak self] result in
            self?.setLoading(false)

            switch result {
            case let .complete(externalId, paymentId, _):
                self?.showSuccess(externalId: externalId, paymentId: paymentId)
            case .pending:
                self?.showPendingScreen()
            case let .failed(error):
                self?.showError(error.localizedDescription)
            case .cancelled:
                break
            }
        }
    }
}
```

## API

Both functions are `@MainActor` — call them from the main thread.

### `isApplePayAvailable(config:)`

```swift
@MainActor
public static func isApplePayAvailable(config: ApplePayConfig) -> Bool
```

Returns `true` when the device can pay with the networks and capabilities declared in your `ApplePayConfig`. Since you draw the button yourself, call this before showing it — `payByApplePay` fails with `apple_pay_unavailable` if Apple Pay cannot be used.

### `payByApplePay(parameters:presentingViewController:onResultCallback:)`

```swift
@MainActor
public static func payByApplePay(
    parameters: ApplePayFormParameters,
    presentingViewController: UIViewController? = nil,
    onResultCallback: @escaping PaymentResultCompletionHandler
)
```

| Parameter | Default | Description |
|---|---|---|
| `parameters` | — | The same [`ApplePayFormParameters`](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button#applepayformparameters--single-payment) used by `ApplePayFormView`: client keys, Apple Pay config, amount, `externalId`, optional `callbackUrl`. |
| `presentingViewController` | `nil` | Controller to present the Apple Pay and 3DS UI from. Defaults to the key window's root controller. Either way the SDK walks down the modal chain to the top-most presented controller, so handing over a controller that is already presenting something — a root view controller, for instance — is safe. |
| `onResultCallback` | — | Called **exactly once** with the terminal `PaymentResult`, after the SDK has torn down its own UI. |

### `payByApplePay(batchParameters:presentingViewController:onResultCallback:)`

```swift
@MainActor
public static func payByApplePay(
    batchParameters: BatchApplePayFormParameters,
    presentingViewController: UIViewController? = nil,
    onResultCallback: @escaping BatchPaymentResultCompletionHandler
)
```

Pays for several orders in one Apple Pay transaction and delivers a `BatchPaymentResult`. `batchParameters` is the same [`BatchApplePayFormParameters`](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button#batchapplepayformparameters--batch-payment) type the SwiftUI component takes.

```swift
RozetkaPaySdk.payByApplePay(
    batchParameters: BatchApplePayFormParameters(
        client: ClientAuthParameters(token: authToken, widgetKey: widgetKey),
        applePayConfig: applePayConfig,
        amountParameters: AmountParameters(
            amount: totalNetAmountInCoins,
            tax: totalVatAmountInCoins,
            total: totalAmountInCoins,
            currencyCode: "UAH"
        ),
        externalId: batchExternalId,
        orders: orders.map {
            BatchOrder(
                apiKey: $0.apiKey,
                amountInCoins: $0.totalAmountInCoins,
                description: $0.description,
                externalId: $0.externalId
            )
        }
    ),
    presentingViewController: self
) { result in
    // BatchPaymentResult
}
```

## What the SDK does while the call is running

1. Presents a **transparent full-screen overlay** above the resolved presenting controller. It draws nothing — it exists so the SDK has somewhere to attach the Apple Pay sheet and the 3DS screen.
2. Shows the **Apple Pay sheet**.
3. Creates the payment, and if the issuer requires confirmation, presents the **3DS screen** (themed with `themeConfigurator` from your parameters).
4. **Polls** the payment until it reaches a terminal status.
5. Dismisses the overlay, then calls `onResultCallback` — once.

The callback never fires while the Apple Pay sheet is still on screen. When Apple Pay rejects the payment it keeps showing its own failure state until the user closes it, and only then does the SDK deliver `.failed` — so your error alert can never appear underneath the sheet.

There is no progress stream in this API (no `stateUICallback`): show your own spinner right before the call and hide it in the result callback, as in the example above. Keep your own button disabled for the duration too, so a second tap cannot start a parallel payment.

## Differences from `ApplePayFormView`

| | `ApplePayFormView` | `RozetkaPaySdk.payByApplePay` |
|---|---|---|
| Host UI | SwiftUI only | UIKit, SwiftUI, React Native bridges |
| Button | Drawn by the SDK | Drawn by you |
| Availability check | Automatic — the view renders nothing when unavailable | Yours, via `isApplePayAvailable(config:)` |
| Progress events | `stateUICallback` | None |
| Apple Pay sheet dismissed without paying | No terminal result — the user can tap the button again | Delivers `.cancelled` |
| 3DS | Presented by the SDK | Presented by the SDK |
| Result | `PaymentResult` / `BatchPaymentResult` | Same |

The dismissal difference is deliberate: the SwiftUI component leaves its button on screen, so nothing is finished yet, whereas an imperative call must always end in exactly one result.

## Results

Identical to the SwiftUI component — [`PaymentResult`](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button#results) for the single-payment call and `BatchPaymentResult` for the batch call.

| Case | Meaning |
|---|---|
| `.complete` | Payment succeeded. `tokenizedCard` is always `nil` — Apple Pay tokens are single-use. |
| `.pending` | Polled for 30 seconds without a terminal status. Not a failure — reconcile from your backend or `callbackUrl`. |
| `.failed` | Payment failed. `error.localizedDescription` is ready to display. |
| `.cancelled` | The user dismissed the Apple Pay sheet without paying. |

### Failure without a presenting controller

If `presentingViewController` is `nil` and the key window has no root controller, the call fails immediately — before any UI is shown — with:

| Field | Value |
|---|---|
| `error.code` | `apple_pay_unavailable` |
| `error.message` | `Unable to find a view controller to present Apple Pay from.` |
| `error.externalId` | Your `externalId` |

This is the only failure the SDK reports before showing any UI.

### Testing on the Simulator

The Simulator's Wallet holds simulated cards whose `paymentData` is empty, so a payment authorized there always fails with:

| Field | Value |
|---|---|
| `error.code` | `apple_pay_token_error` |
| `error.message` | `Failed to encode Apple Pay token` |

This is an Apple Pay limitation, not an integration error — with `enableLogging: true` the SDK logs `🔴 ERROR: Apple Pay paymentData is empty. Likely due to testing on Simulator or without valid Wallet setup.` A successful payment can only be verified on a real device, with a card in Wallet and an approved merchant identifier. Everything else — availability check, sheet presentation, cancellation, error handling — is testable on the Simulator.

## React Native and other bridges

The API is designed to be wrapped by a native module: one function in, one result out, no view to mount.

```swift
@objc(RozetkaPayModule)
final class RozetkaPayModule: NSObject {

    @objc static func requiresMainQueueSetup() -> Bool { true }

    @objc func payByApplePay(
        _ options: NSDictionary,
        resolver resolve: @escaping RCTPromiseResolveBlock,
        rejecter reject: @escaping RCTPromiseRejectBlock
    ) {
        DispatchQueue.main.async {
            RozetkaPaySdk.payByApplePay(
                parameters: Self.makeParameters(from: options)
            ) { result in
                switch result {
                case let .complete(externalId, paymentId, _):
                    resolve(["status": "complete", "externalId": externalId, "paymentId": paymentId])
                case let .pending(externalId, paymentId, _, _):
                    resolve(["status": "pending", "externalId": externalId, "paymentId": paymentId ?? ""])
                case let .failed(error):
                    reject("payment_failed", error.localizedDescription, error)
                case .cancelled:
                    resolve(["status": "cancelled"])
                }
            }
        }
    }
}
```

Notes for bridge authors:

- Call on the main queue — both entry points are `@MainActor`.
- `presentingViewController` can be omitted, or given the React Native root controller — the SDK descends the modal chain either way, so a screen presented modally over the root does not break the presentation.
- Amounts cross the bridge as **coins** (`Int64`). Sending a floating-point major-unit amount is the most common integration bug.

## Prerequisites

1. **`RozetkaPaySdk.initSdk(...)`** must be called before the first payment — the SDK reads the application context from it to locate the key window. See [Configuration](https://github.com/rozetkapay/ios-sdk/wiki/Configuration).
2. **Apple Pay capability** enabled for your app target, with your merchant identifier.
3. **A merchant identifier** registered with Apple and approved by RozetkaPay. Use `ApplePayConfig.Test(...)` in development builds and `ApplePayConfig.Production(...)` in released ones — see [Examples: ApplePay Integration](https://github.com/rozetkapay/ios-sdk/wiki/Examples:-ApplePay-Integration).

## See also

- 🍏 [Form Builder: Apple Pay Button](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button) — the SwiftUI component
- 🧱 [Form Builder](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder)
- 💸 [Payments Flow](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow)