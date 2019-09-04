To be able to use PluginPass [functions](#validate-plugin--theme-features) you need to define plugin as a [dependency](#define-pluginpass-as-a-dependency) to your plugin and/or theme.

## Define PluginPass as a dependency

Following options can be suggested to achieve this.

### Method 1 - Using `register_activation_hook`

Add the following code snippet to the activation hook of your plugin:

```
<?php
register_activation_hook( __FILE__, 'my_plugin_activate' );

function my_plugin_activate() {

$pluginpass_slug   = 'pluginpass-pro-plugintheme-licensing';
	    $pluginpass_folder = "$pluginpass_slug/pluginpass.php";

	    // Require PluginPass plugin
	    if ( is_admin() && current_user_can( 'activate_plugins' ) && ! is_plugin_active( $pluginpass_folder ) ) {
		    // plugin installed but not activated
		    if ( array_key_exists( $pluginpass_folder, get_plugins() ) ) {
			    $pluginpass_activate_url = wp_nonce_url(
				    self_admin_url( 'plugins.php?action=activate&plugin=' . $pluginpass_folder ),
				    'activate-plugin_' . $pluginpass_folder
			    );

			    wp_die( sprintf(
					    'This plugin/theme requires PluginPass plugin to be installed and active.<br> <a href="%s">%s</a>',
					    $pluginpass_activate_url,
					    'Activate PluginPass now &raquo;'
				    )
			    );
		    }

		    $pluginpass_install_url = wp_nonce_url(
			    self_admin_url( 'update.php?action=install-plugin&plugin=' . $pluginpass_slug ),
			    'install-plugin_' . $pluginpass_slug
		    );

		    wp_die( sprintf(
				    'This plugin/theme requires PluginPass plugin to be installed and active.<br> <a href="%s">%s</a>',
				    $pluginpass_install_url,
				    'Install PluginPass now &raquo;'
			    )
		    );
	    }

}
```

### Method 2 - Using `admin_init and admin_notices`

Add admin area action with the following code snippet:

```
<?php
add_action( 'admin_init', 'my_plugin_check_pluginpass' );

function my_plugin_check_pluginpass() {
    if ( is_admin() && current_user_can( 'activate_plugins' ) &&  !is_plugin_active( 'pluginpass-pro-plugintheme-licensing/pluginpass.php' ) ) {
        add_action( 'admin_notices', 'my_plugin_notice' );

        deactivate_plugins( plugin_basename( __FILE__ ) ); 

        if ( isset( $_GET['activate'] ) ) {
            unset( $_GET['activate'] );
        }
    }
}

function my_plugin_notice() {
    ?><div class="error"><p>This plugin/theme requires PluginPass plugin to be installed and active</p></div>
<?php
}
```

## Validate plugin & theme features

The `\PluginPass\Inc\Common\PluginPass_Guard` class contains methods for performing plugin/teme validation as well as other useful functions to work with the NetLicensing [RESTful API](https://www.labs64.de/confluence/x/pwCo).

#### Constructor arguments
- _string_ **$api_key**          : NetLicensing API Key (API Key with role _Licensee_ is recommended)
- _string_ **$product_number**   : NetLicensing product number
- _string_ **$plugin_folder**    : Relative path to your plugin folder

#### Examples
```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );
```

### Method `set_consent`
First of all, you need to obtain the consent of users to use their personal data and send them to NetLicensing, otherwise the validate method will always return false. It will be necessary to obtain consent only once, it will be stored in the database and automatically obtained when the function validate is called.

#### Arguments
*  _boolean_ **$has_consent** : Indicate whether you have the user's consent to use his personal data and send it to NetLicensing.

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';
$module = 'My Product Module Number'

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

print_r($quard->validate($model)); // a validate request will not be sent and function will return false;

$quard->set_concent(true); // if true concent will be saved to db

print_r($quard->validate($model)); // a validate request will be sent and function will return state of validation;

```

### Method `has_consent`
Indicate whether you have the user's consent to use his personal data and send it to NetLicensing.

#### Returns
*  _boolean_

```
<?php

	function my_some_function() {

		$api_key        = 'My NetLicensing API Key';
		$product_number = 'My Product Number';
		$plugin_folder  = 'my-plugin/my-plugin.php';
		$module         = 'My Product Module Number';

		$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

		if ( ! $quard->has_consent() ) {
			if ( isset( $_GET['has_consent'] ) ) {

				if ( $_GET['has_consent'] === true ) {
					$quard->set_consent( true );
				} else {
					wp_die( 'I can not help you without your consent' )ж
				}

			} else {
				my_function_to_get_consent_from_user();
				exit();
			}
		}

		if ( $quard->validate( $module ) ) {
			// some code
		}
	}

	function my_show_popup_or_page_to_get_consent_from_user() {
		// show popup or page to get consent
		global $wp;

		$accept_url = esc_url( add_query_arg( array_merge( $wp->query_vars, [ 'has_consent' => true ] ), admin_url( $wp->request ) ) );

		$cancel_url = esc_url( add_query_arg( array_merge( $wp->query_vars, [ 'has_consent' => false ] ), admin_url( $wp->request ) ) );

		return "<a href='$accept_url'>Accept</a> <a href='$cancel_url'>Cancel</a>";
	}
```

### Method `validate`
Validate plugin feature(-s) for the current WordPress instance.

#### Arguments
*  _string_ **$feature** : The plugin feature to be checked, equal NetLicensing "product module number", or if you use feature license model equal "product module number.license template number".

#### Returns
* _boolean_ : The status, whether this feature is available.

#### Examples

Validation for license models:

* [Try & Buy (Time Limited Evaluation)](http://l64.cc/nlTNB)
* [Subscription (Time Volume)](http://l64.cc/nlSUB)
* [Pay-per-Use](http://l64.cc/nlPPU)
* [Quota](http://l64.cc/nlQTA)

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'my_product_module_number'; // "my_product_module_number" is number of product module

if ( $quard->validate( $feature ) ) {
	// user has had a valid license for product module with number "my_product_module_number"
	// ...
} 

```

License Models Validation:

* [Multi-Feature](http://l64.cc/nlMFT)

In this case $feature argument will contain the product module number and the license template number joined by a dot, example "my_product_module_number.my_license_template_number".

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

// let's imagine that we have product module number: "articles"
// and several license template numbers: "create", "edit", "delete"


if ( $quard->validate( 'articles.create' ) ) {
	// user has had a valid license for product module with number "articles" and license template with the number "create"
	// ...
}

if ( $quard->validate( 'articles.edit' ) ) {
	// user has had a valid license for product module with number "articles" and license template with the number "edit"
	// ...
}

if ( $quard->validate( 'articles.delete' ) ) {
	// user has had a valid license for product module with number "articles" and license template with the number "delete"
	// ...
}
```

### Method `validation_result`

Return array of the validation result

#### Arguments
*  _string_ **$feature** : The plugin feature to return result (optional), if doesn't set returns the entire validation result.

#### Returns
* _array_ || _null_ : Return array of validation result or null if validation doen't exists.

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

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

### Method `open_shop`

Redirect the user to the Shop URL for license acquisition.

#### Arguments
*  _string_ **$successUrl** : (optional) Take customers to this URL when they finish checkout.
*  _string_ **$successUrlTitle** : (optional) Shop link title for successful checkout process.
*  _string_ **$cancelUrl** : (optional) Take customers to this URL when they cancel their checkout.
*  _string_ **$cancelUrlTitle** : (optional) Shop link title for cancel checkout process.

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'my_product_module_number'; // "my_product_module_number" is number of product module

if ( !$quard->validate( $feature ) ) {
	// user hasn't had a valid license for product module with number "my_product_module_number"

	// open shop
	$quard->open_shop('http://my-domain.com/success', 'Back to site', 'http://my-domain.com/cancel', 'Cancel and Back to site');
}
```

### Method `get_shop_url`

Generate shop URL for license acquisition.

#### Arguments
*  _string_ **$successUrl** : (optional) Take customers to this URL when they finish checkout.
*  _string_ **$successUrlTitle** : (optional) Shop link title for successful checkout process.
*  _string_ **$cancelUrl** : (optional) Take customers to this URL when they cancel their checkout.
*  _string_ **$cancelUrlTitle** : (optional) Shop link title for cancel checkout process.

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'my_product_module_number'; // "my_product_module_number" is number of product module

if ( !$quard->validate( $feature ) ) {
	// user hasn't had a valid license for product module with number "my_product_module_number"

	// get shop url
	echo $quard->get_shop_url(); // https://go.netlicensing.io/shop/v2/?shoptoken=686f5554-5978-4a68-a7f0-0b4996e8826c 
}
```
