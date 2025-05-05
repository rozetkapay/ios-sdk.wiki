In the RozetkaPay SDK, all UI configuration parameters can be changed with each call of the SDK functions, allowing you to customize the user interface dynamically as needed. However, all business logic configurations, such as validation rules, are set during initialization and cannot be altered afterward

> For detailed information on UI configuration, including customizing colors, sizes, shapes, texts, and icons, please refer to the UI Configuration page: [UI Configuration](https://github.com/rozetkapay/ios-sdk/wiki/UI-Configuration)

## Initialization parameters

### For SwiftUI applications:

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
            validationRules: RozetkaPaySdkValidationRules()
        )
    }
    
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```