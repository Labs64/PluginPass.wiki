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