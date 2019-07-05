Alipay Cross-border is one of the most popular wallet systems in China. It makes international online shopping easy for Chinese consumers: they can pay using Renminbi (RMB). Alipay Cross-border makes the currency exchange and remits the sum in the currency of the merchant.

<!--Currently, Alipay Cross-border supports transactions with the following currencies: AUD, CAD, CHF, CNY, DKK, EUR, GBP, HKD, JPY, NOK, NZD, SEK, SGD, THB, USD.-->


# Alipay Cross-border Configuration

1. Select  **Shop Settings/Payment Methods.**  
2. Scroll down to **Wirecard Alipay Cross-border.**</br>
   ![edit](img/alipay_option.png)

3. Click **Wirecard Alipay Cross-border** to open the Wirecard Alipay Cross-border configuration page:</br>
[![Payment in Advance Configuration](img/thumbs/alipay_config.png)](img/alipay_config.png)

## Payment Action
Alipay Cross-border payment allows only the payment action **Purchase,** which triggers the transaction type **debit** for Alipay Cross-border.  
Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.  

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

- If the descriptor is set to **No,** the issuer/acquirer generates a default entry for each purchase.

- If the descriptor is set to **Yes,** the default descriptor text consists of the first 9 characters of the shop name and the order number. To modify the descriptor, use the method `getDescriptor` in the file `Extend/Model/Payment_Gateway.php`.
  - Allowed characters: `umlaut`, `0-9`, `a-z`, `A-Z`,``, `+`, `,`, `-`, `.`
  - Max. length: 27 characters

Enable this feature to send the descriptor with each request/response.

## Send additional Information
If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

*Note: The additional information includes the descriptor even if the descriptor option is set to* **Disabled.**

## Delete Canceled Order

If this feature is **Enabled,** every time the payment process is canceled before completion of the authorization/purchase, the corresponding order will be automatically deleted from the OXID order management.

## Delete Failed Order

If this feature is **Enabled,** every time the payment process fails to complete the authorization/purchase successfully, the corresponding order will be automatically deleted from the OXID order management.

# Supported Post-Processing Operations

To access post-processing operations, go to **Wirecard Transactions** to open the transaction table, which lists all successful transactions:</br>
[![Wirecard Payment Gateway Options](img/thumbs/Payment_Gateway_options_700px.png)](img/Payment_Gateway_options.png)

Click a **Transaction ID** to open the transaction detail view. It shows all available post-processing operations, e.g.:
[![Wirecard Payment Gateway Transactiondetails](img/Sofort_Post_Processing_options.png)](img/Sofort_Post_Processing_options.png)

Alipay Cross-border supports the post-processing operation **Refund.**  

**Refund** triggers the transaction type **refund-debit.** The payment/invoice will be refunded and the corresponding order in OXID order management will be updated to status **Refunded.**

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

***

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in OXID order management.
