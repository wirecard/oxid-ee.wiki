## Configuring a Payment Method

To access the payment-method-specific configuration page, select **Shop Settings/Payment Methods** and select the specific Wirecard payment method you want to configure (e.g. Wirecard PayPal):
![Configuring a Payment Method](img/Configuration.png)

### Minimum Configuration Options

- **Active:**  
  Use this checkbox to activate this payment method for your consumers.
  If you disable it later on, you can still do post-processing operations for all transactions performed while enabled.
- **Name:**  
  Name of the payment method as displayed during checkout.
- **Merchant Account ID (MAID):**  
  Enter the **MAID** as provided in your Wirecard contract. You receive a unique **MAID** for each payment method.
- **Secret Key:**  
  Enter the **Secret Key** as provided in your Wirecard contract. You receive a unique **Secret Key** for each payment method.
- **Credentials (Username, Password)** for Wirecard server connection (Wirecard Payment Gateway):
  - For [going live](Going-Live), you will receive credentials after having concluded a Wirecard contract.
  - Click [here](Testing) for test credentials.

### Authorization and Purchase

Two payment actions are generally available:

- **Authorization:** The amount will be authorized only. You need to capture it manually later.
- **Purchase:** The amount will be deposited immediately and automatically.

Depending on the payment method, you can execute either:

- **Authorization** and **Purchase** or
- **Authorization** only or
- **Purchase** only.

For further payment-method-specific configuration, go to the respective payment method configuration page.

### Multilanguage Configuration Fields

Some input fields (Name, Payment Description, Fields) need to be set individually for every installed language, to do so:

1. Select **Shop Settings/Payment Methods.**
2. Click on any payment method (i.e. SEPA Credit Transfer) to open the configuration page:</br>
3. Select the language you want to change</br>
4. Change input field</br>
5. Save</br>
    [![Payment Method Configuration](img/thumbs/Payment_Method_Configuration_700px.png)](img/Payment_Method_Configuration.png)</br>

