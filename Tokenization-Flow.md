> The RozetkaPay SDK provides a smooth tokenization process for handling card payments. Below is an overview of the tokenization flow in various states, along with design examples for each state.

## Features

- **Optional Fields:** The `card name`, `cardholder name`, and `email` fields can be configured in `TokenizationParameters` to be hidden, optional, or required. By default, these fields are hidden, allowing you to simplify the tokenization form. You can tailor the form to meet your specific requirements and improve user experience by only requesting necessary information.
- **Automatic Payment System Detection:** The payment system is automatically detected based on the first few digits of the card number, ensuring seamless integration and accurate identification of card types.
- **Card Number Validation:** The card number field supports cards with 16-19 digits and validates the number using the Luhn algorithm before sending it to the API. This ensures that only valid card numbers are processed.
- **Expiration Date Validation:** The expiration month and year are validated on the client side, ensuring that the card is not expired before sending the information to the API. You can provide custom rules for this validation during the SDK initialization.
- **CVV Requirement:** The CVV field is required to have exactly 3 digits, ensuring compliance with security standards for card transactions.

## Mockups

![Tokenization Flow - Light Mode](https://github.com/user-attachments/assets/4fd7105c-99e5-4349-9b50-c75eae1dd327)
*Tokenization Flow - Light Mode*

![Tokenization Flow - Dark Mode](https://github.com/user-attachments/assets/71a44439-c484-450b-96b7-286e3cef047f)
*Tokenization Flow - Dark Mode*
