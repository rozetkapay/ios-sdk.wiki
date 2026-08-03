The RozetkaPay SDK allows you to customize its user interface to match your app’s theme and design preferences. You can configure the following aspects of the SDK’s UI:

- **Colors:** Customize light and dark theme colors.
- **Sizes:** Adjust sizes and shapes for various UI components.

You can use the struct `RozetkaPayThemeConfigurator` to configure UI elements of SDK, in this class you will find all possible configurable parameters of UI.

```swift
public struct RozetkaPayThemeConfigurator {
    let mode: ThemeMode
    let lightColorScheme: DomainColorScheme
    let darkColorScheme: DomainColorScheme
    let sizes: DomainSizes
    let typography: DomainTypography
    
    public init(
        mode: ThemeMode = .system,
        lightColorScheme: DomainColorScheme = RozetkaPayDomainThemeDefaults.lightColors(),
        darkColorScheme: DomainColorScheme = RozetkaPayDomainThemeDefaults.darkColors(),
        sizes: DomainSizes = RozetkaPayDomainThemeDefaults.sizes(),
        typography: DomainTypography = RozetkaPayDomainThemeDefaults.typography()
    ) {
        self.mode = mode
        self.lightColorScheme = lightColorScheme
        self.darkColorScheme = darkColorScheme
        self.sizes = sizes
        self.typography = typography
    }
}
```

# Colors

You can set the color scheme for both light and dark themes to ensure that the SDK integrates seamlessly with your app’s design.

![Colors](https://github.com/user-attachments/assets/79682df4-3f9d-4ac0-983b-4ffb61902ed4)

**Color Parameters:**

| Parameter | Description |
| --- | --- |
| `surface` | The background color of the main surface |
| `onSurface` | Base text color on the surface |
| `appBarIcon` | Color of icons in the app bar |
| `title` | Color of the title text |
| `subtitle` | Color of subtitle text |
| `error` | Color used for error messages and error inputs |
| `primary` | The primary color used in the UI (buttons, checkboxes, etc) |
| `onPrimary` | Color of text, icons, or other elements over the primary background |
| `placeholder` | Color of placeholder text |
| `componentSurface` | Background color for components (inputs, blocks, etc) |
| `componentDivider` | Color of dividers between components |
| `onComponent` | Color of text and icons on component backgrounds |
| `applePayButtonStyle` | Style of the Apple Pay button. Determines the appearance (e.g., black, white, whiteOutline) to match the light theme and ensure visibility on various backgrounds. |

# Sizes and Shapes

You can adjust the sizes and shapes of various UI components to fit your design requirements.
<img width="800" alt="Shapes" src="https://github.com/user-attachments/assets/d2e49f5c-46de-49fc-9a36-3e052835176c">


**Size Parameters:**

| Parameter | Description |
| --- | --- |
| `sheetCornerRadius` | Corner radius for modal sheets |
| `componentCornerRadius` | Corner radius for general UI components |
| `buttonCornerRadius` | Corner radius for buttons |
| `buttonFrameHeight` | Height of standard action buttons |
| `applePayButtonFrameHeight` | Height of the Apple Pay button |
| `textFieldFrameHeight` | Height of text fields (excluding title and padding) |
| `borderWidth` | Width of borders around components |
| `cardInfoTopPadding` | Top padding above the card info block |
| `cardFormFooterEmbeddedContentTopPadding` | Top padding above the footer content when embedded |
| `mainButtonTopPadding` | Top padding above the main action button |
| `cardInfoLegalViewTopPadding` | Top padding above the legal text block in card info section |
# Typography

You can customize the font family and text styles for various UI elements to match your app’s branding.

| Parameter | Description |
| --- | --- |
| `fontFamily` | Main font family used throughout the SDK |
| `titleTextStyle` | Style for title text (font family (optional), font size, line height, weight) |
| `subtitleTextStyle` | Style for subtitle text |
| `bodyTextStyle` | Style for body text |
| `labelSmallTextStyle` | Style for small labels |
| `labelLargeTextStyle` | Style for large labels |
| `inputTextStyle` | Style for input field text |
| `legalTextTextStyle` | Style for legal/disclaimer text |

# Apple Pay button

The Apple Pay button is a native `PKPaymentButton`, so it always follows Apple’s own rendering rules. Three aspects of it are configurable, and they are split between the theme configurator and the Apple Pay configuration.

**Color and size** come from the theme, exactly like the rest of the UI:

| Parameter | Where | Default |
| --- | --- | --- |
| `applePayButtonStyle` | `lightColorScheme` / `darkColorScheme` | `.black` in light, `.white` in dark |
| `applePayButtonFrameHeight` | `sizes` | `50` |
| `buttonCornerRadius` | `sizes` | `16` |

```swift
RozetkaPayThemeConfigurator(
    mode: .system,
    lightColorScheme: RozetkaPayDomainThemeDefaults.lightColors(
        applePayButtonStyle: .black
    ),
    darkColorScheme: RozetkaPayDomainThemeDefaults.darkColors(
        applePayButtonStyle: .whiteOutline
    ),
    sizes: RozetkaPayDomainThemeDefaults.sizes(
        applePayButtonFrameHeight: 56
    )
)
```

Accepted values for `applePayButtonStyle` are the standard `PKPaymentButtonStyle` cases: `.black`, `.white`, `.whiteOutline`, `.automatic`. The button width is defined by the layout the button is placed in.

**The button label** is not a theme setting — it belongs to `ApplePayConfig`, because the wording has to describe the actual transaction:

```swift
ApplePayConfig.Production(
    merchantIdentifier: "merchant.your.app",
    merchantName: "Your Store",
    buttonType: .buy
)
```

| Parameter | Description | Default |
| --- | --- | --- |
| `buttonType` | Label rendered on the Apple Pay button (`PKPaymentButtonType`) | `.plain` |

Frequently used values are `.plain`, `.buy`, `.checkout`, `.order`, `.subscribe`, `.book`, `.donate`, `.continue` and `.setUp`. Choose the one that matches what happens when the user taps the button — Apple’s [Human Interface Guidelines for Apple Pay](https://developer.apple.com/design/human-interface-guidelines/apple-pay/) describe when each label is appropriate, and a misleading label is a common App Review rejection.

The setting applies both to the Apple Pay button inside [`PayView`](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow) and to the standalone [`ApplePayFormView`](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Apple-Pay-Button).

# Applying configuration
To ensure that your theme settings are applied, you must pass the themeConfigurator each time you start an SDK operation, such as tokenization or payment. 

### Here’s how you can do it:

```swift
import SwiftUI
import RozetkaPaySDK

let myThemeConfigurator = RozetkaPayThemeConfigurator(
    mode: .system, // or .light, .dark
    lightColorScheme: RozetkaPayDomainThemeDefaults.lightColors(
      // Customize light colors here
     ),
     darkColorScheme: RozetkaPayDomainThemeDefaults.darkColors(
      // Customize dark colors here
     ),
     sizes: RozetkaPayDomainThemeDefaults.sizes(
        // Customize sizes here
     ), 
     typography: RozetkaPayDomainThemeDefaults.typography(
        // Customize typography here
     )
  )
            
struct MyScreen: View {
    @State private var showTokenizationSheet = false

    var body: some View {
        Button(action: {
            showTokenizationSheet = true
        }) {
            Text("Start tokenization")
        }
        .sheet(isPresented: $showTokenizationSheet) {
        
         RozetkaPaySDK.TokenizationView(
                parameters: TokenizationParameters(
                    client: ClientWidgetParameters(widgetKey: "WIDGET_KEY"),
                    themeConfigurator: myThemeConfigurator
                ),
                onResultCallback: { result in
                    showTokenizationSheet.toggle()
                }
            )
        }
    }
}
```

Example of theme configuration used for the tokenization process 

# Texts and Icons

All text and icons used in the SDK UI are customizable in your iOS application. The RozetkaPay SDK allows you to modify the default texts and icons to better match the style and localization requirements of your app.

- **Text Resources:** All SDK string resources are stored in localized `.strings` files and can be overridden in your application. The SDK supports two languages by default: English (as the default language) and Ukrainian. If you need to support additional languages, you can add the necessary localization files in your client application.
    - **Customizing Texts:** To customize the text strings, you can add a new strings file for your desired language (e.g., `Localizable.strings`) and include the keys provided by the SDK with your custom text. The SDK uses specific keys prefixed with `rozetka_pay_`, which you can override.
- **Icon Resources:** Icons used in the SDK are stored in the asset catalog and can be customized if needed. You can replace the default icons with your own by adding images to your asset catalog with the same names as those used by the SDK.
    - **Customizing Icons:** To customize an icon, include an image in your app's asset catalog with the same name as the SDK's icon asset. Ensure that your custom icons are designed to align with the overall look and feel of the SDK and your app.

> 🗒️ Note: Customizing texts and icons might affect the consistency and usability of the SDK’s user interface. We recommend using the default resources to ensure a seamless integration with the SDK. If you choose to customize, ensure that your changes maintain clarity and usability for the user.
>

## Example of Customizing Text Resources

To override a text string used by the SDK, follow these steps:

1. **Identify the Text Key:** Determine the key of the text string you wish to override. All SDK text keys start with the prefix `rozetka_pay_`.
2. **Add a Localization File:** In your Xcode project, add a new `Localizable.strings` file if you haven't already.
3. **Provide Custom Text:** Add the key and your custom text to the `Localizable.strings` file. For example:
    
    ```swift
    
    "rozetka_pay_payment_button_title" = "Pay Now";
    ```
    
4. **Repeat for Other Languages:** If you support multiple languages, provide translations in the respective localization files.

## Example of Customizing Icon Resources

To override an icon used by the SDK:

1. **Identify the Icon Name:** Find out the name of the icon asset you wish to replace.
2. **Add Image to Asset Catalog:** In your Xcode project's asset catalog, add a new image set with the same name as the SDK's icon.
3. **Include Your Custom Icon:** Add your custom icon images to the image set, ensuring you provide all necessary sizes (e.g., @1x, @2x, @3x).

**Important:** Be cautious when replacing icons, as it may impact the user experience if the new icons are not consistent with standard design practices.

## Overriding texts without localization keys

The [Card Tokenization Form](https://github.com/rozetkapay/ios-sdk/wiki/Form-Builder:-Tokenization-Form) (`TokenizationFormView`) is the one component that accepts explicit string overrides directly through its view parameters, so you do not have to redefine localization keys for it:

```swift
TokenizationFormViewParameters(
    cardNameField: .optional,
    isVisibleCardInfoTitle: true,
    isVisibleCardInfoLegalView: false,
    stringResources: StringResources(
        cardFormTitle: "Payment card",
        buttonTitle: "Add card"
    )
)
```

| Parameter | Description | Default |
| --- | --- | --- |
| `stringResources.cardFormTitle` | Heading above the card fields, equivalent to the `rozetka_pay_form_card_info_title` key | localized value of `rozetka_pay_form_card_info_title` |
| `stringResources.buttonTitle` | Submit button label, equivalent to the `rozetka_pay_form_save_card` key | localized value of `rozetka_pay_form_save_card` |
| `isVisibleCardInfoTitle` | Shows or hides the heading above the card fields | `true` |
| `isVisibleCardInfoLegalView` | Shows or hides the payment systems legal block under the form | `true` |

Every other string, in every other flow, is overridden the usual way — by declaring the same `rozetka_pay_` key in your app’s own string table, as described above.

## Error dismiss button

The label of the dismiss button on the SDK’s built-in error view is configurable per flow:

```swift
public enum ErrorDismissButtonTitle {
    case cancel
    case close
    case custom(String)
}
```

| Case | Text | Localization key |
| --- | --- | --- |
| `.cancel` | Cancel / Відмінити | `rozetka_pay_common_button_cancel` |
| `.close` | Close / Закрити | `rozetka_pay_common_button_close` |
| `.custom(String)` | The string you pass, used as is | — |

It is accepted by `PaymentParameters`, `BatchPaymentParameters`, `TokenizationParameters` (all defaulting to `.close`) and `TokenizationFormParameters` (defaulting to `.cancel`):

```swift
TokenizationFormParameters(
    client: ClientWidgetParameters(widgetKey: "WIDGET_KEY"),
    themeConfigurator: myThemeConfigurator,
    errorDismissButtonTitle: .custom("Back to cart")
)
```

Only the label changes — dismissing the error always delivers a `.failed` result to your callback.

`ApplePayFormView` does not accept this parameter, because it renders no error view of its own and reports failures to the host application through its `stateUICallback`.

🔙 [Home page](https://github.com/rozetkapay/ios-sdk/wiki/Home)