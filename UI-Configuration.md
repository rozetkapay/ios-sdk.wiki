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
| `title` | SwiftUI `Font` used for titles |
| `subtitle` | SwiftUI `Font` used for subtitles |
| `body` | SwiftUI `Font` for body text |
| `labelSmall` | SwiftUI `Font` for small labels |
| `labelLarge` | SwiftUI `Font` for large labels |
| `input` | SwiftUI `Font` for input fields |
| `legalText` | SwiftUI `Font` for legal/disclaimer text |
| `titleUI` | UIKit `UIFont` for titles |
| `subtitleUI` | UIKit `UIFont` for subtitles |
| `bodyUI` | UIKit `UIFont` for body text |
| `labelSmallUI` | UIKit `UIFont` for small labels |
| `labelLargeUI` | UIKit `UIFont` for large labels |
| `inputUI` | UIKit `UIFont` for input fields |
| `legalTextUI` | UIKit `UIFont` for legal/disclaimer text |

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

- **Text Resources:** All SDK string resources are stored in localized `.strings` files and can be overridden in your application. The SDK supports two languages by default: English (as the default language) and Ukrainian. If you need to support additional languages, you can add the necessary localization files in your client application.
    - **Customizing Texts:** To customize the text strings, you can add a new strings file for your desired language (e.g., `Localizable.strings`) and include the keys provided by the SDK with your custom text. The SDK uses specific keys prefixed with `rozetka_pay_`, which you can override.
- **Icon Resources:** Icons used in the SDK are stored in the asset catalog and can be customized if needed. You can replace the default icons with your own by adding images to your asset catalog with the same names as those used by the SDK.
    - **Customizing Icons:** To customize an icon, include an image in your app's asset catalog with the same name as the SDK's icon asset. Ensure that your custom icons are designed to align with the overall look and feel of the SDK and your app.

> 🗒️ Note: Customizing texts and icons might affect the consistency and usability of the SDK’s user interface. We recommend using the default resources to ensure a seamless integration with the SDK. If you choose to customize, ensure that your changes maintain clarity and usability for the user.
>

## Example of Customizing Text Resources

To override a text string used by the SDK, follow these steps:

1. **Identify the Text Key:** Determine the key of the text string you wish to override. All SDK text keys start with the prefix `rozetka_pay_`.
2. **Add a Localization File:** In your Xcode project, add a new `Localizable.strings` file if you haven't already.
3. **Provide Custom Text:** Add the key and your custom text to the `Localizable.strings` file. For example:
    
    ```swift
    
    "rozetka_pay_payment_button_title" = "Pay Now";
    ```
    
4. **Repeat for Other Languages:** If you support multiple languages, provide translations in the respective localization files.

## Example of Customizing Icon Resources

To override an icon used by the SDK:

1. **Identify the Icon Name:** Find out the name of the icon asset you wish to replace.
2. **Add Image to Asset Catalog:** In your Xcode project's asset catalog, add a new image set with the same name as the SDK's icon.
3. **Include Your Custom Icon:** Add your custom icon images to the image set, ensuring you provide all necessary sizes (e.g., @1x, @2x, @3x).

**Important:** Be cautious when replacing icons, as it may impact the user experience if the new icons are not consistent with standard design practices.

🔙 [Home page](https://github.com/rozetkapay/ios-sdk/wiki/Home)