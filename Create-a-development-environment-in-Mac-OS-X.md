NB: Instructions updated for Catalina 1.15.4

Following [GETRAV]:

1. Install brew.
2. Uninstall the official Apache shipped with Catalina, as it will be in the way when installing other tools with brew.
3. Install Apache with brew.
4. Install PHP.
5. Verify that the system works.

# Install *Brew*

To install *brew* I've followed the procedure described in [BREW]:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew -version
brew update
brew doctor
```

If you already had *brew* installed, you may want to update it. I routinely execute the following three commands each time I use brew:

```
brew update
brew upgrade
brew cleanup
brew doctor
```

Blindly following [GETGRAV], I've also installed some libraries:

```
brew install openldap libiconv
```

# Uninstall official *Apache*, and install the *brew* one.

To uninstall the *Apache* shipped with *Catalina*, and install one from brew, I've followed [GETGRAV]:

```
sudo apachectl stop
sudo launchctl unload -w /System/Library/LaunchDaemons/org.apache.httpd.plist 2>/dev/null
brew install httpd
brew services start httpd
```

To verify that *Apache* is indeed working, go and visit [http://localhost:8080/](http://localhost:8080/), and you should see a reassuring message **It works**.

# Text editor

You need a good text editor to configure *Apache*. If you're daring, use *vi*. If you're not that hard-code, then you have some good options like:

* Atom - https://atom.io/ - My current favorite.
* TextMate - https://macromates.com/ -  My previous favorite
* TextWrangler - https://www.barebones.com/products/textwrangler/ - Used it for years and also very nice.

# Configuring *Apache*

NB: The following configuration is good for a development environment, where you don't have very big security considerations, and you probably need multiple sites to coexist. Don't use that configuration in a production environment. Or even a test environment, which should be almost identical to production.

The *Apache* main configuration file is at:

* ``/usr/local/etc/httpd/httpd.conf``
* There are other configuration files in that folder.

Contrary to [GETGRAV], I believe that using 8080 port is perfectly good for development environment, and I left it just like that.

* Look for ``#ServerName www.example.com:8080``
  * Change to ``ServerName localhost:8080``
  * Why? So *Apache* won't handover all requests to the first ``VirtualHost`` defined (see [SOSN]).
* Look for ``DocumentRoot "/usr/local/var/www"``
  * Change to ``DocumentRoot /Users/your_user/Sites``
  * Why? So *Apache* will look in the folder set in ``DocumentRoot`` for content to serve. Using a folder that is easily located within your user's home folder is convenient, as long as you're the only user in your computer.
* Also change ``<Directory /Users/your_user/Sites>``
  * Why? For the same reason as above.
* Look for ``AllowOverride``
  * Set it to ``AllowOverride All``
  * Why? This setting lets ``All`` configuration to be overridden by a ``.htaccess`` file placed in any folder or subfolder, which is very convenient as the ``.htaccess`` is often part of the installation procedure of any *Wordpress*, *Joomla*, *Dokuwiki* website.
* Look for ``LoadModule rewrite_module lib/httpd/modules/mod_rewrite.so``
  * Uncomment it, or add it if missing.
  * Why? This module allows to catch and modify the path in the request and map it to somewhere else. Once the module is active, you can configure it in ``.htaccess`. This is required by some frameworks like *Dokuwiki* or *Wordpress*.
* Look for ``User`` and ``Group``
  * Change to ``User your_user``
  * Change to ``Group staff``
  * Why? By letting *Apache* run using your own user, it will have access to all resources you can access. This is one thing you don't want to do in a production environment.

Add a basic ``index.html`` file on your new document root folder:
* Using your favorite text editor, create a new file called: ``/Users/your_user/Sites/index.html``
* Paste something like this

```
<html>
        <head>
                <title>Users/jmgonet/Sites/index.html</title>
        </head>
        <body>
                <h1>Users/jmgonet/Sites/index.html</h1>
                <p>Looks like working</p>
        </body>
</html>
```

Now you can restart *Apache* with the following command:

* ``sudo apachectl -k restart``

To verify that everything is all right, use your browser to navigate to:

* http://localhost:8080

And you should see the content of your basic ``index.html`` created just a moment ago.

# Installing multiple versions of PHP

Versions prior to 7.2 are deprecated, but you may want to test your application with them. Those are installed from a different *tap* that is not available by default. To download it, use the following command:

```
brew tap exolnet/homebrew-deprecated
```

I've installed *PHP5.6*, because this is the minimal requirement for *dokuwiki*, and also *PHP7.4* because it is the latest (as of today, at least)

```
brew install php@5.6
brew install php@7.4
```

The configuration files are located at:

* ``/usr/local/etc/php/`` + version number  + ``/php.ini``

Every time you install PHP via brew, you better close all terminal windows, and open a new one.

# Troubleshooting

## dyld: Library not loaded: /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib

After activating *PHP5.6*, you get the following error message:

```
php -version
dyld: Library not loaded: /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib
  Referenced from: /usr/local/bin/php
  Reason: image not found
zsh: abort      php -version
```

PHP5.6 poses a particular problem: it is dependent on *openssl1.0*, which is now deprecated. So there is some convoluted procedure to install the right version without breaking everything.

To verify which versions of *openssl* you've got installed in *brew*, use the following command:

* ``ls -al /usr/local/Cellar/openssl*``

If you're having this error message, chances are that you've only got the ``1.1.1`` version. But you can install the older one without removing the new. For this I followed the comment from [hasahmad](https://disqus.com/by/ahmadhas/).

Execute the following command to install *openssl1.0.0* (Also pay a visit to [Homebrew's bintray](https://bintray.com/homebrew/bottles/openssl/1.0.2t#files)):

```
brew install https://bintray.com/homebrew/bottles/download_file\?file_path\=openssl-1.0.2t.catalina.bottle.tar.gz
brew install https://bintray.com/homebrew/bottles/download_file\?file_path\=icu4c-64.2.catalina.bottle.tar.gz
```

If you check for the versions again, you'll see both - the 1.0.0 and the 1.1.1

You need to change the links from PHP5.6 towards openssl. For this:

```
sudo install_name_tool -change /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib /usr/local/Cellar/openssl/1.0.2t/lib/libcrypto.1.0.0.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/openssl/lib/libssl.1.0.0.dylib /usr/local/Cellar/openssl/1.0.2t/lib/libssl.1.0.0.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/openssl/lib/libssl.1.0.0.dylib /usr/local/Cellar/openssl/1.0.2t/lib/libssl.1.0.0.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
```

If you mess up your PHP, you can uninstall it and reinstall it again, and restart the procedure.


# References
* [BREW] **Homebrew - The Missing Package Manager for macOS (or Linux)**
  * Official page for downloading and installing *brew*.
  * https://brew.sh/
* [GETRAV] **macOS 10.15 Catalina Apache Setup: Multiple PHP Versions**
  * A very thorough procedure to have Apache and PHP working in Mac OS X Catalina.
  * Also check in the comments about the problem with dylib and PHP5.6
  * https://getgrav.org/blog/macos-catalina-apache-multiple-php-versions

# Other references
* [SOSN] **How does ServerName and ServerAlias work?**
  * A very illustrative answer by Jenny D.
  * https://serverfault.com/questions/520195/how-does-servername-and-serveralias-work
