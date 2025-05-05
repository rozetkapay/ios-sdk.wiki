The RozetkaPay SDK allows you to customize its user interface to match your app’s theme and design preferences. You can configure the following aspects of the SDK’s UI:

- **Colors:** Customize light and dark theme colors.
- **Sizes:** Adjust sizes and shapes for various UI components.

You can use the struct `RozetkaPayThemeConfigurator` to configure UI elements of SDK, in this class you will find all possible configurable parameters of UI.

```swift
public struct RozetkaPayThemeConfigurator {
    let lightColorScheme: DomainColorScheme
    let darkColorScheme: DomainColorScheme
    let sizes: DomainSizes
    let typography: DomainTypography
    
    public init(
        lightColorScheme: DomainColorScheme = RozetkaPayDomainThemeDefaults.lightColors(),
        darkColorScheme: DomainColorScheme = RozetkaPayDomainThemeDefaults.darkColors(),
        sizes: DomainSizes = RozetkaPayDomainThemeDefaults.sizes(),
        typography: DomainTypography = RozetkaPayDomainThemeDefaults.typography()
    ) {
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

# Sizes and Shapes

You can adjust the sizes and shapes of various UI components to fit your design requirements.
<img width="800" alt="Shapes" src="https://github.com/user-attachments/assets/d2e49f5c-46de-49fc-9a36-3e052835176c">


**Size Parameters:**

| Parameter | Description |
| --- | --- |
| `sheetCornerRadius` | Corner radius for modal sheets |
| `componentCornerRadius` | Corner radius for general UI components |
| `buttonCornerRadius` | Corner radius for buttons |
| `borderWidth` | Width of borders around components |
