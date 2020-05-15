You can test each payment method for free. This page provides you with the necessary test credentials.

## Authentication Test Credentials

The Wirecard OXID Module is preconfigured with test data for

* Wirecard Server Address (URL)
    * For testing: `https://api-test.wirecard.com`
    * _For going live, use a production endpoint, e.g. `https://api.wirecard.com`_
* For Credit Card: Wirecard Payment Page v2 Address (WPP v2 URL)
    * For testing: `https://wpp-test.wirecard.com`
    * _For going live, use a production endpoint, e.g. `https://wpp.wirecard.com`_
* Username
* Password
* Merchant Account ID (MAID)
* Secret Key

After the installation process has been completed, these test credentials are automatically available in the corresponding fields on the [payment-method-specific configuration page](Configuration).

## Further Test Credentials

These are the test credentials for the respective payment method environment:

### Testing Credit Card Payments (3D Secure)

| Brand | Card Number      | Expiry Date | CVC | ACS Password |
| ----- | ---------------- | ----------- | --- | ------------ |
| Visa  | 4012000300001003 | 01/2023     | 003 | wirecard     |

> For additional information and test credentials, see
> - [Credit Card Test Credentials](https://doc.wirecard.com/CC_Main.html#CreditCard_TestCredentials)
> - [Non 3D Secure Test Credit Cards](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_Non3D_Process)
> - [3D Secure Test Credit Cards](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_3D)
> - [3D Secure 2 Test Credit Cards](https://doc.wirecard.com/CC_Main.html#CreditCard_3DS2_TestCards)

### Testing Alipay Cross-border Payments

| Account Name | Password | Payment Password |
| ------------ | -------- | ---------------- |
| alipaytest20091<span></span>@gmail.com | 111111 | 111111 |

> For additional information and test credentials, see [Alipay Cross-border Test Credentials](https://doc.wirecard.com/AlipayCrossBorder_Main.html#AlipayCrossBorder_TestCredentials).

### Testing giropay Payments

| BIC | Login data |
| --- | --- |
| GENODETT488 | Just click to continue. No further input required.|

> For additional information and test credentials, see [giropay Test Credentials](https://doc.wirecard.com/giropay_Main.html#giropay_TestCredentials).

### Testing Guaranteed Invoice by Wirecard Payments

Enter a date of birth (Minimum age: 18).

> For additional information and test credentials, see [Guaranteed Invoice by Wirecard Test Credentials](https://doc.wirecard.com/PaymentInvoice_Main.html#API_PaymentInvoice_TestCredentials).

### Testing iDEAL Payments

Choose a bank and confirm the transaction. No further input required.

> For additional information and test credentials, see [iDEAL Test Credentials](https://doc.wirecard.com/iDEAL_Main.html#iDEAL_TestCredentials).

### Testing Payment On Invoice / Payment In Advance Payments

No further input required.

> For additional information and test credentials, see [POI/PIA Test Credentials](https://doc.wirecard.com/POIPIA_Main.html#POIPIA_TestCredentials).

### Testing PayPal Payments

| Account Name   | Username                   | Password      |
| -------------- | -------------------------- | ------------- |
| WD PayPal TEST | paypal.buyer2<span></span>@wirecard.com | Wirecardbuyer |

> For additional information and test credentials, see [PayPal Test Credentials](https://doc.wirecard.com/PayPal_Main.html#PayPal_TestCredentials).

### Testing SEPA Direct Debit Payments
| Name     | IBAN               |
| -------- | ------------------ |
| Jane Doe | DE42512308000000060004 |

> For additional information and test credentials, see [SEPA Direct Debit Test Credentials](https://doc.wirecard.com/SEPADirectDebit_Rest.html#SEPADirectDebit_TestCredentials).

### Testing Sofort. Payments
| Country | Bank Name | User ID | Password | Account Number | TAN |
| --------| --------- | ------- | -------- | -------------- | --- |
| Select any available option | Demo Bank | Any text (min. 4 characters) | Any text (min. 4 characters) | Select any available option | Any text (min. 4 characters) |

> For additional information and test credentials, see [Sofort. Test Credentials](https://doc.wirecard.com/Sofort_Main.html#Sofort_TestCredentials).
