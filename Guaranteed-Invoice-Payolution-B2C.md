Guaranteed Invoice lets consumers pay by invoice after receipt of goods and guarantees that merchants receive the respective amount (lower fees) from the financial service provider even if the consumer does not pay.

# Guaranteed Invoice (Payolution B2C) Configuration

1. Select **Shop Settings/Payment Methods.**
2. Scroll down to **Wirecard Guaranteed Invoice (Payolution B2C).**</br>
   ![List of payments](img/payolution_b2c_option.png)

3. Click **Wirecard Guaranteed Invoice (Payolution B2C)** to open the Wirecard Guaranteed Invoice (Payolution B2C) configuration page:</br>
   [![Wirecard Guaranteed Invoice (Payolution B2C) Configuration](img/thumbs/Guaranteed-Invoice-Payolution-B2C_Configuration_700px.png)](img/Guaranteed-Invoice-Payolution-B2C_Configuration.png)

## Payment Action

Guaranteed Invoice (Payolution B2C) transactions allow only the payment action **Authorization,** which triggers the transaction type **authorization** for payment method Guaranteed Invoice (Payolution B2C).

After authorization by the consumer, the order can be prepared for shipping. The required payment reference for your invoice can be found in the transaction detail view as **Descriptor.**

Once the order is ready, the transaction can be **captured,** after which the payment will take place and the order can be shipped to the consumer.

## Additional Features

### Allowed Shipping Countries

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if their shipping country is one of the countries determined in this menu. CTRL-click a country to select/deselect it. By default, **Germany (DE), Austria (AT), Switzerland (CH) & the Nethlerlands (NL)** are set as allowed shipping countries, but this can be changed to all available countries in the shop system.
Select the allowed shipping countries according to your Wirecard contract.

### Allowed Billing Countries

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if their billing country is one of the countries determined in this menu. CTRL-click a country to select/deselect it. By default, **Germany (DE), Austria (AT), Switzerland (CH) & the Nethlerlands (NL)** are set as allowed billing countries, but this can be changed to all available countries in the shop system.
Select the allowed billing countries according to your Wirecard contract.

### Identical Billing/Shipping Address

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if the entered billing and shipping address is identical. This applies whehter **Yes** or **No** is selected.

### Allowed Currencies

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if their currency is one of the currencies determined in this menu. CTRL-click a currency to select/deselect it.
Select the allowed currencies according to your Wirecard contract.
After the selection is saved by clicking **Save**, the input fields for additional currencies are shown and need to be set correctly.
A separate MAID/secret key and username/password configuration per selected currency is required. The configuration for each currency can be tested by clicking the **Test Credentials** button.

### Minimum Amount

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if the total order amount is higher than the minimum value set here.
Select the minimum amount according to your Wirecard contract.

### Maximum Amount

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if the total order amount is lower than the maximum value set here.
Select the maximum amount according to your Wirecard contract.

### Require Consent

During checkout, the consumer can choose Guaranteed Invoice (Payolution B2C) only, if the consumer acknowledges the usage of personal data for identity and credit. This applies whether **Yes** or **No** is selected.

### Payolution URL

If "Require consent" is set to **Yes**, it is required to input a Payolution URL. Otherwise, Payolution URL can remain empty.

## Descriptor

The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

The response for each authorization request returns an individual string (an alphanumerical code, starting with DG) in the field **Descriptor.** The descriptor must be printed on all invoice documents and saved by the shop (as it must be used by the consumer on bank transfers; German: “Verwendungszweck”).­­

This applies whether the descriptor is **Enabled** or **Disabled.**

## Send Additional Information

If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

_Note: The additional information includes the descriptor even if the descriptor option is set to_ **Disabled.**

## Delete Canceled Order

If this feature is **Enabled,** every time the payment process is canceled before completion of the authorization/purchase, the corresponding order will be automatically deleted from the OXID order management.

## Delete Failed Order

If this feature is **Enabled,** every time the payment process fails to complete the authorization/purchase successfully, the corresponding order will be automatically deleted from the OXID order management.

# Supported Post-Processing Operations

To access post-processing operations, go to **Wirecard Transactions** to open the transaction table, which lists all successful transactions:</br>
[![Wirecard Payment Gateway Options](img/thumbs/Payment_Gateway_options_700px.png)](img/Payment_Gateway_options.png)

Click a **Transaction ID** to open the transaction detail view. It shows all available post-processing operations, e.g.:
![Wirecard Payment Gateway Transactiondetails](img/Guaranteed-Invoice-Payolution_Post_Processing_options.png)

After successful authorization, the following post-processing operations are possible:

**1. Cancel:** Triggers transaction type **void-authorization.** The payment will be canceled/voided, and the corresponding order in OXID order management will be updated to status **Canceled.**

**2. Capture:** Triggers transaction type **capture-authorization.** The payment will be captured/invoiced, and the corresponding order in OXID order management will be updated to status **Processing.**

**3. Refund:** Triggers transaction type **refund-capture.** The payment/invoice will be refunded, and the corresponding order in OXID order management will be updated to status **Refunded.**

---

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in OXID order management.
