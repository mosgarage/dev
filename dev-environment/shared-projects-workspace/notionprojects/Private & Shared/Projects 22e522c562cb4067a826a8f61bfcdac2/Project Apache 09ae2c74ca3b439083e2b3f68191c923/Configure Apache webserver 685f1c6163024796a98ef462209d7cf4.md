# Configure Apache webserver

Apache lets you configure the virtual host. The `conf` subdirectory in Apache is what you can use to make configuration changes.

To log into your Apache HTTP server, just connect to your server using your FTP client, and navigate to the `conf` subdirectory. It’s generally found in `/etc/httpd/conf/httpd.conf`.

Before you begin, it’s always wise to create a backup of this file. 
Once you have that, log into the server using an SSH client (Terminal 
for macOS or PuTTY for Windows).

You’ll have to enter your login credentials for the root account for 
the server. Now that you are in, let’s assume that you want to host two 
sites on the server, example1.com, and example2.com.

Before you begin, run the following command to create a root directory for both sites:

`mkdir /var/www/html/igecloud.dev`

`mkdir /var/www/html/igeclouds.com`

Next, you need to create an index.html file for both of these sites. 
You can do that by using the following command for each of the websites:

```json
nano /var/www/html/igecloud.dev/index.html
```

Now, add the following text:

`<html><title>igecloud.dev</title><h1>Welcome to this basic site</h1><p>This is just to show you how to host multiple sites on one server</p></html>`

`<html><title>igeclouds.com</title><h1>Welcome to this basic site</h1><p>This is just to show you how to host multiple sites on one server</p></html>`

Do this for both of the sites (swap out the URL in the command for each), and then run the following command for both to change the ownership of their directory:

`chown -R www-data:www-data /var/www/html/igeclouds.com`

`chown -R www-data:www-data /var/www/html/igecloud.dev`

Now, you’ll need to create the virtual host configuration file on 
Apache for each of these websites. This is possible by running the 
following command for each:

```json
nano /etc/apache2/sites-available/example1.com.conf
```

You’ll also need to add the following code to create the `Virtual Host`:

```json
<VirtualHost *:80>
ServerAdmin admin@example1.com
ServerName example1.com
DocumentRoot /var/www/html/example1.com
DirectoryIndex index.htmlErrorLog ${APACHE_LOG_DIR}/example1.com_error.logCustomLog ${APACHE_LOG_DIR}/example1.com_access.log combined
</VirtualHost>

```

Again, you’ll need to do this for both of your sites by swapping out 
the URLs and replacing them with the sites you want to host.

Once you’re done, you need to enable `Virtual Host` with the following command:

```
a2ensite igeclouds.com
a2ensite igecloud.dev

```

That’s it! You have now configured Apache to serve both sites from the same server. You can now test them by simply typing the URL for each site in your browser!