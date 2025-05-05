To create custom card expiration date validation rules, you can set the `cardExpirationDateValidationRule` field inside the `validationRules` object during the SDK initialization. This allows you to define your own rules for validating card expiration dates, ensuring that they meet your specific requirements.

> 🗒️ You can find more about SDK initialization here [Configuration](https://github.com/rozetkapay/ios-sdk/wiki/Configuration)

To implement a custom rule, you need to conform to the `CardExpirationDateValidationRule` protocol:

```swift
public protocol CardExpirationDateValidationRule {
    func validate(currentDate: Date, expYear: Int, expMonth: Int) -> Bool
}
```

Here is an example of a custom rule implementation that allows only cards expiring in odd months:

```swift
public struct OnlyOddMonthExpirationDateValidationRule: CardExpirationDateValidationRule {
    public init() {}

    public func validate(currentDate: Date, expYear: Int, expMonth: Int) -> Bool {
        return expMonth % 2 != 0
    }
}
```

**Usage Example:**

To use your custom validation rule, pass it to the `validationRules` during the SDK initialization:

```swift
import UIKit
import RozetkaPaySDK

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions
        launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

        let customValidationRule = OnlyOddMonthExpirationDateValidationRule()

        let validationRules = RozetkaPaySdkValidationRules(
            cardExpirationDateValidationRule: customValidationRule
        )

        RozetkaPaySdk.initSdk(
            appContext: application,
            mode: .production,
            enableLogging: false,
            validationRules: validationRules
        )

        return true
    }
}
```

**Explanation:**

- **`OnlyOddMonthExpirationDateValidationRule`**: This custom validation rule checks whether the expiration month (`expMonth`) is an odd number. If it is, the validation passes; otherwise, it fails.
- **Implementing the Protocol**: By conforming to the `CardExpirationDateValidationRule` protocol, you ensure that your custom rule can be used by the SDK.
- **Integration**: Pass your custom rule to the `validationRules` parameter during SDK initialization to enforce it throughout your application.

> 🗒️ Once the `validationRules` are set during initialization, they cannot be changed afterward. Ensure you configure them appropriately at the start of your application's lifecycle.