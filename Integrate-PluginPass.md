To be able to use PluginPass [functions](#validate-plugin--theme-features) you need to define plugin as a [dependency](#define-pluginpass-as-a-dependency) to your plugin or theme.

## Define PluginPass as a dependency

Following option(-s) can be suggested to achieve this.

### Using `register_activation_hook`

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
      'This plugin/theme requires PluginPass plugin to be installed and active.<br><br> <a class="button button-primary" href="%s">%s</a>',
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
          'This plugin/theme requires PluginPass plugin to be installed and active.<br><br> <a class="button button-primary" href="%s">%s</a>',
          $pluginpass_install_url,
          'Install PluginPass now &raquo;'
    )
  );
    }
}
```

## Validate plugin & theme features

The `\PluginPass\Inc\Common\PluginPass_Guard` class contains methods for performing plugin/theme validation, as well as other useful functions to work with the NetLicensing [RESTful API](https://www.labs64.de/confluence/x/pwCo).

* [constructor](#constructor)
* [set_consent](#method-set_consent)
* [has_consent](#method-has_consent)
* [validate](#method-validate)
* [validation_result](#method-validation_result)
* [open_shop](#method-open_shop)
* [get_shop_url](#method-get_shop_url)

### Constructor

#### Arguments
- _string_ **$api_key**          : NetLicensing API Key ([API Key](https://ui.netlicensing.io/#/settings) with role _Licensee_ is recommended)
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
To be able to validate plugin or theme installed in customer's WordPress instance, user consent should be given to process personal data.
All validate() requests without user consent will always return `false`.
Method `set_consent()` need to be called only once. After a successful call, user consent will be stored in the database and used for all NetLicensing call.

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';
$module         = 'My Product Module Number'

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

print_r($quard->validate($model)); // validate() request will not be sent and return false

$quard->set_concent();

print_r($quard->validate($model)); // validate() request will be sent and return plugin/theme validation status

```

### Method `has_consent`

Method `has_consent()` returns `true` if user consent is available and his personal data can be processed.

#### Returns
*  _boolean_ : `true` if user consent is available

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
          $quard->set_consent();
        } else {
          wp_die( 'User consent must be available to process personal data!' )ж
        }

      } else {
        my_function_get_user_consent();
        exit();
      }
    }

    if ( $quard->validate( $module ) ) {
      // some code
    }
  }

  function my_function_get_user_consent() {
    // show popup or page to obtain user consent
    global $wp;

    $accept_url = esc_url( add_query_arg( array_merge( $wp->query_vars, [ 'has_consent' => true ] ), admin_url( $wp->request ) ) );

    $cancel_url = esc_url( add_query_arg( array_merge( $wp->query_vars, [ 'has_consent' => false ] ), admin_url( $wp->request ) ) );

    return "<a href='$accept_url'>Accept</a> <a href='$cancel_url'>Cancel</a>";
  }
```

### Method `validate`

Validate plugin or theme module(-s) for the current WordPress instance.

#### Arguments
*  _string_ **$module** : The plugin or theme module to be validated.

#### Returns
* _boolean_ : Validation status - `true` if requested is available and can be used, otherwise `false`.

#### Examples

**Validation for license models:**

* [Try & Buy](http://l64.cc/nlTNB)
* [Subscription](http://l64.cc/nlSUB)
* [Pay-per-Use](http://l64.cc/nlPPU)
* [Quota](http://l64.cc/nlQTA)

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'my_product_module_number'; // "my_product_module_number" is the number of product module

if ( $quard->validate( $feature ) ) {
  // user has a valid license for product module with the number "my_product_module_number"
  // ...
} 

```

**Validation for license models:**

* [Multi-Feature](http://l64.cc/nlMFT)

In this case $module argument will contain the product module number and the license template number joined by a dot, example "my_product_module_number.my_license_template_number".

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
  // user has a valid license for product module with number "articles" and license template with the number "create"
  // ...
}

if ( $quard->validate( 'articles.edit' ) ) {
  // user has a valid license for product module with number "articles" and license template with the number "edit"
  // ...
}

if ( $quard->validate( 'articles.delete' ) ) {
  // user has a valid license for product module with number "articles" and license template with the number "delete"
  // ...
}
```

**Note:** Following NetLicensing license models aren't tested yet with PluginPass: *Pricing Table*, *Rental*, *Floating*, *Node-Locked*.
Please do not hesitate to [provide your use case](https://github.com/Labs64/PluginPass/issues), which might include the above models. We'll be happy to elaborate on this.

### Method `validation_result`

Return validation result as an array.

#### Arguments
*  _string_ **$module** : (optional) The plugin's module validation result. If not provided returns the complete validation result.

#### Returns
* _array_ || _null_ : Return validation result array or null if the validation doesn't exist.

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
 *           [productModuleName] => Product Module Name
 *           [productModuleNumber] => PRODUCT_MODULE_NUMBER
 *      )
 *
 * )
 */

print_r($quard->validation_result('PRODUCT_MODULE_NUMBER'));

/*
 *  Array
 * (
 *   [valid] => true
 *   [licensingModel] => Subscription
 *   [expires] => 2019-08-19T19:44:00.224Z
 *   [productModuleName] => Product Module Name
 *   [productModuleNumber] => PRODUCT_MODULE_NUMBER
 * )
 */
```

### Method `open_shop`

Redirect the user to the NetLicensing Shop for license acquisition.

#### Arguments
*  _string_ **$successUrl** : (optional) Forward customer to this URL after successful checkout.
*  _string_ **$successUrlTitle** : (optional) Link title for successful checkout.
*  _string_ **$cancelUrl** : (optional) Forward customer to this URL after cancelled checkout.
*  _string_ **$cancelUrlTitle** : (optional) Link title for cancelled checkout.

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'my_product_module_number'; // "my_product_module_number" is the number of product module

if ( !$quard->validate( $feature ) ) {
  // user doesn't have a valid license for product module with the number "my_product_module_number"

  // open shop
  $quard->open_shop('https://my-domain.com/success', 'Back to site', 'https://my-domain.com/cancel', 'Cancel and Back to site');
}
```

### Method `get_shop_url`

Generate shop NetLicensing URL for license acquisition.

#### Arguments
*  _string_ **$successUrl** : (optional) Forward customer to this URL after successful checkout.
*  _string_ **$successUrlTitle** : (optional) Link title for successful checkout.
*  _string_ **$cancelUrl** : (optional) Forward customer to this URL after cancelled checkout.
*  _string_ **$cancelUrlTitle** : (optional) Link title for cancelled checkout.

#### Returns
*  _string_ **$url** : NetLicensing Shop URL.

#### Examples

```
<?php

$api_key        = 'My NetLicensing API Key';
$product_number = 'My Product Number';
$plugin_folder  = 'my-plugin/my-plugin.php';

$quard = new \PluginPass\Inc\Common\PluginPass_Guard( $api_key, $product_number, $plugin_folder );

$feature = 'my_product_module_number'; // "my_product_module_number" is the number of product module

if ( !$quard->validate( $feature ) ) {
  // user doesn't have a valid license for product module with the number "my_product_module_number"

  // get shop url
  echo $quard->get_shop_url(); // https://go.netlicensing.io/shop/v2/?shoptoken=686f5554-5978-4a68-a7f0-0b4996e8826c 
}
```
