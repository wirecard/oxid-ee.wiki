SEPA Credit Transfer is not a payment method in the traditional sense. It is used to execute the payment action **Refund** for other supported payment methods: [iDEAL](iDEAL), [SEPA Direct Debit](SEPA-Direct-Debit) and [Sofort.](Sofort.)

SEPA Credit Transfer needs to be set up correctly in order for you to be able to execute refunds for [iDEAL](iDEAL), [SEPA Direct Debit](SEPA-Direct-Debit) and [Sofort.](Sofort.)

# SEPA Credit Transfer Configuration

1. Select **Shop Settings/Payment Methods.**
2. Scroll down to **Wirecard SEPA Credit Transfer.**</br>
   ![List of payments](img/SEPA_Credit_Transfer_option.png)

3. Click **Wirecard SEPA Credit Transfer** to open the SEPA Credit Transfer configuration page:</br>
   [![SEPA Credit Transfer Configuration](img/thumbs/SEPA_Credit_Transfer_Configuration_700px.png)](img/SEPA_Credit_Transfer_Configuration.png)

SEPA Credit Transfer is used to carry out a refund for the payment methods [iDEAL](iDEAL), [SEPA Direct Debit](SEPA-Direct-Debit) and [Sofort](Sofort.), i.e. to return funds to the consumer if delivered goods are faulty or do not meet consumers' expectations.

The following fields are _mandatory:_

- **Merchant Account ID (MAID)**
- **Secret Key**
- **Wirecard Server Address (URL)**
- **Username**
- **Password**

_Note: The optional feature **cross-MAID** (cross-payment-method referencing) has to be ordered and activated by [Wirecard Support](Contact-Information)._

# Supported Post-Processing Operations

**Refund** triggers transaction type **sepacredit.** The payment/invoice will be refunded, and the corresponding order in OXID order management will be updated to status **Refunded.**

You also have the option of partial **Refund.** Partial **Refund** is possible until the payment has been refunded in full.

---

Please be aware that stock management is not included in the post-processing operations triggered in the Wirecard module but only in OXID order management.
