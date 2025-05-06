# Apple Pay Integration

RozetkaPay SDK offers seamless integration with **Apple Pay**, allowing users to complete payments using their saved cards directly through Apple Pay. This integration follows Apple’s official setup requirements, and the SDK includes all necessary configurations to simplify the process.

## Enabling Apple Pay in Payment Flow

To enable Apple Pay, you need to pass an instance of `ApplePayConfig` to the `PaymentParameters` object when initiating the payment. The `ApplePayConfig` supports both test and production environments, depending on your use case.

---

## 🔧 Key Components

### `ApplePayConfig.Test` — *Test configuration*:

- Should only be used in development and testing builds.
- `merchantIdentifier`: Your Apple Pay **test merchant identifier** (usually starts with `"merchant."`).
- `merchantName`: The name that appears in the Apple Pay sheet for the test environment.

### `ApplePayConfig.Production` — *Production configuration*:

- Used **only** in production builds.
- `merchantIdentifier`: Your Apple Pay **production merchant identifier** registered with Apple and approved by RozetkaPay.
- `merchantName`: The name of your business, which will be displayed in the Apple Pay payment sheet.

---

## ✅ Usage Example

```swift
let applePayConfig = ApplePayConfig.Production(
    merchantIdentifier: "your.merchant.identifier", // e.g. merchant.com.yourapp
    merchantName: "Your Merchant Name",
    supportedNetworks: [.visa, .masterCard],        // Optional: customize supported networks
    merchantCapabilities: .capability3DS,           // Optional: customize merchant capabilities
    currencyCode: "UAH",                            // Optional: default is "UAH"
    countryCode: "UA"                               // Optional: default is "UA"
)

// Client authentication parameters
let myClientParameters = ClientAuthParameters(
    token: Credentials.DEV_AUTH_TOKEN,  // Set the token for authentication
    widgetKey: Credentials.WIDGET_KEY  // Set the widget key for authentication
)



let paymentParams = PaymentParameters(
    amountParameters: PaymentParameters.AmountParameters(
        amount: 10000,  // 100.00 UAH
        tax: 0,
        total: 10000,
        currencyCode: "UAH"
    ),
    orderId: "unique_order_id",
    applePayConfig: applePayConfig,
    client: myClientParameters,
    callbackUrl: "https://yourapp.com/callback"
)
