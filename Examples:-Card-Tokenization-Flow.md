## TokenizationView

The `TokenizationView`  is used to manage all tokenization processes in the RozetkaPay SDK..

Keys required to perform requests provided by RozetkaPay:

- `widgetKey`

### SwiftUI Integration

To integrate the RozetkaPay SDK for tokenization within a SwiftUI application, you can use the following approach. This example demonstrates how to start the tokenization process and handle its results.

```swift
import SwiftUI
import RozetkaPaySDK

struct TokenizationView: View {
    @State private var showTokenizationSheet = false
    @State private var tokenizationResult: TokenizationResult?

    // Customize theme if needed
   let myThemeConfigurator = RozetkaPayThemeConfigurator(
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
   
    var body: some View {
        Button(action: {
            showTokenizationSheet = true
        }) {
            Text("Start card tokenization")
        }
        .sheet(isPresented: $showTokenizationSheet) {
            RozetkaPaySDK.TokenizationView(
                parameters: TokenizationParameters(
                    client: ClientWidgetParameters(
                    widgetKey: "rozetka_pay_widget_key"
                    ),
                    viewParameters: TokenizationViewParameters(
                        cardNameField: .optional,
                        emailField: .required,
                        cardholderNameField: .optional
                    ),
                    themeConfigurator: myThemeConfigurator
                ),
                onResultCallback: { result in
                    tokenizationFinished(result: result)
                    isSheetPresented.toggle()
                }
            )
        }
    }

    func handleResult(_ result: TokenizationResult) {
        switch result {
        case .complete(let tokenizedCard):
            // Card successfully tokenized
            print("Tokenization complete: \(tokenizedCard)")
        case .failure(let error):
            switch error {
            case let .failed(message, _):
                // Tokenization failed
                if let message = message, !message.isEmpty {
                    print(
                        "⚠️ WARNING: An error with message \"\(message)\". Please try again. ⚠️"
                    )
                } else {
                    print(
                        "⚠️ WARNING: An error occurred during tokenization process. Please try again. ⚠️"
                    )
                }
            case .cancelled:
	             // Tokenization was cancelled by user
                print("Tokenization was cancelled")
            }
        }
        }
    }
}
```
> 🗒️ Replace "rozetka_pay_widget_key" with your actual widgetKey provided by RozetkaPay.


### UIKit Integration

To integrate the RozetkaPay SDK for tokenization within a UIKit application, you can use the following approach. This example demonstrates how to start the tokenization process and handle its results.

```swift
import UIKit
import RozetkaPaySDK

class TokenizationViewController: UIViewController {

    // Customize theme if needed
    let myThemeConfigurator = RozetkaPayThemeConfigurator(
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

    override func viewDidLoad() {
        super.viewDidLoad()

        // Create and configure the button
        let button = UIButton(type: .system)
        button.setTitle("Start card tokenization", for: .normal)
        button.addTarget(self, action: #selector(startTokenization), for: .touchUpInside)
        button.translatesAutoresizingMaskIntoConstraints = false

        // Add the button to the view
        view.addSubview(button)

        // Set up constraints
        NSLayoutConstraint.activate([
            button.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            button.centerYAnchor.constraint(equalTo: view.centerYAnchor)
        ])
    }

    @objc func startTokenization() {
        // Create the TokenizationView
        let tokenizationView = RozetkaPaySDK.TokenizationView(
            parameters: TokenizationParameters(
                client: ClientWidgetParameters(
                    widgetKey: "rozetka_pay_widget_key"
                ),
                viewParameters: TokenizationViewParameters(
                    cardNameField: .optional,
                    emailField: .required,
                    cardholderNameField: .optional
                ),
                themeConfigurator: myThemeConfigurator
            ),
            onResultCallback: { [weak self] result in
                self?.handleResult(result)
            }
        )

        // Present the tokenization view
        let tokenizationViewController = UIViewController()
        tokenizationViewController.view = tokenizationView
        tokenizationViewController.modalPresentationStyle = .fullScreen
        present(tokenizationViewController, animated: true, completion: nil)
    }

    func handleResult(_ result: TokenizationResult) {
        // Dismiss the tokenization view
        dismiss(animated: true, completion: nil)

        switch result {
        case .complete(let tokenizedCard):
            // Card successfully tokenized
            print("Tokenization complete: \(tokenizedCard)")
        case .failure(let error):
            switch error {
            case let .failed(message, _):
                // Tokenization failed
                if let message = message, !message.isEmpty {
                    print(
                        "⚠️ WARNING: An error occurred with message \"\(message)\". Please try again. ⚠️"
                    )
                } else {
                    print(
                        "⚠️ WARNING: An error occurred during the tokenization process. Please try again. ⚠️"
                    )
                }
            case .cancelled:
                // Tokenization was cancelled by the user
                print("Tokenization was cancelled")
            }
        }
    }
}
```
> 🗒️ Replace "rozetka_pay_widget_key" with your actual widgetKey provided by RozetkaPay.

Presenting the View Controller
To use the TokenizationViewController, you can present it from your app's flow, such as from a button tap in another view controller:

```swift
let tokenizationVC = TokenizationViewController()
present(tokenizationVC, animated: true, completion: nil)
```

Or, if using a navigation controller:

```swift
navigationController?.pushViewController(tokenizationVC, animated: true)
```