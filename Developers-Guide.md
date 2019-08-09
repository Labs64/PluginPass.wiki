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