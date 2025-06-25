RozetkaPay SDK supports **batch payments**, which allow customers to pay for multiple orders to different merchants in a single transaction. Each order in a batch will be processed separately, but the payment will be initiated once for all orders. This is useful for marketplaces, aggregators, or any case where a customer pays multiple vendors at once.

---

## Batch Payment Flow

The flow for batch payment is similar to regular payments, but instead of a single merchant order, you pass multiple `Order` items in a `BatchPaymentParameters` object.

The payment flow will guide the user through selecting a card or using a token, and will return one of the possible `BatchPaymentResult` values.

---

## Integration Options

You can initiate a batch payment flow using either **SwiftUI** or **UIKit**. Below are examples demonstrating both approaches.

---

## SwiftUI Integration Example

Use the `RozetkaPaySDK.PayView` as a full-screen sheet in SwiftUI to start a batch payment and handle results.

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

    let myBatchOrders: [BatchOrder] = [BatchOrder]()
    
    var body: some View {
        Button(action: {
            showCheckoutSheet = true
        }) {
            Text("Checkout")
        }
        .sheet(isPresented: $showCheckoutSheet) {
            RozetkaPaySDK.PayView(
                batchPaymentParameters: BatchPaymentParameters(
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
                    orders: myBatchOrders                      // Set the batch orders for payment
                ),
                onResultCallback: { result in
                    handleResult(result)        // Handle payment result
                    showCheckoutSheet.toggle()   // Dismiss checkout sheet
                }
            )
        }
    }

    // Function to handle the result of the payment
    private func handleResult(_ result: BatchPaymentResult) {
        switch result {
        case let .pending(batchExternalId, ordersPayments, message, error):
            print("ℹ️ BatchPayment is pending. External ID: \(batchExternalId)")
            print("Message: \(message ?? "No message"). Error: \(error?.localizedDescription ?? "No error description")")
            
        case let .complete(batchExternalId, ordersPayments, tokenizedCard):
            var text = "✅ BatchPayment was successful. External ID: \(batchExternalId)"
            if let tokenizedCard = tokenizedCard {
                text += ". TokenizedCard: \(tokenizedCard.cardInfo?.maskedNumber ?? tokenizedCard.name ?? tokenizedCard.token)"
            }
            print(text)
            
        case let .failed(batchExternalId, error, ordersPayments):
            if error.code == .transactionAlreadyPaid {
                print("⚠️ BatchPayment \(batchExternalId ?? "Unknown ID") already paid.")
                return
            }
            
            if let message = error.message, !message.isEmpty {
                print("❌ BatchPayment \(batchExternalId ?? "Unknown ID") failed with message: \(message)")
                print("Error description: \(error.localizedDescription). Please try again.")
            } else {
                print("❌ An unknown error occurred with BatchPayment \(batchExternalId ?? "Unknown ID"). Please try again.")
            }
            
        case .cancelled:
            print("🛑 BatchPayment was cancelled manually by the user.")
        }
    }
}
```

---

## UIKit Integration Example

Wrap the SwiftUI `PayView` inside a `UIHostingController` to use it in UIKit.

```swift
import UIKit
import RozetkaPaySDK

class BatchCartViewController: UIViewController {

    private var showCheckoutSheet = false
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
    
    let myBatchOrders: [BatchOrder] = [BatchOrder]()
    
    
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
        let payView =  RozetkaPaySDK.PayView(
            batchPaymentParameters: BatchPaymentParameters(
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
                orders: myBatchOrders                      // Set the batch orders for payment
            ),
            onResultCallback: { [weak self] result in
                self?.handleResult(result)
                self?.dismiss(animated: true, completion: nil)
            }
        )
        
        let hostingController = UIHostingController(rootView: payView)
        hostingController.modalPresentationStyle = .fullScreen
        present(hostingController, animated: true, completion: nil)
    }
    
    // Function to handle the result of the payment
    private func handleResult(_ result: BatchPaymentResult) {
            switch result {
        case let .pending(batchExternalId, ordersPayments, message, error):
            print("ℹ️ BatchPayment is pending. External ID: \(batchExternalId)")
            print("Message: \(message ?? "No message"). Error: \(error?.localizedDescription ?? "No error description")")

        case let .complete(batchExternalId, ordersPayments, tokenizedCard):
            var text = "✅ BatchPayment was successful. External ID: \(batchExternalId)"
            if let tokenizedCard = tokenizedCard {
                text += ". TokenizedCard: \(tokenizedCard.cardInfo?.maskedNumber ?? tokenizedCard.name ?? tokenizedCard.token)"
            }
            print(text)

        case let .failed(batchExternalId, error, ordersPayments):
            if error.code == .transactionAlreadyPaid {
                print("⚠️ BatchPayment \(batchExternalId ?? "Unknown ID") already paid.")
                return
            }

            if let message = error.message, !message.isEmpty {
                print("❌ BatchPayment \(batchExternalId ?? "Unknown ID") failed with message: \(message)")
                print("Error description: \(error.localizedDescription). Please try again.")
            } else {
                print("❌ An unknown error occurred with BatchPayment \(batchExternalId ?? "Unknown ID"). Please try again.")
            }

        case .cancelled:
            print("🛑 BatchPayment was cancelled manually by the user.")
        }
     }
}

```

---

## BatchPaymentParameters

Define all required data for batch payments using the following structure:

```swift
struct BatchPaymentParameters {
    let client: ClientAuthParameters
    let themeConfigurator: ThemeConfigurator
    let paymentType: PaymentTypeConfiguration
    let amountParameters: AmountParameters
    let externalId: String
    let callbackUrl: String?
    let orders: [BatchOrder]
}
```

### Properties

| Name                | Type                       | Required | Description                                     |
| ------------------- | -------------------------- | -------- | ----------------------------------------------- |
| `client`            | `ClientAuthParameters`     | Yes      | Authentication data (token and widgetKey)       |
| `themeConfigurator` | `ThemeConfigurator`        | Yes      | UI appearance customization                     |
| `paymentType`       | `PaymentTypeConfiguration` | Yes      | Use `.regular` or `.singleToken`                |
| `amountParameters`  | `AmountParameters`         | Yes      | Includes total, tax, and base amount            |
| `externalId`        | `String`                   | Yes      | Unique identifier for the transaction           |
| `callbackUrl`       | `String?`                  | No       | Optional server callback URL for payment status |
| `orders`            | `[BatchOrder]`             | Yes      | List of individual merchant orders              |

---

## BatchOrder

Each order in a batch is represented by a `BatchOrder` structure:

```swift
struct BatchOrder {
    let apiKey: String
    let amount: String
    let description: String
    let externalId: String
    let unifiedExternalId: String?
    let products: [BatchProduct]?
}
```

### Properties

| Name                | Type               | Required | Description                                                                 |
| ------------------- | ------------------ | -------- | --------------------------------------------------------------------------- |
| `apiKey`            | `String`           | Yes      | API key of the target merchant                                              |
| `amount`            | `String`           | Yes      | Payment amount in minor currency units (e.g., 100 UAH = `"10000"`)          |
| `description`       | `String`           | Yes      | Short description of the order. Cannot be empty.                            |
| `externalId`        | `String`           | Yes      | Unique order identifier in your system                                      |
| `unifiedExternalId` | `String?`          | No       | Optional unified external ID used to group multiple orders into one batch   |
| `products`          | `[BatchProduct]?`  | No       | Optional list of products included in the order                             |

---

## BatchProduct

```swift
public struct BatchProduct: Codable {
    public let category: String
    public let currency: String
    public let description: String
    public let id: String
    public let image: String
    public let name: String
    public let netAmount: String
    public let vatAmount: String
    public let quantity: String
    public let url: String
}
```

## Properties

| Name           | Type     | Required | Description                                                                 |
|----------------|----------|----------|-----------------------------------------------------------------------------|
| `id`           | `String` | Yes      | Unique product ID                                                           |
| `name`         | `String` | Yes      | Product name                                                                |
| `description`  | `String` | Yes      | Short product description                                                   |
| `category`     | `String` | Yes      | Product category                                                            |
| `currency`     | `String` | Yes      | Currency code (ISO-4217 format, e.g., `"UAH"`)                              |
| `netAmount`    | `String` | Yes      | Net amount (excluding VAT), in minor units, e.g., `"8000"` for 80.00 UAH    |
| `vatAmount`    | `String` | Yes      | VAT amount, in minor units, e.g., `"2000"` for 20.00 UAH                    |
| `quantity`     | `String` | Yes      | Quantity of items (e.g., `"1"`, `"3"`)                                     |
| `image`        | `String` | Yes      | URL to the product image                                                    |
| `url`          | `String` | Yes      | Link to the product page                                                    |

---

## BatchPaymentResult

After the payment flow ends, one of the following enum cases is returned:

```swift
enum BatchPaymentResult {
    case complete(externalId: String, ordersPayments: [BatchOrderPaymentResult], tokenizedCard: TokenizedCard?)
    case pending(externalId: String, ordersPayments: [BatchOrderPaymentResult])
    case failed(externalId: String?, message: String?, error: Error?)
    case cancelled
}
```

### Result Types

| Case        | Description                                                               |
| ----------- | ------------------------------------------------------------------------- |
| `complete`  | All orders processed successfully. Includes optional saved card token.    |
| `pending`   | Payment initiated but not completed. Status updates via callback.         |
| `failed`    | One or more orders failed. Includes error details and optional exception. |
| `cancelled` | User cancelled the payment.                                               |

---

## Handling Result Callback

Example of how to handle a result callback after the batch payment is completed:

```swift
private func handleResult(_ result: BatchPaymentResult) {
    switch result {
    case let .complete(batchExternalId, ordersPayments, tokenizedCard):
        print("Payment complete: \(externalId)")
    case let .pending(batchExternalId, ordersPayments, message, error):
        print("Payment pending: \(externalId)")
    case let .failed(batchExternalId, error, ordersPayments):
        print("Payment failed: \(message ?? "Unknown error")")
    case .cancelled:
        print("Payment cancelled by user")
    }
}
```

---

## Additional Notes

- The `description` field in each `BatchOrder` must not be empty.
- Ensure valid `apiKey` values are used for all merchants.
- Orders are executed independently but within the same payment session.
- To use a saved token, choose the `.singleToken` payment type.


