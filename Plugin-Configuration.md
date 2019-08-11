Add the following code in your plugin
```
    /**
     */
    public function general_options_callback()
    {
        if (!is_plugin_active('pluginpass/pluginpass.php') and current_user_can('activate_plugins')) {
            // Stop activation redirect and show error
            wp_die('Sorry, but this plugin requires the PluginPass Plugin to be installed and active. <br>');
        }
        $api_key = '06553fbc-836b-4b8e-92b6-142c2e8426cc';
        $product_number = 'P6N6UW7U4';
        $plugin_name = 'PluginPass Demo';
        $quard = new \PluginPass\Inc\Common\PluginPass_Guard($api_key, $product_number, $plugin_name);
        $product_module_number = 'MN5VYRR54';

        if ($quard->validate($product_module_number)) {
            echo "<div class=\"notice notice-success\"><p>Valid license for $product_module_number found</p></div>";
        } else {
            $go_to_shop = $quard->get_shop_url('Acquire licenses');
            echo "<div class=\"notice notice-error\"><p>No valid license for $product_module_number found</p><p>$go_to_shop</p></div>";
        }
    }
```