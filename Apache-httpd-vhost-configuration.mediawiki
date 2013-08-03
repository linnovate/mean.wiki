example of apache httpd vhost configuration.
proxying requests to node.js, skipping static content proxying

<pre>
<VirtualHost *:80>
        ServerName m.yourdomain.org
        <Proxy http://localhost:3000*>
          AddDefaultCharset off
          Order allow,deny
          Allow from all
        </Proxy> 
        ProxyPassMatch ^/(lib|js|img|css|views|robots\.txt$|humans\.txt$) !
        ProxyPass / http://localhost:3000
        <Directory />
                Options None
                AllowOverride None
        </Directory>
        DocumentRoot /var/www/mean/public
        <Directory /var/www/mean/public>
                Options None
                AllowOverride None
                Order allow,deny
                allow from all
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/m.yourdomain_error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/m.yourdomain_access.log combined
</VirtualHost>
</pre>