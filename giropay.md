giropay is a popular e-commerce payment method in Germany. Consumers can make online purchases using direct transfers from their bank accounts. giropay works together with most German banks, using the banks' online banking systems to carry out payment transactions.

# giropay Configuration

1. Select **Shop Settings/Payment Methods.**
2. Scroll down to **Wirecard giropay.**</br>
   ![giropay Configuration](img/giropay_option.png)

3. Click **Wirecard giropay** to open the giropay configuration page:</br>
   [![giropay Configuration](img/thumbs/giropay_Configuration_1_700px.png)](img/giropay_Configuration_1.png)

## Descriptor

The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

- If the descriptor is set to **No,** the issuer/acquirer generates a default entry for each purchase.

- If the descriptor is set to **Yes,** the default descriptor text consists of the first 9 characters of the shop name and the order number. To modify the descriptor, use the method `getDescriptor` in the file `Extend/Model/Payment_Gateway.php`.
  - Allowed characters: `umlaut`, `0-9`, `a-z`, `A-Z`,``, `+`, `,`, `-`, `.`
  - Max. length: 27 characters

Enable this feature to send the descriptor with each request/response.

## Send Additional Information

If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

_Note: The additional information includes the descriptor even if the descriptor option is set to_ **Disabled.**

## Delete Canceled Order

If this feature is **Enabled,** every time the payment process is canceled before completion of the authorization/purchase, the corresponding order will be automatically deleted from the OXID order management.

## Delete Failed Order

If this feature is **Enabled,** every time the payment process fails to complete the authorization/purchase successfully, the corresponding order will be automatically deleted from the OXID order management.

## Payment Action

giropay payment allows only the payment action **Capture,** which triggers the transaction type **debit** for giropay.
Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.

# Supported Post-processing Operations

giropay currently does not support post-processing operations.

---

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in OXID order management.
