With SEPA Direct Debit Core, creditors may collect payments in EUR both domestically and in other SEPA member countries.

_On this page SEPA Direct Debit always refers to SEPA Direct Debit Core._

# SEPA Direct Debit Configuration

1. Select **Shop Settings/Payment Methods**.
2. Scroll down to **Wirecard SEPA Direct Debit.**

   ![List of payments](img/SEPA_Direct_Debit_option.png)

3. Click **Wirecard PayPal** to open the PayPal configuration page:

   [![PayPal Configuration](img/thumbs/SEPA_Direct_Debit_Configuration_700px.png)](img/SEPA_Direct_Debit_Configuration.png)

## SEPA Mandate

SEPA Direct Debit requires a Creditor ID to create a SEPA Direct Debit Mandate and supports configuration fields for creditor name and creditor city to be displayed in the mandate.

To enter the merchant's data select **Master Settings/Core Settings**

[![Merchant Configuration](img/thumbs/Merchant_Configuration_700px.png)](img/Merchant_Configuration.png)

### Mandate Text

SEPA Direct Debit payments need a SEPA Mandate which has to be confirmed by the consumer. The text in this mandate can be changed by the merchant.
To change it edit the text in the SEPA Mandate field and save it for each language. The text has to be plain text with optional placehoders for inserting the creditor name.

To use the placeholder insert **%creditorName%** whereever you want into the text.

![SEPA Creditor](img/SEPA_Direct_Debit_Configuration_Mandate.png)

### Creditor ID

In order to be able to offer SEPA Direct Debit as a payment method, you have to apply for a Creditor Identifier. The Creditor ID is a mandatory identifier for anyone who wants to offer SEPA Direct Debit. It allows consumers to be able to manage their mandates with merchants more easily. SEPA Direct Debit supports configuration for the creditor name and the creditor city to be displayed in the mandate.

This strongly depends on the local rules and regulations. Depending on the country of origin, the merchant may need to apply for the Creditor ID at a tax office, local authority, or another organization.

A German merchant needs to apply for a Creditor ID at the Bundesbank Deutschland. To learn more about how to apply for a Creditor ID, please refer to [http://www.bundesbank.de](https://www.bundesbank.de/en/tasks/payment-systems/sepa/creditor-identifier).

An Austrian merchant needs to apply for a Creditor ID at the Österreichische Nationalbank. To learn more about how to apply for a Creditor ID in Austria, refer to [www.oenb.at](https://www.oenb.at/Statistik/Meldewesen/Meldebestimmungen/Stammdaten/Creditor-ID.html).

![SEPA Creditor](img/SEPA_Direct_Debit_Configuration_Creditor_ID.png)

## Payment Action

SEPA Direct Debit payment can be performed with two different payment actions:

**1. Authorization:** Payments for orders are not captured/invoiced but only authorized by the consumer and thus only reserved. For debit, you have to confirm/capture the amount manually.

- This payment action triggers the transaction type **authorization** for payment method SEPA Direct Debit.
- **Authorization** is possible through the payment provider services of either Wirecard Bank or Hobex (for Austrian, German and Dutch merchants)

**2. Purchase:** Payments for orders are captured/invoiced automatically.

- This payment action triggers the transaction type **debit** for payment method SEPA Direct Debit.

SEPA Direct Debit payments require a notification from SEPA to be completed. Therefore, SEPA Direct Debit payments are marked as **Pending** for up to two days.

## BIC Enabled

Enable this feature to display an input field for the consumer's BIC during checkout process. In this case, _this is a mandatory input field for your consumer_.

## Descriptor

The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.

- If the descriptor is **Disabled,** the Provider Transaction Reference ID is provided for the bank statement.

- If the descriptor is **Enabled,** the default descriptor text consists of the first 9 characters of the shop name and the order number.  
  To modify the descriptor, use the method `_addDescriptor` in the file `Extend/Model/PaymentGateway.php`.
  - Max. total descriptor length: 100 characters.

Enable this feature to send the descriptor with each request/response.

## Send Additional Information

If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address, shopping basket, and descriptor.

_Note: The additional information includes the descriptor even if the descriptor option is set to_ **Disabled.**

## Delete Canceled Order

If this feature is **Enabled,** every time the payment process is canceled before completion of the authorization/purchase, the corresponding order will be automatically deleted from the Oxid order management.

## Delete Failed Order

If this feature is **Enabled,** every time the payment process fails to complete the authorization/purchase successfully, the corresponding order will be automatically deleted from the Oxid order management.

# Supported Post-Processing Operations

To access post-processing operations, go to **Wirecard Transactions** to open the transaction table which lists all successful transactions:
[![Wirecard Payment Gateway Options](img/thumbs/Payment_Gateway_options_700px.png)](img/Payment_Gateway_options.png)

Click a **Transaction ID** to open the transaction detail view. It shows all available post-processing operations, e.g.:
![Wirecard Payment Gateway Transactiondetails](img/SEPA_Direct_Debit_Post_Processing_options.png)

SEPA Direct Debit requires some time to confirm a transaction. _Transactions are only visible in the transaction table if they have been confirmed as successful._

Please note that even when a transaction may have been successfully processed by the consumer's bank, the transaction might still be reversed due to, for example, insufficient funds on the consumer's bank account. Should this be the case, a new transaction using the transaction type **debit-return** will be created. This transaction will contain a detailed description of what happened.

It should further be noted that a consumer can object to any authorized debit without giving a reason for up to 8 weeks. In this case a transaction of type **debit-return** will be created.

Depending on your **Payment Action** settings, there are different options for SEPA Direct Debit post-processing operation workflow:

## Payment Action **Authorization**

**1. Capture:** Triggers transaction type **debit.** The payment will be captured/invoiced and the corresponding order in Oxid order management will be updated to status **Processing.**

**2. Refund:** Triggers transaction type **sepacredit.** The payment/invoice will be refunded and the corresponding order will be updated to status **Refunded.**

## Payment Action **Purchase**

**1. Refund:** Triggers transaction type **sepacredit.** The payment/invoice will be refunded and the corresponding order will be updated to status **Refunded.**

You also have the option of partial **Refund/Capture.** Partial **Refund/Capture** is possible until the payment has been refunded/captured in full.

SEPA Direct Debit supports the post-processing operation **Refund** via SEPA Credit Transfer. For more details on how to enable and configure refunds for SEPA Direct Debit, please see the [SEPA Credit Transfer](SEPA-Credit-Transfer) page.

---

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard extension but only in Oxid order management.
