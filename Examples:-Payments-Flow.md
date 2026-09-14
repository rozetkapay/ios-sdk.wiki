RozetkaPay SDK simplifies the process of integrating payment flows into your application. The primary struct used to manage payments is `PayView`. To initiate a payment, you must provide authentication information and specific payment parameters.

> UI representation of payment flow can be found here
> [Payment flow](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow)


### Client Authentication

To authenticate the client, you need to pass an instance of the `ClientAuthParameters` struct. This struct contains the widgetKey and authentication token, which is a Base64-encoded string composed of the login and password, separated by a colon (`:`). For more detailed information on authorization, refer to the [Link](https://cdn.rozetkapay.com/public-docs/index.html#section/Authorization)

> **Important**  
> The widgetKey, login and password required for generating the authentication token should be provided by our support team.

### Payment Parameters

When starting a payment, you need to provide the necessary payment details via the `PaymentParameters` class. 

**Key Parameters:**

- **`amountParameters`:** Specifies the payment amount in the smallest currency units (e.g., cents for USD, coins for UAH) and the currency code (ISO-4217 format).
- **`externalId `:** A unique identifier for the order in your system.
- **`callbackUrl`:** (Optional) A URL to be called once the payment is complete.
- **`isAllowTokenization`:** (Optional) Whether card should be tokenized during the payment. If true, a token will be returned in the response. Defaults to `true`.
- **`applePayConfig`:** (Optional) Configuration for Apple Pay. If `null`, Apple Pay will be disabled.

    > More about ApplePay configuration and how to use it is available here [ApplePay Integration](https://github.com/rozetkapay/ios-sdk/wiki/Examples:-ApplePay-Integration)
    

## `PaymentResult` ##

The `PaymentResult` enum represents the outcome of a payment operation.

### Cases ###

#### `.cancelled(externalId: String?, paymentId: String?)` ####

- **Description:** The user canceled the payment before completion.
- **Parameters:**
   - `externalId`: The original identifier passed by your system during the payment request.
   - `paymentId`: The unique identifier of the processed payment.

---

#### `.failed(error: PaymentError)` ####

- **Description:** The payment failed due to an error (e.g., insufficient funds, network failure, etc.).
- **Parameters:**
  - `error` — A `PaymentError` object containing details about the failure.

---

#### `.complete(externalId: String, paymentId: String, tokenizedCard: TokenizedCard?)` ####

- **Description:** The payment completed successfully.
- **Parameters:**
   - `externalId`: The original identifier passed by your system during the payment request.
   - `paymentId`: The unique identifier of the processed payment.
   - `tokenizedCard`: (Optional) If card tokenization was enabled and successful, this field contains the tokenized card details for storing and reusing the card in the future

---

#### `.pending(externalId: String, paymentId: String?, message: String?, error: PaymentError?)` ####

- **Description:** The payment is in a pending state (e.g., the bank did not respond within the timeout period). The user should check the order status later.
- **Parameters:**
  - `externalId`: The original identifier passed by your system during the payment request.
  - `paymentId`: The unique identifier of the processed payment.
  - `message` — Optional message from the payment system.
  - `error` — A `PaymentError` object containing details about the failure.

---

## `PaymentError` ##

The `PaymentError` struct represents an error that occurred during the payment process. It conforms to both `Error` and `Decodable`.

### Properties ###

| Name               | Type                   | Description                                                                |
|--------------------|------------------------|----------------------------------------------------------------------------|
| `code`             | `ErrorResponseCode`    | Machine-readable error code.                                               |
| `message`          | `String?`              | *(Optional)* Human-readable error message, in the language set by [`apiLanguage`](https://github.com/rozetkapay/ios-sdk/wiki/Configuration). |
| `errorDescription` | `String?`              | *(Optional)* Technical details of the error.                               |
| `param`            | `String?`              | *(Optional)* The parameter that caused the error, if applicable.           |
| `paymentId`        | `String?`              | *(Optional)* The ID of the associated payment.                             |
| `type`             | `ErrorResponseType`    | The category/type of the error (e.g., validation, system).                 |
| `errorId`          | `String?`              | *(Optional)* A unique identifier for this error instance.                  |
| `externalId `      | `String?`              | *(Optional)* The original identifier passed by your system during the payment request.                                  |

`PaymentError` also exposes two ready-made texts. `localizedDescription` is the message to show the buyer — it carries no identifiers or codes. `debugDescription` is the diagnostic form for your logs, adding `code`, `type`, `param`, `externalId`, `paymentId` and `errorId`.

## SwiftUI Integration

To integrate the payment flow in a SwiftUI application, you can use the PayView provided by RozetkaPaySDK to handle the entire payment process.

The following example demonstrates how to present the payment view using a .sheet, configure it with parameters like amount, order ID, and theme, and handle different payment outcomes such as success, failure, cancellation, or pending status.

```swift
import SwiftUI
import RozetkaPaySDK

struct CartView: View {
    @State private var showCheckoutSheet = false
    @State private var isNeedToUseTokenizedCard = false
    
    // Client authentication parameters
    let myClientParameters = ClientAuthParameters(
        token: Credentials.DEV_AUTH_TOKEN,  // Set the token for authentication
        widgetKey: Credentials.WIDGET_KEY  // Set the widget key for authentication
    )
    
    // Customize theme if needed
    let myThemeConfigurator = RozetkaPayThemeConfigurator(
        lightColorScheme: RozetkaPayDomainThemeDefaults.lightColors(
            // Customize light colors here
            // Example: lightBackgroundColor = .white, lightTextColor = .black
        ),
        darkColorScheme: RozetkaPayDomainThemeDefaults.darkColors(
            // Customize dark colors here
            // Example: darkBackgroundColor = .black, darkTextColor = .white
        ),
        sizes: RozetkaPayDomainThemeDefaults.sizes(
            // Customize sizes here
            // Example: buttonHeight = 50, fontSize = 16
        )
    )

    // Apple Pay configuration for testing
    let myTestApplePayConfig = ApplePayConfig.Test(
        merchantIdentifier: Credentials.APPLE_PAY_MERCHANT_ID,  // Set the Apple Pay merchant identifier
        merchantName: Credentials.APPLE_PAY_MERCHANT_NAME  // Set the Apple Pay merchant name
    )
    
    // Payment amount parameters
    let myAmountParameters = PaymentParameters.AmountParameters(
        amount: totalAmount,  // Total payment amount
        tax: totalTax,        // Tax amount
        total: totalPrice,    // Total amount (including tax)
        currencyCode: currencyCode  // Currency code, e.g., "USD" or "EUR"
    )
    
    // Payment view parameters for customizing the UI fields
    let myViewParameters = PaymentViewParameters(
        cardNameField: .none,           // Card name field, not shown
        emailField: .none,              // Email field, not shown
        cardholderNameField: .none      // Cardholder name field, not shown
    )
    
    let mySavedCardToken = MySavedCard.token // Set the token for saved tokenized card

    var body: some View {
        Button(action: {
            showCheckoutSheet = true
        }) {
            Text("Checkout")
        }
        .sheet(isPresented: $showCheckoutSheet) {
          RozetkaPaySDK.PayView(
            paymentParameters: PaymentParameters(
                client: myClientParameters,                // Set the client authentication parameters
                themeConfigurator: myThemeConfigurator,    // Set the theme configuration
                paymentType:
                    isNeedToUseTokenizedCard ?
                    .singleToken(
                        SingleTokenPayment(
                            token: mySavedCardToken // Set the token for saved tokenized card
                        )
                    ) :
                    .regular(
                        RegularPayment(
                            viewParameters: myViewParameters,          // Set the view parameters
                            isAllowTokenization: true,                 // Allow tokenization
                            applePayConfig: myTestApplePayConfig      // Set the Apple Pay configuration
                        )
                ),
                amountParameters: myAmountParameters,      // Set the payment amount parameters
                externalId: orderId,                       // Set the order ID for the payment
                callbackUrl: Config.exampleCallbackUrl,    // Set the callback URL for payment result
            )
            ,
            onResultCallback: { result in
                  handleResult(result)        // Handle payment result
                  showCheckoutSheet.toggle()   // Dismiss checkout sheet
            }
        )
        }
    }

    // Function to handle the result of the payment
    func handleResult(_ result: PaymentResult) {
        switch result {
        case let .pending(orderId, paymentId, message, error):
            print("ℹ️ Payment \(paymentId ?? "Without paymentId") is pending. Order ID: \(orderId)")
            print("Message: \(message ?? "No message"). Error: \(error?.localizedDescription ?? "No error description")")
            
        case let .complete(orderId, paymentId, tokenizedCard):
             var text = "✅ Payment \(paymentId) was successful. Order ID: \(orderId)"
            if let tokenizedCard = tokenizedCard {
                text += "TokenizedCard: \(tokenizedCard.cardInfo?.maskedNumber ?? tokenizedCard.name ?? tokenizedCard.token)"
            }
         print(text)
        case let .failed(error):
            if error.code == .transactionAlreadyPaid {
                print("⚠️ Payment \(error.paymentId ?? "Without paymentId") already paid. Order ID: \(error.orderId ?? "")")
                return
            }

            if let message = error.message, !message.isEmpty {
                print("❌ Payment \(error.paymentId ?? "") failed with message: \(message)")
                print("Error description: \(error.localizedDescription). Please try again.")
            } else {
                print("❌ An unknown error occurred with payment \(error.paymentId ?? ""). Please try again.")
            }

        case .cancelled:
            print("🛑 Payment was cancelled manually by the user.")
        }
    }
}

```


## UIKit Integration

To integrate the payment flow in a UIKit application, you can use the PayView provided by RozetkaPaySDK to handle the entire payment process.

The following example demonstrates how to present the payment view modally from a view controller, configure it with parameters like amount, order ID, and theme, and handle different payment outcomes such as success, failure, cancellation, or pending status.


```swift
import UIKit
import RozetkaPaySDK

class CartViewController: UIViewController {

    private var isNeedToUseTokenizedCard = false

    // Client authentication parameters
    let myClientParameters = ClientAuthParameters(
        token: Credentials.DEV_AUTH_TOKEN,  // Set the token for authentication
        widgetKey: Credentials.WIDGET_KEY  // Set the widget key for authentication
    )

    // Customize theme if needed
    let myThemeConfigurator = RozetkaPayThemeConfigurator(
        lightColorScheme: RozetkaPayDomainThemeDefaults.lightColors(
            // Customize light colors here
            // Example: lightBackgroundColor = .white, lightTextColor = .black
        ),
        darkColorScheme: RozetkaPayDomainThemeDefaults.darkColors(
            // Customize dark colors here
            // Example: darkBackgroundColor = .black, darkTextColor = .white
        ),
        sizes: RozetkaPayDomainThemeDefaults.sizes(
            // Customize sizes here
            // Example: buttonHeight = 50, fontSize = 16
        )
    )

    // Apple Pay configuration for testing
    let myTestApplePayConfig = ApplePayConfig.Test(
        merchantIdentifier: Credentials.APPLE_PAY_MERCHANT_ID,  // Set the Apple Pay merchant identifier
        merchantName: Credentials.APPLE_PAY_MERCHANT_NAME  // Set the Apple Pay merchant name
    )

    // Payment amount parameters
    let myAmountParameters = PaymentParameters.AmountParameters(
        amount: totalAmount,  // Total payment amount
        tax: totalTax,        // Tax amount
        total: totalPrice,    // Total amount (including tax)
        currencyCode: currencyCode  // Currency code, e.g., "USD" or "EUR"
    )

    // Payment view parameters for customizing the UI fields
    let myViewParameters = PaymentViewParameters(
        cardNameField: .none,           // Card name field, not shown
        emailField: .none,              // Email field, not shown
        cardholderNameField: .none      // Cardholder name field, not shown
    )

    let mySavedCardToken = MySavedCard.token // Set the token for saved tokenized card
    
    override func viewDidLoad() {
        super.viewDidLoad()

        // Setup checkout button
        let checkoutButton = UIButton(type: .system)
        checkoutButton.setTitle("Checkout", for: .normal)
        checkoutButton.addTarget(self, action: #selector(checkoutButtonTapped), for: .touchUpInside)
        checkoutButton.frame = CGRect(x: 50, y: 100, width: 200, height: 50)
        view.addSubview(checkoutButton)
    }

    @objc func checkoutButtonTapped() {
        showCheckoutSheet = true
        if showCheckoutSheet {
            presentCheckoutSheet()
        }
    }

    // Function to present the checkout sheet
    func presentCheckoutSheet() {
     let payView = RozetkaPaySDK.PayView(
            paymentParameters: PaymentParameters(
                client: myClientParameters,                // Set the client authentication parameters
                themeConfigurator: myThemeConfigurator,    // Set the theme configuration
                paymentType: isNeedToUseTokenizedCard ?
                    .singleToken(
                        SingleTokenPayment(
                            token: mySavedCardToken // Set the token for saved tokenized card
                        )
                    ) :
                    .regular(
                        RegularPayment(
                            viewParameters: myViewParameters,          // Set the view parameters
                            isAllowTokenization: true,                 // Allow tokenization
                            applePayConfig: myTestApplePayConfig      // Set the Apple Pay configuration
                        )
                ),
                amountParameters: myAmountParameters,      // Set the payment amount parameters
                externalId: orderId,                       // Set the order ID for the payment
                callbackUrl: Config.exampleCallbackUrl,    // Set the callback URL for payment result
            )
            ,
            onResultCallback: { [weak self] result in
                  self?.handleResult(result)                      // Handle payment result
                  self?.dismiss(animated: true, completion: nil) // Dismiss checkout sheet
            }
        )
       

        // Present the PayView as a modal
        let navigationController = UINavigationController(rootViewController: payView)
        present(navigationController, animated: true, completion: nil)
    }

    // Function to handle the result of the payment
    func handleResult(_ result: PaymentResult) {
        switch result {
        case let .pending(orderId, paymentId, message, error):
            print("ℹ️ Payment \(paymentId ?? "Without paymentId") is pending. Order ID: \(orderId)")
            print("Message: \(message ?? "No message"). Error: \(error?.localizedDescription ?? "No error description")")
            
        case let .complete(orderId, paymentId, tokenizedCard):
             var text = "✅ Payment \(paymentId) was successful. Order ID: \(orderId)"
            if let tokenizedCard = tokenizedCard {
                text += "TokenizedCard: \(tokenizedCard.cardInfo?.maskedNumber ?? tokenizedCard.name ?? tokenizedCard.token)"
            }
         print(text)

        case let .failed(error):
            if error.code == .transactionAlreadyPaid {
                print("⚠️ Payment \(error.paymentId ?? "Without paymentId") already paid. Order ID: \(error.orderId ?? "")")
                return
            }

            if let message = error.message, !message.isEmpty {
                print("❌ Payment \(error.paymentId ?? "") failed with message: \(message)")
                print("Error description: \(error.localizedDescription). Please try again.")
            } else {
                print("❌ An unknown error occurred with payment \(error.paymentId ?? ""). Please try again.")
            }

        case .cancelled:
            print("🛑 Payment was cancelled manually by the user.")
        }
    }
}
```
