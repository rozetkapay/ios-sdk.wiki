In the RozetkaPay SDK, all UI configuration parameters can be changed with each call of the SDK functions, allowing you to customize the user interface dynamically as needed. However, all business logic configurations, such as validation rules, are set during initialization and cannot be altered afterward

> For detailed information on UI configuration, including customizing colors, sizes, shapes, texts, and icons, please refer to the UI Configuration page: 🎨 [UI Configuration](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration)

## Initialization parameters

### For SwiftUI applications

```swift
import SwiftUI
import RozetkaPaySDK

@main
struct My_UIApp: App {
    
    init() {
        RozetkaPaySdk.initSdk(
            appContext: UIApplication.shared,
            mode: .development, // Use .production in a live environment
            enableLogging: false,
            validationRules: RozetkaPaySdkValidationRules(),
            decimalSeparator: ".",
            apiLanguage: .system
        )
    }
    
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```
### For UIKit applications

```swift
import UIKit
import RozetkaPaySDK

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions:
        [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        
        RozetkaPaySdk.initSdk(
            appContext: application,
            mode: .development, // Use .production in a live environment
            enableLogging: false,
            validationRules: RozetkaPaySdkValidationRules(),
            decimalSeparator: ".",
            apiLanguage: .system
        )
        
        return true
    }
}
```

## appContext

The `appContext: UIApplication` parameter is required and must be the application context. The SDK uses this context internally. In iOS, you should pass the `UIApplication` instance, which provides the necessary context for the SDK.

## mode

The `mode: RozetkaPaySdkMode` parameter specifies the SDK's operating mode. It can be one of the following:

- `.production`: Use this mode for production environments. It is the default mode.
- `.development`: Use this mode for development and testing purposes. This mode should not be used in released applications.

## enableLogging

The `enableLogging: Bool` parameter enables or disables logging within the SDK. Logging can be helpful during development to debug issues, but it should be disabled in production to ensure security and performance. The default value is `false`.

## validationRules

The `validationRules: RozetkaPaySdkValidationRules` parameter allows you to define custom validation rules for card details. This configuration is set once during initialization and cannot be changed afterward. By default, `RozetkaPaySdkValidationRules()` provides a standard set of validation rules.

The following validation parameters can be configured:

### cardExpirationDateValidationRule

Rule to validate the card expiration date.

🗒️ You can find more examples here [Examples](https://github.com/rozetkapay/ios-sdk/wiki/Examples)

- **DefaultCardExpirationDateValidationRule**
    
    Validates that the card expiration date is not in the past from the current date.
    
- **MinimalDateCardExpirationDateValidationRule**
    
    Allows setting a minimal allowed expiration date as a parameter.
    
- **Custom Validation Rules:**
    
    You can create your own validation rules by implementing the `CardExpirationDateValidationRule` interface to suit your specific requirements.

## decimalSeparator

The `decimalSeparator: String` parameter sets the character used to separate the fractional part when the SDK formats amounts, for example on the payment button. The default value is `"."`.

## apiLanguage

The `apiLanguage: RozetkaPayLanguage` parameter selects the language of the payment status descriptions returned by the API. These descriptions are what the buyer sees when a payment fails, so this setting controls the language of the error text on your thank-you page. The default value is `.system`.

- `.system`: follows the language of the device or app. Resolves to English for an English device language, and to Ukrainian for any other.
- `.ukrainian`: always Ukrainian, regardless of the device language.
- `.english`: always English, regardless of the device language.

The resolved description is delivered in `PaymentError.message` and is also what `PaymentError.localizedDescription` returns. If the API does not provide a description in the selected language, the SDK falls back to the language-agnostic one it sent.

> This parameter affects only the text coming from the API. The SDK's own interface strings follow the device language — see [UI Configuration](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration) for overriding them.

🔙 [Home page](https://github.com/rozetkapay/ios-sdk/wiki/Home)