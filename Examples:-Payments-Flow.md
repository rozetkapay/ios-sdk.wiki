RozetkaPay SDK simplifies the process of integrating payment flows into your application. The primary class used to manage payments is `PaymentSheet`. To initiate a payment, you must provide authentication information and specific payment parameters.

> UI representation of payment flow can be found here
> [Payment flow](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow)


### Client Authentication

To authenticate the client, you need to pass an instance of the `ClientAuthParameters` class. This class contains the authentication token, which is a Base64-encoded string composed of the login and password, separated by a colon (`:`). For more detailed information on authorization, refer to the [Link](https://cdn.rozetkapay.com/public-docs/index.html#section/Authorization)

> **Important**  
> The login and password required for generating the authentication token should be provided by our support team.

### Payment Parameters

When starting a payment, you need to provide the necessary payment details via the `PaymentParameters` class. 

**Key Parameters:**

- **`amountParameters`:** Specifies the payment amount in the smallest currency units (e.g., cents for USD, coins for UAH) and the currency code (ISO-4217 format).
- **`orderId`:** A unique identifier for the order in your system.
- **`callbackUrl`:** (Optional) A URL to be called once the payment is complete.
- **`allowTokenization`:** (Optional) Determines whether the card should be tokenized during the payment process. Defaults to `true`.
- **`googlePayConfig`:** (Optional) Configuration for Google Pay. If `null`, Google Pay will be disabled.

    > More about GooglePay configuration and how to use it is available here [GooglePay Integration](https://github.com/rozetkapay/android-sdk/wiki/Examples:-GooglePay-Integration)
    

### `PaymentResult` Statuses

When performing a payment the result of the payment process is delivered via a callback. This result is encapsulated in the `PaymentResult` sealed class, which can have one of the following statuses:

**`PaymentResult.Cancelled`**

- **Description:** Indicates that the user has canceled the payment process before completing it.

**`PaymentResult.Failed`**

- **Description:** Indicates that the payment attempt failed due to an error. The failure could be due to various reasons such as insufficient funds, network issues, or other transaction errors.
- **Details Provided:**
    - `paymentId`: The unique identifier for the payment attempt, can be null.
    - `message`: An optional message providing more information about the failure.
    - `error`: The underlying exception or error that caused the failure.

**`PaymentResult.Complete`**

- **Description:** Indicates that the payment was successful.
- **Details Provided:**
    - `orderId`: The unique identifier for the order.
    - `paymentId`: The unique identifier for the payment.

**`PaymentResult.Pending`**

- **Description:** Indicates that the payment process is still pending. This status occurs when the SDK cannot retrieve a definitive result from the bank or payment processor within a certain period (typically after 30 seconds). In such cases, the client must manually check the payment status using the provided `orderId` later.
- **Details Provided:**
    - `orderId`: The unique identifier for the order.
    - `paymentId`: The unique identifier for the payment.

