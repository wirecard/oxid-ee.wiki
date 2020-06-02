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
- Street Nr (\*) <!--Street No-->
- ZIP (\*)
- City (\*)
- Ust-Id <!--(USt ID)-->
- Country (\*)
- Telephone
- Telefax
- Mobile Phone
- Telephone (Private)
- Birthdate

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process._
<!--Fields marked with (*) are required by default.-->

You can change the cardinality (i.e. mandatory/optional) of the billing address fields in your admin interface:

<!--Billing address fields can be changed to required/nonrequired in the backend:-->

1. Select **Master Settings/Core Settings.**
2. Click the **Settings** tab.
3. Open the **Other Settings** section.
4. Add the field name codes starting with **oxuser** to or remove them from the **Mandatory fields in User Registration Form** (scrollable) list.
5. Click **Save** to save the changes.

![Image description](shop_system_screenshots/4.billing_address.png)


### Shipping Address

**Available fields:**</br>
- Salutation
- First Name (/\*)
- Last Name (\*)
- Company
- Additional Information
- Street (\*)
- Street Nr (\*)
- Zip (\*)
- City (\*)
- Ust-Id
- Country (\*)
- Telephone
- Telefax

> _Fields marked with (\*) are mandatory for a 3D Secure 2 payment process._
<!--Fields marked with (*) are required by default.-->

Shipping address fields can be changed to required/nonrequired in the backend:   

1. Login to shop backend
2. Click the "Master Settings" tab 
3. Click the "Core Settings" sub tab
4. Click the "Settings" menu
5. Collapse the "Other Settings" element
6. Add/Remove field codes starting with 'oxaddress' to 'Mandatory fields in User Registration Form'
7. Click on "Save" button to save changes

![Image description](shop_system_screenshots/5.shipping_address.png)


#### Email Address

Email is a mandatory field by default and cannot be changed to optional


### General Terms and Conditions

There are two AGB fields that can be required in the checkout:

1.General Terms and Conditions  
2.General Terms and Conditions for digital products

Enable/Disable the fields in the backend:

1. Login to shop backend
2. Click the "Master Settings" tab 
3. Click the "Core Settings" sub tab
4. Click the "Settings" menu
5. Collapse the "Order" element
6. Enable/Disable by clicking one of the following checkboxes or both:
    * 'Users have to confirm terms and conditions for downloadable and intangible products during the check-out'
    * 'Users have to Confirm General Terms and Conditions during Check-Out'
7. Click on "Save" button to save changes

![Image description](shop_system_screenshots/6.general_terms_and_conditions.png)  


### Guest Checkout

Guest checkout can be enabled/disabled in the backend:  
1. Login to shop backend
2. Click the "Master Settings" tab 
3. Click the "Core Settings" sub tab
4. Click the "System" menu
5. Collapse the "Order" element
6. Enable/Disable by clicking checkbox 'Disable Ordering without Registration.'
7. Click on "Save" button to save changes

![Image description](shop_system_screenshots/3.guest_checkout.png)
