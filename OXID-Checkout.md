## Configuring the OXID Checkout Page

By default, the OXID checkout page displays the following information:

1. Billing address
2. Shipping address
3. Selected [payment method](https://github.com/wirecard/oxid-ee/wiki#supported-payment-methods)
4. Terms and Conditions section
5. Cart overview

[![Checkout Page](img/thumbs/OXID_Checkout_ed_scal.png)](img/OXID_Checkout.png)


### Billing Address

**Available fields:**</br>
- Email Address (\*)
- Salutation
- First Name (\*)
- Last Name (\*)
- Company
- Additional Information
- Street (\*)
- Street Nr (\*)
- ZIP (\*)
- City (\*)
- USt-ID
- Country (\*)
- Telephone
- Telefax
- Mobile Phone
- Telephone (Private)
- Birthdate

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process._

You can change the cardinality (i.e. mandatory/optional) of the billing address fields in the admin panel of your shop:

1. Select **Master Settings/Core Settings.**
2. Click the **Settings** tab.
3. Open the **Other Settings** section.
4. **Mandatory fields in User Registration Form** list: Press and hold the Ctrl key while clicking on the field name codes starting with **oxuser** to mark the respective billing address fields as mandatory, or to deselect them.
  > _All fields mandatory for a 3D Secure 2 payment process (see above) are preselected by default._ </br>
  > _Email Address is not included in this list since you cannot change the cardinality of this field._  

  [![Billing Address Fields](img/thumbs/Billing_Address_Fields_ed_scal.png)](img/Billing_Address_Fields_ed.png)
  
5. Click **Save** to save the changes.  


### Shipping Address

**Available fields:**</br>
- Salutation
- First Name (\*)
- Last Name (\*)
- Company
- Additional Information
- Street (\*)
- Street Nr (\*)
- ZIP (\*)
- City (\*)
- USt-ID
- Country (\*)
- Telephone
- Telefax

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process._

You can change the cardinality (i.e. mandatory/optional) of the shipping address fields in the admin panel of your shop:

1. Select **Master Settings/Core Settings.**
2. Click the **Settings** tab.
3. Open the **Other Settings** section.
4. **Mandatory fields in User Registration Form** list: Press and hold the Ctrl key while clicking on the field name codes starting with **oxaddress** to mark the respective shipping address fields as mandatory, or to deselect them.
  > _All fields mandatory for a 3D Secure 2 payment process (see above) are preselected by default._ 

  [![Shipping Address Fields](img/thumbs/Shipping_Address_Fields_ed_scal.png)](img/Shipping_Address_Fields_ed.png)
  
5. Click **Save** to save the changes.


### General Terms and Conditions

There are two fields that can be displayed during checkout:

- General Terms and Conditions  
- General Terms and Conditions for digital products

You can enable/disable these fields in the admin panel of your shop:

1. Select **Master Settings/Core Settings.**
2. Click the **Settings** tab.
3. Open the **Order** section.
4. Check/Uncheck one or both of the following checkboxes:
  - Users have to Confirm General Terms and Conditions during Check-Out
  - Users have to confirm terms and conditions for downloadable and intangible products during the check-out

  [![Terms and Conditions](img/thumbs/Terms_and_Conditions_ed_scal.png)](img/Terms_and_Conditions_ed.png)
  
5. Click **Save** to save the changes.


### Guest Checkout

To allow consumers to place orders without an account, enable the guest checkout feature in the admin panel of your shop:

1. Select **Master Settings/Core Settings.**
2. Click the **System** tab.
3. Open the **Order** section.
4. Uncheck the checkbox **Disable Ordering without Registration.**

  [![Guest Checkout](img/thumbs/Guest_Checkout_ed_scal.png)](img/Guest_Checkout_ed.png)

5. Click **Save** to save the changes.
