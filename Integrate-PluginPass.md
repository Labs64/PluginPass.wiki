# Define PluginPass as dependency
First of all, you need to add PluginPass as a dependency for your plugin.
### Method 1 - Using register_activation_hook:
Create the "Your Plugin" in plugins/your-plugin/your-plugin.php:

```
<?php
/*
Plugin Name: Your Plugin
Description: PluginPass Plugin should be installed and active to use this plugin.
Version: 1.0.0
*/

register_activation_hook( __FILE__, 'your_plugin_activate' );

function your_plugin_activate(){

    // Require PluginPass plugin
    if ( ! is_plugin_active( 'pluginpass/pluginpass.php' ) and current_user_can( 'activate_plugins' ) ) {
        // Stop activation redirect and show error
        wp_die('Sorry, but this plugin requires the PluginPass Plugin to be installed and active. <br><a href="' . admin_url( 'plugins.php' ) . '">&laquo; Return to Plugins</a>');
    }
}

```

### Method 2 - Using admin_init and admin_notices
Create the "Your Plugin" in plugins/your-plugin/your-plugin.php:
```
<?php
/*
Plugin Name: Your Plugin
Description: PluginPass Plugin should be installed and active to use this plugin.
Version: 1.0.0
*/

add_action( 'admin_init', 'your_plugin_has_pluginpass_plugin' );

function your_plugin_has_pluginpass_plugin() {
    if ( is_admin() && current_user_can( 'activate_plugins' ) &&  !is_plugin_active( 'pluginpass/pluginpass.php' ) ) {
        add_action( 'admin_notices', 'your_plugin_notice' );

        deactivate_plugins( plugin_basename( __FILE__ ) ); 

        if ( isset( $_GET['activate'] ) ) {
            unset( $_GET['activate'] );
        }
    }
}

function your_plugin_notice(){
    ?><div class="error"><p>Sorry, but Your Plugin requires the Pluginpass plugin to be installed and active.</p></div><?php
}
```

# Class PluginPass_Guard
The \PluginPass\Inc\Common\PluginPass_Guard class contains methods for conducting validation and obtaining validation results.

### Constructor arguments
- _string_ **$api_key**        : NetLicensing APIKey (recommended use APi KEY with role Licensee)
- _string_ **$product_number** : NetLicensing product number.
- _string_ **$plugin_folder**    : Relative path to single plugin folder.
- _boolean_ **$has_consent**    : (optional) False by default. Indicate whether you have the user's consent to the use his personal data and send it to netlicensing. Need only once when you have got user consent. 

### Example
```
<?php

$api_key        = 'Your NetLicensing APIKey';
$product_number = 'Your Product Number';
$plugin_folder  = 'your-plugin/your-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard($api_key, $product_number, $plugin_folder );
```

### Method validate
Validate plugin feature for the current wordpress instance.

#### Arguments
*  _string_ **$feature** : The plugin feature to be checked, equal NetLicensing "product module number", or if you use feature  license model equal "product module number.license template number".

#### Returns
* _boolean_ : The status, whether this feature is available.

#### Examples
Validation for license models:
* [Try & Buy (Time Limited Evaluation)](https://www.labs64.de/confluence/pages/viewpage.action?pageId=11010231)
* [Subscription (Time Volume)](https://www.labs64.de/confluence/pages/viewpage.action?pageId=11010234)
* [Pay-per-Use](https://www.labs64.de/confluence/display/NLICPUB/Pay-per-Use)
* [Quota](https://www.labs64.de/confluence/display/NLICPUB/Quota)
```
<?php

$api_key        = 'Your NetLicensing APIKey';
$product_number = 'Your Product Number';
$plugin_folder  = 'your-plugin/your-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'your_product_module_number'; // "your_product_module_number" is number of product module

if ( $quard->validate( $feature ) ) {
	// user has had valid license for product module with number "your_product_module_number"
	
	// ...
	// your code
} 

```
Validation for license models:
* [Multi-Feature](https://www.labs64.de/confluence/display/NLICPUB/Multi-Feature)

In this case $feature argument will contain the product module number and the license template number joined by a dot, example "your_product_module_number.your_license_template_number".
```
<?php

$api_key        = 'Your NetLicensing APIKey';
$product_number = 'Your Product Number';
$plugin_folder  = 'your-plugin/your-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

// let's imagine that we have product module number: "articles"
// and several license template numbers: "create", "edit", "delete"


if ( $quard->validate( 'articles.create' ) ) {
	// user has had valid license for product module with number "articles" and license template with number "create"

	// ...
	// your code
}


if ( $quard->validate( 'articles.edit' ) ) {
	// user has had valid license for product module with number "articles" and license template with number "edit"

	// ...
	// your code
}

if ( $quard->validate( 'articles.delete' ) ) {
	// user has had valid license for product module with number "articles" and license template with number "delete"

	// ...
	// your code
}
```
### Method validation_result
Return array of validation result

#### Arguments
*  _string_ **$feature** : The plugin feature to return result (optional), if doesn't set returns the entire validation result.

#### Returns
* _array_ || _null_ : Return array of validation result or null if validation doen't exists.

```
<?php

$api_key        = 'Your NetLicensing APIKey';
$product_number = 'Your Product Number';
$plugin_folder  = 'your-plugin/your-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

print_r($quard->validation_result());

/*
 *  Array
 * (
 *   [Some Product Module Number] => Array
 *       (
 *           [valid] => true
 *           [licensingModel] => Subscription
 *           [expires] => 2019-08-19T19:44:00.224Z
 *           [productModuleName] => Some Product Module Name
 *           [productModuleNumber] => Some Product Module Number
 *      )
 *
 * )
 */

print_r($quard->validation_result('Some Product Module Number'));

/*
 *  Array
 * (
 *   [valid] => true
 *   [licensingModel] => Subscription
 *   [expires] => 2019-08-19T19:44:00.224Z
 *   [productModuleName] => Some Product Module Name
 *   [productModuleNumber] => Some Product Module Number
 * )
 */


```
### Method open_shop
Redirect user to the Shop URL for license acquisition.

#### Arguments
*  _string_ **$successUrl** : (optional) Take customers to this URL when they finish checkout.
*  _string_ **$successUrlTitle** : (optional) Shop link title for successful checkout process.
*  _string_ **$cancelUrl** : (optional) Take customers to this URL when they cancel their checkout.
*  _string_ **$cancelUrlTitle** : (optional) Shop link title for cancel checkout process.

```
<?php

$api_key        = 'Your NetLicensing APIKey';
$product_number = 'Your Product Number';
$plugin_folder  = 'your-plugin/your-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'your_product_module_number'; // "your_product_module_number" is number of product module

if ( !$quard->validate( $feature ) ) {
	// user hasn't had valid license for product module with number "your_product_module_number"

	// open shop
	$quard->open_shop('http://your-domain.com/success', 'Back to site', 'http://your-domain.com/cancel', 'Cancel and Back to site');
}
```

### Method get_shop_url
Generate shop URL for license acquisition.

#### Arguments
*  _string_ **$successUrl** : (optional) Take customers to this URL when they finish checkout.
*  _string_ **$successUrlTitle** : (optional) Shop link title for successful checkout process.
*  _string_ **$cancelUrl** : (optional) Take customers to this URL when they cancel their checkout.
*  _string_ **$cancelUrlTitle** : (optional) Shop link title for cancel checkout process.

```
<?php

$api_key        = 'Your NetLicensing APIKey';
$product_number = 'Your Product Number';
$plugin_folder  = 'your-plugin/your-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'your_product_module_number'; // "your_product_module_number" is number of product module

if ( !$quard->validate( $feature ) ) {
	// user hasn't had valid license for product module with number "your_product_module_number"

	// get shop url
	echo $quard->get_shop_url(); // https://go.netlicensing.io/shop/v2/?shoptoken=686f5554-5978-4a68-a7f0-0b4996e8826c 
}
```

## Code sample
```
    public function general_options_callback()
    {
        if (!is_plugin_active('pluginpass/pluginpass.php') and current_user_can('activate_plugins')) {
            // Stop activation redirect and show error
            wp_die('Sorry, but this plugin requires the PluginPass Plugin to be installed and active. <br>');
        }
        $api_key = '588a16b3-d8b8-4a37-8965-b217eb93dc70';
        $product_number = 'P6N6UW7U4';
        $product_module_number = 'MN5VYRR54';
        $plugin_folder = 'pluginpass-demo/pluginpass-demo.php';
        $quard = new \PluginPass\Inc\Common\PluginPass_Guard($api_key, $product_number, $plugin_folder, true /*has_consent*/);
        if ($quard->validate($product_module_number)) {
            echo "<div class=\"notice notice-success\"><p>Valid license(-s) for $product_module_number found.</p></div>";
        } else {
            $go_to_shop = $quard->get_shop_url();
            echo "<div class=\"notice notice-error\"><p>No valid license(-s) for $product_module_number found!</p><p>Acquire licenses here: $go_to_shop</p></div>";
        }
        echo '<p>RAW Validation Result:</p><pre>';
        print_r($quard->validation_result());
        echo  '</pre>';
    }
```