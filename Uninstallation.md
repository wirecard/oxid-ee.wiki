Uninstallation removes all module software components. However, uninstalling does not affect transaction data and database entries.

This module follows the standard OXID rules. Create a full backup of your shop ecosystem as a fallback before you uninstall the module.

## Uninstalling the Module

1. Navigate to **Extensions/Modules** and click **Deactivate:**

   [![Deactivate Module](img/thumbs/Uninstallation_1_700px.png)](img/Uninstallation_1.png)

2. After deactivation, navigate to the root directory of the OXID shop, e.g. `cd /var/www/html/`

3. Remove the module via Composer:  
   `composer remove wirecard/oxid-ee`

4. At this point, the module will be completely disabled but may still be listed under **Extensions/Modules**. To remove the module entirely, you need to delete the module directory.

_Post-processing operations are no longer possible after deletion_.

However, since the uninstallation does not affect the transaction database, you may perform post-processing operations after reinstalling and reconfiguring the module. For each performed transaction, all post-processing operations are available, regardless of whether or not a payment method is enabled.
