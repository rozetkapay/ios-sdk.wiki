> `TokenizationFormView` is the embeddable card-tokenization form. It renders the card fields and the submit button inside *your* screen, collects and validates the card, exchanges it for a card token, and hands the token back to you. No charge is made — use it for "add a card" and "save a card for later" screens.
>
> Part of the 🧱 [Form Builder](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder) section.

## Quick start

```swift
import SwiftUI
import RozetkaPaySDK

struct AddCardScreen: View {
    @State private var isLoading = false
    @State private var errorMessage: String?

    var body: some View {
        VStack(alignment: .leading) {
            Text("Add a new card")
                .font(.headline)

            TokenizationFormView(
                parameters: TokenizationFormParameters(
                    client: ClientWidgetParameters(widgetKey: "<YOUR_WIDGET_KEY>")
                ),
                onResultCallback: { result in
                    switch result {
                    case .complete(let tokenizedCard):
                        save(token: tokenizedCard.token)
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
                    case .error:        break
                    }
                }
            )

            Spacer()
        }
    }
}
```

The form draws its own submit button, so you do not need to add one. Tapping it validates every field and starts tokenization.

## Initializer

```swift
public init(
    parameters: TokenizationFormParameters,
    onResultCallback: @escaping TokenizationFormResultCompletionHandler,
    stateUICallback: @escaping TokenizationFormUIStateCompletionHandler,
    @ViewBuilder cardFormFooterEmbeddedContent: @escaping () -> Content = { EmptyView() }
)
```

| Parameter | Description |
|---|---|
| `parameters` | Client credentials, field configuration and theme — see below. |
| `onResultCallback` | Delivers the terminal `TokenizationFormResult`. |
| `stateUICallback` | Streams `TokenizationFormUIState` so your screen can mirror progress. |
| `cardFormFooterEmbeddedContent` | Optional view injected between the card fields and the submit button. Defaults to `EmptyView()`. |

## Parameters

### `TokenizationFormParameters`

```swift
public init(
    client: ClientWidgetParameters,
    viewParameters: TokenizationFormViewParameters = TokenizationFormViewParameters(),
    themeConfigurator: RozetkaPayThemeConfigurator = RozetkaPayThemeConfigurator(),
    errorDismissButtonTitle: ErrorDismissButtonTitle = .cancel
)
```

| Parameter | Default | Description |
|---|---|---|
| `client` | — | `ClientWidgetParameters(widgetKey:)`. Tokenization needs the widget key only, not the payment token. |
| `viewParameters` | `TokenizationFormViewParameters()` | Which fields are shown and what the texts say. |
| `themeConfigurator` | `RozetkaPayThemeConfigurator()` | Colors, sizes and typography — see [UI Configuration](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration). |
| `errorDismissButtonTitle` | `.cancel` | Label of the dismiss button on the built-in error view: `.cancel`, `.close` or `.custom(String)`. |

### `TokenizationFormViewParameters`

This is the only view-parameters type in the SDK that exposes visibility flags and string overrides.

```swift
public init(
    cardNameField: FieldRequirement = .none,
    emailField: FieldRequirement = .none,
    cardholderNameField: FieldRequirement = .none,
    isVisibleCardInfoTitle: Bool = true,
    isVisibleCardInfoLegalView: Bool = true,
    stringResources: StringResources = StringResources(
        cardFormTitle: Localization.rozetka_pay_form_card_info_title.description,
        buttonTitle: Localization.rozetka_pay_form_save_card.description
    )
)
```

| Parameter | Default | Description |
|---|---|---|
| `cardNameField` | `.none` | Optional friendly name for the card ("Mono Black"). |
| `emailField` | `.none` | Customer email. |
| `cardholderNameField` | `.none` | Name printed on the card. |
| `isVisibleCardInfoTitle` | `true` | Shows the form heading above the fields. |
| `isVisibleCardInfoLegalView` | `true` | Shows the payment-systems legal strip under the form. |
| `stringResources` | localized defaults | Overrides the form heading and the submit-button title. |

Card number, expiry date and CVV are always shown and always required. The other three fields are controlled by `FieldRequirement`:

```swift
public enum FieldRequirement {
    case none      // field is hidden and not validated
    case optional  // field is shown; validated only when the user types something
    case required  // field is shown and must be filled in
}
```

### `StringResources`

```swift
public init(cardFormTitle: String, buttonTitle: String)
```

| Parameter | Overrides | Default key |
|---|---|---|
| `cardFormTitle` | Heading above the card fields (rendered only when `isVisibleCardInfoTitle == true`) | `rozetka_pay_form_card_info_title` |
| `buttonTitle` | Submit button label | `rozetka_pay_form_save_card` |

To change any *other* SDK string, override its localization key in your own app — see [UI Configuration](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration).

## What the component renders

```
┌──────────────────────────────┐
│ Card information             │  ← isVisibleCardInfoTitle
│ ┌──────────────────────────┐ │
│ │ Card number         VISA │ │
│ │ MM/YY            │  CVV  │ │  ← always shown
│ └──────────────────────────┘ │
│ [ optional fields ]          │  ← cardName / cardholderName / email
│                              │
│ ☑ Your own footer content    │  ← cardFormFooterEmbeddedContent
│                              │
│ [       Save card        ]   │  ← built-in submit button
│  Visa · Mastercard · Prostir │  ← isVisibleCardInfoLegalView
└──────────────────────────────┘
```

On top of that layout the form also shows **its own loading overlay** while the request is in flight, and **its own error view** when tokenization fails. The error view offers *Retry* and a dismiss button whose label comes from `errorDismissButtonTitle`.

This is the main difference from the [Apple Pay Button](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button), which renders no loader and no error UI at all. Use `stateUICallback` here to keep your *own* chrome in sync — for example to disable a "Continue" button in your navigation bar while the form is busy.

## The footer slot

`cardFormFooterEmbeddedContent` is a `@ViewBuilder` slot rendered between the card fields and the submit button. It is the place for consent checkboxes, hints or anything else that belongs to the form rather than to the page:

```swift
TokenizationFormView(
    parameters: parameters,
    onResultCallback: { result in ... },
    stateUICallback: { state in ... },
    cardFormFooterEmbeddedContent: {
        Toggle("Save this card for future purchases", isOn: $isSaveCardEnabled)
            .font(.subheadline)
    }
)
```

When the slot is omitted the SDK skips it entirely — no empty spacing is added.

## Results

### `TokenizationFormResult`

```swift
public enum TokenizationFormResult: Error, Decodable {
    case complete(tokenizedCard: TokenizedCard)
    case failed(error: TokenizationError)
    case cancelled
}
```

There is no `.pending` case — tokenization does not poll.

`TokenizedCard` is what you send to your backend:

```swift
public struct TokenizedCard: Codable {
    public let token: String          // the card token
    public let name: String?          // card name, if the field was enabled
    public let email: String?         // customer email, if the field was enabled
    public let cardInfo: CardInfo

    public struct CardInfo: Codable {
        public let maskedNumber: String   // "**** **** **** 1234"
        public let expiresAt: String
        public let paymentSystem: String? // "Visa" / "MasterCard" / "Prostir"
        public let bank: String?
        public let isoA3Code: String?
        public let cardType: String?
    }
}
```

> ⚠️ `TokenizedCard.debugDescription` prints the raw token. Do not log it in production builds.

### `TokenizationError`

```swift
public enum TokenizationError: Error, Decodable {
    case failed(message: String?, errorDescription: String?)
    case cancelled
}
```

`error.localizedDescription` is the message to show the buyer: the server's `message` when there is one, otherwise a generic localized fallback. It never carries technical details — read `errorDescription`, or the ready-made `error.debugDescription`, for your logs.

### `TokenizationFormUIState`

```swift
public enum TokenizationFormUIState: Equatable {
    case startLoading
    case stopLoading
    case success
    case error(String)
}
```

Emitted through `stateUICallback` alongside — not instead of — the terminal result.

## Callback timing

| Moment | `stateUICallback` | `onResultCallback` |
|---|---|---|
| User taps the submit button, fields are valid | `.startLoading` | — |
| Fields are invalid | *(nothing — errors are shown inline on the fields)* | — |
| Tokenization succeeds | `.stopLoading` | `.complete(tokenizedCard:)` |
| Tokenization fails | `.stopLoading` | `.failed(error:)` |
| User taps *Retry* on the error view | `.stopLoading` | — |
| User dismisses the error view | `.stopLoading` | `.failed(error:)` |

> ℹ️ Note that `.failed` is delivered when the request fails **and** again if the user then dismisses the built-in error view. Make your handler idempotent — for example by ignoring a second failure for a card you have already reported.

## Full example

```swift
struct CardsScreen: View {
    @StateObject private var viewModel = CardsViewModel()
    @State private var isSaveCardEnabled = true

    var body: some View {
        VStack(alignment: .leading) {
            Text("Your cards").font(.headline)

            List(viewModel.cards) { card in
                CardRow(card: card)
            }

            TokenizationFormView(
                parameters: TokenizationFormParameters(
                    client: ClientWidgetParameters(widgetKey: Credentials.widgetKey),
                    viewParameters: TokenizationFormViewParameters(
                        cardNameField: .optional,
                        emailField: .none,
                        cardholderNameField: .optional,
                        isVisibleCardInfoTitle: true,
                        isVisibleCardInfoLegalView: true,
                        stringResources: StringResources(
                            cardFormTitle: "Payment card",
                            buttonTitle: "Add card"
                        )
                    ),
                    themeConfigurator: RozetkaPayThemeConfigurator(mode: .system),
                    errorDismissButtonTitle: .close
                ),
                onResultCallback: { result in
                    viewModel.handle(result)
                },
                stateUICallback: { state in
                    viewModel.handle(state)
                },
                cardFormFooterEmbeddedContent: {
                    Toggle("Remember this card", isOn: $isSaveCardEnabled)
                        .font(.subheadline)
                }
            )
        }
        .padding()
    }
}
```

## Notes and limitations

- The form manages its own field state. There is no API to prefill the card number or to submit it programmatically — submission is always driven by the built-in button.
- Because the component owns `@StateObject` internally, avoid recreating it on every state change of the parent view; keep it in a stable position in your view hierarchy.
- Tokenization never charges the card and never triggers 3DS. If you need to charge the saved token later, pass it to a payment flow as `PaymentTypeConfiguration.singleToken(SingleTokenPayment(token:))`.

## See also

- 🍏 [Form Builder: Apple Pay Button](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button)
- 💳 [Tokenization Flow](https://github.com/rozetkapay/ios-sdk/wiki/Tokenization-Flow) — the full-screen `TokenizationView`
- 🎨 [UI Configuration](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration)