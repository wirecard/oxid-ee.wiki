Sofort (also known as Pay Now., Online Bank Transfer., formerly known as SOFORT, SOFORTÜBERWEISUNG) is an online direct payment method provided by Klarna. Sofort uses online banking systems established by banks and acts as an intermediary between an online shop and a consumer’s online banking account.  

# Sofort. Configuration
1. Select **Shop Settings/Payment Methods**.
2. Scroll down to **Wirecard Sofort.**

   ![List of payments](img/Sofort_option.png)

3. Click **Wirecard Sofort** to open the Sofort configuration page:
    [![Sofort. Configuration](img/thumbs/Sofort_Configuration_700px.png)](img/Sofort_Configuration.png)

## Payment Action
Sofort transactions allow only payment action **Purchase,** which triggers the transaction type **debit** for payment method Sofort.  

Successful transactions (i.e. payments for orders) are captured/invoiced automatically and do not have to be confirmed manually.

## Descriptor
The descriptor is the text representing an order on the consumer's bank statement issued by their bank. It provides information for the consumer, as it associates a specific debit on the consumer's account with the respective purchase in your shop.  

* For Sofort, each request/response *must* contain the descriptor. The extension ensures that the descriptor is sent with each request/response.
* By default, the descriptor text consists of the first 9 characters of the shop name and the order number.  
* To modify the descriptor, use the method ``createDescriptor`` in the file ``catalog/model/extension/payment/wirecard_pg/helper/additional_information_helper.php``.   
    * Allowed characters: ``umlaut``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``  
    * Max. length: 27 characters

## Send Additional Information
If this feature is **Enabled,** additional data will be sent for the purpose of fraud protection. This additional data includes billing/shipping address and shopping basket.

## Delete Canceled Order
If this feature is **Enabled,** every time the payment process is canceled before completion of the authorization/purchase, the corresponding order will be automatically deleted from the Oxid order management.

## Delete Failed Order
If this feature is **Enabled,** every time the payment process fails to complete the authorization/purchase successfully, the corresponding order will be automatically deleted from the Oxid order management.
