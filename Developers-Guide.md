## Local Development

1. Clone repository
```
$ git clone https://github.com/Labs64/PluginPass.git
```

2. Start environment
```
$ docker-compose up -d
```

3. Build project
```
$ docker exec --workdir=/var/www/html/wp-content/plugins/pluginpass pluginpass-wordpress ./dockerfiles/bin/prj-build.sh
```

Now you can browse the site at [http://localhost:8000](http://localhost:8000) (user/pass: pluginpass/pluginpass)

---

4. Stop environment
```
$ docker-compose down
```

## Test Plugin

The easiest way to test PluginPass is to create a new _PluginPass Demo_ plugin using https://wppb.me

* Plugin Name: `PluginPass Demo`
* Plugin Slug: `pluginpass-demo`

and extract downloaded ZIP file into `data/pluginpass-demo` folder (Docker enabled)

Copy [examples/class-pluginpass-demo-settings.php](https://github.com/Labs64/PluginPass/blob/master/examples/class-pluginpass-demo-settings.php) into `data/pluginpass-demo/admin` and adjust `$api_key`, `$product_number` and `$product_module_number` according to the product configuration made in [[NetLicensing Setup]].